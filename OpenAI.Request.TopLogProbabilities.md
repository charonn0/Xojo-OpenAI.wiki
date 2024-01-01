# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request).TopLogProbabilities

## Property declaration
```realbasic
 Dim TopLogProbabilities As Integer
```

## Remarks
When [LogProbabilities](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.LogProbabilities) is `True`, this property specifies the number of alternate tokens to return in addition to the chosen tokens. For example, if `TopLogProbabilities` is `5`, the API will return 4 alternates for each token. 
