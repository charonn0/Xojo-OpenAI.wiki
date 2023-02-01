# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Moderation](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTune).Create

## Method signatures
```realbasic
 Shared Function Create(Request As OpenAI.Request) As OpenAI.FineTune
 Shared Function Create(TrainingFileID As String) As OpenAI.FineTune
```

## Parameters
#### `Create(OpenAI.Request)`

|Name|Type|Comment|
|----|----|-------|
|Request|[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request)|An OpenAI request object.|

#### `Create(String)`

|Name|Type|Comment|
|----|----|-------|
|TrainingFileID|String|The ID of the training file.|

## Return value
Returns a new instance of `OpenAI.FineTune`.
