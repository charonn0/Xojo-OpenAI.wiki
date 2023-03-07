# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[ChatCompletionData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData).AddMessage

## Method signature
```realbasic
Sub AddMessage(Role As String, Content As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Role|String|One of "user", "assistant", or "system", identifying the speaker of the message.|
|Content|String|The message that the speaker is adding to the chat.|

## Remarks
Adds a new message to the end of the chat log.

## See also
* [ChatCompletionData.RemoveMessage](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.RemoveMessage)
* [ChatCompletionData.InsertMessage](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.InsertMessage)
* [ChatCompletionData.GetMessage](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.GetMessage)