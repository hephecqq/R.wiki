#R进行时间序列分析
#1.时间序列分析
#2.读取时间序列数据
#当你要进行分析时间序列数据时,第一件事就是将数据读取R软件
#并且绘制时间序列图,假设你的数据是以连续的时间点的形式存在在
#简单的文本文件的一列里,你可以使用scan()函数将数据读入到R
#Age of Death of Successive Kings of England
#starting with William the Conqueror
#Source:McNeil,"Interactive Data Analysis"
#可以使用scan()函数的“skip“,参数指定文件中从顶部开始有多少行需要忽略，为了将数据
#读入到R中,并且忽略文件中的前三行
kings<-scan("http://robjhyndman.com/tsdldata/misc/kings.dat",skip=3);
kings;
#一旦将数据存储到R中的一个时间序列对象里,以便你能使用R的很多函数分析时间序列
#数据,我们在R中使用ts()函数将数据存储到一个时间序列对象中去,例如存储
#“kings”这个变量中的数据到时间序列对象中
kingstimeseries<-ts(kings);
kingstimeseries;
#有时候时间序列数据集是少于一年的间隔相同的数据，比如年度或者季度数据
#在这种钱情况下，你可以使用ts()函数中的“frequency”参数指定收集数据在一年
#中的频数。如月度数据就设定frequency=12,季度数据就设定为frequency=4
#可以通过ts()函数中的"start"参数来指定收集数据的第一年和这一年第一个间隔期,
#例如你想指定第一个样本数据集是从1946年1月到1951年12月的纽约每月出生人口数量（由牛顿最初收集）
births<-scan("http://robjhyndman.com/tsdldata/data/nybirths.dat");
births;
birthstimeseries<-ts(births,frequency=12,start=c(1946,1));
birthstimeseries;
#包含一家位于昆兰士海滨度假胜地的纪念品商店从1987年1月到12月的每月
#销售数据
souvenir<-scan("http://robjhyndman.com/tsdldata/data/fancy.dat");
souvenirtimeseries<-ts(souvenir,frequency=12,start=c(1987,1));
souvenirtimeseries;
#3.绘制时间曲线图
#Plotting Time Series绘制时间序列图
#一旦我们将时间序列读取R,下一步通常就是用这些数据绘制时间序列图,我们可以利用R中的plot.ts()函数
#例如：绘制英国国王去世年龄数据的时间序列图，我们输入代码：
plot(kingstimeseries);
#同样，我们画出一个纽约出生人口数量的时间序列图。
plot.ts(birthstimeseries);
plot.ts(souvenirtimeseries);
#对原始数据取自然对数进行转换计算：
logsouvenirtimeseries<-log(souvenirtimeseries);
plot.ts(logsouvenirtimeseries);
#4.分解时间序列
#4.1 分解非季节性数据
#4.2 分解季节性数据
#4.3 季节性的修正
#5.使用指数平滑法进行预测
#5.1 简单指数平滑法
#5.2 Holt指数平滑法
#5.3 Holt-Winters指数平滑法
#6 ARIMA模型
#6.1 时间序列的差分
#6.2 选择一个合适的ARIMA模型
#6.3 使用ARIMA模型进行预测
