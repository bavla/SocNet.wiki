# Temporal citation analysis 

## Diagrams from TCiA
For the first 6 or 8 from Table 1 (second or third column):    
1. joint diagram of indeg TCiA and windeg TCiA     
2. diagram windeg TCiA''    

I selected the 3rd column:     
NEWMAN_M      
GRANOVET_M      
BURT_R     
FREEMAN_L     
BARABASI_A     
WASSERMA_S     
WATTS_D     
FAUST_K     

### TCiA construction
TCiA = CiI * WAc      
Vlado made the right code:     

Python - `start.py` [Link](https://github.com/bavla/SocNet/wiki/HowTo)
```
edir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/ACiA_authors citation"
net = edir+"/CiteIns.json"
CiI = N.loadNetsJSON(net)
net = edir+"/CiteCum.json"
CiC = N.loadNetsJSON(net)
net = edir+"/WAins.json"
WAi = N.loadNetsJSON(net)
net = edir+"/WAcum.json"
WAc = N.loadNetsJSON(net)
CiI.Info()
CiC.Info()
WAi.Info()
WAc.Info()
```
change Granovetter's label
```
WAi._nodes[70793][3]['lab']
WAi._nodes[70793][3]['lab'] = 'GRANOVET_M'
WAc._nodes[70793][3]['lab']
WAc._nodes[70793][3]['lab'] = 'GRANOVET_M'
```
TCiA network: 
```
CiI2 = CiI.one2twoMode()
TCiA = N.TQmultiply(CiI2,WAc,oneMode=False)
TCiA.Info()
```
Indegree and weighted indegree: 
```
Au = list(TCiA.nodesMode(2))
Ind = [ [a-70792,TCiA._nodes[a][3]['lab'],TQ.cutGT(TCiA.TQnetInDeg(a),0),TQ.cutGT(TCiA.TQnetInSum(a),0)] for a in Au ]
ai = { e[1]:e[0]-1 for e in Ind }
# TEST
# Ind[ai['#GRANOVET_M']]
# Ind[ai['NEWMAN_M']]
# TQ.total(Ind[ai['NEWMAN_M']][2])
# TQ.total(Ind[ai['NEWMAN_M']][3])
```
TCiAn (normalized) network: 
```
CiI2n = CiI2.TQnormal()
CiI2n.Info()
WAcN = WAc.TQnormal()
WAcN.Info()
TCiAn = N.TQmultiply(CiI2n,WAcN,oneMode=False)
TCiAn.Info()
```
Weighted indegree: 
```
Jnd = [ [a-70792,TCiAn._nodes[a][3]['lab'],TQ.cutGT(TCiAn.TQnetInSum(a),0)] for a in Au ]
# TEST
# TQ.total(Jnd[ai['NEWMAN_M']][2])
# TQ.total(Jnd[ai['GRANOVET_M']][2])
```
Obtaining the values for the authors that we need: 
```
L = ["NEWMAN_M","GRANOVET_M","BURT_R","FREEMAN_L","BARABASI_A",
     "WASSERMA_S","WATTS_D","FAUST_K"]
S = [ ai[a] for a in L ]
R = [ [ Ind[i][1], Ind[i][2], Ind[i][3], Jnd[i][2] ] for i in S ]
R[0]
R[7]
```
To save the results in Python to JSON
```
import json
Rjs = json.dumps(R)
json = open("TCiA.json","w")
json.write(Rjs)
json.close()
```
To read the results in R
```
> wdir="C:/Users/batagelj/work/Python/WoS/SocNet/2020/time"
> setwd(wdir)
> library(jsonlite)
> jsonR <- paste(wdir,"/","TCiA.json",sep="")
> R <- fromJSON(jsonR,flatten=TRUE)
> R[[1]][[1]]
> R[[1]][[2]]
> R[[1]][[3]]
> R[[1]][[4]]
> R[[8]][[1]]
> source("https://raw.githubusercontent.com/bavla/Nets/master/source/hist.R")
```
To draw the pictures
```
> N <- R[[1]][[1]]
> TQ1 <- list(N,R[[1]][[2]])
> TQ2 <- list(N,R[[1]][[3]])
> TQ3 <- list(N,R[[1]][[4]])
> siHist(TQ3,2000,2018,cex.lab=1.5)
> coHist(TQ1,TQ2,2000,2018,cex.lab=1.5,lab="Newman M")
```
Drawing histograms:
```
L <- c("Newman M","Granovetter M","Burt R","Freeman L","Barabasi A",
     "Wasserman S","Watts D","Faust K") 
i <- 2; first <- 1973
TQ1 <- list(L[i],R[[i]][[2]]); TQ2 <- list(L[i],R[[i]][[3]])
TQ3 <- list(L[i],R[[i]][[4]]); # first <- R[[i]][[2]][1,1]
siHist(TQ3,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5)
coHist(TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5)
Changing the value of i in 1:8 we get different authors.
```
To save histograms on the PDF file:
```
ena <- paste(R[[i]][[1]],"a.pdf",sep="")
dva <- paste(R[[i]][[1]],"b.pdf",sep="")
siHist(TQ3,first,2018,cex.lab=1.5,lab=L[i],PDF=ena,cex.names=0.5)
coHist(TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],PDF=dva,cex.names=0.5)
```
Save all histograms to PDF files:
```
first <- 1973
for(i in 1:8){
  TQ1 <- list(L[i],R[[i]][[2]]); TQ2 <- list(L[i],R[[i]][[3]])
  TQ3 <- list(L[i],R[[i]][[4]]); # first <- R[[i]][[2]][1,1]
  ena <- paste(R[[i]][[1]],"a.pdf",sep="")
  dva <- paste(R[[i]][[1]],"b.pdf",sep="")
  siHist(TQ3,first,2018,cex.lab=1.5,lab=L[i],PDF=ena,cex.names=0.5)
  coHist(TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],PDF=dva,cex.names=0.5)
}
```
I made a modification to the plot, so that the y scale remains of the same size for all the figures: 
```
siHist(TQ3,first,2018,cex.lab=1.5,lab=L[i],PDF=ena,cex.names=0.5, ylim = c (0,160))
coHist(TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],PDF=dva,cex.names=0.5, ylim = c (0,2000))
```

## Diagrams from TACiA for the top pairs    
Robins-Pattison    298      
Fowler-Christakis   240    
Christakis-Fowler   237    
Croft-James  215    
Croft-Krause  189    
Newman-Barabasi  147     
Pattison-Robins  146     
Dunbar-Roberts  145     

### Network creation 
TACiA = WAi * CiI * WAc 
```
AWi = WAi.transpose()
net = wdir+"/WAcum.json"
WAc = N.loadNetJSON(net)
TACiA = N.TQmultiply(N.TQmultiply(AWi,Cii),WAc,True)
```
Checked: 
```
ai = { v[3]['lab']: k for k,v in TACiA._nodes.items() }
TACiA._links[(ai['BORGATTI_S'],ai['EVERETT_M'])][4]['tq']
```
TACiA = WAi * CiI * WAc = WAi * TCiA 
```
TACiA = N.TQmultiply(WAi.transpose(),TCiA,oneMode=True)
TACiA.Info()
```
Obtain the values: 
```
T = TACiA.TQtopLinks(thresh=140)
T[0]
for i in range(len(T)): print(i,T[i][2],'-',T[i][3],":",T[i][4])

0 DUNBAR_R - DUNBAR_R : 589
1 LATKIN_C - LATKIN_C : 387
2 ROBINS_G - PATTISON_P : 298
3 CHRISTAK_N - CHRISTAK_N : 291
4 VALENTE_T - VALENTE_T : 280
5 BURT_R - BURT_R : 268
6 NEWMAN_M - NEWMAN_M : 248
7 FOWLER_J - CHRISTAK_N : 239
8 CHRISTAK_N - FOWLER_J : 236
9 ROBINS_G - ROBINS_G : 232
10 PATTISON_P - PATTISON_P : 224
11 FOWLER_J - FOWLER_J : 220
12 CROFT_D - JAMES_R : 215
13 CROFT_D - CROFT_D : 204
14 BARABASI_A - BARABASI_A : 201
15 FARINE_D - FARINE_D : 191
16 CROFT_D - KRAUSE_J : 189
17 SNIJDERS_T - SNIJDERS_T : 188
18 LIU_J - NEWMAN_M : 158
19 WELLMAN_B - WELLMAN_B : 153
20 ZHANG_Y - NEWMAN_M : 148
21 NEWMAN_M - BARABASI_A : 147
22 DOREIAN_P - DOREIAN_P : 147
23 BORGATTI_S - BORGATTI_S : 146
24 PATTISON_P - ROBINS_G : 146
25 KRAUSE_J - JAMES_R : 146
26 ZENOU_Y - ZENOU_Y : 146
27 DUNBAR_R - ROBERTS_S : 145
28 RICE_E - RICE_E : 143
29 JAMES_R - JAMES_R : 142
30 KRAUSE_J - KRAUSE_J : 141
```
Write in json: 
```
import json
Tjs = json.dumps(T)
json = open("TACiA.json","w")
json.write(Tjs)
json.close()
```
We need: 
```
2 ROBINS_G - PATTISON_P : 298
7 FOWLER_J - CHRISTAK_N : 239
8 CHRISTAK_N - FOWLER_J : 236
12 CROFT_D - JAMES_R : 215
16 CROFT_D - KRAUSE_J : 189
21 NEWMAN_M - BARABASI_A : 147
24 PATTISON_P - ROBINS_G : 146
27 DUNBAR_R - ROBERTS_S : 145
```
in R these are: 
```
jsonTj <- paste(wdir,"/","TACiA.json",sep="")
Tj <- fromJSON(jsonTj,flatten=TRUE)
# test: Tj[[3]]

# I checked the numbers of the pairs that we need in Tj: 3,8,9,13,17,22,25,28
Tj1 <- list(Tj[[3]], Tj[[8]], Tj[[9]], Tj[[13]], Tj[[17]], Tj[[22]], Tj[[25]], Tj[[28]]) # I selected them to a separate list 
Tj1 # to check. now they have ranks 1-8

# test histogram 
N1 <- Tj1[[1]][[3]]
TQ11 <- list(N1,Tj1[[1]][[6]])
siHist(TQ11,1970,2018,cex.lab=1.5)

# histogram with nicely written names 
L1 <- c("Robins to Pattison","Fowler to Christakis","Christakis to Fowler","Croft to James",
       "Croft to Krause", "Newman to Barabasi","Pattison to Robins","Dunbar to Roberts")

i <- 1; first <- 1990 # here I have to change i from 1 to 8 
TQ11 <- list(L1[i],Tj1[[i]][[6]]) 
siHist(TQ11,first,2018,cex.lab=1.5,lab=L1[i],cex.names=0.5, col="purple4")
ena <- paste(L1[[i]],".pdf",sep="")
siHist(TQ11,first,2018,cex.lab=1.5,lab=L1[i],PDF=ena,cex.names=0.5, col="purple4", ylim = c (0,80))

# histograms for all 8 pairs, saved in pdf 
first <- 1990
for(i in 1:8){
  TQ11 <- list(L1[i],Tj1[[i]][[6]]) 
  ena <- paste(L1[[i]],".pdf",sep="")
  siHist(TQ11,first,2018,cex.lab=1.5,lab=L1[i],PDF=ena,cex.names=0.5, col="purple4", ylim = c (0,80))
} 
```

## Diagrams from TACiA 
For the first 6 or 8 from Table 1 (second or third column):     
1. joint diagram windeg TACiA, indeg TACiA, TACiA[a,a] - selfcitation     
2. joint diagram windeg TACiA'', TACiA''[a,a] - selfcitation     
``` 
NEWMAN_M    
GRANOVET_M        
BURT_R        
FREEMAN_L          
BARABASI_A        
WASSERMA_S       
WATTS_D      
FAUST_K        
```
Above, we already wrote them to
```
L = ["NEWMAN_M","GRANOVET_M","BURT_R","FREEMAN_L","BARABASI_A",
     "WASSERMA_S","WATTS_D","FAUST_K"]
```


### TACiA and TACiAn 

`TACiA` net is the same constructed above 
`TACiAn`: 
```
WAiN = WAi.TQnormal()
WAiN.Info()
TACiAn = N.TQmultiply(WAiN.transpose(),TCiAn,oneMode=True)
```
Count the measures that we need:    
`TACiA` - indegree, weighted indegree, loops     
`TACiAn` - weighted indegree, loops     
```
def TQgetLink(G,u,v):
    return G._links[(u,v)][4]['tq'] if (u,v) in G._links else []

Ind2 = [ [ a,TACiA._nodes[a][3]['lab'],TQ.cutGT(TACiA.TQnetInDeg(a),0),
           TQ.cutGT(TACiA.TQnetInSum(a),0),TQgetLink(TACiA,a,a),
           TQ.cutGT(TACiAn.TQnetInSum(a),0),TQgetLink(TACiAn,a,a)
         ] for a in Au2 ]
```
Then we write these measures for the set authors `L` that we need: 
```
ai2 = { e[1]:e[0]-1 for e in Ind2 }
S2 = [ ai2[a] for a in L ]
R2 = [ Ind2[i] for i in S2 ]
```
Write to json format: 
```
import json
Tjs = json.dumps(R2)
json = open("TACiA2.json","w")
json.write(Tjs)
json.close()
```
## TACiA2 (3rd task) in R 
### TACiAn 
This works only for `TACiAn` network (weighted indegree and loops), using coHist: 
```
jsonTj2 <- paste(wdir,"/","TACiA2.json",sep="")
Tj2 <- fromJSON(jsonTj2,flatten=TRUE)
# Test Tj2[[1]]
# Tj2[[3]][[2]]
# [1] "BURT_R"

# For Newman 
NM <- Tj2[[1]][[2]]
TQ1 <- list(NM,Tj2[[1]][[3]]) # TACiA indegree
TQ2 <- list(NM,Tj2[[1]][[4]]) # TACiA weighted indegree
TQ3 <- list(NM,Tj2[[1]][[5]]) # TACiA loops 
TQ4 <- list(NM,Tj2[[1]][[6]]) # ACiAn weighted indegree - they are used
TQ5 <- list(NM,Tj2[[1]][[7]])  # TACiAn loops — they are used 

coHist(TQ4,TQ5,2000,2018,cex.lab=1.5,lab="Newman M")
L <- c("Newman M","Granovetter M","Burt R","Freeman L","Barabasi A",
       "Wasserman S","Watts D","Faust K")
i <- 1; first <- 1973
TQ1 <- list(L[i],Tj2[[i]][[3]]); TQ2 <- list(L[i],Tj2[[i]][[4]])
TQ3 <- list(L[i],Tj2[[i]][[5]]); TQ4 <- list(L[i],Tj2[[i]][[6]])
TQ5 <- list(L[i],Tj2[[i]][[7]])
# for any i: 
coHist(TQ4,TQ5,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5)
# save pdf 
tri <- paste(R[[i]][[1]],"d.pdf",sep="")
coHist(TQ4,TQ5,first,2018,cex.lab=1.5,lab=L[i],PDF=tri,cex.names=0.5)
# for all 8 authors: 
first <- 1973
for(i in 1:8){
  TQ1 <- list(L[i],Tj2[[i]][[3]]); TQ2 <- list(L[i],Tj2[[i]][[4]])
  TQ3 <- list(L[i],Tj2[[i]][[5]]); TQ4 <- list(L[i],Tj2[[i]][[6]])
  TQ5 <- list(L[i],Tj2[[i]][[7]])
  tri <- paste(R[[i]][[1]],"d.pdf",sep="")
  coHist(TQ4,TQ5,first,2018,cex.lab=1.5,lab=L[i],PDF=tri,cex.names=0.5, ylim = c (0,140))
}
```
### TACiA 
Indegree, weighted indegree, loops.      
Vlado added a new function triHist to the drawing procedures in R. [See](https://github.com/bavla/SocNet/wiki/CombHist)
```
source("https://raw.githubusercontent.com/bavla/Nets/master/source/hist.R")
first <- 1973
for(i in 1:8){
  TQ1 <- list(L[i],Tj2[[i]][[3]]); TQ2 <- list(L[i],Tj2[[i]][[4]])
  TQ3 <- list(L[i],Tj2[[i]][[5]]);
  triHist(TQ3,TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5)
  invisible(readline(prompt="Press [enter] to continue"))
}
```
### Another combination of TACiA and TACiAn measures 
It seems that the self-citations are very small with respect to indegrees and weighted indegrees. Maybe we can try with the following combinations.     
Indegree, weighted indegree, and loops in `TACiA` and `TACiAn`: 
```
for(i in 1:8){
  TQ1 <- list(L[i],Tj2[[i]][[3]]); TQ2 <- list(L[i],Tj2[[i]][[4]])
  TQ4 <- list(L[i],Tj2[[i]][[6]]);
  triHist(TQ4,TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5)
  invisible(readline(prompt="Press [enter] to continue"))
}
```
Loops in `TACiA` and `TACiAn`: 
```
for(i in 1:8){
  TQ3 <- list(L[i],Tj2[[i]][[5]]); TQ5 <- list(L[i],Tj2[[i]][[7]])
  coHist(TQ3,TQ5,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5)
  invisible(readline(prompt="Press [enter] to continue"))
}
```
Small modification: 
```
# TQ 1, 2, 4 
first <- 1973
for(i in 1:8){
  TQ1 <- list(L[i],Tj2[[i]][[3]]); TQ2 <- list(L[i],Tj2[[i]][[4]])
  TQ4 <- list(L[i],Tj2[[i]][[6]]);
  tri <- paste(L[[i]],"i.pdf",sep="")
  triHist(TQ4,TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5, PDF=tri)
  invisible(readline(prompt="Press [enter] to continue"))
}

## Limit on y scale 
N <- c("Newman","Granovetter","Burt","Freeman","Barabasi",
       "Wasserman","Watts","Faust")
first <- 1973
for(i in 1:8){
  TQ1 <- list(L[i],Tj2[[i]][[3]]); TQ2 <- list(L[i],Tj2[[i]][[4]])
  TQ4 <- list(L[i],Tj2[[i]][[6]]);
  tri <- paste(N[[i]],"iy.pdf",sep="")
  triHist(TQ4,TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5, PDF=tri, ylim = c (0,6000))
  invisible(readline(prompt="Press [enter] to continue"))
}

# TQ 3,5 
for(i in 1:8){
  TQ3 <- list(L[i],Tj2[[i]][[5]]); TQ5 <- list(L[i],Tj2[[i]][[7]])
  tri <- paste(N[[i]],"l.pdf",sep="")
  coHist(TQ3,TQ5,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5, PDF=tri)
  invisible(readline(prompt="Press [enter] to continue"))
}

## Limit on y axe
for(i in 1:8){
  TQ3 <- list(L[i],Tj2[[i]][[5]]); TQ5 <- list(L[i],Tj2[[i]][[7]])
  tri <- paste(N[[i]],"ly.pdf",sep="")
  coHist(TQ3,TQ5,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5, PDF=tri, ylim = c (0,50))
  invisible(readline(prompt="Press [enter] to continue"))
}
```
`TCiA and TACiA for article.R`