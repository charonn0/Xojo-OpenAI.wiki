# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[FineTuneData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData).FindLine

## Method signature
```realbasic
 Function FindLine(Prompt As String, Completion As String, StartWith As Integer = 0) As Integer
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Prompt|String|Part of the prompt text to look for.|
|Completion|String|Part of the training completion to look for.|
|StartWith|Integer|The index of the line to start looking at.|

## Return value
The index of the first/next line that matches the search parameters. If the `Prompt` or the `Completion` are the empty string then the other parameter is used exclusively (both cannot be empty.)

## See also
* [FineTuneData.GetLine](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData.GetLine)