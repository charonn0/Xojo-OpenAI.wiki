# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[ChatCompletionData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData).Load

## Method signature
```realbasic
Shared Function Load(ChatLogFile As FolderItem) As OpenAI.ChatCompletionData
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ChatLogFile|FolderItem|The JSON chat log file to load.|

## Return value
A new instance of `ChatCompletionData` with the `ChatLogFile` loaded into it.

## Remarks
Loads a chat log from a previously saved file.

## See also
* [ChatCompletionData.Save](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.Save)