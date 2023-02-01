# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Moderation](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Moderation).Create

## Method signatures
```realbasic
 Shared Function Create(Request As OpenAI.Request) As OpenAI.Moderation
 Shared Function Create(Prompt As String, Model As OpenAI.Model = Nil) As OpenAI.Moderation
```

## Parameters
#### `Create(OpenAI.Request)`

|Name|Type|Comment|
|----|----|-------|
|Request|[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request)|An OpenAI request object.|

#### `Create(String, OpenAI.Model)`

|Name|Type|Comment|
|----|----|-------|
|Prompt|String|A prompt for the AI.|
|Model|[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model)|Optional. An AI model to use for the request. If not specified then `text-moderation-stable` is used.|

## Return value
Returns a new instance of `OpenAI.Moderation` containing the response to the query.
