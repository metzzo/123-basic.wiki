## Extended FOR Syntax
State: Implemented

Additionally to the classic `FOR i = 0 TO 10`, 123basic supports a UNTIL version of this syntax `FOR i = 0 UNTIL 10`, which does basically the same but excludes the last number (instead of 0-10 it goes 0-9). This is very helpful when iterating over an array or something similar but not intending to use "-1".
```
LOCAL arr[]
DIM arr[10]

// classic iterating
FOR i = 0 TO LEN(arr[]) - 1
    STDOUT "i: "+arr[i]+"\n"
NEXT

// new iterating
FOR i = 0 UNTIL LEN(arr[]) // the -1 is not needed
    STDOUT "i: "+arr[i]+"\n"
NEXT
```

## Array brackets not needed
State: Implemented

When passing arrays as an argument to a function GLB needs you to use `[]`. 123basic does this automatically for you.
```
LOCAL arr[]
STDOUT LEN(arr[]) // classic
STDOUT LEN(arr) // new
```
