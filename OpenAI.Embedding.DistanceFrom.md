# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Embedding](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Embedding).DistanceFrom

## Method signature
```realbasic
 Function DistanceFrom(OtherEmbedding As OpenAI.Embedding) As Double
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OtherEmbedding|`Embedding`|The embedding to be compared to _this_ embedding.|

## Return value
A Double between `-1.0` and `+1.0` where `+1.0` means completely identical and `-1.0` means completely different.

## Remarks
Calculates the cosine similarity between this embedding and the other embedding.