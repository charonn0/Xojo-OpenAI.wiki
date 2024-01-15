# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[ChatCompletionData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData).Save

## Method signature
```realbasic
Sub Save(ChatLogFile As FolderItem, Overwrite As Boolean = False)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ChatLogFile|FolderItem|The file to save the log in.|
|Overwrite|Boolean|Optional. If `True` then the `ChatLogFile` is overwritten if it exists.|

## Remarks
Saves the internal JSONItem to the specified file.
