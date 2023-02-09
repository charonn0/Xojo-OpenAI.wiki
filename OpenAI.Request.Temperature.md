# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request).Temperature

## Property declaration
```realbasic
 Dim Temperature As Single
```

## Remarks
What sampling temperature to use, between `0.0` and `2.0`. Higher values like `0.8` will make the output more random, while lower values like `0.2` will make it more focused and deterministic.

OpenAI generally recommends altering this _or_ [Top_P](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Top_P) but not both.