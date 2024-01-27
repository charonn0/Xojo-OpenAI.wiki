# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).ResultType

## Enumeration
```realbasic
 Protected Enum JobStatus
  Queued
  ValidatingFiles
  Running
  Succeeded
  Failed
  Canceled
  Pending
```

## Remarks
Returned by [FineTuneJob.Status](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.FineTuneJob.Status) to indicate the current status of the job.

|Type|Comment|
|-----------|-------|
|Queued|Received but not yet processed| 
|ValidatingFiles|Checking the training file(s) for errors.| 
|Running|The training job is currently running.| 
|Succeeded|The job completed without error.| 
|Failed|The job completed with errors.| 
|Canceled|The job was canceled by the user.| 
|Pending|Reserved.| 
