```smalltalk
exampleMethod
    "Method-Comment"

    | example |
    example:= OrderedCollection new.

    example do: [ :each | 
        each doStuff ].
    ^ example
```
Übernommen aus vorhandenen Code:
- keine Leezeile nach Methodensignatur