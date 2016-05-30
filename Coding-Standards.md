```smalltalk
exampleMethod
    "Method-Comment"

    | example |
    example:= OrderedCollection new.

    example do: [ :each | 
        each doStuff ].
    ^ example
```