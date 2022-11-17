<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="PlayerFileMetadata">PlayerFileMetadata

  The player file metadata is represented by a struct and contains metadata information for a specific player file. This struct is returned by the following functions:

* [EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EpicGames_PlayerDataStorage_CopyFileMetadataAtIndex.htm)
* [EpicGames_PlayerDataStorage_CopyFileMetadataByFilename](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\PlayerDataStorage\EpicGames_PlayerDataStorage_CopyFileMetadataByFilename.htm)

|Key|Type|Description|
|----|----|----|
|FileSizeBytes|real|The total size of the file in bytes (Includes file header in addition to file contents)|
|MD5Hash|string|The MD5 Hash of the entire file (including additional file header), in hex digits|
|Filename|string|The file's name|
|LastModifiedTime|real|The POSIX timestamp when the file was saved last time.|
|UnencryptedDataSizeBytes|real|The size of data (payload) in file in unencrypted (original) form.|


<br><br>

---