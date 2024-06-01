# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[TokenEngine](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.TokenEngine).Count

## Property declaration
```realbasic
Dim Count As Integer ' read-only
```
## Remarks
This property contains the number of tokens in the response, if that information is available.


## Example
```realbasic
 Dim reply As OpenAI.ChatCompletion = OpenAI.ChatCompletion.Create(chatlog, "user", "Who won the world series in 2020?")
 Dim tokencount As Integer = reply.Tokens.Count
```