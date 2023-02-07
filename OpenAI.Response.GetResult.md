# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Response](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response).GetResult

## Method signature
```realbasic
 Function GetResult(Index As Integer = 0) As Variant
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|Optional. The index of the result to retrieve if there are more than one. If the index is invalid then an `OutOfBoundsException` will be raised.|

## Return value
A `Variant` containing the result. This may be a `String`, a `Picture`, a `JSONObject`, or another kind of data depending on the request. Refer to [Response.ResultType()](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType) to determine the type of the result.

## Remarks
Use this method to retrieve the response(s) to the query. The first (and often only) response is at index zero. The last response is at [Response.ResultCount](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)-1.