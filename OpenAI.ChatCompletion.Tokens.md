# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[ChatCompletion](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion).Tokens

## Method signature
```realbasic
 Function Tokens(ResultIndex As Integer = 0) As OpenAI.TokenEngine
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ResultIndex|Integer|Optional. The index of the result to retrieve if there are more than one. If the index is invalid then an `OutOfBoundsException` will be raised.|

## Return value
A reference to a [TokenEngine](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.TokenEngine) for the result at `ResultIndex`. Not all endpoints provide token information.

