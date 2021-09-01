# Combined histogram
Moscow, 10-11, 15 February 2020

[[Manual|https://github.com/bavla/Nets/wiki/hist]]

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
byYear <- function(TQ,i,ymin,ymax){
  n <- ymax-ymin+1; value <- rep(0,n); k <- 1; m <- nrow(TQ) 
  year <- ymin; TQ <- rbind(TQ,c(ymax+1,0,0))
  while(i<=m){
    while((year<TQ[i,1])&(year<=ymax)){
      value[k] <- 0; k <- k+1; year <- year+1}
    while((year<TQ[i,2])&(year<=ymax)){
      value[k] <- TQ[i,3]; k <- k+1; year <- year+1}
    if(year>ymax) break
    i <- i+1
  }
  return(value)
}

biHist <- function(H,first,last,lab=NULL,PDF=FALSE,w=6,h=4.2,
  ylim=NULL,col=c("steelblue","khaki2"),cex.axis=0.7,cex.names=0.7,
  xpd=FALSE,xlab=0,ylab=NULL,cex.lab=0.8,...){
  author <- H[[1]]; TQ <- H[[2]]; i <- 1
  while(TQ[i,3]<=0) i <- i+1
  ymin <- min(first,TQ[i,1]); ymax <- max(last,TQ[nrow(TQ),2])   
  years <- ymin:ymax 
  value <- byYear(TQ,i,ymin,ymax)
  range <- first:last; names <- as.character(range)
  fs <- cumsum(value); fr <- fs-value;
  for(j in 1:length(years)) if(years[j]==first) break
  index <- j:(j+length(range)-1)  
  D <- rbind(value[index],fr[index])
  if(is.null(lab)) lab <- author
  if(is.character(PDF)) {Pdf <- PDF; PDF <- TRUE} else {
    if(PDF) Pdf <- paste("bi",author,".pdf",sep="") }
  if(PDF) pdf(Pdf,width=w,height=h)
  par(mar=c(6,4,4,4))
  barplot(height=D, col=col, names.arg=names, las=2, 
    cex.axis=cex.axis, cex.names=cex.names, space=0, border = NA,
    ylim=ylim, xpd=xpd, ... )
  if(is.null(ylab)) ylab <- 0.9*if(is.null(ylim)) 
    fs[index[length(index)]] else ylim[2] 
  text(xlab,ylab,lab,pos=4,cex=cex.lab, ...)
  if(PDF) dev.off() 
}

siHist <- function(H,first,last,instant=TRUE,lab=NULL,PDF=FALSE,
  w=6,h=4.2,col="blue",cex.axis=0.7,cex.names=0.7,ylim=NULL,
  xpd=FALSE,xlab=0,ylab=NULL,cex.lab=0.8,...){
  author <- H[[1]]; TQ <- H[[2]]; i <- 1
  while(TQ[i,3]<=0) i <- i+1
  ymin <- min(first,TQ[i,1]); ymax <- max(last,TQ[nrow(TQ),2])   
  years <- ymin:ymax 
  value <- byYear(TQ,i,ymin,ymax)
  range <- first:last; names <- as.character(range)
  for(j in 1:length(years)) if(years[j]==first) break
  index <- j:(j+length(range)-1); D <- value[index]
  if(!instant) D <- cumsum(value)[index]
  if(is.null(lab)) lab <- author
  if(is.character(PDF)) {Pdf <- PDF; PDF <- TRUE} else {
    if(PDF) Pdf <- paste("si",author,".pdf",sep="") }
  if(PDF) pdf(Pdf,width=w,height=h)
  par(mar=c(6,4,4,4))
  barplot(height=D, col=col, names.arg=names, las=2, cex.axis=cex.axis,
    cex.names=cex.names, space=0, border = NA,
    ylim=ylim, xpd=xpd, ... )
  if(is.null(ylab)) ylab <- 0.9*if(is.null(ylim)) max(D) else ylim[2] 
  text(xlab,ylab,lab,pos=4,cex=cex.lab,...)
  if(PDF) dev.off() 
}
```
## Drawing TQs in R on the screen and to a PDF file
```
> wdir <- "C:/Users/batagelj/test/socnet/test/"
> setwd(wdir)
> library(jsonlite)
> JSON <- "https://raw.githubusercontent.com/bavla/Nets/master/data/time/TQs.json"
> TQs <- fromJSON(JSON,flatten=TRUE)
> source("https://raw.githubusercontent.com/bavla/Nets/master/source/hist.R")
> biHist(TQs[[3]],1990,2018)
> for(i in 1:4) biHist(TQs[[i]],1990,2018,TRUE)
> siHist(TQs[[3]],1990,2018,TRUE)
> siHist(TQs[[3]],1990,2018,FALSE)
> biHist(TQs[[3]],1990,2018,col=c("blue","orange"))
> biHist(TQs[[4]],1990,2018,col=c("red","cyan"))
> biHist(TQs[[4]],1990,2018,col=c("sienna","olivedrab3"))
> biHist(TQs[[4]],1990,2018,col=c("steelblue","khaki2"))
> biHist(TQs[[4]],1990,2018,ylim=c(0,100))
```

[[https://github.com/bavla/SocNet/raw/master/pics/Dunbar.png]] [[https://github.com/bavla/SocNet/raw/master/pics/Dunbar2.png]]

https://github.com/bavla/SocNet/raw/master/pics/DUNBAR_R.pdf

https://github.com/bavla/SocNet/raw/master/pics/NEWMAN_M.pdf

http://guianaplants.stir.ac.uk/seminar/materials/colorPaletteCheatsheet.pdf

## Overlapping histograms

```
coHist <- function(H1,H2,first,last,lab=NULL,PDF=FALSE,w=6,h=4.2,
  ylim=NULL,col=c("purple4","royalblue1","tomato1"),cex.axis=0.7,
  cex.names=0.7,xpd=FALSE,xlab=0,ylab=NULL,cex.lab=0.8,...){
  author1 <- H1[[1]]; TQ1 <- H1[[2]]; author2 <- H2[[1]]; TQ2 <- H2[[2]]
  i <- 1; while(TQ1[i,3]<=0) i <- i+1
  ymin <- min(first,TQ1[i,1]); ymax <- max(last,TQ1[nrow(TQ1),2])
  j <- 1; while(TQ2[j,3]<=0) j <- j+1
  ymin <- min(ymin,TQ2[j,1]); ymax <- max(ymax,TQ2[nrow(TQ2),2])
  years <- ymin:ymax  
  value1 <- byYear(TQ1,i,ymin,ymax); value2 <- byYear(TQ2,j,ymin,ymax)
  range <- first:last; names <- as.character(range)
  c <- pmin(value1,value2); a <- value1-c; b <- value2-c
  for(j in 1:length(years)) if(years[j]==first) break
  index <- j:(j+length(range)-1)  
  D <- rbind(c[index],a[index],b[index])
  if(is.null(lab)) lab <- paste(author1,"+",author2,sep="")
  if(is.character(PDF)) {Pdf <- PDF; PDF <- TRUE} else {
    if(PDF) Pdf <- paste("co",lab,".pdf",sep="") }
  if(PDF) pdf(Pdf,width=w,height=h)
  par(mar=c(6,4,4,4))
  barplot(height=D, col=col, names.arg=names, las=2,
    cex.axis=cex.axis, cex.names=cex.names, space=0, border = NA,
    ylim=ylim, xpd=xpd, ... )
  if(is.null(ylab)) ylab <- 0.9*if(is.null(ylim)) 
    max(value1[index],value2[index]) else ylim[2] 
  text(xlab,ylab,lab,pos=4,cex=cex.lab,...)
  if(PDF) dev.off() 
}
```
and here is the result
```
coHist(TQs[[1]],TQs[[2]],1990,2018)
```
[[https://github.com/bavla/SocNet/raw/master/pics/NewLat.png]]

### Triple histogram
Ljubljana, 27-28 May 2020

Assume that we have three histograms H1 <= H2 <= H3 (for example self-citations, different citations, all citations) and we would like to display them on a single picture. Adapting the procedure `coHist`  we get a new procedure
```
triHist <- function(H1,H2,H3,first,last,lab=NULL,PDF=FALSE,w=6,h=4.2,
  ylim=NULL,col=c("purple4","royalblue1","tomato1"),cex.axis=0.7,
  cex.names=0.7,xpd=FALSE,xlab=0,ylab=NULL,cex.lab=0.8,...){
  author1 <- H1[[1]]; TQ1 <- H1[[2]]; TQ2 <- H2[[2]]; TQ3 <- H3[[2]];
  i <- 1; while(TQ1[i,3]<=0) i <- i+1
  ymin <- min(first,TQ1[i,1]); ymax <- max(last,TQ1[nrow(TQ1),2])
  j <- 1; while(TQ2[j,3]<=0) j <- j+1
  ymin <- min(ymin,TQ2[j,1]); ymax <- max(ymax,TQ2[nrow(TQ2),2])
  k <- 1; while(TQ3[k,3]<=0) k <- k+1
  ymin <- min(ymin,TQ3[k,1]); ymax <- max(ymax,TQ3[nrow(TQ3),2])
  years <- ymin:ymax  
  value1 <- byYear(TQ1,i,ymin,ymax); value2 <- byYear(TQ2,j,ymin,ymax)
  value3 <- byYear(TQ3,k,ymin,ymax)
  range <- first:last; names <- as.character(range)
  a <- value1; b <- value2-value1; c <- value3-value2
  for(j in 1:length(years)) if(years[j]==first) break
  index <- j:(j+length(range)-1)  
  D <- rbind(a[index],b[index],c[index])
  if(is.null(lab)) lab <- author1
  if(is.character(PDF)) {Pdf <- PDF; PDF <- TRUE} else {
    if(PDF) Pdf <- paste("co",lab,".pdf",sep="") }
  if(PDF) pdf(Pdf,width=w,height=h)
  par(mar=c(6,4,4,4))
  barplot(height=D, col=col, names.arg=names, las=2,
    cex.axis=cex.axis, cex.names=cex.names, space=0, border = NA,
    ylim=ylim, xpd=xpd, ... )
  if(is.null(ylab)) ylab <- 0.9*if(is.null(ylim)) 
    max(value3[index]) else ylim[2] 
  text(xlab,ylab,lab,pos=4,cex=cex.lab,...)
  if(PDF) dev.off() 
}
```
with an application
```
source("https://raw.githubusercontent.com/bavla/Nets/master/source/hist.R")
first <- 1973
L <- c("Newman M","Granovetter M","Burt R","Freeman L","Barabasi A",
       "Wasserman S","Watts D","Faust K")
for(i in 1:8){
  TQ1 <- list(L[i],Tj2[[i]][[3]]); TQ2 <- list(L[i],Tj2[[i]][[4]])
  TQ4 <- list(L[i],Tj2[[i]][[6]]);
  triHist(TQ4,TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5)
  invisible(readline(prompt="Press [enter] to continue"))
}
```
[[https://github.com/bavla/SocNet/raw/master/pics/Granovetter_ACiA.png]]


## TO DO

* Call to R from Python

https://www.r-bloggers.com/integrating-python-and-r-part-ii-executing-r-from-python-and-vice-versa/

* use the time labels from TQ