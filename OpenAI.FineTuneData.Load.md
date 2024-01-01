# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[FineTuneData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData).Load

## Method signatures
```realbasic
 Shared Function Load(TrainingFile As FolderItem) As OpenAI.FineTuneData
 Shared Function Load(TrainingFile As OpenAI.File) As OpenAI.FineTuneData
```

## Parameters
#### `Edit(FolderItem)`

|Name|Type|Comment|
|----|----|-------|
|TrainingFile|FolderItem|A local JSONL file to load.|

|Name|Type|Comment|
|----|----|-------|
|TrainingFile|[File](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File)|A remote JSONL file to download.|



## Return value
Returns a new instance of `OpenAI.FineTuneData` containing the loaded JSONL lines.

## See also
* [FineTuneData.Save](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData.Save)