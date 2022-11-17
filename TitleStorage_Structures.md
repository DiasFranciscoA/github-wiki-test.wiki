<a id="top"></a>
<!-- Page HTML do not touch -->
<a /><p align="right">[Back To Top](#top)</p>

# <a name="TitleFileMetadata">TitleFileMetadata

  The player file metadata is represented by a struct and contains metadata information for a specific title file. This struct is returned by the following functions:

* [EpicGames_TitleStorage_CopyFileMetadataAtIndex](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EpicGames_TitleStorage_CopyFileMetadataAtIndex.htm)
* [EpicGames_TitleStorage_CopyFileMetadataByFilename](E:\Source\YoYoExtensionDocumentation\YoYoExtensionDocumentation_RoboHelp\contents\EpicOnlineServices\TitleStorage\EpicGames_TitleStorage_CopyFileMetadataByFilename.htm)

|Key|Type|Description|
|----|----|----|
|FileSizeBytes|double|The total size of the file in bytes (Includes file header in addition to file contents)|
|MD5Hash|string|The MD5 Hash of the entire file (including additional file header), in hex digits|
|Filename|string|The file's name|
|UnencryptedDataSizeBytes|double|The size of data (payload) in file in un-encrypted (original) form.|


<br><br>

---