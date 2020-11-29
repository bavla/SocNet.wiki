# TF-IDF by years

An attempt to apply the tf-idf approach to keywords by years.

I decided to try it on SN17 keywords network KWr. **Terms** are keywords, **documents** are all papers published in a year:

tf(K,Y) = # of instances of the keyword K in the year Y / # of all instances of keywords in the year Y

if(K) = log( # of years / # of years with some instance of K )

## Number of papers by year using R

```
> sdir <- "C:/Users/batagelj/work/Python/WoS/SocNet/2018/"
> wdir <- paste(sdir,"test",sep="")
> wdir
[1] "C:/Users/batagelj/work/Python/WoS/SocNet/2018/test"
> setwd(wdir)
> yFile <- paste(sdir,"Time/WAt/yearR.clu",sep="")
> yFile
[1] "C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/WAt/yearR.clu"
> Y <- read.table(yFile,skip=1,header=FALSE)
> dim(Y)
[1] 70792     1
> t <- table(Y$V1)
> length(t)
[1] 75
> t

1894 1901 1934 1939 1941 1946 1948 1950 1951 1953 1954 1955 1956 1957 1958 1959 1960 1961 1962 
   1    1    1    1    1    1    1    2    1    2    4    1    1    3    1    2    2    1    2 
1963 1964 1965 1966 1967 1968 1969 1970 1971 1972 1973 1974 1975 1976 1977 1978 1979 1980 1981 
   2    2    4    2    5    1    5   21    7    6   12   14   20   24   34   36   39   51   62 
1982 1983 1984 1985 1986 1987 1988 1989 1990 1991 1992 1993 1994 1995 1996 1997 1998 1999 2000 
  65   80   77   92   70   77   77   69   91  148  188  210  229  250  310  313  336  370  377 
2001 2002 2003 2004 2005 2006 2007 2008 2009 2010 2011 2012 2013 2014 2015 2016 2017 2018 
 427  466  562  603  707  915 1576 2119 2955 3564 4333 5035 6081 7006 9285 9693 9042 2618 
> t[37]
1980 
  51 
> y <- as.numeric(names(t)[37:75])
> f <- as.vector(t[37:75])
> plot(y,f,main="Years / SN17",pch=16)
```

![Years](https://github.com/bavla/SocNet/blob/master/pics/years17.png)

I decided to consider the time interval yMin = 1980 and yMax = 2018.

## Tf-Idf using Python

```
gdir = "c:/users/batagelj/work/python/graph/Nets"
wdir = "C:/Users/batagelj/work/Python/WoS/SocNet/2018/test"
sdir = "C:/Users/batagelj/work/Python/WoS/SocNet/2018/"
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N
from math import log
import collections

def readPajekClu(file):
    try:
        clu = open(file,'r')
    except:
        raise N.NetworkError(
            "Problems with Pajek file {0}".format(file))
    k = -1
    while True:
        line = clu.readline()
        if not line: break
        if line[0] == '%': continue
        if line[0] == '*':
            L = re.split('\s+',line.strip())
            control = L[0].lower()
            if control=='*vertices':
                num = eval(L[1])
                P = [0]*num
                k = 0; continue
        elif k >= 0:
            P[k] = eval(line.strip())
            k += 1
            if k > num: break
            continue
        else:
            raise N.NetworkError(
                "Problems on Pajek file {0}".format(file))
    clu.close()
    return P
```

```
WKfile = sdir+"WoS/WKr.net"
WK = N.loadPajek(WKfile)

yFile = sdir+"Time/WAt/yearR.clu"
WK.loadPajekClu("year",yFile)

yMin = 1980; yMax = 2018; ny = yMax-yMin+1 
C = [ collections.Counter() for i in range(ny)]
for e in WK._links:
   u = WK._links[e][0]-1; year = y[u]
   if year >= yMin:
      v = WK._links[e][1]; vlab = WK._nodes[v][3]['lab']
      C[year-yMin].update([vlab])

T = collections.Counter()
for i in range(ny): T = T+C[i]

N = collections.Counter()
for i in range(ny): N.update(list(C[i]))

S = [ sum(C[i].values()) for i in range(ny) ]

W = [ {} for i in range(ny) ]
for i in range(ny): 
   W[i] = { key: C[i][key]/S[i]*log(ny/N[key]) for key in list(C[i]) }

Q = [ [] for i in range(ny) ]
for i in range(ny):
   Q[i] = sorted(W[i].items(), key=lambda x: x[1], reverse=True)

for i in range(ny):
   print(yMin+i,"/",S[i],"-"*40,"\n")
   for j in range(50): print("{:>3} {:<20} {:.3f}".format(
      j+1,Q[i][j][0],round(1000*Q[i][j][1],3)) )
   print(" ")
```

The list of the 50 top keywords for each year is available in the file https://github.com/bavla/SocNet/blob/master/analysis/year/SN17_TF-IDF50.txt .

```
>>> import pickle
>>> pFile = open('Q-keywords17', 'wb')
>>> pickle.dump(Q,pFile)
>>> pFile.close()
```

```
>>> pFile = open('Q-keywords17', 'rb')
>>> Q1 = pickle.load(pFile)
>>> pFile.close()
```