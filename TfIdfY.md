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

## Visualization

### Preparing data in Python

Keywords that at least once appear among top 20:
```
>>> T20 = set()
>>> for i in range(ny): T20 = T20.union(set({ e[0] for e in Q[i][0:20] }))
>>> len(T20)
393
>>> TQ = {}
>>> for i in range(ny):
   for j, e in enumerate(Q[i]):
      key = e[0]
      if key in T20: 
         if key in TQ: TQ[key].append((yMin+i,j+1,e[1]))
         else: TQ[key] = [(yMin+i,j+1,e[1])]
>>> TQ['holland']
[(1980, 18, 0.005487704463496271), (1981, 7, 0.009759383506104165), (1991, 121, 0.0008946101547262151), 
 (1994, 211, 0.0005285081529459487), (1996, 367, 0.00036827862287185526), (1998, 398, 0.00032767102195237186), 
 (2015, 11146, 1.1194871324588959e-05)]
>>> import json
>>> with open('TQ.json','w') as jsonF: json.dump(TQ,jsonF) 
```

List of keywords for manual editing of their type:
```
>>> TQ50 = { e : sum([ 1 for t in TQ[e] if t[1] < 51 ]) for e in TQ }
>>> L = [ (e, len(TQ[e]), TQ50[e]) for e in TQ ]
>>> L.sort(key=lambda x: x[1], reverse=True)
>>> L[0:50]
>>> for i,e in enumerate(L): 
   print("{:>3}, {:<20} , 0, {:>3}, {:>3}".format(i+1,e[0],e[1],e[2]))
```
0 - general; 1 - medical; 2 - personal; 3 - geographical

Save as `top.txt`.
https://raw.githubusercontent.com/bavla/SocNet/master/analysis/year/top.txt

To read it in python

```
>>> import csv
>>> with open('top.txt', newline='') as csvfile:
   reader = csv.reader(csvfile, delimiter=',')
   com = next(reader); head = next(reader); D = {}
   for row in reader:
      D[row[0].strip()] = tuple((eval(e) for e in row[1:len(row)]))
>>> D['depression']
(1, 31)
```

### Visualization using R

```
library(rjson)
TQ <- fromJSON(file="TQ.json")
length(TQ)
[1] 393
cl <- colors(); N <- names(TQ)
x <- c(); y <- c()
plot(x,y,xlim=c(1978,2020),ylim=c(0,50),type='l')
for(j in 1:30){
  L <- TQ[[j]]; k <- length(L); x <- c(); y <- c()
  for(i in 1:k){
    z <- max(0,51-round(L[[i]][2]))
    if(z > 0) {x <- c(x,round(L[[i]][1])); y <- c(y,z)}
  }
  lines(x,y,type='o',pch=16,cex=0.7,col=cl[j+1])
  text(x[length(x)],y[length(y)],N[j],cex=0.7)
}
```


```
> cols <- c("black", "yellow4", "tomato3", "cornflowerblue", "coral2", "blue", 
+ "olivedrab3", "chocolate3", "darkblue", "blueviolet", "deeppink2", "cyan2", 
+ "green2", "gold4", "tan3", "orangered3", "aquamarine3", "red3", "cadetblue3", 
+ "orangered4", "chartreuse2", "yellowgreen", "tomato", "chocolate1", "darkgoldenrod3",
+ "darkolivegreen4", "darkmagenta", "darkolivegreen4", "darkorange2", "darkorchid3",
+ "dodgerblue3", "forestgreen", "firebrick1", "gold3", "darkcyan", "darkslateblue", 
+ "darkslategray4", "red4", "green4", "indianred1", "indianred3", "lightsalmon1",
+ "lightseagreen", "mediumorchid2", "mediumpurple3", "mediumseagreen", "mediumvioletred",
+ "lightslateblue", "lightslategrey", "maroon", "orange2", "orange4", "olivedrab", 
+ "navy", "mediumorchid", "cadetblue", "navajowhite3", "orange", "orangered", 
+ "chocolate4", "orchid4", "palegreen4", "plum4", "purple1", "purple4", "red1", 
+ "darkolivegreen3", "palevioletred3", "palevioletred4", "rosybrown", "royalblue2", 
+ "royalblue4", "salmon", "salmon3", "saddlebrown", "seagreen", "peru", "sienna1", 
+ "chartreuse3", "sienna3", "tan4", "slateblue", "slateblue4", "chartreuse4", "tomato4",
+ "turquoise3", "turquoise4", "violetred1", "violetred3", "springgreen3", "yellow3",
+ "steelblue2", "steelblue", "tan2" )
> length(cols)
[1] 94
```

```
> H <- read.table("top.txt",skip=1,sep=",",header=TRUE)
> head(H)
  i                    key type freq cnt
1 1  behavior                 0   35  17
2 2  disease                  1   34   6
3 3  older                    0   34   1
4 4  self                     0   33  10
5 5  mortality                1   33   2
6 6  information              0   32  17
> table(H$cnt)

  1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20  24 
260  51  16   4   7   2   6   4   5   6   7   7   3   2   1   2   4   3   1   1   1 
> ok3 <- H$cnt>3
> I3 <- H$i[ok3]; K3 <- trimws(as.character(H$key[ok3]))
> K3
 [1] "behavior"       "disease"        "self"           "information"    "performance"   
 [6] "gender"         "people"         "work"           "management"     "state"         
[11] "technology"     "drug"           "quality"        "depression"     "risk"          
[16] "knowledge"      "unit"           "user"           "disorder"       "small"         
[21] "aid"            "adjustment"     "dynamics"       "world"          "hiv"           
[26] "peer"           "school"         "experience"     "disability"     "base"          
[31] "learn"          "public"         "prevention"     "web"            "capital"       
[36] "infection"      "sexual"         "search"         "transmission"   "industry"      
[41] "trust"          "networking"     "media"          "complex"        "digital"       
[46] "collaborative"  "internet"       "collaboration"  "virtual"        "online"        
[51] "content"        "agent"          "mining"         "site"           "detection"     
[56] "mobile"         "recommendation" "software"       "node"           "privacy"       
[61] "0"              "big"            "sentiment"      "facebook"       "twitter"       
[66] "berkowitz"  
```
#### Manual clustering
```
K31 <- c(
"knowledge", "web", "networking", "media", "internet", "virtual", 
"collaboration", "collaborative", "online", "content", "site",
"mining", "mobile", "recommendation", "software", "privacy", "sentiment",
"facebook", "twitter" )

K32 <- c(
"disease", "drug", "hiv", "infection", "sexual",
"depression", "aid", "disability", "prevention", "transmission") 

K33 <- c(
"small", "world", "dynamics", "complex", "node", "0", "big", 
"risk", "disorder", "experience", "trust", "digital",  
"public", "capital", "industry",  "agent")

K34 <- c(
"information", "work", "state", "technology", "unit", "base",
"school", "learn", "search", "detection", 
"performance", "behavior", "management", "quality", "adjustment",
"people", "self", "gender", "user", "peer", "berkowitz")
```
#### WWW cluster
```
> K31 <- c(
+ "knowledge", "web", "networking", "media", "internet", "virtual", 
+ "collaboration", "collaborative", "online", "content", "site",
+ "mining", "mobile", "recommendation", "software", "privacy", "sentiment",
+ "facebook", "twitter" )
> K <- K31
> x <- c(); y <- c(); j <- 0
> plot(x,y,xlim=c(1999,2020),ylim=c(0,50),type='l')
> for(k in K){
+   j <- j+1; L <- TQ[[k]]; m <- length(L); x <- c(); y <- c()
+   for(i in 1:m){
+     z <- max(0,51-round(L[[i]][2]))
+     if(z > 0) {x <- c(x,round(L[[i]][1])); y <- c(y,z)}
+   }
+   lines(x,y,type='o',pch=16,cex=0.7,col=cl[j],lw=2)
+   text(x[length(x)],y[length(y)],k,cex=0.7)
+ }
```

![WWW](https://github.com/bavla/SocNet/blob/master/pics/www.png)

#### Network science cluster

```
> K33 <- c(
+ "small", "world", "dynamics", "complex", "node", "0", "big", 
+ "risk", "disorder", "experience", "trust", "digital",  
+ "public", "capital", "industry",  "agent")
> K <- K33
> x <- c(); y <- c(); j <- 0
> plot(x,y,xlim=c(1990,2020),ylim=c(0,50),type='l')
...
```
![Network science](https://github.com/bavla/SocNet/blob/master/pics/NS.png)

#### Medical cluster

```
> K32 <- c(
+ "disease", "drug", "hiv", "infection", "sexual",
+ "depression", "aid", "disability", "prevention", "transmission") 
> K <- K32
> x <- c(); y <- c(); j <- 0
> plot(x,y,xlim=c(1990,2009),ylim=c(0,50),type='l')
...
```
![Medicine](https://github.com/bavla/SocNet/blob/master/pics/med.png)

#### General cluster

```
> K34 <- c(
+ "information", "work", "state", "technology", "unit", "base",
+ "school", "learn", "search", "detection", 
+ "performance", "behavior", "management", "quality", "adjustment",
+ "people", "self", "gender", "user", "peer", "berkowitz")
> K <- K34
> x <- c(); y <- c(); j <- 0
> plot(x,y,xlim=c(1993,2020),ylim=c(0,50),type='l')
...
```
![General 0](https://github.com/bavla/SocNet/blob/master/pics/gen0.png)

![General](https://github.com/bavla/SocNet/blob/master/pics/gen.png)

#### Splitting the general cluster

```
> K34a <- c(
+ "work", "state",  "unit", "school",  "search",
+ "quality", "adjustment", "people", "gender",  "peer", "berkowitz")
> K <- K34a
> x <- c(); y <- c(); j <- 0
> plot(x,y,xlim=c(1993,2012),ylim=c(0,50),type='l')
...
```
![General A](https://github.com/bavla/SocNet/blob/master/pics/genA.png)

```
> K34b <- c(
+ "information", "base", "detection", "management", "user",
+ "behavior", "learn", "technology", "self", "performance" ) 
> K <- K34b
> x <- c(); y <- c(); j <- 0
> plot(x,y,xlim=c(1993,2020),ylim=c(0,50),type='l')
...
```
![General B](https://github.com/bavla/SocNet/blob/master/pics/genB.png)

## References

  - Julia Silge and David Robinson: Text Mining with R: A Tidy Approach. O'Reilly, 2017. https://www.tidytextmining.com/
  - Tomas Roelleke: Information Retrieval Models: Foundations and Relationships. Morgan & Claypool, 2013
  - Akiko Aizawa: An information-theoretic perspective of tf–idf measures. Information Processing and Management 39 (2003) 45–65
  - Paul Sheridan, Mikael Onsjö: Fisher's exact test explains a popular metric in information retrieval. 2020. https://arxiv.org/abs/2002.11844
  - Ignacio Arroyo-Fernandez, Carlos-Francisco Mendez-Cruz, Gerardo Sierra, Juan-Manuel Torres-Moreno, Grigori Sidorov: Unsupervised sentence representations as word information series: Revisiting TF-DF. Computer Speech & Language 56(2019) 107-129
