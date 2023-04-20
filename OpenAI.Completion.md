# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).Completion

## Class Declaration
```realbasic
 Protected Class Completion
 Inherits OpenAI.Response
```

## Remarks
This class represents an API text completion or edit response. Refer to the OpenAI documentation on the [`/v1/completions`](https://beta.openai.com/docs/api-reference/completions) and [`/v1/edits`](https://beta.openai.com/docs/api-reference/edits) endpoints for further details.

## Methods
* [FinishReason](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.FinishReason)
* [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult)
* [GetResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResultAttribute)
* [Tokens](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Tokens)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ToString)

## Properties
* [Created As Date](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Created)
* [ID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ID)
* [PromptTokenCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.PromptTokenCount)
* [ReplyTokenCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ReplyTokenCount)
* [ResultCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)
* [ResultType As OpenAI.ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType)
* [TokenCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.TokenCount)

## Shared methods
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion.Create)
* [Edit](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion.Edit)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion.IsValid)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion.Prevalidate)

## See also
* Examples:
    * [Correct natural language](https://github.com/charonn0/Xojo-OpenAI/wiki/Examples#correct-text)
    * [Translate natural language](https://github.com/charonn0/Xojo-OpenAI/wiki/Examples#translate-text)
    * [Answers from supplied text](https://github.com/charonn0/Xojo-OpenAI/wiki/Examples#answer-questions-based-on-supplied-text)