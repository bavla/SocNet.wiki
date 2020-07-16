# Years 
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/BatMal2012")

YN <- read.csv("./yearBM.clu",header=FALSE,skip=1)$V1
tn <- table(YN)
xn <- as.numeric(names(tn))
yn <- as.vector(tn)
zn <- yn/sum(yn)

setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/LietzSN")
YR <- read.csv("./year.clu",header=FALSE,skip=2)$V1
tr <- table(YR)
xr <- as.numeric(names(tr))
yr <- as.vector(tr)
zr <- yr/sum(yr)
plot(xn,yn,xlim=c(1900,2018),pch=16,col='red')
# plot frequencies
plot(xn,yn,xlim=c(1900,2018),pch=16,col='red')
points(xr,yr,pch=16,col='blue')
# plot probabilities
plot(xn,zn,xlim=c(1900,2018),log='y',pch=16,col='red', main = "Works per years - Probability distributions")
points(xr,zr,pch=16,col='blue')

legend("topleft", 
       legend = c("SNA", "SNS"), 
       col = c('red', 'blue'), 
       pch = c(16,16), 
       bty = "n", 
       pt.cex = 2, 
       cex = 1, 
       text.col = "black", 
       horiz = F , 
       #inset = c(0.1, 0.1)
)
```
# Degrees 
## WA Indegree
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/WAbm")

YN <- read.csv("./WAbm_indegree.vec",header=FALSE,skip=1)$V1
tn <- table(YN)
xn <- as.numeric(names(tn))
yn <- as.vector(tn)
zn <- yn/sum(yn)

setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/WAl")

YR <- read.csv("./WAl_Indegree.vec",header=FALSE,skip=1)$V1
tr <- table(YR)
xr <- as.numeric(names(tr))
yr <- as.vector(tr)
zr <- yr/sum(yr)

plot(xn,yn,pch=16,col='red')
# plot frequencies
plot(xn,yn,pch=16,col='red')
points(xr,yr,pch=16,col='blue')
# plot probabilities
plot(xn,zn,log='y',pch=16,col='red', main = "WA Indegree - Probability distributions")
points(xr,zr,pch=16,col='blue')

legend("topright", 
       legend = c("SNA", "SNS"), 
       col = c('red', 'blue'), 
       pch = c(16,16), 
       bty = "n", 
       pt.cex = 2, 
       cex = 1, 
       text.col = "black", 
       horiz = F , 
       #inset = c(0.1, 0.1)
)
```
## WA Outdegree 

Note different order of datasets 
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/WAl")

YN <- read.csv("./WAl_Outdegree.vec",header=FALSE,skip=1)$V1
tn <- table(YN)
xn <- as.numeric(names(tn))
yn <- as.vector(tn)
zn <- yn/sum(yn)

setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/WAbm")
YR <- read.csv("./WAbm_Outdegree.vec",header=FALSE,skip=1)$V1
tr <- table(YR)
xr <- as.numeric(names(tr))
yr <- as.vector(tr)
zr <- yr/sum(yr)

plot(xn,yn,pch=16,col='blue')
# plot frequencies
plot(xn,yn,pch=16,col='blue')
points(xr,yr,pch=16,col='red')
# plot probabilities
plot(xn,zn,log='y',pch=16,col='blue', main = "WA Outdegree - Probability distributions")
points(xr,zr,pch=16,col='red')

legend("topright", 
       legend = c("SNS", "SNA"), 
       col = c('blue', 'red'), 
       pch = c(16,16), 
       bty = "n", 
       pt.cex = 2, 
       cex = 0.9, 
       text.col = "black", 
       horiz = F , 
       #inset = c(0.1, 0.1)
)
```
## WK indegree 
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/WKbm")

YN <- read.csv("./WKbm_indegree.vec",header=FALSE,skip=1)$V1
tn <- table(YN)
xn <- as.numeric(names(tn))
yn <- as.vector(tn)
zn <- yn/sum(yn)

setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/Wkl")

YR <- read.csv("./WKl_indegree.vec",header=FALSE,skip=1)$V1
tr <- table(YR)
xr <- as.numeric(names(tr))
yr <- as.vector(tr)
zr <- yr/sum(yr)

setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Comparison/Analyses/WKls")

YR1 <- read.csv("./WKls_Indegree.vec",header=FALSE,skip=1)$V1
tr1 <- table(YR1)
xr1 <- as.numeric(names(tr1))
yr1 <- as.vector(tr1)
zr1 <- yr1/sum(yr1)

plot(xn,yn,pch=16,col='red')
# plot frequencies
plot(xn,yn,pch=16,col='red')
points(xr,yr,pch=16,col='blue')
points(xr1,yr1,pch=16,col='black')
# plot probabilities
plot(xn,zn,log='y',pch=16,col='red', main = "WK Indegree - Probability distributions")
points(xr,zr,pch=16,col='blue')
points(xr1,zr1,pch=16,col='black')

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