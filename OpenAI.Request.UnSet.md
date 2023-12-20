# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request).UnSet

## Method signature
```realbasic
 Sub UnSet(KeyName As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|KeyName|String|The name of the JSON key to delete from the request.|

## Remarks
Deletes the specified request parameter. The `KeyName` must exactly match the parameter name used by the API, which might not match the name of property exposed by this class. For example, the [NumberOfResults](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.NumberOfResults) property corresponds to the `"n"` API parameter.

## See also
* [Request.Set](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Set)
* [Request.IsSet](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.IsSet)

