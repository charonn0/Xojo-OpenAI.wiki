# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[TokenEngine](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.TokenEngine).Alternates

## Method signature
```realbasic
Function Alternates(TokenIndex As Integer) As Dictionary
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|TokenIndex|Integer|The index of the token to get alternate tokens for.|

## Return value
A Dictionary of `"string":Double` pairs containing the alternate tokens and their probabilities. 

## Example
This example gets the alternate tokens for the first token in the response.
```realbasic
 Dim reply As OpenAI.ChatCompletion = OpenAI.ChatCompletion.Create(chatlog, "user", "Who won the world series in 2020?")
 Dim alternates As Dictionary = reply.Tokens.Alternates(0)
```