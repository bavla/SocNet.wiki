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
Previous code:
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


