# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model).Lookup

## Method signature
```realbasic
 Shared Function Lookup(ModelName As String) As OpenAI.Model
 Shared Function Lookup(Index As Integer) As OpenAI.Model
```

## Parameters
#### `Lookup(String)`

|Name|Type|Comment|
|----|----|-------|
|ModelName|String|The name of the `Model` to retrieve. If no model matches the name then the return value is `Nil`|

#### `Lookup(Integer)`

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the `Model` to retrieve. If the index is invalid then an `OutOfBoundsException` will be raised.|

## Return value
An instance of `OpenAI.Model` representing the requested AI model.

## See also
* [Model.Count](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Count)
