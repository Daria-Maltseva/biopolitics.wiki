# Два распределения работ по годам

```
# Для DC=0
years0<-read.table(file="C:/Users/Insha/Pajek/dc=0.clu", sep=",", header=FALSE, skip=2)$V1
t0<-table(years0)
year0 <- as.integer(names(t0))
freq <- as.vector(t[1900<=year0 & year0<=2018])
y0 <- 1900:2018
plot(y0, freq)
plot(y0, freq, main="Distribution of N of hits by years", pch=16, cex=1.2, xlab="Years", ylab="Works")
View(t0)
```

```
#Для DC=1
number1<-read.table(file="C:/Users/Insha/Pajek/dc=1.clu", sep=",", header=FALSE, skip=2)$V1
t1<-table(number1)
years1 <- as.integer(names(t1))
length(years1)
x <- years1[1:length(years1)]
y <- as.vector(t1[1:length(t1)])
plot(x,y)
View(t1)
```