# Details
The existing documentation within the Visual Basic codebase is to a fair degree. Every file has at least some documentation. However:
- Only some modules have an explanation
- Only some functions have an explanation

There is a standard that is followed by the existing documentation which is:
```vb
' <summary>
' Explantation...
' </summary>
Sub Method
    ...
End Sub
```

but this only appears on some modules, some functions, and some Enum members.  
It is not clear why only some of them have comment explanations, so this can be improved.

After we convert the codebase to C#, we should document all modules/functions/enums/properties correctly according to the same standard. We should also insert comments about code within functions that isn't too obvious about what it's doing.