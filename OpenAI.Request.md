# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).Request

## Class Declaration
```realbasic
 Protected Class Request
```

## Remarks
This class represents an API request. Set the appropriate properties of this class to build your request, then pass it to the factory method that corresponds to the API endpoint you want to make the request of.

Most properties are not valid for all endpoints. Refer to the [OpenAI documentation](https://platform.openai.com/docs/api-reference/introduction) for the endpoint you're interacting with to determine which properties are mandatory, which are optional, and which are invalid. If a `Request` has invalid properties set then an [exception](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.OpenAIException) will be raised when it gets rejected by the endpoint.

You may encounter situations where you need to set a request parameter that is either not wrapped by one of this class's properties, or where the property doesn't support the datatype you want to set for the parameter. For example, on some endpoints the `Input` parameter can optionally be an array of strings instead of just a single string. In such cases you can use the [Set()](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Set) method to manually set the parameter value. Care must be taken when doing this; the parameter name must be exactly right and the parameter datatype must be something that can be serialized by a JSONItem. 

## Example
This example builds a [ChatCompletion](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.ChatCompletion) request:

```realbasic
  OpenAI.APIKey = "YOUR API KEY"
  Dim request As New OpenAI.Request
  request.Model = "gpt-4"
  Dim chatlog As New OpenAI.ChatCompletionData
  chatlog.AddMessage("user", "What is the airspeed velocity of an unladen European swallow?")
  request.Messages = chatlog
 ' the request is now ready to be sent
  Dim result As OpenAI.Response = OpenAI.ChatCompletion.Create(request)
  Dim answer As String = result.GetResult()
```

## Methods
* [Constructor](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Constructor)
* [IsSet](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.IsSet)
* [Operator_Convert](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Operator_Convert)
* [Set](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Set)
* [UnSet](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.UnSet)

## Properties
* [BatchSize As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.BatchSize)
* [BestOf As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.BestOf)
* [ClassificationBetas As JSONItem](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ClassificationBetas)
* [ClassificationNClasses As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ClassificationNClasses)
* [ClassificationPositiveClass As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ClassificationPositiveClass)
* [ComputeClassificationMetrics As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ComputeClassificationMetrics)
* [Echo As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Echo)
* [File As MemoryBlock](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.File)
* [FileMIMEType As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.FileMIMEType)
* [FileName As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.FileName)
* [FineTuneID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.FineTuneID)
* [FrequencyPenalty As Single](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.FrequencyPenalty)
* [Input As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Input)
* [Instruction As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Instruction)
* [Language As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Language)
* [LearningRateMultiplier As Single](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.LearningRateMultiplier)
* [LogItBias As JSONItem](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.LogItBias)
* [LogProbabilities As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.LogProbabilities)
* [MaskImage As Picture](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.MaskImage)
* [MaxTokens As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.MaxTokens)
* [Messages As JSONItem](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Messages)
* [Model As Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Model)
* [NumberOfEpochs As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.NumberOfEpochs)
* [NumberOfResults As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.NumberOfResults)
* [PresencePenalty As Single](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.PresencePenalty)
* [Prompt As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Prompt)
* [PromptLossWeight As Single](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.PromptLossWeight)
* [Purpose As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Purpose)
* [ResponseFormat As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ResponseFormat)
* [ResultsAsBase64 As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ResultsAsBase64)
* [ResultsAsJSON As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ResultsAsJSON)
* [ResultsAsJSON_Verbose As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ResultsAsJSON_Verbose)
* [ResultsAsSRT As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ResultsAsSRT)
* [ResultsAsText As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ResultsAsText)
* [ResultsAsURL As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ResultsAsURL)
* [ResultsAsVTT As Boolean](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ResultsAsVTT)
* [Size As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Size)
* [SourceImage As Picture](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.SourceImage)
* [Stop As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Stop)
* [Suffix As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Suffix)
* [Temperature As Single](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Temperature)
* [TopLogProbabilities As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.TopLogProbabilities)
* [Top_P As Single](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.Top_P)
* [TrainingFile As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.TrainingFile)
* [User As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.User)
* [ValidationFile As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Request.ValidationFile)
