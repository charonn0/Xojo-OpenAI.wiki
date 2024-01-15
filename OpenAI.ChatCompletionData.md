# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).ChatCompletionData

## Class Declaration
```realbasic
 Protected Class ChatCompletionData
```

## Remarks
This class represents a sequence of zero or more chat messages, which provide the context for the AI in [ChatCompletion](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion) requests.

Messages may be attributed to one of three entities: `"user"`, `"assistant"`, or `"system"`. A chat conversation is typically, but not necessarily, initiated with the `"system"` providing guidance to the AI `"assistant"` as to how to respond to the `"user"`.

```realbasic
 Dim chatlog As New OpenAI.ChatCompletionData
 chatlog.AddMessage("system", "You are a helpful assistant.")
 Dim reply As OpenAI.ChatCompletion = OpenAI.ChatCompletion.Create(chatlog, "user", "Who won the world series in 2020?")
```

## Methods
* [AddMessage](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.AddMessage)
* [Constructor](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.Constructor)
* [GetMessage](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.GetMessage)
* [GetMessageAttachments](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.GetMessageAttachments)
* [GetMessageRole](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.GetMessageRole)
* [GetMessageText](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.GetMessageText)
* [InsertMessage](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.InsertMessage)
* [Operator_Compare](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.Operator_Convert)
* [RemoveMessage](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.RemoveMessage)
* [Save](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.Save)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.ToString)

## Properties
* [MessageCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.MessageCount)

## Shared methods
* [Load](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData.Load)

## See also
* [ChatCompletion.ChatLog](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.ChatLog)