## 
Downloaded Python files from GitHub [Nets](https://github.com/bavla/Nets/tree/master/source), put to the C:\Nets (Daria`s computer). 
```
>>> gdir = 'C:/Nets'
>>> import sys, os, datetime
>>> sys.path = [gdir]+sys.path
>>> from TQ import *
>>> TQ.report()
semiring = combinatorial
add = add
mult = mul
sZero = 0
sOne = 1
...
>>> TQ.sAdd(3,4)
7
>>> TQ.sMul(3,4)
12
>>> TQ.path()
>>> TQ.report()
semiring = path
add = min
mult = add
sZero = inf
sOne = 0
...
>>> TQ.sAdd(3,4)
3
>>> TQ.sMul(3,4)
7
>>>
```

