# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request).LearningRateMultiplier

## Property declaration
```realbasic
 Dim LearningRateMultiplier As Single
```

## Remarks
The learning rate multiplier to use for training a [FineTune](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTune). The fine-tuning learning rate is the original learning rate used for pretraining multiplied by this value.

By default, the learning rate multiplier is the `0.05`, `0.1`, or `0.2` depending on final [BatchSize](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.BatchSize) (larger learning rates tend to perform better with larger batch sizes). We recommend experimenting with values in the range `0.02` to `0.2` to see what produces the best results.