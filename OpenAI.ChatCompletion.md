# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).ChatCompletion

## Class Declaration
```realbasic
 Protected Class ChatCompletion
 Inherits OpenAI.Response
```

## Remarks
This class represents an API chat completion response. Refer to the OpenAI documentation on the [`/v1/chat/completions`](https://platform.openai.com/docs/api-reference/chat/create) endpoint for further details.


## Methods
* [GenerateNext](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.GenerateNext)
* [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult)
* [GetResultRole](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.GetResultRole)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ToString)

## Properties
* [ChatLog As OpenAI.ChatCompletionData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.ChatLog)
* [Created As Date](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Created)
* [ID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ID)
* [ResultCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)
* [ResultType As OpenAI.ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType)

## Shared methods
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.Create)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.IsValid)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.Prevalidate)

## See also
* [Chat example](https://github.com/charonn0/Xojo-OpenAI/wiki/Examples#chatting-with-an-ai-assistant)