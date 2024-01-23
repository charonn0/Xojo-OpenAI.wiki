# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).Response

## Class Declaration
```realbasic
 Protected Class Response
```

## Remarks
This class represents a generic API response. It is the common ancestor to all other response classes, but can be used directly for "raw" access to the OpenAI API.

### Example
This example sends a request to the [`/v1/completions`](https://beta.openai.com/docs/api-reference/completions) endpoint, and collects the raw JSON output.

```realbasic
  Dim request As New OpenAI.Request
  request.Prompt = "What is the airspeed velocity of an unladen European swallow?"
  request.Model = "text-davinci-003"
  request.NumberOfResults = 5
  request.BestOf = 10
  
  Dim result As OpenAI.Response = OpenAI.Response.Create("/v1/completions", request)
  Dim choices() As JSONItem
  For i As Integer = 0 To result.ResultCount - 1
    choices.Append(result.GetResult(i))
  Next
```

## Methods
* [Constructor](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Constructor)
* [FinishReason](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.FinishReason)
* [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult)
* [GetResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResultAttribute)
* [HasResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.HasResultAttribute)
* [Operator_Convert](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Operator_Convert)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ToString)

## Properties
* [Created As Date](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Created)
* [ID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ID)
* [Model As OpenAI.Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Model)
* [OriginalRequest As OpenAI.Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.OriginalRequest)
* [ResponseFormat](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResponseFormat)
* [ResultCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)
* [ResultType As OpenAI.ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType)

## Shared methods
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Create)
* [CreateRaw](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.CreateRaw)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.IsValid)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Prevalidate)