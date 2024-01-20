# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).AudioTranscription

## Class Declaration
```realbasic
 Protected Class AudioTranscription
 Inherits OpenAI.Response
```

## Remarks
This class represents an API audio transcription response. Refer to the OpenAI documentation on the [`/v1/audio/transcriptions`](https://platform.openai.com/docs/api-reference/audio/create) endpoint for further details.

## Example
This example uploads a file for transcription:

```realbasic
 OpenAI.APIKey = "YOUR KEY HERE"
 Dim file As FolderItem = SpecialFolder.Desktop.Child("speech.mp3")
 Dim reply As OpenAI.Response = OpenAI.AudioTranscription.Create(file)
 Dim transcript As String = reply.GetResult()
```

This example requests the output in raw SRT (subtitles file) format.

```realbasic
 OpenAI.APIKey = "YOUR KEY HERE"
 Dim file As FolderItem = SpecialFolder.Desktop.Child("speech.mp3")
 Dim transcript As String = OpenAI.AudioTranscription.CreateRaw(file, "srt")
```

## Methods
* [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult)
* [GetResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResultAttribute)
* [HasResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.HasResultAttribute)
* [Operator_Convert](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Operator_Convert)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ToString)

## Properties
* [Created As Date](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Created)
* [ID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ID)
* [Model As OpenAI.Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Model)
* [OriginalRequest As OpenAI.Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.OriginalRequest)
* [ResponseFormat As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResponseFormat)
* [ResultCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)
* [ResultType As OpenAI.ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType)

## Shared methods
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioTranscription.Create)
* [CreateRaw](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioTranscription.CreateRaw)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioTranscription.IsValid)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioTranscription.Prevalidate)