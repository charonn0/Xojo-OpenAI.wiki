# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[ChatCompletionData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData).InsertMessage

## Method signature
```realbasic
Sub InsertMessage(Index As Integer, Role As String, Content As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index to insert the message at.|
|Role|String|One of "user", "assistant", or "system", identifying the speaker of the message.|
|Content|String|The message that the speaker is adding to the chat.|

## Remarks
Inserts a new message into the chat log, pushing existing messages downward.

## See also
* [ChatCompletionData.RemoveMessage](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.RemoveMessage)
* [ChatCompletionData.AddMessage](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.AddMessage)
* [ChatCompletionData.GetMessage](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.GetMessage)