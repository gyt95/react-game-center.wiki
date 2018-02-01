=======2017.11.5  
3种。  
Mount(已插入真实DOM)  
update(更新插入的DOM)  
unmount(移除DOM)  
  
一共5个时段：  
componentWillMount()  
componentDidMount()  
componentWillUpdate(object nextProps, object nextState)  
componentDidUpdate(object prevProps, object prevState)  
componentWillUnmount()  
  
> 每次DOM重新渲染，都会执行两个Update   
> 一般ajax请求都写在componentDidMount()
   
=======2018.2.1续更  
   
正确、详细的生命周期  
  
getDefaultProps()  初始化默认属性
constructor() 初始化state和函数绑定，改变React.component的this指针使其指向当前组件  
componentWillMount()  组件渲染前，只调用一次，可以this.setState()  
render()  组件渲染  
componentDidMount()  组件渲染后，只调用一次，因为组件已经挂载，可以进行一些DOM操作例如ajax  
  
----  下面是更新周期
  
componentWillReceiveProps() 当组件接收到新props时，触发，在更新周期中唯一允许this.setState的函数    
shouldComponentUpdate() 当组件有state或props时触发  
// 这个函数关键在于返回的boolean值  
// return true则执行下面方法，return false则更新周期结束  
   
componentWillUpdate()  组件准备更新  
render()  组件更新，重新渲染  
componentDidUpdate()  组件更新完毕
  
componentDidUnmount()  组件被移除时触发，一般写去掉定时器、监听器等操作  

PS：  
1.绝对不要在componentWillUpdate和componentDidUpdate中调用this.setState方法，否则将导致无限循环调用。 
   
2.componentWillUnmount会在组件即将从挂载点移去时调用，此方法专门用来『擦屁股』，比如去除即将被销毁的DOM节点的引用，或者是清除计时器，取消监听的时间等等。（例如回到顶部功能，监听滚动条滚动，当组件移除后，要在这里remove掉监听否则报错）  
  
3.shouldComponentUpdate()。父组件有子组件A和B，当父组件向更新A的state时，render()会被调用。这时A和B都会被更新。  
但其实只有组件A需要更新，这个函数的作用就在这里。通过比较props和states，如没变化就取消更新，是React性能优化的重点！  
（如果对象非常复杂的话，通过===判断是否相等就很难了，于是就需要immutable.js）  
  
4.