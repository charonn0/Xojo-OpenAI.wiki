# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request).IsSet

## Method signature
```realbasic
 Function IsSet(KeyName As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|KeyName|String|The name of the JSON key to add to the request.|

## Return value
Returns `True` is the `KeyName` exists in the request.

## Remarks
Checks for the existence of the specified request parameter. The `KeyName` must exactly match the name used by the API.
