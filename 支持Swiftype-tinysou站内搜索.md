#前言
第一次pull request就merged了，感动了~  
但是目前用了以后发现还是有点问题的，Swiftype这个国外团队才进行了B轮融资，有点水土不服~没有对中文进行优化，中文词都被拆开，虽然可以高度自定义搜索结果，但是效果还是不好...发现国内也有一个团队在做类似的功能，名字叫[微搜索](http://tinysou.com/)，相比之下，似乎tinysou在中文下更具优势，目前的免费版对于博客站点也足够用了，不过颜值还是有差距，细节上处理也不够好，用了你就知道了。。。  
重新整合两种站内搜索模块，可自行选择用哪一种，微搜索的搜索框样式高仿Swiftype。

我的博客现在已经换成Tinysou，[在线预览](http://lizhuolun.com) 
| http://lizhuolun.com 。

>**发现一个很奇怪的BUG，写在最下面**

edit:
>已解决，在hexo issue下找到了，先执行`hexo clean`,[原文](https://github.com/hexojs/hexo/issues/568)


#Swiftype/tinysou站内搜索
相比百度站内搜索和Google站内搜索，Swiftye/tinysou在颜值上有巨大优势，但是在搜索准确度上比不上专业搜索引擎。
##使用说明

###支持Swifype站内搜索
在站点的配置文件中增加  

```
swiftype_key: yourswiftypekey
```  

在swiftype控制面板中选择install，可看到自己的swiftype_key,在st('install','yourswiftypekey')中
![](http://7xiewb.com1.z0.glb.clouddn.com/image%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202015-04-05%20%E4%B8%8A%E5%8D%8810.26.10.png)
默认使用Swiftype的overplay样式，感觉和主题蛮搭的。在Swiftype的官网后台设置一下，将样式改为overplay。
![](http://7xiewb.com1.z0.glb.clouddn.com/image%E5%B1%8F%E5%B9%95%E5%BF%AB%E7%85%A7%202015-04-05%20%E4%B8%8A%E5%8D%8810.20.57.png)
无需自行添加searchfield代码，保存即可。

###支持tinysou站内搜索
在站点的配置文件中增加

```
tinysou_Key: yourtinysou_engineKey  
```
enginekey在[微搜索](https://dashboard.tinysou.com/)后台取得。

------


#Bug
>**在写代码中我似乎遇到了一个BUG**

我在header.styl中添加了自己定制的tinysou样式，


```
//searchbar
input.menu-search-input {
  background-repeat: no-repeat;  
  background-position: 5px center; 
  width:70px;
  height:20px;
  padding:3px 9px 3px 23px;
  border-radius:25px;
  border:1px solid #C4C4C4;
  box-shadow:inset 1px 1px 1px 1px rgba(0,0,0,0.17);
  color:#555555;
  font-size: 13px;
  //这里有问题
  background-image: url(/images/searchicon.png);
  background-size: 15px 15px;
}
```
在使用`hexo g`命令时，生成的main.ccs中没有background-image以下的所有属性，如果我把

```
  background-image: url(/images/searchicon.png);
```
放在这个样式的最前，整个样式都不会生成。很奇怪，想请教一下这是什么原因呢？我用的hexo3.0

##解决办法

edit:
>已解决，在hexo issue下找到了，先执行`hexo clean`,[原文](https://github.com/hexojs/hexo/issues/568)

最笨的办法，手动将

```
  background-image: url(/images/searchicon.png);
  background-size: 15px 15px;
```
放入生成以后的main.css文件中，只要改一次，以后不需要再修改。

