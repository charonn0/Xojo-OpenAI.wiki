# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).AudioGeneration

## Class Declaration
```realbasic
 Protected Class AudioGeneration
 Inherits OpenAI.Response
```

## Remarks
This class represents an API Text-to-Speech (TTS) response. Refer to the OpenAI documentation on the [`/v1/audio/speech`](https://platform.openai.com/docs/api-reference/audio/createSpeech) endpoint for further details.

## Example
This example uploads some text and downloads the spoken version as an MP3:

```realbasic
 OpenAI.APIKey = "YOUR KEY HERE"
 Dim data As String = "This is a test. This is a test of the OpenAI API. This is only a test."
 Dim response As OpenAI.Response = OpenAI.AudioGeneration.Create(data, "tts-1", "alloy")
 Dim audio As MemoryBlock = response.GetResult()
```

This example does the same as the previous example, but asks for the raw audio data only:

```realbasic
 OpenAI.APIKey = "YOUR KEY HERE"
 Dim data As String = "This is a test. This is a test of the OpenAI API. This is only a test."
 Dim audio As MemoryBlock = OpenAI.AudioGeneration.CreateRaw(data, "tts-1", "alloy")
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
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioGeneration.Create)
* [CreateRaw](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioGeneration.CreateRaw)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioGeneration.IsValid)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioGeneration.Prevalidate)