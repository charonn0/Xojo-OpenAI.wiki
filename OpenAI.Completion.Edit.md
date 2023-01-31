# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Completion](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion).Edit

## Method signatures
```realbasic
 Shared Function Edit(Request As OpenAI.Request) As OpenAI.Completion
 Shared Function Edit(TextToEdit As String, EditInstruction As String, ResultCount As Integer = 1, Model As OpenAI.Model = Nil) As OpenAI.Completion
```

## Parameters
#### `Edit(OpenAI.Request)`

|Name|Type|Comment|
|----|----|-------|
|Request|[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request)|An OpenAI request object.|

#### `Edit( As String, As String, ResultCount As Integer = 1, Model As OpenAI.Model = Nil)`

|Name|Type|Comment|
|----|----|-------|
|TextToEdit|String|A prompt for the AI to edit.|
|EditInstruction|String|A natural language editing instruction.|
|ResultCount|Integer|Optional. The number of choices to return.|
|Model|[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model)|Optional. An AI model to use for the request. If not specified then `text-davinci-edit-001` is used.|

## Return value
Returns a new instance of `OpenAI.Completion` containing the response to the query.

## See also
* [Completion.Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion.Create)