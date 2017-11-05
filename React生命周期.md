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