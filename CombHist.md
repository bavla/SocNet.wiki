# Combined histogram
Moscow, February 10-11, 2020

## Computing TQs

We compute TQs in Python and save them in JSON format
```
>>> cdir = "C:/Users/batagelj/test/socnet/test/chart"
>>> ddir = "C:/Users/batagelj/test/socnet/nets"
>>> wdir = "C:/Users/batagelj/test/socnet/test"
>>> gdir = "C:/Users/batagelj/work/Python/graph/Nets"
>>> import sys, os, datetime
>>> sys.path = [gdir]+sys.path; os.chdir(wdir)
>>> from TQ import *
>>> from Nets import Network as N
>>> net = ddir+"/WAi.json"
>>> WAi = N.loadNetsJSON(net)
>>> A = list(WAi.nodesMode(2))
>>> len(A)
93011
>>> wInDeg = [ [WAi._nodes[a][3]['lab'],WAi.TQnetInSum(a)] for a in A ]
>>> Tot = [ TQ.total(e[1]) for e in wInDeg ]
>>> L = [ i for (i,t) in enumerate(Tot) if t > 80 ]
>>> for i in L: print(i,Tot[i],WAi._nodes[70793+i][3]['lab'])

86 167 CHEN_L
94 113 PARK_H
103 110 WANG_B
121 81 NEWMAN_M
...
>>> wInDeg[121]
['NEWMAN_M', [(1894, 1999, 0), (1999, 2000, 2), (2000, 2001, 4), (2001, 2002, 9), ...
>>> wInDeg[514]
['LATKIN_C', [(1894, 1994, 0), (1994, 1995, 1), (1995, 1996, 2), (1996, 1997, 3), ...
>>> wInDeg[528]
['VALENTE_T', [(1894, 1995, 0), (1995, 1998, 1), (1998, 1999, 2), (1999, 2000, 4), ...
>>> wInDeg[1591]
['DUNBAR_R', [(1894, 1992, 0), (1992, 1993, 1), (1993, 1995, 0), (1995, 1996, 1), ...
>>> TQs = [ wInDeg[121], wInDeg[514], wInDeg[528], wInDeg[1591] ]
>>> import json
>>> JS = json.dumps(TQs)
>>> json = open("TQs.json","w")
>>> json.write(JS)
>>> json.close()
```
## Drawing combined barplot in R

https://www.r-graph-gallery.com/218-basic-barplots-with-ggplot2.html

https://www.r-graph-gallery.com/211-basic-grouped-or-stacked-barplot.html

```
biHist <- function(author,TQ,first,last,PDF=FALSE,w=6,h=4.2,
  col=c("blue","red"),cex.axis=0.7,cex.names=0.7){
  i <- 1; m <- nrow(TQ); k <- 1
  while(TQ[i,3]<=0) i <- i+1
  ymin <- min(first,TQ[i,1]); ymax <- max(last,TQ[m,2])   
  years <- ymin:ymax; n <- length(years); value <- rep(0,n) 
  year <- ymin; TQ <- rbind(TQ,c(ymax+1,0,0))
  while(i<=m){
    while((year<TQ[i,1])&(year<=ymax)){
      value[k] <- 0; k <- k+1; year <- year+1}
    while((year<TQ[i,2])&(year<=ymax)){
      value[k] <- TQ[i,3]; k <- k+1; year <- year+1}
    if(year>ymax) break
    i <- i+1
  }
  range <- first:last; names <- as.character(range)
  fs <- cumsum(value); fr <- fs-value;
  for(j in 1:n) if(years[j]==first) break
  index <- j:(j+length(range)-1)  
  D <- rbind(value[index],fr[index])
  if(PDF) pdf(paste(author,".pdf",sep=""),width=w,height=h)
  par(mar=c(6,4,4,4))
  barplot(height=D, col=col, names.arg=names, 
    las=2, cex.axis=cex.axis, cex.names=cex.names, space=0, border = NA 
  )
  text(0,0.9*fs[index[length(index)]],author,pos=4)
  if(PDF) dev.off() 
}

siHist <- function(author,TQ,first,last,instant=TRUE,PDF=FALSE,w=6,h=4.2,
  col="blue",cex.axis=0.7,cex.names=0.7){
  i <- 1; m <- nrow(TQ); k <- 1
  while(TQ[i,3]<=0) i <- i+1
  ymin <- min(first,TQ[i,1]); ymax <- max(last,TQ[m,2])   
  years <- ymin:ymax; n <- length(years); value <- rep(0,n) 
  year <- ymin; TQ <- rbind(TQ,c(ymax+1,0,0))
  while(i<=m){
    while((year<TQ[i,1])&(year<=ymax)){
      value[k] <- 0; k <- k+1; year <- year+1}
    while((year<TQ[i,2])&(year<=ymax)){
      value[k] <- TQ[i,3]; k <- k+1; year <- year+1}
    if(year>ymax) break
    i <- i+1
  }
  range <- first:last; names <- as.character(range)
  for(j in 1:n) if(years[j]==first) break
  index <- j:(j+length(range)-1); D <- value[index]
  if(!instant) D <- cumsum(value)[index] 
  if(PDF) pdf(paste(author,".pdf",sep=""),width=w,height=h)
  par(mar=c(6,4,4,4))
  barplot(height=D, col=col, names.arg=names, 
    las=2, cex.axis=cex.axis, cex.names=cex.names, space=0, border = NA 
  )
  text(0,0.9*max(D),author,pos=4)
  if(PDF) dev.off() 
}
```
## Drawing TQs in R on screen and to PDF file
```
> wdir <- "C:/Users/batagelj/test/socnet/test/"
> setwd(wdir)
> library(jsonlite)
> JSON <- "https://raw.githubusercontent.com/bavla/Nets/master/data/time/TQs.json"
> TQs <- fromJSON(JSON,flatten=TRUE)
> source("https://raw.githubusercontent.com/bavla/Nets/master/source/hist.R")
> biHist(TQs[[3]][[1]],TQs[[3]][[2]],1990,2018)
> for(i in 1:4) biHist(TQs[[i]][[1]],TQs[[i]][[2]],1990,2018,TRUE)
> siHist(TQs[[3]][[1]],TQs[[3]][[2]],1990,2018,TRUE)
> siHist(TQs[[3]][[1]],TQs[[3]][[2]],1990,2018,FALSE)
> biHist(TQs[[3]][[1]],TQs[[3]][[2]],1990,2018,col=c("blue","orange"))
> biHist(TQs[[4]][[1]],TQs[[4]][[2]],1990,2018,col=c("red","cyan"))
> biHist(TQs[[4]][[1]],TQs[[4]][[2]],1990,2018,col=c("sienna","olivedrab3"))
> biHist(TQs[[4]][[1]],TQs[[4]][[2]],1990,2018,col=c("steelblue","khaki2"))
```

[[https://github.com/bavla/SocNet/raw/master/pics/Dunbar.png]]

[[https://github.com/bavla/SocNet/raw/master/pics/Dunbar2.png]]

https://github.com/bavla/SocNet/raw/master/pics/DUNBAR_R.pdf

https://github.com/bavla/SocNet/raw/master/pics/NEWMAN_M.pdf

http://guianaplants.stir.ac.uk/seminar/materials/colorPaletteCheatsheet.pdf

## Overlapping histograms

```
coHist <- function(H1,H2,first,last,PDF=FALSE,w=6,h=4.2,
  col=c("purple4","royalblue1","tomato1"),cex.axis=0.7,cex.names=0.7){
  author1 <- H1[[1]]; TQ1 <- H1[[2]]
  author2 <- H2[[1]]; TQ2 <- H2[[2]]
  i <- 1; m <- nrow(TQ1)
  while(TQ1[i,3]<=0) i <- i+1
  ymin <- min(first,TQ1[i,1]); ymax <- max(last,TQ1[m,2])
  j <- 1; l <- nrow(TQ2)
  while(TQ2[j,3]<=0) j <- j+1
  ymin <- min(ymin,TQ2[j,1]); ymax <- max(ymax,TQ2[l,2])
  years <- ymin:ymax; n <- length(years); value1 <- rep(0,n) 
  year <- ymin; TQ1 <- rbind(TQ1,c(ymax+1,0,0)); k <- 1
  while(i<=m){
    while((year<TQ1[i,1])&(year<=ymax)){
      value1[k] <- 0; k <- k+1; year <- year+1}
    while((year<TQ1[i,2])&(year<=ymax)){
      value1[k] <- TQ1[i,3]; k <- k+1; year <- year+1}
    if(year>ymax) break
    i <- i+1
  }
  year <- ymin; TQ2 <- rbind(TQ2,c(ymax+1,0,0)); k <- 1
  value2 <- rep(0,n)
  while(j<=l){
    while((year<TQ2[j,1])&(year<=ymax)){
      value2[k] <- 0; k <- k+1; year <- year+1}
    while((year<TQ2[j,2])&(year<=ymax)){
      value2[k] <- TQ2[j,3]; k <- k+1; year <- year+1}
    if(year>ymax) break
    j <- j+1
  }
  range <- first:last; names <- as.character(range)
  c <- (value1+value2-abs(value1-value2))/2
  a <- value1-c; b <- value2-c
  for(j in 1:n) if(years[j]==first) break
  index <- j:(j+length(range)-1)  
  D <- rbind(c[index],a[index],b[index])
  label <- paste(author1,"+",author2,sep="")
  if(PDF) pdf(paste(label,".pdf",sep=""),width=w,height=h)
  par(mar=c(6,4,4,4))
  barplot(height=D, col=col, names.arg=names, 
    las=2, cex.axis=cex.axis, cex.names=cex.names, space=0, border = NA 
  )
  text(0,0.9*max(value1[index],value2[index]),label,pos=4)
  if(PDF) dev.off() 
}
```
and here is the result
```
coHist(TQs[[1]],TQs[[2]],1990,2018)
```
[[https://github.com/bavla/SocNet/raw/master/pics/NewLat.png]]


## TO DO

Call to R from Python

https://www.r-bloggers.com/integrating-python-and-r-part-ii-executing-r-from-python-and-vice-versa/

