# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request).Suffix

## Property declaration
```realbasic
 Dim Suffix As String
```

## Remarks
On [Completion](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Completion) requests, the suffix comes after a completion of inserted text.

On [FineTune](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTune) requests, the suffix is a string of up to 40 characters that will be added to your fine-tuned model name. For example, a suffix of `"custom-model-name"` would produce a model name like `ada:ft-your-org:custom-model-name-2022-02-15-04-21-04`.