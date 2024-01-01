# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[ChatCompletion](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion).Constructor

## Method signature
```realbasic
 Sub Constructor(ResponseData As JSONItem, Optional ChatLogData As JSONItem)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ResponseData|`JSONItem`|A previously generated response.|
|ChatLog|`JSONItem`|Optional. If specified, the chat log context for the `ResponseData`.|

## Remarks
Loads a previously created Response that was stored as JSON.