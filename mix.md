# Mix

```
D = {"A": ["a", "b", "a", "c", "a"], "B": ["c", "b", "c", "c"], "C": ["d", "a", "d", "a", "d", "a"]}
for i,a in enumerate(D):
    S = D[a]; S.sort()
    T = {}; c = S[0]; n = 0
    for z in S:
        if z == c: n = n+1
        else: T[c] = n; c = z; n = 1
    T[c] = n
    print(str(i+1),a,T) 

----------------------------------------------
>>> D = {"A": ["a", "b", "a", "c", "a"], "B": ["c", "b", "c", "c"], "C": ["d", "a", "d", "a", "d", "a"]}
>>> D
{'A': ['a', 'b', 'a', 'c', 'a'], 'B': ['c', 'b', 'c', 'c'], 'C': ['d', 'a', 'd', 'a', 'd', 'a']}

>>> for i,a in enumerate(D): print(str(i+1),a)

1 A
2 B
3 C
>>> for i,a in enumerate(D): print(str(i+1),a,D[a])

1 A ['a', 'b', 'a', 'c', 'a']
2 B ['c', 'b', 'c', 'c']
3 C ['d', 'a', 'd', 'a', 'd', 'a']

>>> for i,a in enumerate(D):
    S = D[a]; S.sort()
    print(str(i+1),a,S); 

1 A ['a', 'a', 'a', 'b', 'c']
2 B ['b', 'c', 'c', 'c']
3 C ['a', 'a', 'a', 'd', 'd', 'd']
>>> for i,a in enumerate(D):
    S = D[a]; S.sort()
    T = {}; c = S[0]; n = 0
    for z in S:
        if z == c: n = n+1
        else: T[c] = n; c = z; n = 1
    T[c] = n
    print(str(i+1),a,T) 

1 A {'a': 3, 'b': 1, 'c': 1}
2 B {'b': 1, 'c': 3}
3 C {'a': 3, 'd': 3}
>>> 
```


```
import os
os.chdir("C:\\Users\\batagelj\\work\\Python\\WoS\\SocNet\\2018")
os.getcwd()
D = {"a":["a","b","a","c","a"], "b":["c","b","c","c"], "c":["d","a","d","a","d","a"], "d":["c"]}
E = {}
for i,a in enumerate(D):
  S = sorted(D[a]); T = {}; c = S[0]; n = 0
  for z in S:
    if z == c: n = n+1
    else: T[c] = n; c = z; n = 1
  T[c] = n; E[a] = [i+1,T]
#  print(i+1,a,T)
net = open("pajek.net", "w")
net.write('*vertices {0}\n'.format(len(E)))
for i,a in enumerate(E): net.write('{0} "{1}"\n'.format(E[a][0],a))
net.write("*arcs\n")
for a in E:
  for b in E[a][1]:
    net.write('{0} {1} {2}\n'.format(E[a][0],E[b][0],E[a][1][b]))
net.close()
```

When I use
```
E = {}
for i,a in enumerate(bigrams):
  S = sorted(bigrams[a]); T = {}; c = S[0]; n = 0
  for z in S:
    if z == c: n = n+1
    else: T[c] = n; c = z; n = 1
  T[c] = n; E[a] = [i+1,T]
```
I got the answer: 
```
---------------------------------------------------------------------------
IndexError                                Traceback (most recent call last)
<ipython-input-88-b212bee2f1bb> in <module>()
      1 E = {}
      2 for i,a in enumerate(bigrams):
----> 3   S = sorted(bigrams[a]); T = {}; c = S[0]; n = 0
      4   for z in S:
      5     if z == c: n = n+1
IndexError: list index out of range
```
I use previous code instead:
```
E = {}
for i,a in enumerate(bigrams):
    S = bigrams[a]; S.sort()
    T = {}; c = S[0]; n = 0
    for z in S:
        if z == c: n = n+1
        else: T[c] = n; c = z; n = 1
    T[c] = n
    print(str(i+1),a,T) 
    E[a] = [i+1,T]
```
But there is a problem as well:
```
IndexError                                Traceback (most recent call last)
<ipython-input-86-f07c349f89bc> in <module>()
      2 for i,a in enumerate(bigrams):
      3     S = bigrams[a]; S.sort()
----> 4     T = {}; c = S[0]; n = 0
      5     for z in S:
      6         if z == c: n = n+1
IndexError: list index out of range
```
Old version of writing to Pajek code:
```
net = open("pajek.net", "w")
n = len(E)
net.write('{0}{1}\n'.format('*vertices ',n))
for i,a in enumerate(E):
    net.write('{0} "{1}"\n'.format(E[a][0], a))
net.write("*arcs\n")
for a in E:
    i = E[a][0]
    for b in E[a][1]:
        j = E[b][0]; k = E[a][1][b]
        net.write('{0} {1} {2}\n'.format(i,j,k))
net.close()
```
## Improved version

The first program was based on assumption that each word appears on both sides of a dictionary. Because the decision to make an asymmetric network this is not the case anymore - the list S can be empty. We have to account for this case:
```
>>> D = {"a":["a","b","a","c","a"], "b":["c","b","c","c"], "e":[],
         "c":["d","a","d","a","d","a"], "d":["c"]}
>>> E = {}
>>> for i,a in enumerate(D):  
  S = sorted(D[a]); T = {}
  if S:
    c = S[0]; n = 0
    for z in S:
      if z == c: n = n+1
      else: T[c] = n; c = z; n = 1
    T[c] = n;
  E[a] = [i+1,T]
  print(i+1,a,T)

1 a {'a': 3, 'b': 1, 'c': 1}
2 b {'b': 1, 'c': 3}
3 e {}
4 c {'a': 3, 'd': 3}
5 d {'c': 1}
>>> net = open("pajek.net", "w")
>>> net.write('*vertices {0}\n'.format(len(E)))
12
>>> for i,a in enumerate(E): net.write('{0} "{1}"\n'.format(E[a][0],a))
6
6
6
6
6
>>> net.write("*arcs\n")
6
>>> for a in E:
  for b in E[a][1]:
    net.write('{0} {1} {2}\n'.format(E[a][0],E[b][0],E[a][1][b]))
6
6
6
6
6
6
6
6
>>> net.close()
```
We get the following Pajek network file
```
*vertices 5
1 "a"
2 "b"
3 "e"
4 "c"
5 "d"
*arcs
1 1 3
1 2 1
1 4 1
2 2 1
2 4 3
4 1 3
4 5 3
5 4 1
```

```
E = {}
for i,a in enumerate(D):  
  S = sorted(D[a]); T = {}
  if S:
    c = S[0]; n = 0
    for z in S:
      if z == c: n = n+1
      else: T[c] = n; c = z; n = 1
    T[c] = n;
  E[a] = [i+1,T]
#  print(i+1,a,T)
net = open("pajek.net", "w")
net.write('*vertices {0}\n'.format(len(E)))
for i,a in enumerate(E): net.write('{0} "{1}"\n'.format(E[a][0],a))
net.write("*arcs\n")
for a in E:
  for b in E[a][1]:
    net.write('{0} {1} {2}\n'.format(E[a][0],E[b][0],E[a][1][b]))
net.close()
```
