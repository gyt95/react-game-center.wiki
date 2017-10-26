npm install -g create-react-app     
    
create-react-app my-app    
cd my-app/    
npm start   
    
http://localhost:3000/ 查看你的 app
    
   
推崇单依赖、零配置、无锁定   
  
即只有一个构建依赖，就整合了webpack babel eslint...   
开发和生产构建配置都设置好了，没有配置文件或命令行选项    
随时自定义设置（npm run eject命令虽然能把所有配置和构建依赖移动到你的项目，个人选择其他方案解决）    

看看create-react-app能给你什么：
> React, JSX, ES6的支持
> ES6以外的扩展，如对象扩展运算符
> 从JavaScript中引入CSS和图片文件   
> 自动补全CSS，不需要-webkit等其他前缀   
> 开发服务器能用于检查常见错误  
> build构建脚本实现打包   

看看create-react-app不支持什么：   
> 服务端渲染
> 一些实验语法扩展 (如: 装饰器)(这次用到了，MobX涉及到了装饰器)
> CSS 模块   
> LESS SASS(这次也用到了，一波三折后找到了解决方案)  
> 组件热加载Hot load   
 

