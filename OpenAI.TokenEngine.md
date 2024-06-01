# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).TokenEngine

## Class Declaration
```realbasic
 Protected Class TokenEngine
```

## Remarks
This class represents the tokens of an API response. Not all endpoints provide token information.

## Methods
* [AlternateProbabilities](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.TokenEngine.AlternateProbabilities)
* [Alternates](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.TokenEngine.Alternates)
* [AlternateTokens](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.TokenEngine.AlternateTokens)
* [Probability](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.TokenEngine.Probability)
* [Token](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.TokenEngine.Token)

## Properties
* [Count As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.TokenEngine.Count)

## Example
This example gets the first token of the response, its probability, and a list of alternate tokens and their probabilities.

```realbasic
 Dim reply As OpenAI.ChatCompletion = OpenAI.ChatCompletion.Create(chatlog, "user", "Who won the world series in 2020?")
 Dim token As String = chat.Tokens.Token(0)
 Dim probability As Double = chat.Tokens.Probability(0)
 Dim alternates() As String = chat.Tokens.AlternateTokens(0)
 Dim altprobs() As Double = chat.Tokens.AlternateProbabilities(0)
```
