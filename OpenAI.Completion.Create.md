# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Completion](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion).Create

## Method signatures
```realbasic
 Shared Function Create(Request As OpenAI.Request) As OpenAI.Completion
 Shared Function Create(Prompt As String, ResultCount As Integer = 1, Model As OpenAI.Model = Nil) As OpenAI.Completion
```

## Parameters
#### `Create(OpenAI.Request)`

|Name|Type|Comment|
|----|----|-------|
|Request|[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request)|An OpenAI request object.|

#### `Create(String, Integer, OpenAI.Model)`

|Name|Type|Comment|
|----|----|-------|
|Prompt|String|A prompt for the AI.|
|ResultCount|Integer|Optional. The number of choices to return.|
|Model|[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model)|Optional. An AI model to use for the request. If not specified then `text-davinci-003` is used.|

## Return value
Returns a new instance of `OpenAI.Completion` containing the response to the query.

## See also
* [Completion.Edit](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion.Edit)