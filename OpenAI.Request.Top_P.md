# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request).Top_P

## Property declaration
```realbasic
 Dim Top_P As Single
```

## Remarks
An alternative to sampling with [Temperature](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Temperature), called nucleus sampling, where the model considers the results of the tokens with `Top_P` probability mass. 

For example, a `Top_P` of `0.1` means only the tokens comprising the top 10% probability mass are considered.

OpenAI generally recommends altering this _or_ `Temperature`, but not both.