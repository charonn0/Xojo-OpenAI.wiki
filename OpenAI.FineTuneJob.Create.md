# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[FineTuneJob](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob).Create

## Method signatures
```realbasic
 Shared Function Create(TrainingFile As OpenAI.File, BaseModel As OpenAI.Model, Name As String = "") As OpenAI.FineTuneJob
 Shared Function Create(TrainingFile As OpenAI.FineTuneData, BaseModel As OpenAI.Model, Name As String = "") As OpenAI.FineTuneJob
 Shared Function Create(TrainingFileID As String, BaseModel As OpenAI.Model, Name As String = "") As OpenAI.FineTuneJob
```

## Parameters
#### `Create(OpenAI.File, OpenAI.Model, String)`

|Name|Type|Comment|
|----|----|-------|
|TrainingFile|[File](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File)|A previously uploaded training file.|
|BaseModel|[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model)|The base model to be trained.|
|Name|`String`|Optional. If specified, a custom suffix to be included in the resulting model ID.|

#### `Create(OpenAI.FineTuneData, OpenAI.Model, String)`

|Name|Type|Comment|
|----|----|-------|
|TrainingFile|[FineTuneData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData)|A training file to be uploaded.|
|BaseModel|[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model)|The base model to be trained.|
|Name|`String`|Optional. If specified, a custom suffix to be included in the resulting model ID.|

#### `Create(String, OpenAI.Model, String)`

|Name|Type|Comment|
|----|----|-------|
|TrainingFileID|`String`|The ID of a previously uploaded training file.|
|BaseModel|[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model)|The base model to be trained.|
|Name|`String`|Optional. If specified, a custom suffix to be included in the resulting model ID.|

## Return value
Returns a new instance of `OpenAI.FineTuneJob`.
