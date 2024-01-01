# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).FineTuneData

## Class Declaration
```realbasic
 Protected Class FineTuneData
```

## Remarks
This class can create, load, and save JSONL-based training files for the fine-tuning API. Once you have created the training file locally you can upload it using the [File.Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File.Create) shared method.

## Example
This example creates a new training file and uploads it for use with fine-tuning:

```realbasic
  OpenAI.APIKey = "YOUR KEY HERE"
  Dim file As FolderItem = SpecialFolder.Desktop.Child("example.jsonl")
  Dim trainingdata As OpenAI.FineTuneData = OpenAI.FineTuneData.Create(file)
  trainingdata.AddLine("You are a helpful assistant.", "What is the capital of France?", "Paris is the capital of France.")
  trainingdata.AddLine("You are a helpful assistant.", "What is the capital of Germany?", "Berlin is the capital of Germany.")
  trainingdata.AddLine("You are a helpful assistant.", "What is the capital of Spain?", "Madrid is the capital of Spain.")
  ' etc. 
  trainingdata.Save(file, True)
  Dim trainingfile As OpenAI.File = OpenAI.File.Create(file, "fine-tune")
```

## Methods
* [AddLine](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData.AddLine)
* [GetLine](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData.GetLine)
* [RemoveLine](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData.RemoveLine)
* [Save](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData.Save)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData.ToString)

## Properties
* [Filename As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData.Filename)
* [LineCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData.LineCount)

## Shared methods
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData.Create)
* [Load](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData.Load)