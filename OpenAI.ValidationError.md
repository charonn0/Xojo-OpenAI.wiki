# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).ValidationError

## Enumeration
```realbasic
 Protected Enum ValidationError
  BatchSize
   BestOf
   ClassificationBetas
   ClassificationNClasses
   ClassificationPositiveClass
   ComputeClassificationMetrics
   Echo
   File
   FileMIMEType
   FileName
   FineTuneID
   FrequencyPenalty
   Input
   Instruction
   Language
   LearningRateMultiplier
   LogItBias
   LogProbabilities
   MaskImage
   MaxTokens
   Messages
   Model
   NumberOfEpochs
   NumberOfResults
   PresencePenalty
   Prompt
   PromptLossWeight
   Purpose
   ResultsAsType
   Size
   SourceImage
   Stop
   Suffix
   Temperature
   Top_P
   TrainingFile
   ValidationFile
   None
  ResultsAsURL=ValidationError.ResultsAsType
```

## Remarks
Returned by [Response.IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.IsValid) to indicate whether and how the request appears invalid.
