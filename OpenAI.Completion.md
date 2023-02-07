# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).Completion

## Class Declaration
```realbasic
 Protected Class Completion
 Inherits OpenAI.Response
```

## Remarks
This class represents an API text completion or edit response. Refer to the OpenAI documentation on the [`/v1/completions`](https://beta.openai.com/docs/api-reference/completions) and [`/v1/edits`](https://beta.openai.com/docs/api-reference/edits) endpoints for further details.

## Methods
* [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult)
* [ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ToString)

## Properties
* [Created As Date](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Created)
* [ID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ID)
* [ResultCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)

## Shared methods
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion.Create)
* [Edit](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion.Edit)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion.IsValid)