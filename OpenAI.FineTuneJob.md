# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).FineTuneJob

## Class Declaration
```realbasic
 Protected Class FineTuneJob
```

## Remarks
This class represents a fine-tune job that is, has been, or will be run with one of the base AI models. Refer to the OpenAI documentation on the [`/v1/fine_tuning/jobs`](https://platform.openai.com/docs/api-reference/fine-tuning/create) endpoint for further details.

Fine tuning requires the creation of JSONL-formatted training files. Refer to the [FineTuneData](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneData) class to generate such files.

## Example
This example creates a new fine tuning job using a previously-uploaded JSONL training [File](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File):

```realbasic
  OpenAI.APIKey = "YOUR KEY HERE"
  Dim trainingfile As OpenAI.File = OpenAI.File.Lookup(0) ' a previously uploaded training file
  Dim basemodel As OpenAI.Model = "gpt-3.5-turbo-1106" ' the model to be trained
  Dim job As OpenAI.FineTuneJob = OpenAI.FineTuneJob.Create(trainingfile, basemodel, "test")
  Dim jobID As String = job.ID ' e.g. "ftjob-cBiqPrOfW8sLZSSlMI2mLNYX"
```

Once the job is created it will take some time before it is finished running. You can check the status of a job by reading its `Status` property. You can retrieve existing jobs by calling the `Lookup()` shared method:

```realbasic
  OpenAI.APIKey = "YOUR KEY HERE"
  Dim job As OpenAI.FineTuneJob = OpenAI.FineTuneJob.Lookup("ftjob-cBiqPrOfW8sLZSSlMI2mLNYX")
  Select Case job.Status
  Case OpenAI.JobStatus.Succeeded
    ' finished running successfully
  Case OpenAI.JobStatus.Failed
    ' finished running with errors
  Else
    ' running or processing
  End Select
```

After the fine-tune job has successfully completed, the resulting fine-tuned [Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Model) will be available for use with any compatible endpoint:

```realbasic
  OpenAI.APIKey = "YOUR KEY HERE"
  Dim job As OpenAI.FineTuneJob = OpenAI.FineTuneJob.Lookup("ftjob-cBiqPrOfW8sLZSSlMI2mLNYX")
  If job.Status = OpenAI.JobStatus.Succeeded Then
    Dim modelID As String = job.FineTunedModel.ID ' e.g. "ft:gpt-3.5-turbo-1106:personal:test:8dwvgMxW"
  End If
```

Fine-tuned models are also listed alongside the base models:

```realbasic
  OpenAI.APIKey = "YOUR KEY HERE"
  Dim m As OpenAI.Model = "ft:gpt-3.5-turbo-1106:personal:test:8dwvgMxW"
  Dim response As OpenAI.ChatCompletion = OpenAI.ChatCompletion.Create("user", "What time is it?", m)
  Dim chatreply As String = response.GetResult()
```

## Methods
* [Cancel](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Cancel)
* [Delete](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Delete)
* [GetResultFile](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.GetResultFile)
* [ListEvents](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.ListEvents)
* [Refresh](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Refresh)

## Properties
* [Created As Date](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Created)
* [ErrorCode As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.ErrorCode)
* [ErrorMessage As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.ErrorMessage)
* [ErrorParam As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.ErrorParam)
* [FineTunedModel As OpenAI.Model](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.FineTunedModel)
* [Finished As Date](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Finished)
* [Hyperparameters As Dictionary](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Hyperparameters)
* [ID As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.ID)
* [Organization As String](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Organization)
* [ResultFileCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.ResultFileCount)
* [Status As FineTuneJob.JobStatus](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Status)
* [TokenCount As Integer](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.TokenCount)
* [TrainingFile As OpenAI.File](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.TrainingFile)
* [ValidationFile As OpenAI.File](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.ValidationFile)

## Shared methods
* [Count](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Count)
* [Create](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Create)
* [IsValid](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.IsValid)
* [Lookup](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Lookup)