<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Title_Storage">Title Storage

  The [Title Storage Interface](https://dev.epicgames.com/docs/game-services/title-storage) enables developers using  **Epic Online Services**  (EOS) to retrieve encrypted data from cloud servers. Data that you store through this interface is accessible to any user on any device where they can log in. While similar to the [Player Data Storage](PlayerDataStorage#Player_Data_Storage), this interface is specialized to handle game-specific data rather than user-specific data, and can provide different versions of files based on the user&#39;s platform, region, or other conditions.

## Functions

  These functions are provided for handling title storage:

* [EpicGames_TitleStorage_CopyFileMetadataAtIndex](#EpicGames_TitleStorage_CopyFileMetadataAtIndex)
* [EpicGames_TitleStorage_CopyFileMetadataByFilename](#EpicGames_TitleStorage_CopyFileMetadataByFilename)
* [EpicGames_TitleStorage_DeleteCache](#EpicGames_TitleStorage_DeleteCache)
* [EpicGames_TitleStorage_GetFileMetadataCount](#EpicGames_TitleStorage_GetFileMetadataCount)
* [EpicGames_TitleStorage_QueryFile](#EpicGames_TitleStorage_QueryFile)
* [EpicGames_TitleStorage_QueryFileList](#EpicGames_TitleStorage_QueryFileList)
* [EpicGames_TitleStorage_ReadFile](#EpicGames_TitleStorage_ReadFile)
* [EpicGames_TitleStorageFileTransferRequest_CancelRequest](#EpicGames_TitleStorageFileTransferRequest_CancelRequest)

## Structures

  These are the structures used by this API:

* [TitleFileMetadata](TitleStorage_Structures#TitleFileMetadata)


<br><br>

---