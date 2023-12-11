# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).ResultType

## Enumeration
```realbasic
 Protected Enum ResultType
  String
  Picture
  PictureURL
  FileObject
  JSONObject
  Audio
```

## Remarks
Returned by [Response.ResultType](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response.ResultType) to indicate the data type of the response(s).

|Type|Comment|
|-----------|-------|
|String|A UTF-8 encoded text string.| 
|Picture|A Xojo `Picture` object.| 
|PictureURL|Like `String`, but specifically containing a URL pointing to a picture.| 
|JSONObject|A Xojo `JSONItem` object.| 
|Audio|A text-to-speech audio file object.| 
