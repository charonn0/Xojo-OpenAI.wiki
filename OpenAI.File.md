# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).File

## Class Declaration
```realbasic
 Protected Class File
 Inherits OpenAI.Response
```

## Remarks
This class represents an API file response. Refer to the OpenAI documentation on the [`/v1/files`](https://beta.openai.com/docs/api-reference/files) endpoint for further details.

## Example
This example uploads a file.

```realbasic
 OpenAI.APIKey = "YOUR KEY HERE"
 Dim f As FolderItem = SpecialFolder.Desktop.Child("training.jsonl")
 Dim file As OpenAI.File = OpenAI.File.Create(f) ' upload
```

This example downloads a previously-created file.

```realbasic
 OpenAI.APIKey = "YOUR KEY HERE"
 Dim file As OpenAI.File = OpenAI.File.Lookup(0) ' get the first known file
 Dim content As String = file.GetResult() ' download
```
This example deletes a previously-created file.

```realbasic
 OpenAI.APIKey = "YOUR KEY HERE"
 Dim file As OpenAI.File = OpenAI.File.Lookup(0) ' get the first known file
 file.Delete()
```
## Methods
* [Delete](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File.Delete)
* [FinishReason](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.FinishReason)
* [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult)
* [GetResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResultAttribute)
* [Tokens](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Tokens)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ToString)

## Properties
* [Bytes As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File.Bytes)
* [Created As Date](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Created)
* [ID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ID)
* [Model As OpenAI.Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Model)
* [Name As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File.Name)
* [PromptTokenCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.PromptTokenCount)
* [Purpose As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File.Purpose)
* [ReplyTokenCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ReplyTokenCount)
* [ResponseFormat As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResponseFormat)
* [ResultCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)
* [ResultType As OpenAI.ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType)
* [TokenCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.TokenCount)
* [Type As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File.Type)

## Shared methods
* [Count](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File.Count)
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File.Create)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File.IsValid)
* [Lookup](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File.Lookup)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File.Prevalidate)