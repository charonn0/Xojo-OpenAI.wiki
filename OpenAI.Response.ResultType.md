# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Response](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response).ResultType

## Method signature
```realbasic
 Function ResultType(Index As Integer) As OpenAI.ResultType
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the result to retrieve. If the index is invalid then an `OutOfBoundsException` will be raised.|

## Return value
A member of the [`ResultType`](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ResultType) enumeration.

## Remarks
Use this method to determine what kind of data will be returned by [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult).