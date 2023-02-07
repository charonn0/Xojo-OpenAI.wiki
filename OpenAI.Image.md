# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).Image

## Class Declaration
```realbasic
 Protected Class Image
 Inherits OpenAI.Response
```

## Remarks
This class represents an API image response. Refer to the OpenAI documentation on the [`/v1/images/generations`](https://beta.openai.com/docs/api-reference/images/create) and [`/v1/images/edits`](https://beta.openai.com/docs/api-reference/images/create-edit) endpoints for further details.

## Methods
* [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult)
* [ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ToString)

## Properties
* [Created As Date](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Created)
* [ResultCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)

## Shared methods
* [CreateVariation](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Image.CreateVariation)
* [Edit](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Image.Edit)
* [Generate](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Image.Generate)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Image.IsValid)