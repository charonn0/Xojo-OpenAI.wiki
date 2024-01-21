# [OpenAI](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI).[Response](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Response).Operator_Subscript

## Method signature
```realbasic
 Function Operator_Subscript(Optional ResponseIndex As Integer, VectorIndex As Integer) As Double
```

## Return value
The vector at `VectorIndex` from the vector list corresponding to the `ResponseIndex`.

## Remarks
Call this method with array-access syntax. The `ResponseIndex` is almost always zero, and may be omitted.

### Syntax example
```realbasic
 Dim myEmbedding As OpenAI.Embedding ' assume populated
 Dim vector As Double = myEmbedding(5) ' retrieve 6th vector in the list
```

## See also
* [Embedding.Length](https://github.com/charonn0/Xojo-OpenAI/wiki/OpenAI.Embedding.Length)