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

# Get data out of Titles file

```
description <- function(netFile,csvFile,T){
  f <- function(L){
    s <- unlist(strsplit(L,"[[:space:]]+"))
    if(s[1]=="") t <- s[3] else t <- s[2]
    t <- substr(t,2,nchar(t)-1)
    if(substr(t,1,1)=="=") t <- substr(t,2,nchar(t))
    return(t)
  }
  net <- file(netFile,"r")
  L <- readLines(net,n=1)       
  n <- as.integer(unlist(strsplit(L,"[[:space:]]+"))[2])
  S <- readLines(net,n=n);  close(net)
  N <- gsub("&#39;","'",unlist(lapply(S,f)))
  nn <- length(N); tit <- character(nn); aut <- character(nn); jrn <- character(nn);
  cod <- character(nn); wos <- integer(nn); yer <- integer(nn)
  for(k in 1:nn){j <- which(T$name==N[k]); 
  tit[k] <- ifelse(length(j)==0,NA,T$title[j])
  aut[k] <- ifelse(length(j)==0,NA,T$author[j])
  wos[k] <- ifelse(length(j)==0,NA,T$WoSline[j])
  jrn[k] <- ifelse(length(j)==0,NA,T$journal[j])
  cod[k] <- ifelse(length(j)==0,NA,T$code[j])
  yer[k] <- ifelse(length(j)==0,NA,T$year[j])
  #    cat(k,yer[k],tit[k],'\n'); flush.console()
  if(is.na(yer[k])){
    l <- regexpr("(",N[k],fixed=TRUE)[1]+1
    r <- regexpr(")",N[k],fixed=TRUE)[1]-1
    yer[k] <- as.integer(substr(N[k],l,r))
  }
  }
  D <- data.frame(name=as.character(N),WoSline=wos,author=as.character(aut),
                  title=as.character(tit),journal=as.character(jrn),year=yer,code=as.character(cod))
  write.csv2(D,file=csvFile,fileEncoding="UTF-8",row.names=FALSE,quote=FALSE)
  return(D)
}
T <- read.csv('titles.csv',sep=";",colClasses="character")
T$code <- 1
d <- description(netFile = 'SPC_MGP(18).net', csvFile = 'titles.csv', T = T)
```