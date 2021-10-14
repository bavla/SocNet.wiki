# Number of authors

How is the number of authors changing through the years? Are authors becoming more collaborative?

At `SocNet/2018/Time/WAt` we have the network file `WAsr.net` and the partition file `yearR.clu`. Using Pajek I created the partition to a number of authors `numAuth.clu` (first mode class of the outdegree partition of `WAsr.net`)

## Python exercise - skip
First I tried to get data into Python
```
gdir = 'c:/users/batagelj/work/python/graph/Nets'
wdir = "C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/work"
ddir = 'C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/WAt'
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N
# WAfile = ddir+'/WAr.net'
WAfile = ddir+'/WAsr.net'
WA = N.loadPajek(WAfile)
yearFile = ddir+'/yearR.clu'
G = N()
for i in range(70792): G.addNode(i+1)
G.loadPajekClu('year',yearFile)
numAFile = ddir+'/numAuth.clu'
G.loadPajekClu('numa',numAFile)
```
There were some problems:
  * current version of `loadPajek` does not allow `[`  and `]` in node names - `[ANON]`.
  * if an UTF-8 file starts with `*vertices` insert a comment as the first line - `% UTF-8 file`.

Essentially we only need both partitions.

## Solution with Pajek and R

The files `numAuth.clu` and `numAuth.clu` are on this github in the subdirectory `Socnet/Nets`.

In Pajek we look to the info on partition `numAuth.clu`
```
==============================================================================
2. C:\Users\batagelj\work\Python\WoS\SocNet\2018\Time\WAt\numAuth.clu (70792)
==============================================================================
Dimension: 70792
The lowest value:    0
The highest value: 126

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        44    0.0622        44    0.0622     13847
         1     13155   18.5826     13199   18.6448         4
         2     18637   26.3264     31836   44.9712         1
         3     16661   23.5351     48497   68.5063         5
         4     10617   14.9975     59114   83.5038         9
         5      5759    8.1351     64873   91.6389         6
         6      2802    3.9581     67675   95.5970         8
         7      1322    1.8674     68997   97.4644        53
         8       686    0.9690     69683   98.4334         2
         9       384    0.5424     70067   98.9759       174
        10       247    0.3489     70314   99.3248       175
        11       155    0.2190     70469   99.5437       127
        12        90    0.1271     70559   99.6709      1249
        13        70    0.0989     70629   99.7697       315
        14        54    0.0763     70683   99.8460      2128
        15        32    0.0452     70715   99.8912      4563
        16        12    0.0170     70727   99.9082     19675
        17        14    0.0198     70741   99.9280     12623
        18         9    0.0127     70750   99.9407     17462
        19         6    0.0085     70756   99.9491     11599
        20         2    0.0028     70758   99.9520     26034
        21         4    0.0057     70762   99.9576      5418
        22         3    0.0042     70765   99.9619      4017
        23         4    0.0057     70769   99.9675      1590
        24         2    0.0028     70771   99.9703     44536
        25         1    0.0014     70772   99.9717     56911
        26         2    0.0028     70774   99.9746      6028
        27         5    0.0071     70779   99.9816      8443
        28         2    0.0028     70781   99.9845     12090
        29         1    0.0014     70782   99.9859     37370
        31         3    0.0042     70785   99.9901     11564
        36         1    0.0014     70786   99.9915     58533
        41         1    0.0014     70787   99.9929       328
        42         1    0.0014     70788   99.9943       590
        43         1    0.0014     70789   99.9958     36852
        48         1    0.0014     70790   99.9972      1734
        53         1    0.0014     70791   99.9986     65596
       126         1    0.0014     70792  100.0000     39713
 ----------------------------------------------------------------
       Sum     70792  100.0000
```
and also the info on partition `yearR.clu`
```
==============================================================================
1. C:\Users\batagelj\work\Python\WoS\SocNet\2018\Time\WAt\yearR.clu (70792)
==============================================================================
Dimension: 70792
The lowest value:  1894
The highest value: 2018

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
      1894         1    0.0014         1    0.0014     70541
      1901         1    0.0014         2    0.0028      1598
      1934         1    0.0014         3    0.0042        30
      1939         1    0.0014         4    0.0057      1155
      1941         1    0.0014         5    0.0071      1153
      1946         1    0.0014         6    0.0085      1160
      1948         1    0.0014         7    0.0099       412
      1950         2    0.0028         9    0.0127       614
      1951         1    0.0014        10    0.0141      1087
      1953         2    0.0028        12    0.0170      1424
      1954         4    0.0057        16    0.0226       641
      1955         1    0.0014        17    0.0240       598
      1956         1    0.0014        18    0.0254      1157
      1957         3    0.0042        21    0.0297      1329
      1958         1    0.0014        22    0.0311      1602
      1959         2    0.0028        24    0.0339       580
      1960         2    0.0028        26    0.0367      3214
      1961         1    0.0014        27    0.0381      1962
      1962         2    0.0028        29    0.0410       594
      1963         2    0.0028        31    0.0438       826
      1964         2    0.0028        33    0.0466       726
      1965         4    0.0057        37    0.0523       148
      1966         2    0.0028        39    0.0551        31
      1967         5    0.0071        44    0.0622       115
      1968         1    0.0014        45    0.0636      1192
      1969         5    0.0071        50    0.0706       116
      1970        21    0.0297        71    0.1003      1027
      1971         7    0.0099        78    0.1102       256
      1972         6    0.0085        84    0.1187       147
      1973        12    0.0170        96    0.1356        21
      1974        14    0.0198       110    0.1554       181
      1975        20    0.0283       130    0.1836       441
      1976        24    0.0339       154    0.2175       184
      1977        34    0.0480       188    0.2656        28
      1978        36    0.0509       224    0.3164       245
      1979        39    0.0551       263    0.3715        29
      1980        51    0.0720       314    0.4436       379
      1981        62    0.0876       376    0.5311       113
      1982        65    0.0918       441    0.6230        84
      1983        80    0.1130       521    0.7360        20
      1984        77    0.1088       598    0.8447       122
      1985        92    0.1300       690    0.9747         3
      1986        70    0.0989       760    1.0736        65
      1987        77    0.1088       837    1.1823        38
      1988        77    0.1088       914    1.2911         5
      1989        69    0.0975       983    1.3886       182
      1990        91    0.1285      1074    1.5171        90
      1991       148    0.2091      1222    1.7262        15
      1992       188    0.2656      1410    1.9918        27
      1993       210    0.2966      1620    2.2884       126
      1994       229    0.3235      1849    2.6119        33
      1995       250    0.3531      2099    2.9650         1
      1996       310    0.4379      2409    3.4029       154
      1997       313    0.4421      2722    3.8451        23
      1998       336    0.4746      3058    4.3197         7
      1999       370    0.5227      3428    4.8424        52
      2000       377    0.5325      3805    5.3749         8
      2001       427    0.6032      4232    5.9781         2
      2002       466    0.6583      4698    6.6363        25
      2003       562    0.7939      5260    7.4302         6
      2004       603    0.8518      5863    8.2820         4
      2005       707    0.9987      6570    9.2807        11
      2006       915    1.2925      7485   10.5732        58
      2007      1576    2.2262      9061   12.7995         9
      2008      2119    2.9933     11180   15.7927       418
      2009      2955    4.1742     14135   19.9669      8260
      2010      3564    5.0345     17699   25.0014      8252
      2011      4333    6.1207     22032   31.1222      8261
      2012      5035    7.1124     27067   38.2345      8242
      2013      6081    8.5900     33148   46.8245      8251
      2014      7006    9.8966     40154   56.7211      8243
      2015      9285   13.1159     49439   69.8370      8249
      2016      9693   13.6922     59132   83.5292      8244
      2017      9042   12.7726     68174   96.3018      8241
      2018      2618    3.6982     70792  100.0000      8247
 ----------------------------------------------------------------
       Sum     70792  100.0000
```
Using Tools in Pajek we export both partitions (converted to vectors) in R.
```
-----------------------------------------------------------------------
 The following vectors read:
 v1  :  Copy of Partition C1 (70792)
 v2  :  Copy of Partition C2 (70792)
-----------------------------------------------------------------------
> v1[1:9]
[1] 1995 2001 1985 2004 1988 2003 1998 2000 2007
> v2[1:9]
[1] 2 8 2 1 3 5 2 6 4
> ymin <- 1979; ymax <- 2018; nmax <- 9
> nr <- ymax-ymin+1; nc <- nmax+1; F <- matrix(0,nrow=nr,ncol=nc)
> rownames(F) <- ymin:ymax; colnames(F) <- 0:nmax
> n <- length(v1)
> for(i in 1:n){
+   k <- min(v2[i],nmax)+1; y <- min(max(ymin,v1[i]),ymax)-ymin+1
+   F[y,k] <- F[y,k] + 1
+ }
> F
     0    1    2    3    4   5   6   7  8   9
1979 0  178   62   15    5   1   1   0  1   0
1980 0   29   13    8    1   0   0   0  0   0
1981 0   33   22    7    0   0   0   0  0   0
1982 0   38   18    7    0   0   1   0  0   1
1983 0   51   17   10    2   0   0   0  0   0
1984 0   44   23    4    6   0   0   0  0   0
1985 0   49   23   14    4   2   0   0  0   0
1986 0   36   27    3    3   1   0   0  0   0
1987 0   39   25    8    2   2   1   0  0   0
1988 0   46   20    8    0   2   0   0  0   1
1989 0   36   19    9    4   1   0   0  0   0
1990 0   48   27   10    2   3   1   0  0   0
1991 0   59   45   23   16   2   0   1  1   1
1992 0   69   66   27   14   6   4   0  1   1
1993 0   75   75   30   16   6   3   2  1   2
1994 0   80   68   35   19  12   5   4  1   5
1995 0   83   75   27   29  20   7   4  1   4
1996 0  116   77   59   25  15   6   7  3   2
1997 0  110   87   53   30  18   6   5  3   1
1998 0  106   89   61   33  20  16   3  3   5
1999 0  116  117   68   29  16   9   7  3   5
2000 0  143  108   52   28  21  10   4  6   5
2001 0  133  123   77   42  26   9   8  3   6
2002 0  165  112   88   48  16  15   5  7  10
2003 0  164  152  101   66  35  22  10  5   7
2004 0  174  162  119   66  38  22  10  4   8
2005 0  209  192  134   71  46  24  11  5  15
2006 0  251  240  180  104  65  27  20 14  14
2007 2  373  458  354  193  93  43  31 12  17
2008 2  524  603  476  263 117  60  26 23  25
2009 5  654  807  699  392 189 107  44 24  34
2010 6  759 1004  829  487 243 108  64 22  42
2011 4  867 1197 1042  615 277 149  73 40  69
2012 2  956 1265 1223  780 402 185 104 39  79
2013 2  968 1552 1506  955 559 253 109 69 108
2014 5  985 1851 1745 1169 625 290 132 82 122
2015 4 1389 2419 2286 1561 836 396 165 94 135
2016 6 1422 2490 2390 1642 867 448 189 85 154
2017 6 1258 2305 2247 1424 907 427 207 91 170
2018 0  320  602  627  471 270 147  77 43  61
```
or convereted to percentages
```
> f <- round(F/rowSums(F),3)
> f
         0     1     2     3     4     5     6     7     8     9
1979 0.000 0.677 0.236 0.057 0.019 0.004 0.004 0.000 0.004 0.000
1980 0.000 0.569 0.255 0.157 0.020 0.000 0.000 0.000 0.000 0.000
1981 0.000 0.532 0.355 0.113 0.000 0.000 0.000 0.000 0.000 0.000
1982 0.000 0.585 0.277 0.108 0.000 0.000 0.015 0.000 0.000 0.015
1983 0.000 0.638 0.212 0.125 0.025 0.000 0.000 0.000 0.000 0.000
1984 0.000 0.571 0.299 0.052 0.078 0.000 0.000 0.000 0.000 0.000
1985 0.000 0.533 0.250 0.152 0.043 0.022 0.000 0.000 0.000 0.000
1986 0.000 0.514 0.386 0.043 0.043 0.014 0.000 0.000 0.000 0.000
1987 0.000 0.506 0.325 0.104 0.026 0.026 0.013 0.000 0.000 0.000
1988 0.000 0.597 0.260 0.104 0.000 0.026 0.000 0.000 0.000 0.013
1989 0.000 0.522 0.275 0.130 0.058 0.014 0.000 0.000 0.000 0.000
1990 0.000 0.527 0.297 0.110 0.022 0.033 0.011 0.000 0.000 0.000
1991 0.000 0.399 0.304 0.155 0.108 0.014 0.000 0.007 0.007 0.007
1992 0.000 0.367 0.351 0.144 0.074 0.032 0.021 0.000 0.005 0.005
1993 0.000 0.357 0.357 0.143 0.076 0.029 0.014 0.010 0.005 0.010
1994 0.000 0.349 0.297 0.153 0.083 0.052 0.022 0.017 0.004 0.022
1995 0.000 0.332 0.300 0.108 0.116 0.080 0.028 0.016 0.004 0.016
1996 0.000 0.374 0.248 0.190 0.081 0.048 0.019 0.023 0.010 0.006
1997 0.000 0.351 0.278 0.169 0.096 0.058 0.019 0.016 0.010 0.003
1998 0.000 0.315 0.265 0.182 0.098 0.060 0.048 0.009 0.009 0.015
1999 0.000 0.314 0.316 0.184 0.078 0.043 0.024 0.019 0.008 0.014
2000 0.000 0.379 0.286 0.138 0.074 0.056 0.027 0.011 0.016 0.013
2001 0.000 0.311 0.288 0.180 0.098 0.061 0.021 0.019 0.007 0.014
2002 0.000 0.354 0.240 0.189 0.103 0.034 0.032 0.011 0.015 0.021
2003 0.000 0.292 0.270 0.180 0.117 0.062 0.039 0.018 0.009 0.012
2004 0.000 0.289 0.269 0.197 0.109 0.063 0.036 0.017 0.007 0.013
2005 0.000 0.296 0.272 0.190 0.100 0.065 0.034 0.016 0.007 0.021
2006 0.000 0.274 0.262 0.197 0.114 0.071 0.030 0.022 0.015 0.015
2007 0.001 0.237 0.291 0.225 0.122 0.059 0.027 0.020 0.008 0.011
2008 0.001 0.247 0.285 0.225 0.124 0.055 0.028 0.012 0.011 0.012
2009 0.002 0.221 0.273 0.237 0.133 0.064 0.036 0.015 0.008 0.012
2010 0.002 0.213 0.282 0.233 0.137 0.068 0.030 0.018 0.006 0.012
2011 0.001 0.200 0.276 0.240 0.142 0.064 0.034 0.017 0.009 0.016
2012 0.000 0.190 0.251 0.243 0.155 0.080 0.037 0.021 0.008 0.016
2013 0.000 0.159 0.255 0.248 0.157 0.092 0.042 0.018 0.011 0.018
2014 0.001 0.141 0.264 0.249 0.167 0.089 0.041 0.019 0.012 0.017
2015 0.000 0.150 0.261 0.246 0.168 0.090 0.043 0.018 0.010 0.015
2016 0.001 0.147 0.257 0.247 0.169 0.089 0.046 0.019 0.009 0.016
2017 0.001 0.139 0.255 0.249 0.157 0.100 0.047 0.023 0.010 0.019
2018 0.000 0.122 0.230 0.239 0.180 0.103 0.056 0.029 0.016 0.023
> 
```
To visualize this we use the following R code:
```
df <- as.data.frame(f)
s <- df[,1]; s[40] <- 1
plot(rownames(df),s,xlab="year",ylab="numAuth",main="Number of authors",type="n")
s <- 0
for (k in 1:10) {
  s <- s+df[,k]; 
  points(rownames(df),s,type="l")
}
p <- 0; for (k in 1:10) {p <- p+df[40,k]; text(2018,p,as.character(k-1),cex=0.7)}
```
[[https://github.com/bavla/SocNet/blob/master/pics/numAuth.png|alt=Number of authors]]

Or
```
b <- c("black","red","blue","magenta","orange","green","black","black","black","black")
s <- df[,2]; s[40] <- 0
plot(rownames(df),s,xlab="year",ylab="numAuth",main="Number of authors",type="n")
for (k in 1:10) points(rownames(df),df[,k],col=b[k],type="l")
for (k in 1:10) text(1998,df[20,k],as.character(k-1),cex=0.7)
```
[[https://github.com/bavla/SocNet/blob/master/pics/numAuth2.png|alt=Number of authors]]

### Percentages

```
> f <- round(100*F/rowSums(F),2)
> f
        0     1     2     3     4     5    6    7    8    9
1979 0.00 67.68 23.57  5.70  1.90  0.38 0.38 0.00 0.38 0.00
1980 0.00 56.86 25.49 15.69  1.96  0.00 0.00 0.00 0.00 0.00
1981 0.00 53.23 35.48 11.29  0.00  0.00 0.00 0.00 0.00 0.00
1982 0.00 58.46 27.69 10.77  0.00  0.00 1.54 0.00 0.00 1.54
1983 0.00 63.75 21.25 12.50  2.50  0.00 0.00 0.00 0.00 0.00
1984 0.00 57.14 29.87  5.19  7.79  0.00 0.00 0.00 0.00 0.00
1985 0.00 53.26 25.00 15.22  4.35  2.17 0.00 0.00 0.00 0.00
1986 0.00 51.43 38.57  4.29  4.29  1.43 0.00 0.00 0.00 0.00
1987 0.00 50.65 32.47 10.39  2.60  2.60 1.30 0.00 0.00 0.00
1988 0.00 59.74 25.97 10.39  0.00  2.60 0.00 0.00 0.00 1.30
1989 0.00 52.17 27.54 13.04  5.80  1.45 0.00 0.00 0.00 0.00
1990 0.00 52.75 29.67 10.99  2.20  3.30 1.10 0.00 0.00 0.00
1991 0.00 39.86 30.41 15.54 10.81  1.35 0.00 0.68 0.68 0.68
1992 0.00 36.70 35.11 14.36  7.45  3.19 2.13 0.00 0.53 0.53
1993 0.00 35.71 35.71 14.29  7.62  2.86 1.43 0.95 0.48 0.95
1994 0.00 34.93 29.69 15.28  8.30  5.24 2.18 1.75 0.44 2.18
1995 0.00 33.20 30.00 10.80 11.60  8.00 2.80 1.60 0.40 1.60
1996 0.00 37.42 24.84 19.03  8.06  4.84 1.94 2.26 0.97 0.65
1997 0.00 35.14 27.80 16.93  9.58  5.75 1.92 1.60 0.96 0.32
1998 0.00 31.55 26.49 18.15  9.82  5.95 4.76 0.89 0.89 1.49
1999 0.00 31.35 31.62 18.38  7.84  4.32 2.43 1.89 0.81 1.35
2000 0.00 37.93 28.65 13.79  7.43  5.57 2.65 1.06 1.59 1.33
2001 0.00 31.15 28.81 18.03  9.84  6.09 2.11 1.87 0.70 1.41
2002 0.00 35.41 24.03 18.88 10.30  3.43 3.22 1.07 1.50 2.15
2003 0.00 29.18 27.05 17.97 11.74  6.23 3.91 1.78 0.89 1.25
2004 0.00 28.86 26.87 19.73 10.95  6.30 3.65 1.66 0.66 1.33
2005 0.00 29.56 27.16 18.95 10.04  6.51 3.39 1.56 0.71 2.12
2006 0.00 27.43 26.23 19.67 11.37  7.10 2.95 2.19 1.53 1.53
2007 0.13 23.67 29.06 22.46 12.25  5.90 2.73 1.97 0.76 1.08
2008 0.09 24.73 28.46 22.46 12.41  5.52 2.83 1.23 1.09 1.18
2009 0.17 22.13 27.31 23.65 13.27  6.40 3.62 1.49 0.81 1.15
2010 0.17 21.30 28.17 23.26 13.66  6.82 3.03 1.80 0.62 1.18
2011 0.09 20.01 27.63 24.05 14.19  6.39 3.44 1.68 0.92 1.59
2012 0.04 18.99 25.12 24.29 15.49  7.98 3.67 2.07 0.77 1.57
2013 0.03 15.92 25.52 24.77 15.70  9.19 4.16 1.79 1.13 1.78
2014 0.07 14.06 26.42 24.91 16.69  8.92 4.14 1.88 1.17 1.74
2015 0.04 14.96 26.05 24.62 16.81  9.00 4.26 1.78 1.01 1.45
2016 0.06 14.67 25.69 24.66 16.94  8.94 4.62 1.95 0.88 1.59
2017 0.07 13.91 25.49 24.85 15.75 10.03 4.72 2.29 1.01 1.88
2018 0.00 12.22 22.99 23.95 17.99 10.31 5.61 2.94 1.64 2.33
> df <- as.data.frame(f)
> b <- c("black","red","blue","magenta","orange","green","black","black","black","black")
> s <- df[,2]; s[40] <- 0
> plot(rownames(df),s,xlab="year",ylab="numAuth",main="Number of authors",type="n")
> for (k in 1:10) points(rownames(df),df[,k],col=b[k],type="l")
> for (k in 1:10) text(1998,df[20,k],as.character(k-1),cex=0.7)
```
[[https://github.com/bavla/SocNet/blob/master/pics/numAuth3.png|alt=Number of authors]]

The number of single-author papers dropped from 70% to almost 10%. The number of papers authored by a pair of authors is relatively constant around 25%. The numbers of papers authored by 3 and more authors are increasing (3: from 6% to 25%, 4: from 2% to 17%, 5: from 0% to 10%, etc.).

Besides the general trend to higher collaboration, the reason could be also the expansion of NA to other disciplines (physics, computer science, neuroscience, biology, chemistry, etc.) with different writing cultures.

### Improved picture

```
> wdir <- "C:/Users/batagelj/Documents/papers/2019/SNA/auth/pics/fig2"
> setwd(wdir)
> source("https://raw.githubusercontent.com/bavla/Rnet/master/R/Pajek.R")
> v1 <- clu2vector("yearR.clu")
> v2 <- clu2vector("numAuth.clu")
> ymin <- 1979; ymax <- 2018; nmax <- 9
> nr <- ymax-ymin+1; nc <- nmax+1; F <- matrix(0,nrow=nr,ncol=nc)
> rownames(F) <- ymin:ymax; colnames(F) <- 0:nmax
> n <- length(v1)
> for(i in 1:n){
+   k <- min(v2[i],nmax)+1; y <- min(max(ymin,v1[i]),ymax)-ymin+1
+   F[y,k] <- F[y,k] + 1
+ }
> f <- round(F/rowSums(F),3)
> df <- as.data.frame(f)
> dump(c('df'),'NumAuth.Rdata')
> b <- c("black","red","blue","magenta","orange","green","black","black","black","black")
> s <- df[,2]; s[40] <- 0
> plot(rownames(df),s,xlab="year",ylab="numAuth",main="Number of authors",type="n")
> for (k in 1:10) points(rownames(df),df[,k],col=b[k],type="l")
> for (k in 1:10) text(1978+3*k,df[3*k,k],as.character(k-1),cex=0.7)
``` 

### Picture with joined counts (3-5) and (6-)

May 15, 2020

This picture is based on **iMetrics** data.

``` 
wdir <- "C:/Users/batagelj/Documents/papers/2019/SNA/X/nets"
setwd(wdir)
df <-  COPY FROM 'NumAuth.Rdata' 
s <- df[,2]; s[40] <- 0
x <- as.numeric(rownames(df))
ena <- df[,2]
dva <- df[,3]
trp <- df[,4]+df[,5]+df[,6]
nad <- df[,7]+df[,8]+df[,9]+df[,10]
plot(rownames(df),s,xlab="year",ylab="percentage",
  main="Percentages of number of authors",type="n")
points(x,ena,col="red",type="l",lw=2)
points(x,dva,col="blue",type="l",lw=2)
points(x,trp,col="magenta",type="l",lw=2)
points(x,nad,col="orange",type="l",lw=2)
text(1981,ena[3]-1,"1",cex=1.2)
text(1981,dva[3]-3,"2",cex=1.2)
text(1981,trp[3]-5,"3-5",cex=1.2)
text(1981,nad[3]+3.5,"6-",cex=1.2)
``` 
Simplified picture with data smoothed using the function lowess. 
```
plot(rownames(df),s,xlab="year",ylab="percentage",
  main="Percentages of number of authors / lowess",type="n")
lines(lowess(x,ena),col="red",lw=2)
lines(lowess(x,dva),col="blue",lw=2)
lines(lowess(x,trp),col="magenta",lw=2)
lines(lowess(x,nad),col="orange",lw=2)
text(1981,ena[3]+4,"1",cex=1.2)
text(1981,dva[3]-4.5,"2",cex=1.2)
text(1981,trp[3]-6.5,"3-5",cex=1.2)
text(1981,nad[3]+3,"6-",cex=1.2)
``` 
[[https://github.com/bavla/SocNet/blob/master/pics/figure1C.png|alt=Number of authors / lowess]]

## NumAuth 1, 2, 3, 4, 5, 6+
For the updated version of the article
```
> wdir <- "D:/vlado/work/Python/WoS/SocNet/2018/Time/WAt"
> setwd(wdir)
> v1 <- read.csv("yearR.clu",header=FALSE,skip=1,colClasses="integer")$V1
> v2 <- read.csv("numAuth.clu",header=FALSE,skip=1,colClasses="integer")$V1
> length(v1)
[1] 70792
> length(v2)
[1] 70792
> ymin <- 1979; ymax <- 2018; nmax <- 9
> nr <- ymax-ymin+1; nc <- nmax+1; F <- matrix(0,nrow=nr,ncol=nc)
> rownames(F) <- ymin:ymax; colnames(F) <- 0:nmax
> n <- length(v1)
> for(i in 1:n){
+   k <- min(v2[i],nmax)+1; y <- min(max(ymin,v1[i]),ymax)-ymin+1
+   F[y,k] <- F[y,k] + 1
+ }
> F
     0    1    2    3    4   5   6   7  8   9
1979 0  178   62   15    5   1   1   0  1   0
1980 0   29   13    8    1   0   0   0  0   0
1981 0   33   22    7    0   0   0   0  0   0
...
2017 6 1258 2305 2247 1424 907 427 207 91 170
2018 0  320  602  627  471 270 147  77 43  61 
> 
> f <- round(F/rowSums(F),3)
> 
> df <- as.data.frame(f) 
> dump(c('df'),'NumAuth.Rdata')
>
> # 0-9 authors
> b <- c("black","red","blue","magenta","orange","green","black","black","black","black")
> s <- df[,2]; s[40] <- 0
> plot(rownames(df),s,xlab="year",ylab="numAuth",main="Number of authors",type="n")
> for (k in 1:10) points(rownames(df),df[,k],col=b[k],type="l")
> for (k in 1:10) text(1978+3*k,df[3*k,k],as.character(k-1),cex=0.7)
> 
> # 1-5,6+ authors
> DF <- df[,2:7]
> DF[,6] <- DF[,6]+df[,8]+df[,9]+df[,10]+df[,1]
> DF[1,]
         1     2     3     4     5     6
1979 0.677 0.236 0.057 0.019 0.004 0.008
> DF[2,]
         1     2     3    4 5 6
1980 0.569 0.255 0.157 0.02 0 0
> DF[40,]
         1    2     3    4     5     6
2018 0.122 0.23 0.239 0.18 0.103 0.124
> b <- c("red","blue","magenta","orange","green","black","black","black","black")
> s <- DF[,1]; s[40] <- 0
> plot(rownames(DF),s,xlab="year",ylab="numAuth",main="Number of authors",type="n")
> for (k in 1:6) points(rownames(DF),DF[,k],col=b[k],type="l",lw=2)
> for (k in 1:5) text(1978+5*k,DF[5*k,k],as.character(k),cex=1.2)
> k <- 6; text(1978+5*k,DF[5*k,k],"6+",cex=1.2)
```
[[https://github.com/bavla/SocNet/blob/master/pics/numAuth4.png|alt=Number of authors]]