## WA networks 
WAbm -- Indegree     
WAl -- Indegree    
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/WAbm")
d <- read.csv("./WAbm_indegree.vec",header=FALSE,skip=1)$V1
t <- table(d)
x <- as.numeric(names(t))
yt <- c(0,500,1000,5000,10000, 30000); yl <- c("0","500","1000","5000","10000", "30000")
plot(x,t,log="xy",pch=16,col='red', cex=0.75,xlab='freq',ylab='N of authors', main="WA indegree - Log")
axis(side=2,at=yt, labels=yl)

setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/WAl")
d1 <- read.csv("./WAl_Indegree.vec",header=FALSE,skip=1)$V1
t1 <- table(d1)
x1 <- as.numeric(names(t1))
points(x1,t1,log="xy", cex=0.75,pch=16, col='blue')
legend("topright", 
       legend = c("SNA", "SNS"), 
       col = c('red', 'blue'), 
       pch = c(16,16), 
       bty = "n", 
       pt.cex = 2, 
       cex = 0.9, 
       text.col = "black", 
       horiz = F , 
       #inset = c(0.1, 0.1)
)
```

## WK networks
WKbm -- Indegree   
WKl (SNS(1)) -- Indegree    
WKls (SNS(2)) -- Indegree    
```
## Keywords 

setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/WKbm")
d <- read.csv("./WKbm_indegree.vec",header=FALSE,skip=1)$V1
t <- table(d)
x <- as.numeric(names(t))
plot(x,t,log="xy",pch=16,col='red', cex=0.75,xlab='freq',ylab='N of keywords', main="WK indegree - Log",)

setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/WAl")
d1 <- read.csv("./WKl_indegree.vec",header=FALSE,skip=1)$V1
t1 <- table(d1)
x1 <- as.numeric(names(t1))
points(x1,t1,log="xy", cex=0.75,pch=16, col='blue')


setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/WKls")
d2 <- read.csv("./WKls_Indegree.vec",header=FALSE,skip=1)$V1
t2 <- table(d2)
x2 <- as.numeric(names(t2))
points(x2,t2,log="xy", cex=0.75,pch=16, col='black')

legend("topright", 
       legend = c("SNA", "SNS(1)", "SNS(2)"), 
       col = c('red', 'blue', "black"), 
       pch = c(16,16), 
       bty = "n", 
       pt.cex = 2, 
       cex = 0.9, 
       text.col = "black", 
       horiz = F , 
       #inset = c(0.1, 0.1)
)
```