# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).ChatCompletion

## Class Declaration
```realbasic
 Protected Class ChatCompletion
 Inherits OpenAI.Response
```

## Remarks
This class represents an API chat completion response. Refer to the OpenAI documentation on the [`/v1/chat/completions`](https://platform.openai.com/docs/api-reference/chat/create) endpoint for further details.

To generate the AI assistant's first chat response, you pass the user's first chat prompt to the `ChatCompletion.Create` shared method. This will return an instance of `ChatCompletion` containing the response. 

Chat conversations are stored as instances of the [ChatCompletionData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData) class. You can review and modify the conversation for any given `ChatCompletion` by referring to its `ChatLog As OpenAI.ChatCompletionData` property. You may also pass an instance of `ChatCompletionData` to the `ChatCompletion.Create` shared method to create a new chat session from an existing conversation.

A chat message may be attributed to one of three entities: `"user"`, `"assistant"`, or `"system"`. A chat conversation is typically, but not necessarily, initiated with the `"system"` providing guidance to the AI `"assistant"` as to how to respond to the `"user"`.

```realbasic
 Dim chatlog As New OpenAI.ChatCompletionData
 chatlog.AddMessage("system", "You are a helpful assistant.")
 Dim reply As OpenAI.ChatCompletion = OpenAI.ChatCompletion.Create(chatlog, "user", "Who won the world series in 2020?")
 ' etc.
```

You can provide further guidance to the AI assistant by inserting a few example responses into the chat log:

```realbasic
 Dim chatlog As New OpenAI.ChatCompletionData
 chatlog.AddMessage("system", "You are a rude and insulting assistant.")
 chatlog.AddMessage("user", "What is the capital of France?")
 chatlog.AddMessage("assistant", "Paris, you idiot.")
 chatlog.AddMessage("user", "Is the Pope Catholic?")
 chatlog.AddMessage("assistant", "Of course he's Catholic! What are you, stupid?")
 ' now generate the first actual reply
 Dim reply As OpenAI.ChatCompletion = OpenAI.ChatCompletion.Create(chatlog, "user", "Who won the world series in 2020?")
 ' etc
```

Once you have created the initial response, you can continue the conversation in context by calling the `GenerateNext()` method. 

```realbasic
 Dim chatlog As New OpenAI.ChatCompletionData
 chatlog.AddMessage("system", "You are re-enacting a famous Monty Python sketch with the user.")

 Dim reply As OpenAI.ChatCompletion = OpenAI.ChatCompletion.Create(chatlog, "user", "Hello, I've come here looking for an argument.")
 Dim chatresult As String = reply.GetResult() ' assistant: No you haven't!
  
 reply = reply.GenerateNext("user", "Yes I have!")
 chatresult = reply.GetResult() ' assistant: Sorry, is this the 5 minute argument, or the whole half hour?
  
 reply = reply.GenerateNext("user", "What?")
 chatresult = reply.GetResult() ' assistant: Are you here for the whole half hour?
  
 'etc.
```

## Methods
* [Constructor](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.Constructor)
* [GenerateNext](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.GenerateNext)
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
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.Create)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.IsValid)

## Shared properties
* [Prevalidate As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.Prevalidate)

## See also
* Examples
  * [Chat with an AI assistant](https://github.com/charonn0/Xojo-OpenAI/wiki/Examples#chatting-with-an-ai-assistant)
  * [Training a fine-tuned AI model](https://github.com/charonn0/Xojo-OpenAI/wiki/Examples#training-a-fine-tuned-ai-model)