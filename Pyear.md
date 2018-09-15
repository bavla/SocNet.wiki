# Year of publication
**September 15, 2018**
```
> setwd("C:/Users/batagelj/work/Python/WoS/SocNet/2018/WoS")
> Y <- read.csv("./yearN.clu",header=FALSE,skip=2)$V1
> t <- table(Y)
> t
Y
    0     1     2     3     4     6  1008  1010  1020  1030  1050  1082  1145  1195 
28602     5    80   250     1     2     1     1     1     1     1     1     2     1 
...
 1860  1861  1862  1863  1864  1865  1866  1867  1868  1869  1870  1871  1872  1873 
   22    21    25    33    23    25    25    27    15    18    31    27    27    30 
 1874  1875  1876  1877  1878  1879  1880  1881  1882  1883  1884  1885  1886  1887 
   27    34    25    22    23    32    34    22    37    39    29    38    37    54 
 1888  1889  1890  1891  1892  1893  1894  1895  1896  1897  1898  1899  1900  1901 
   30    35    54    41    40    38    56    53    61    56    56    54    56    57 
 1902  1903  1904  1905  1906  1907  1908  1909  1910  1911  1912  1913  1914  1915 
   73    63    77    74    87    75   114   105   109    97    97    97    85    83 
 1916  1917  1918  1919  1920  1921  1922  1923  1924  1925  1926  1927  1928  1929 
   73    69    65    80   107    92   128    95   111   128   140   157   172   153 
 1930  1931  1932  1933  1934  1935  1936  1937  1938  1939  1940  1941  1942  1943 
  146   174   202   189   210   169   208   210   198   221   204   152   158   174 
 1944  1945  1946  1947  1948  1949  1950  1951  1952  1953  1954  1955  1956  1957 
  162   210   265   302   326   397   492   454   457   481   538   589   619   707 
 1958  1959  1960  1961  1962  1963  1964  1965  1966  1967  1968  1969  1970  1971 
  712   765   869   906  1005  1062  1164  1360  1456  1740  1785  1973  2077  2256 
 1972  1973  1974  1975  1976  1977  1978  1979  1980  1981  1982  1983  1984  1985 
 2553  2851  3081  3206  3695  4104  4397  4909  5208  5697  6143  6361  6821  7792 
 1986  1987  1988  1989  1990  1991  1992  1993  1994  1995  1996  1997  1998  1999 
 8644  9430 10313 11288 13293 13496 15262 15908 17595 19383 20966 22967 25507 28105 
 2000  2001  2002  2003  2004  2005  2006  2007  2008  2009  2010  2011  2012  2013 
33562 35231 38869 42759 46466 50918 56072 60829 63349 67726 70907 70865 69502 66780 
 2014  2015  2016  2017  2018  2019  2020  2100 
59080 49009 33397 17087  3097     2     2     2 
> years <- as.numeric(names(t))
> year <- years[375:496]
> freq <- t[375:496]
> plot(year,freq,cex=0.75,main="Publications per year")
> model <- nls(freq~c*dlnorm(2019-year,a,b),start=list(c=1e6,a=2,b=0.7))
> model
Nonlinear regression model
  model: freq ~ c * dlnorm(2019 - year, a, b)
   data: parent.frame()
        c         a         b 
1.278e+06 2.543e+00 7.206e-01 
 residual sum-of-squares: 59507589

Number of iterations to convergence: 6 
Achieved convergence tolerance: 8.922e-06
> lines(year,predict(model,list(x=2019-year)),col="red",lw=2)
```

![Publication year distribution](https://github.com/bavla/SocNet/blob/master/analysis/year/pubYear.png)

Vladimir Batagelj, Patrick Doreian, Anuška Ferligoj and Nataša Kejžar: Understanding Large Temporal Networks and Spatial Networks: Exploration, Pattern Searching, Visualization and Network Evolution. Wiley Series in Computational and Quantitative Social Science. Wiley, 2014. p 35-37.