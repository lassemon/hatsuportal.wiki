# PATCH Story (new image) – sequence diagram

Flow when the frontend calls `PATCH /stories/{storyId}` with a new image (base64) and the story has **no existing cover image**: a new staged image is created via the media gateway and then promoted to current.

```mermaid
sequenceDiagram
    autonumber
    participant Frontend
    participant StoryController
    participant StoryApiMapper
    participant UseCaseFactory
    participant ErrorHandlingDecorator
    participant UpdateStoryWithValidation
    participant UpdateStoryUseCase
    participant TransactionManager as TransactionManager(Post)
    participant StoryWriteRepository
    participant MediaGateway as MediaGateway(Post)
    participant MediaCommandFacade
    participant CreateStagedImageUseCase
    participant ImageRepository as ImageRepository(Media)
    participant PromoteImageVersionUseCase
    participant StoryLookupService
    participant StoryReadRepository
    participant UserGateway
    participant TagRepository
    participant CommentLookupService

    Frontend->>+StoryController: PATCH /stories/{storyId} (UpdateStoryRequest with image)
    StoryController->>StoryController: validateAuthentication(request)
    StoryController->>StoryApiMapper: toUpdateStoryInputDTO(updateStoryRequest, storyId, userId)
    StoryApiMapper-->>StoryController: UpdateStoryInputDTO (id, image: { mimeType, size, base64 })
    StoryController->>UseCaseFactory: createUpdateStoryUseCase()
    UseCaseFactory-->>StoryController: decorated use case
    StoryController->>ErrorHandlingDecorator: execute({ updatedById, updateStoryInput, storyUpdated, updateConflict })

    ErrorHandlingDecorator->>UpdateStoryWithValidation: execute(options)
    UpdateStoryWithValidation->>UpdateStoryWithValidation: validateDomainRules (visibility, name, description, image)
    UpdateStoryWithValidation->>UserGateway: getUserById(updatedById)
    UserGateway-->>UpdateStoryWithValidation: user
    UpdateStoryWithValidation->>StoryWriteRepository: findByIdForUpdate(storyId)
    StoryWriteRepository-->>UpdateStoryWithValidation: existingStory
    UpdateStoryWithValidation->>UpdateStoryWithValidation: validateAuthorization (canUpdateStory)
    UpdateStoryWithValidation->>UpdateStoryUseCase: execute(options)

    UpdateStoryUseCase->>TransactionManager: execute(callback, [storyRepository, tagRepository])

    rect rgb(240, 248, 255)
        Note over UpdateStoryUseCase, ImageRepository: Transaction scope (post) + media calls
        UpdateStoryUseCase->>StoryWriteRepository: findByIdForUpdate(storyId)
        StoryWriteRepository-->>UpdateStoryUseCase: existingStory (no cover image)
        UpdateStoryUseCase->>MediaGateway: getImageById(coverImageId)
        Note right of MediaGateway: existingStory.coverImageId null → not asked or returns notSet
        MediaGateway-->>UpdateStoryUseCase: ImageLoadResult.notSet()
        UpdateStoryUseCase->>UpdateStoryUseCase: clone story, apply name/visibility/description
        UpdateStoryUseCase->>UpdateStoryUseCase: syncCoverImage (path: no currentImage → Add cover image)

        UpdateStoryUseCase->>MediaGateway: createStagedImageVersion(role, mimeType, size, ownerEntityType, ownerEntityId, base64, createdById)
        MediaGateway->>MediaCommandFacade: createStagedImageVersion(command)
        MediaCommandFacade->>CreateStagedImageUseCase: execute({ createdById, createImageInput, imageCreated })
        CreateStagedImageUseCase->>CreateStagedImageUseCase: transactionManager.execute([imageRepository])
        CreateStagedImageUseCase->>CreateStagedImageUseCase: StagedImage.createNewFrom(…), storageKeyGenerator.generateStorageKey
        CreateStagedImageUseCase->>ImageRepository: insertStaged(stagedImage)
        ImageRepository-->>CreateStagedImageUseCase: ok
        CreateStagedImageUseCase-->>CreateStagedImageUseCase: imageCreated(imageId, stagedVersionId)
        MediaCommandFacade-->>MediaGateway: { imageId, stagedVersionId }
        MediaGateway-->>UpdateStoryUseCase: { imageIdForStory, stagedVersionId }

        UpdateStoryUseCase->>UpdateStoryUseCase: updatedStory.updateCoverImage(new CoverImageId(imageIdForStory))
        UpdateStoryUseCase->>StoryWriteRepository: update(updatedStory)
        StoryWriteRepository-->>UpdateStoryUseCase: savedStory

        UpdateStoryUseCase->>MediaGateway: promoteImageVersion({ imageId, stagedVersionId })
        MediaGateway->>MediaCommandFacade: promoteImageVersion(command)
        MediaCommandFacade->>PromoteImageVersionUseCase: execute({ imageId, stagedVersionId, imagePromoted })
        PromoteImageVersionUseCase->>ImageRepository: findByIdAndVersionId(imageId, stagedVersionId)
        ImageRepository-->>PromoteImageVersionUseCase: image (staged)
        PromoteImageVersionUseCase->>PromoteImageVersionUseCase: promoteToCurrent(stagedVersionId, permanentStorageKey)
        PromoteImageVersionUseCase->>ImageRepository: update(CurrentImage)
        ImageRepository-->>PromoteImageVersionUseCase: savedImage
        PromoteImageVersionUseCase-->>MediaCommandFacade: imagePromoted()
        MediaCommandFacade-->>MediaGateway: void
        MediaGateway-->>UpdateStoryUseCase: void

        UpdateStoryUseCase->>TransactionManager: return [savedStory]
    end

    TransactionManager-->>UpdateStoryUseCase: [savedStory] (transaction committed)

    UpdateStoryUseCase->>StoryLookupService: findById(savedStory.id)
    StoryLookupService->>StoryReadRepository: findById(id)
    StoryReadRepository-->>StoryLookupService: baseStory
    StoryLookupService->>UserGateway: getUserById(createdById)
    UserGateway-->>StoryLookupService: creator
    StoryLookupService->>MediaGateway: getImageById(coverImageId)
    MediaGateway-->>StoryLookupService: cover image (for response)
    StoryLookupService->>TagRepository: findByIds(tagIds)
    TagRepository-->>StoryLookupService: tags
    StoryLookupService->>CommentLookupService: listTopLevelForPost(storyId, …)
    CommentLookupService-->>StoryLookupService: comments
    StoryLookupService->>StoryLookupService: storyApplicationMapper.toDTOWithRelations(…)
    StoryLookupService-->>UpdateStoryUseCase: StoryWithRelationsDTO

    UpdateStoryUseCase->>StoryController: storyUpdated(dtoWithRelations) → updateResponse(200, …)
    StoryController->>Frontend: 200 OK, StoryWithRelationsResponse
```

## Path summary (new image, no existing cover)

1. **Controller** – Maps request to `UpdateStoryInputDTO`, creates decorated update use case, calls it and maps errors to HTTP.
2. **Validation** – Domain rules (e.g. `PostId`, `NonEmptyString` for image fields), load user and existing story, then `canUpdateStory`.
3. **UpdateStoryUseCase** – Inside post transaction:
   - Load existing story (no cover → `getImageById` not used or returns notSet).
   - **syncCoverImage** “Add cover image”: `mediaGateway.createStagedImageVersion(...)` → **MediaCommandFacade** → **CreateStagedImageVersionUseCase** → new staged image in **ImageRepository**; returns `imageId` + `stagedVersionId`.
   - Update story aggregate with `CoverImageId(imageId)`, then `storyRepository.update(updatedStory)`.
   - **Promote**: `mediaGateway.promoteImageVersion({ imageId, stagedVersionId })` → **MediaCommandFacade** → **PromoteImageVersionUseCase** → load image by id+version, `promoteToCurrent`, **ImageRepository.update(CurrentImage)**.
   - Return `[savedStory]` to commit the post transaction.
4. **Response** – **StoryLookupService.findById** loads story + creator (UserGateway) + cover image (MediaGateway) + tags + comments, maps to **StoryWithRelationsDTO**; controller sends **200** with **StoryWithRelationsResponse**.

## Files along the path

| Layer / BC        | File |
|-------------------|------|
| Controller        | `backend/src/infrastructure/controllers/StoryController.ts` (update) |
| API mapping       | `backend/src/infrastructure/dataAccess/http/mappers/StoryApiMapper.ts` (toUpdateStoryInputDTO) |
| Use case wiring   | `backend/src/infrastructure/services/UseCaseFactory.ts` (createUpdateStoryUseCase) |
| Decorator         | `packages/platform/.../ErrorHandlingUseCaseDecorator.ts` |
| Validation        | `boundedContext/postManagement/.../UpdateStoryUseCaseWithValidation.ts` |
| Use case          | `boundedContext/postManagement/.../UpdateStoryUseCase/UpdateStoryUseCase.ts` |
| Gateway (post)    | `boundedContext/postManagement/.../mediaManagement/gateways/MediaGateway.ts` |
| Facade (media)    | `boundedContext/mediaManagement/.../MediaCommandFacade.ts` |
| Create staged     | `boundedContext/mediaManagement/.../CreateStagedImageVersionUseCase.ts` |
| Promote           | `boundedContext/mediaManagement/.../PromoteImageVersionUseCase.ts` |
| Lookup            | `boundedContext/postManagement/.../StoryLookupService.ts` |
