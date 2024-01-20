# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).Moderation

## Class Declaration
```realbasic
 Protected Class Moderation
 Inherits OpenAI.Response
```

## Remarks
This class represents an API content moderation response. Refer to the OpenAI documentation on the [`/v1/moderations`](https://beta.openai.com/docs/api-reference/moderations) endpoint for further details.

```realbasic
 OpenAI.APIKey = "YOUR API KEY"
 Dim result As OpenAI.Response = OpenAI.Moderation.Create("I will kill that bitch")
 Dim response As JSONItem = result.GetResult()
 If response.Value("flagged") = True Then
   Dim categories As JSONItem = response.Value("categories")
   Dim scores As JSONItem = response.Value("category_scores")
   ' etc
 End If
```

## Methods
* [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult)
* [GetResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResultAttribute)
* [HasResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.HasResultAttribute)
* [Operator_Convert](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Operator_Convert)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ToString)

## Properties
* [ID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ID)
* [Model As OpenAI.Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Model)
* [OriginalRequest As OpenAI.Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.OriginalRequest)
* [ResponseFormat As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResponseFormat)
* [ResultCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)
* [ResultType As OpenAI.ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType)

## Shared methods
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Moderation.Create)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Moderation.IsValid)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Moderation.Prevalidate)