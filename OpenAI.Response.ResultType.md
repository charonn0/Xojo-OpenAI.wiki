# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Response](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response).ResultType

## Method signature
```realbasic
 Function ResultType(Index As Integer = 0) As OpenAI.ResultType
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|Optional. The index of the result to retrieve if there are more than one. If the index is invalid then an `OutOfBoundsException` will be raised.|

## Return value
A member of the [`ResultType`](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ResultType) enumeration.

## Remarks
Use this method to determine what kind of data will be returned by [Response.GetResult()](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult).

Usually, but not necessarily, all of the results in a single `Response` will be of the same type.