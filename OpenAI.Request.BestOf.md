# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request).BestOf

## Property declaration
```realbasic
 Dim BestOf As Integer
```

## Remarks
Generates `BestOf` completions server-side and returns the "best" (the one with the highest log probability per token). When used with [NumberOfResults](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.NumberOfResults), `BestOf` controls the number of candidate completions and `NumberOfResults` specifies how many to return – `BestOf` must be greater than `NumberOfResults`.
