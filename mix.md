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
˛˛˛