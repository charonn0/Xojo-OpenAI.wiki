# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request).IsSet

## Method signature
```realbasic
 Function IsSet(KeyName As String) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|KeyName|String|The name of the JSON key to look for.|

## Return value
Returns `True` if the `KeyName` has been set.

## Remarks
Checks for the existence of the specified request parameter. The `KeyName` must exactly match the parameter name used by the API, which might not match the name of property exposed by this class. For example, the [NumberOfResults](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.NumberOfResults) property corresponds to the `"n"` API parameter. 

## See also
* [Request.Set](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Set)
* [Request.UnSet](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.UnSet)
