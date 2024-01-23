# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Embedding](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Embedding).Create

## Method signatures
```realbasic
 Shared Function Create(Request As OpenAI.Request) As OpenAI.Embedding
 Shared Function Create(Input As String, Model As OpenAI.Model) As OpenAI.Embedding
 Shared Function Create(Inputs() As String, Model As OpenAI.Model) As OpenAI.Embedding
 Shared Function Create(Inputs() As Integer, Model As OpenAI.Model) As OpenAI.Embedding
```

## Parameters
#### `Create(OpenAI.Request)`

|Name|Type|Comment|
|----|----|-------|
|Request|[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request)|An OpenAI request object.|

#### `Create(String, OpenAI.Model)`

|Name|Type|Comment|
|----|----|-------|
|Input|String|The text to create an embedding for.|
|Model|[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model)|An AI model that supports embeddings.|

#### `Create(String(), OpenAI.Model)`

|Name|Type|Comment|
|----|----|-------|
|Input|String array|The texts to create embeddings for.|
|Model|[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model)|An AI model that supports embeddings.|

#### `Create(Integer(), OpenAI.Model)`

|Name|Type|Comment|
|----|----|-------|
|Input|Integer array|An integer vector to create an embedding for.|
|Model|[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model)|An AI model that supports embeddings.|

## Return value
Returns a new instance of `OpenAI.Embedding` containing the response to the request.

## Remarks
Creates a new `Embedding` from a given text, list of texts, or integer vector.