# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[FineTuneData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData).Create

## Method signature
```realbasic
 Shared Function Create(TrainingFile As FolderItem, Overwrite As Boolean = False) As OpenAI.FineTuneData
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TrainingFile|FolderItem|The new training file to create.|
|Overwrite|Boolean|Optional. If `True`, the `TrainingFile` will be overwritten if it exists.|

## Remarks
Create a new, empty JSONL training file.
