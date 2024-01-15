# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[ChatCompletionData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData).GetMessageAttachments

## Method signature
```realbasic
Function GetMessageAttachments(Index As Integer) As Variant()
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the message to get.|

## Return value
An array of zero of more attachment(s) to the message. Attachments may be either String URLs to an image file or Xojo Picture objects.

## See also
* [ChatCompletionData.GetMessage](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.GetMessage)
* [ChatCompletionData.GetMessageRole](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.GetMessageRole)
* [ChatCompletionData.GetMessageText](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.GetMessageText)