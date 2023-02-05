# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[FineTune](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTune).Lookup

## Method signatures
```realbasic
 Shared Function Lookup(Index As Integer) As OpenAI.FineTune
 Shared Function Lookup(FineTuneID As String) As OpenAI.FineTune
```
## Parameters
#### `Lookup(String)`

|Name|Type|Comment|
|----|----|-------|
|ModelName|String|The name of the `FineTune` to retrieve. If no `FineTune` matches the ID then the return value is `Nil`|

#### `Lookup(Integer)`

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the `FineTune` to retrieve. If the index is invalid then an `OutOfBoundsException` will be raised.|

## Return value
Returns a new instance of `OpenAI.FineTune`.

## See also
* [FineTune.Count](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTune.Count)
