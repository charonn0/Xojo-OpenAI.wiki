# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[ChatCompletion](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion).GenerateNext

## Method signature
```realbasic
Function GenerateNext(Role As String, Content As String, Model As OpenAI.Model = Nil) As OpenAI.ChatCompletion
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Role|String|One of "user", "assistant", or "system", identifying the speaker of the message.|
|Content|String|The message that the speaker is sending to the chat.|
|Model|[Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model)|Optional. An AI model to use for the request. If not specified then `gpt-3.5-turbo` is used.|

## Return value
A new instance of `ChatCompletion` containing the AI's reply to the message.

## Remarks
Pass the `Role` and `Content` of the user's chat message to generate the AI assistant's reply to that message. The AI is provided with [a complete transcript](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion.ChatLog) of the chat so far to give it the necessary context.

## Example
This example demonstrates how to use this method to carry on a chat conversation:

```realbasic
  OpenAI.APIKey = "YOUR KEY HERE"
  Dim reply As OpenAI.ChatCompletion = OpenAI.ChatCompletion.Create("user", "Hello, I've come here looking for an argument.")
  Dim chatresult As String = reply.GetResult() ' assistant: No you haven't!
  
  reply = reply.GenerateNext("user", "Yes I have!")
  chatresult = reply.GetResult() ' assistant: Sorry, is this the 5 minute argument, or the whole half hour?
  
  reply = reply.GenerateNext("user", "What?")
  chatresult = reply.GetResult() ' assistant: Are you here for the whole half hour?
  
  'etc.
```