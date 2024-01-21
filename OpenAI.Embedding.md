# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).Embedding

## Class Declaration
```realbasic
 Protected Class Embedding
 Inherits OpenAI.Response
```

## Remarks
This class represents an API embedding response. Refer to the OpenAI documentation on the [`/v1/embeddings`](https://platform.openai.com/docs/api-reference/embeddings) endpoint for further details.

An embedding is basically a list of numbers generated from a text that can be compared to other lists generated from other texts to determine how similar they are. Once generated you can save/reload an embedding for future comparisons.

## Example
This example creates two embeddings and then calculates the distance between them:

```realbasic
 OpenAI.APIKey = "YOUR KEY HERE"
 Dim embed1 As OpenAI.Embedding = OpenAI.Embedding.Create("Hello, my name is Alice.", "text-embedding-ada-002")
 Dim embed2 As OpenAI.Embedding = OpenAI.Embedding.Create("Hello, my name is Bob.", "text-embedding-ada-002")
 Dim distance As Double = embed1.DistanceFrom(embed2) ' 0.9008139275638367 (very similar)
```

## Methods
* [DistanceFrom](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Embedding.DistanceFrom)
* [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult)
* [GetResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResultAttribute)
* [HasResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.HasResultAttribute)
* [Operator_Convert](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Operator_Convert)
* [Operator_Subscript](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Embedding.Operator_Subscript)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ToString)

## Properties
* [Length As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Embedding.Length)
* [Model As OpenAI.Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Model)
* [OriginalRequest As OpenAI.Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.OriginalRequest)
* [Text As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Embedding.Text)
* [ResultCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)
* [ResultType As OpenAI.ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType)

## Shared methods
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Embedding.Create)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Embedding.IsValid)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Embedding.Prevalidate)