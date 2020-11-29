# TF-IDF by years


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

```
```

```
```
