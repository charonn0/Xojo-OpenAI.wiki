# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).AudioTranslation

## Class Declaration
```realbasic
 Protected Class AudioTranslation
 Inherits OpenAI.AudioTranscription
```

## Remarks
This class represents an API audio translation response. Refer to the OpenAI documentation on the [`/v1/audio/translations`](https://platform.openai.com/docs/api-reference/audio/create) endpoint for further details.

## Example
This example uploads a file for translation:

```realbasic
 OpenAI.APIKey = "YOUR KEY HERE"
 Dim file As FolderItem = SpecialFolder.Desktop.Child("speech.mp3")
 Dim reply As OpenAI.Response = OpenAI.AudioTranslation.Create(file)
 Dim translation As String = reply.GetResult()
```

This example requests the output in raw SRT (subtitles file) format.

```realbasic
 OpenAI.APIKey = "YOUR KEY HERE"
 Dim file As FolderItem = SpecialFolder.Desktop.Child("speech.mp3")
 Dim translation As String = OpenAI.AudioTranslation.CreateRaw(file, "srt")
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
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioTranslation.Create)
* [CreateRaw](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioTranslation.CreateRaw)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioTranslation.IsValid)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioTranslation.Prevalidate)