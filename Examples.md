## Correct text
This example asks the AI to correct an English sentence.

```realbasic
  OpenAI.APIKey = "YOUR API KEY"
  Dim instruction As String = "Correct this to standard English" ' natural language instructions to AI
  Dim prompt As String = "This ez uh test uv teh OpenAI AIP"
  Dim result As OpenAI.Response = OpenAI.Completion.Edit(prompt, instruction)
  Dim correction As String = result.GetResult(0)
```

## Translate text
This example asks the AI to translate an English sentence into French.

```realbasic
  OpenAI.APIKey = "YOUR API KEY"
  Dim instruction As String = "Translate this into French: " + EndOfLine.UNIX + EndOfLine.UNIX
  Dim prompt As String = "Hello, I would like to purchase some matches"
  Dim result As OpenAI.Response = OpenAI.Completion.Create(instruction + prompt)
  Dim translation As String = result.GetResult(0)
```

## Explain source code
This example asks the AI to explain a snippet of Python source code.

```realbasic
  OpenAI.APIKey = "YOUR API KEY"
  Dim instruction As String = """""""" + EndOfLine.UNIX + "Here's what the above class is doing:" + EndOfLine.UNIX + "1." + EndOfLine.UNIX + EndOfLine.UNIX
  Dim prompt As String = "print('Hello, world!')" + EndOfLine.UNIX + EndOfLine.UNIX
  Dim result As OpenAI.Response = OpenAI.Completion.Create(prompt + instruction, 1, OpenAI.Model.GetByName("code-davinci-002"))
  Dim explanation As String = result.GetResult(0)
```

## Generate picture
This example asks the AI to generate a picture from a natural language prompt.

```realbasic
  OpenAI.APIKey = "YOUR API KEY"
  Dim result As OpenAI.Response = OpenAI.Image.Generate("A rodent of unusual size")
  Dim p As Picture = result.GetResult(0)
```

## Sending a custom request
This example creates a new [OpenAI.Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request) object and uses it to set the parameters of a custom request.

```realbasic
  OpenAI.APIKey = "YOUR API KEY"
  Dim request As New OpenAI.Request
  request.Model = OpenAI.Model.GetByName("text-davinci-003")
  request.MaxTokens = 60
  request.Prompt = "What is the airspeed velocity of an unladed European swallow?"
  Dim result As OpenAI.Response = OpenAI.Completion.Create(request)
  Dim choices() As String
  For i As Integer = 0 To result.ResultCount - 1
    choices.Append(result.GetResult(i).Trim)
  Next
```