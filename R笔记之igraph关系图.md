#基本统计方法
#1.描述性统计分析
#2.频数表和列联表
#3.相关
#4.t检验
#5.组间差异的非参数检验
#6.组间差异的可视化
#解决的问题类型：
#(1).各车型的油耗如何？特别是,在对车型的调查中,每加仑汽油行驶英里数
#的分布是什么样的？(均值,标准差,中位数,值域等。)
#(2).在进行新药实验后,用药组合安慰剂组的治疗结果(无改善,一定程度的改善,显著的改善)
#相比如何？实验参与者的性别是否对结果有影响。
#(3).收入和预期寿命的相关性如何?它是否明显不为零？
#(4).美国的某些地区是否更有可能因为你的犯罪而将你监禁?不同地区的差别是在统计上显著。
#示例程序:1.使用Motor Trend杂志的车辆路试（mtcars）数据集,我们关注焦点是每加仑汽油行驶
#英里数(mpg),马力(hp)和车重(wt)
vars<-c("mpg","hp","wt");
head(mtcars[vars]);
#使用summary()函数来获取描述性统计量.
summary(mtcars[vars]);
#程序说明：summary()函数计算描述性统计量.
#summary()函数提供了最小值,最大值,四分位数和数值型变量的均值,以及因子向量和逻辑性向量的
#频数统计,可以使用apply()函数,或者sapply()函数计算所选择的任意描述性统计量
#对于sapply()函数,使用格式为：
#sapply(x,FUN,options)
#其中x是数据框(或矩阵),FUN是一个任意的函数,如果指定了options,他们将被传递给FUN
#可以在这里插入典型的函数有mean,sd,var,min,max,median,length,range和quantile
#函数fivenum()可以返回图五数包括(最小值,下四分位数,中位数,上四分位数,和最大值)
mystats<-function(x,na.omit=FALSE){
    if(na.omit){
      x<-x[!is.na(x)]
    }
  m<-mean(x);
  n<-length(x);
  s<-sd(x);
  skew<-sum((x-m)^3/(s^3))/n
  kurt<-sum(x-m)^4/s^4/n-3
  return(c(n=n,mean=m,stdev=s,skew=skew,kurtosis=kurt))
}
sapply(mtcars[vars],mystats);
#基础包并没有提供偏度和峰度的计算函数。

#R语言,画社交关系图
install.packages("igraph");
library(igraph)#读取数据
singer<-read.csv("C://singers.csv",head=T,fileEncoding = "UTF-8",stringsAsFactors = F);
g<-graph.data.frame(singer);
#生成图片,大小为800*800px jpeg
jpeg(filename="singers1.jpg",width = 800,height=800,units='px');
plot(g,vertex.size=5,#节点大小
      layout=layout.fruchterman.reingold,#布局方式
      vertex.shape='none',#不带边框
      vertex.label.cex=1.5,#节点字体大小
      vertex.label.color='red',#节点字体颜色
     edge.arrow.size=0.7#连线的箭头的大小
     )
dev.off();
getwd();
plot(c(1,2,3,4),c(1,2,2,2));
plot(mpg~disp,data=mtcars)


