# Lietz dataset 

```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/LietzSN")

Y <- read.csv("./year.clu",header=FALSE,skip=2)$V1
t <- table(Y)
t

> t
Y
1916 1925 1927 1936 1937 1938 1943 1945 1946 1948 1949 1950 1951 1953 1954 1955 1956 1957 1958 1959 1960 1961 
   1    1    1    1    1    3    1    2    1    3    1    5    4    2    5    5    3    4    2    3    7    8 
1962 1963 1964 1965 1966 1967 1968 1969 1970 1971 1972 1973 1974 1975 1976 1977 1978 1979 1980 1981 1982 1983 
   7    8    6    7    9   10    7   18   12    6   22   28   25   23   37   38   51   50   42   65   62   86 
1984 1985 1986 1987 1988 1989 1990 1991 1992 1993 1994 1995 1996 1997 1998 1999 2000 2001 2002 2003 2004 2005 
  89  112  107  113  102  110  165  182  254  248  286  289  351  381  451  475  583  573  649  812  833  981 
2006 2007 2008 2009 2010 2011 2012 
1202 1640 2032 2702 2717 3004 3634

length(t)
[1] 73

years <- as.integer(names(t))
length(years)

year <- years[1:73]
length(year)
freq <- t[1:73]
length(freq)

yt <- c(0,500,1000,3000,5000); yl <- c("0","500","1000","3000","5000")
plot(year,freq,cex=0.75,main="Lietz dataset: works per year", yaxt="n", xlab = "Years", ylab = "Freq")
axis(side=2,at=yt, labels=yl)
```
![Lietz year distribution](https://github.com/bavla/SocNet/blob/master/comparison/Rplot_L.png)