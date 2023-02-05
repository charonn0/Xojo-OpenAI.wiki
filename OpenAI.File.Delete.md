# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[File](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.File).Delete

## Method signature
```realbasic
 Sub Delete()
```

## Remarks
Deletes the file from the server.

## Example
This example deletes all of your files!

```realbasic
  OpenAI.APIKey = "YOUR KEY HERE"
  For i As Integer = 0 To OpenAI.File.Count - 1
    Dim file As OpenAI.File = OpenAI.File.Lookup(i)
    file.Delete()
  Next
```