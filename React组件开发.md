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