# Year - hits, citations 
```
#1
number<-read.table(file="yearN_DC=1.clu", sep=",", header=FALSE, skip=2)$V1
t<-table(number)
head(t)
t
plot(t,main='Hits distribution', xlab='Years', ylab='N of articles')

#other way (in the book)
years<-read.table(file="yearN_DC=1.clu", sep=",", header=FALSE, skip=2)$V1
t<-table(years)
years
t
year <- as.integer(names(t))
typeof(year)
freq <- as.vector(t[1984<=year & year<=2018])
y <- 1984:2018
y
plot(y, freq)
plot(y, freq, main="Distribution of N of hits by years", pch=16, cex=1.2, xlab="Years", ylab="Works")



Y <- read.csv("./yearN_DC=1.clu",header=FALSE,skip=2)$V1
t <- table(Y)
t
Y
years <- as.integer(names(t))
freq <- as.vector(t[1984<=year & year<=2018])
year <- 1984:2018
plot(year,freq,cex=0.75,main="Hits per year", pch=20, cex=1.5)

model <- nls(freq~c*dlnorm(2018-year,a,b),start=list(c=1e6,a=2,b=0.7))
model
lines(y,predict(model,list(x=2018-year)),col="red",lw=2)
```