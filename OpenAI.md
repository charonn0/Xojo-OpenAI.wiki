# OpenAI

## Module declaration
```realbasic
 Protected Module OpenAI
```

## Remarks

Contains all methods, properties, classes, etc. relating to OpenAI.

## Classes

* [ChatCompletionData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletionData)
* [FineTuneData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData)
* [FineTuneJob](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob)
* [Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model)
* [OpenAIException](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.OpenAIException)
* [Response](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response)
  * [AudioGeneration](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Audiogeneration)
  * [AudioTranscription](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioTranscription)
    * [AudioTranslation](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.AudioTranslation)
  * [ChatCompletion](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion)
    * [ImageRecognition](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ImageRecognition)
  * [Embedding](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Embedding)
  * [File](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File)
  * [Image](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Image)
  * [Moderation](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Moderation)
* [Request](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request)
* [TokenEngine](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.TokenEngine)

## Enumerations
* [JobStatus](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.JobStatus)
* [ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ResultType)
* [TokenEstimationMethod](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.TokenEstimationMethod)
* [ValidationError](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ValidationError)

## Properties

* [APIKey As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.APIKey)
* [OrganizationID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.OrganizationID)

## Constants
* `Private Const OPENAI_URL = "https://api.openai.com"`: The base URL of the OpenAI API
* `Private Const USER_AGENT_STRING = "Xojo-OpenAI/0.1"`: The HTTP User-Agent string to use when making requests
* `Private Const USE_MBS = False`: If `True`, the [MBS libcurl plugin](https://www.monkeybreadsoftware.net/class-curlmbs.shtml) is enabled.
* `Private Const USE_RBLIBCURL = False`: If `True`, the [RB-libcURL](https://github.com/charonn0/RB-libcURL) wrapper is enabled (overrides `USE_MBS`).