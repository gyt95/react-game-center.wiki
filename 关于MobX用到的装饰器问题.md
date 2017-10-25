在用MobX代替Redux进行数据管理的时候，发现报错了。如图1  
   
图1   
   
然后我一开始以为vscode不支持MobX，想看看装什么插件才能解决。  
  
@observable是ES7才支持的装饰器语法。而MobX官方给的[地址](https://ihatetomatoes.net/how-to-remove-experimentaldecorators-warning-in-vscode/)只是用于解决vscode警告提示(而且还要改为jsconfig.json..不是ts...)  
  
在朋友帮助下，得知是编译的问题，与vscode无关。  
  
编译的话，就涉及webpack配置了。   
   
由于是create-react-app脚手架，需要找到react-scripts然后找到webpack.config.js，如图1-1  
  
图1-1     
  
一开始尝试在webpack.config.js中添加stage-0，如图2  
  
图2  
   
发现没有效果。。而且还报错。。如图2-2   
   
图2-2   
  
后来尝试使用transform-decorators-legacy。
  
具体步骤是：

npm install --save-dev babel-plugin-transform-decorators-legacy  
  
在webpack.config.js中的js加载器中增加plugins，如图3
  
图3   
   
但还是报错了，删掉stage-0就可以了。  
  
完整配置如图4  
  
图4  
  
### 小结   
   
编译出问题，babel无法解析装饰器，因此可以选择加一个babel-xxx的插件，像上面的那个babel-plugins...-legacy，也可以指定一个支持装饰器的preset。   
   
我没有装babel-preset-stage-0，所以可能stage-0无效，也可能是图4中的babel-preset-react-app已经包含了stage-0的功能。
   
关于stage-0，stage-2，这里有篇文章进行讲解。  
[如何区分Babel中的stage-0,stage-1,stage-2以及stage-3（一）](http://www.cnblogs.com/chris-oil/p/5717544.html)     
   
stage0包含stage-1 stage-2 stage-3，而stage-2已经移除了装饰器的支持，如图5   
   
图5    
   
所以目前最好用增加插件方法。   
    
### 感谢

@RIPm