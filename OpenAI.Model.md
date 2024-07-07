# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).Model

## Class Declaration
```realbasic
 Protected Class Model
```

## Remarks
This class represents an AI model. Refer to the OpenAI documentation on the [`/v1/models`](https://beta.openai.com/docs/api-reference/models) endpoint for further details.

Use the `Count()` and `Lookup()` shared methods to list and select from the available AI models, or use the `Operator_Convert()` method to create an instance of `Model` from the model name as a string. `Operator_Convert()` will raise an exception if the model name is invalid.

### Example
Listing and selecting from available models:
```realbasic
 ' using Count() and Lookup() to find the model you want
 Dim gpt4 As OpenAI.Model
 For i As Integer = 0 To OpenAI.Model.Count - 1
   Dim model As OpenAI.Model = OpenAI.Model.Lookup(i)
   If model.ID = "gpt-4" Then
     gpt4 = model
     Exit For
   End If
 Next
```
Or, calling `Operator_Convert()` with the name of the model:
```realbasic
 ' converting from the name
 Dim gpt4 As OpenAI.Model = "gpt-4"
```

## Methods
* [Delete](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Delete)
* [Operator_Convert](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Operator_Convert)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.ToString)

## Properties
* [AllowCreate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.AllowCreate)
* [AllowFineTuning As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.AllowFineTuning)
* [AllowLogProbs As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.AllowLogProbs)
* [AllowSampling As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.AllowSampling)
* [AllowSearchIndices As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.AllowSearchIndices)
* [AllowView As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.AllowView)
* [Created As Date](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Created)
* [Group As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Group)
* [ID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.ID)
* [IsBlocking As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.IsBlocking)
* [Organization As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Organization)
* [OwnedBy As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.OwnedBy)
* [Parent As Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Parent)
* [Root As Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Root)

## Shared Methods
* [Count](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Count)
* [GetModelsForEndpoint](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.GetModelsForEndpoint)
* [Lookup](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Lookup)

