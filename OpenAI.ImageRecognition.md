# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).ImageRecognition

## Class Declaration
```realbasic
 Protected Class ImageRecognition
 Inherits OpenAI.ChatCompletion
```

## Remarks
This class represents an API image interpretation response. Refer to the OpenAI documentation on the [`/v1/chat/completions` endpoint with the `gpt-4-vision-preview` model](https://platform.openai.com/docs/guides/vision) for further details.

To generate the AI assistant's first response, pass one or more images and a text prompt to the `ImageRecognition.Create` shared method. This will return an instance of `ImageRecognition` containing the response. 

Chat conversations are stored as instances of the [ChatCompletionData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData) class. You can review and modify the conversation for any given `ImageRecognition` by referring to its `ChatLog As OpenAI.ChatCompletionData` property. 

A chat message may be attributed to one of three entities: `"user"`, `"assistant"`, or `"system"`. However, for image recognition chat sessions you will usually only use `"user"`.

```realbasic
  OpenAI.APIKey = "YOUR KEY HERE"
  Dim url As String = "https://upload.wikimedia.org/wikipedia/commons/9/99/Aerial_view_of_the_White_House.jpg"
  Dim response As OpenAI.ImageRecognition = OpenAI.ImageRecognition.Create("What is this a photo of?", url)
  Dim answer As String = response.GetResult() ' This is an aerial photo of the the White House in Washington, DC.
```

Once you have created the initial response, you can continue the conversation in context by calling the `GenerateNext()` method. 

```realbasic
  OpenAI.APIKey = "YOUR KEY HERE"
  Dim url1 As String = "https://upload.wikimedia.org/wikipedia/commons/9/99/Aerial_view_of_the_White_House.jpg"
  Dim url2 As String = "https://upload.wikimedia.org/wikipedia/commons/b/bd/Taj_Mahal%2C_Agra%2C_India_edit3.jpg"
  
  Dim response As OpenAI.ImageRecognition = OpenAI.ImageRecognition.Create("What is this a photo of?", url1)
  Dim answer As String = response.GetResult() ' This is an aerial photo of the the White House in Washington, DC.
  
  response = response.GenerateNext("user", "What direction is the camera facing?")
  answer = response.GetResult() ' The camera is facing northward.
  
  response = response.GenerateNext("user",  "Is this a picture of the same building?", url2)
  answer = response.GetResult() ' No, this is a photo of the Taj Mahal located in Agra, India.

  ' etc.
```

You can include more than one image in a single request by using an array:

```realbasic
  OpenAI.APIKey = "YOUR KEY HERE"
  Dim urls() As String
  urls.Append("https://upload.wikimedia.org/wikipedia/commons/9/99/Aerial_view_of_the_White_House.jpg")
  urls.Append("https://upload.wikimedia.org/wikipedia/commons/b/bd/Taj_Mahal%2C_Agra%2C_India_edit3.jpg")
  Dim response As OpenAI.ImageRecognition = OpenAI.ImageRecognition.Create("Are these photos of the same building?", urls)
  Dim answer As String = response.GetResult() ' No, the first image is of the White House but the second image is of the Taj Mahal.
```


### Image formats
You may use either Xojo `Picture` objects or URLs to pictures on the Internet. Using URLs will improve performance since the picture data doesn't have to be encoded directly into the request.

## Methods
* [Constructor](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.Constructor)
* [GenerateNext](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ImageRecognition.GenerateNext)
* [GetResult](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResult)
* [GetResultRole](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.GetResultRole)
* [GetResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.GetResultAttribute)
* [HasResultAttribute](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.HasResultAttribute)
* [Operator_Convert](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Operator_Convert)
* [Tokens](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.Tokens)
* [ToString](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ToString)

## Properties
* [ChatLog As OpenAI.ChatCompletionData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.ChatLog)
* [Created As Date](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Created)
* [ID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ID)
* [Model As OpenAI.Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.Model)
* [OriginalRequest As OpenAI.Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.OriginalRequest)
* [PromptTokenCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.PromptTokenCount)
* [ReplyTokenCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.ReplyTokenCount)
* [ResponseFormat As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResponseFormat)
* [ResultCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultCount)
* [ResultType As OpenAI.ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType)
* [TokenCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.TokenCount)

## Shared methods
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ImageRecognition.Create)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ImageRecognition.IsValid)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ImageRecognition.Prevalidate)

## See also
* Examples
  * [Computer Vision](https://github.com/charonn0/Xojo-OpenAI/wiki/Examples#computer-vision)
  * [Chat with an AI assistant](https://github.com/charonn0/Xojo-OpenAI/wiki/Examples#chatting-with-an-ai-assistant)