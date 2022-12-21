和项目无关，也和Mods开发无关，只是记录一下
# 新增的Mod如何添加进Git
不知道为什么不能选择unTrack，只能在这里选择“所有”

![image](https://user-images.githubusercontent.com/10510839/208843490-52085851-b71e-41c0-a49c-c631d0f4e794.png)

一开始以为是SourceTree的问题，后来发现原来是项目添加了.ignores

![image](https://user-images.githubusercontent.com/10510839/208844421-55de38cd-ce2f-48b8-9736-a7af946ff617.png)


# 从排除中提交

# 直接Https提交
个人是建议用回SourceTree自带的putty处理的，但后来发现自身项目设置的原因，直接https提交也是可以的（不确定是否因为启动了putty)

putty的使用方法，还是记录一下吧

# 一些配置不一定需要同步，反而影响多人开发，如何排除
多余的如下：1）每个开发者使用的Unity不能说差很多，也都会多多少少有些版本差异，各使用不同的Unity版本进行开发，其实没问题的。。

![image](https://user-images.githubusercontent.com/10510839/208845663-ee9ef34c-6010-4d2d-bea4-56bb6b5d3a28.png)

2）例如最后打开的是哪个场景了，Editor 的Layout位置，真的每个人的习惯都不同

![image](https://user-images.githubusercontent.com/10510839/208845705-8a9998b3-b196-4f9b-bd6f-9ce24eb161af.png)


# 参考
https://blog.csdn.net/qq_46893497/article/details/110944722