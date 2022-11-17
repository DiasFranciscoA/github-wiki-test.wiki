<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="Player_Data_Storage">Player Data Storage

  The [Player Data Storage Interface](https://dev.epicgames.com/docs/game-services/player-data-storage) enables developers using  **Epic Online Services**  (EOS) to save encrypted, user-specific, game-specific data to cloud servers. Data that you store through this interface is accessible to the user on any device where they can log in. The Player Data Storage Interface supports any file format; typical use cases would include saved games and replay data.

## Functions

  These functions are provided for handling player data storage:

* [EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex](#EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex)
* [EpicGames_PlayerDataStorage_CopyFileMetadataByFilename](#EpicGames_PlayerDataStorage_CopyFileMetadataByFilename)
* [EpicGames_PlayerDataStorage_DeleteCache](#EpicGames_PlayerDataStorage_DeleteCache)
* [EpicGames_PlayerDataStorage_DeleteFile](#EpicGames_PlayerDataStorage_DeleteFile)
* [EpicGames_PlayerDataStorage_DuplicateFile](#EpicGames_PlayerDataStorage_DuplicateFile)
* [EpicGames_PlayerDataStorage_GetFileMetadataCount](#EpicGames_PlayerDataStorage_GetFileMetadataCount)
* [EpicGames_PlayerDataStorage_QueryFile](#EpicGames_PlayerDataStorage_QueryFile)
* [EpicGames_PlayerDataStorage_QueryFileList](#EpicGames_PlayerDataStorage_QueryFileList)
* [EpicGames_PlayerDataStorage_ReadFile](#EpicGames_PlayerDataStorage_ReadFile)
* [EpicGames_PlayerDataStorage_WriteFile](#EpicGames_PlayerDataStorage_WriteFile)
* [EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest](#EpicGames_PlayerDataStorageFileTransferRequest_CancelRequest)

## Structures

  These are the structures used by this API:

* [PlayerFileMetadata](PlayerDataStorage_Structures#PlayerFileMetadata)


<br><br>

---