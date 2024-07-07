# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model).Operator_Convert

## Method signature
```realbasic
Sub Operator_Convert(FromName As String)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|FromName|String|The name of the Model. For example, `"gpt-4"`.|

## Remarks
Creates an instance of `Model` from the specified model name. If the `FromName` is not a valid model name then an exception will be raised. 

## See also
* [Model.Lookup](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Lookup)
* [Model.Count](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model.Count)