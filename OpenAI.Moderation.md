# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).Moderation

## Class Declaration
```realbasic
 Protected Class Moderation
 Inherits OpenAI.Response
```

## Remarks
This class represents an API content moderation response. Refer to the OpenAI documentation on the [`/v1/moderations`](https://beta.openai.com/docs/api-reference/moderations) endpoint for further details.

## Methods
* [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult)
* [GetResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResultAttribute)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ToString)

## Properties
* [ID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ID)
* [ResultCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)
* [ResultType As OpenAI.ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType)

## Shared methods
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Moderation.Create)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Moderation.IsValid)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Moderation.Prevalidate)