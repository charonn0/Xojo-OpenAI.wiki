# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model).GetByIndex

## Method signature
```realbasic
 Shared Function GetByIndex(Index As Integer) As OpenAI.Model
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the `Model` to retrieve. If the index is invalid then an `OutOfBoundsException` will be raised.|

## Return value
An instance of `OpenAI.Model` representing the requested AI model.

## See also
* [Model.Count](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Count)
* [Model.GetByName](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.GetByName)