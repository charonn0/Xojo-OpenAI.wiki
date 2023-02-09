# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request).LogProbabilities

## Property declaration
```realbasic
 Dim LogProbabilities As Integer
```

## Remarks
Include the log probabilities on the specified number of most likely tokens, as well the chosen tokens. For example, if `LogProbabilities` is `5`, the API will return a list of the 5 most likely tokens. The API will always return the `LogProbabilities` of the sampled token, so there may be up to `LogProbabilities + 1` elements in the response.
