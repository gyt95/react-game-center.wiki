React 需要将虚拟 DOM 和真实 DOM 绑定起来，是通过 ReactDOM.render 函数，它是 React 中最基本的用法

```
<head>
  <script src="react.js"></script>
  <script src="react-dom.js"></script>
  <script src="JSX.js"></script>
</head>
<body>
  <div id="example"></div>
  <script type="text/jsx">
    ReactDOM.render(
      <h1>Hello World!</h1>,
      document.getElementById("example")
    )
  </script>
<body>
```