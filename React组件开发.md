React提供虚拟DOM，我们可以构造组件，用React.createClass函数实现，或者继承于Component类
```
var Hello = React.createClass({
  render() {
    return <h1>Hello {this.props.name}</h1>;
  }
});

// 或者 ES6 写法，继承于 Component 类
class Hello extends Component{
  render() {
    return <h1>Hello {this.props.name}</h1>;
  }
}

// 使用
ReactDOM.render(
  <Hello name="React" />,
  document.getElementById('example')
);
```
this.props是组件的一个对象，用于接收传过来的属性和值，并在定义组件的地方使用  
  
  
  
[解剖react组件的多种写法与演进](http://sinn.boyagirl.com/detail/58db5263c1a5bd0001672ce3)  
这篇文章写得挺全面，回想学react的历程，写demo时一直写的是createClass，后来终于接受class写法，开始应用在本项目。  
再后来，终于接受无状态组件写法，又把写法进行了一次优化（commit message为Use SFC writing）