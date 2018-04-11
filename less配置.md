一开始想用react-app-rewired，后来发现上面的less不可行。  
  
硬着头皮去试用网上的一个常见的配置办法。没想到那种办法就可以了。。。  
  
### 快速启动项目
> npm i create-react-app -g  
> create-react-app react-demo  
> cd react-demo/  
> npm start  

### 安装less-loader 和 less
  
npm install less-loader less --save-dev
  
### 修改 webpack.config.dev.js 和 webpack.config-prod.js 配置文件

```
exclude: [
  /\.html$/,
  /\.(js|jsx)$/,
  /\.(css|less)$/,   //敲黑板，划重点
  /\.json$/,
  /\.bmp$/,
  /\.gif$/,
  /\.jpe?g$/,
  /\.png$/,
],
{
  test: /\.(css|less)$/,   //敲黑板，划重点
  use: [
    require.resolve('style-loader'),
    {
      loader: require.resolve('css-loader'),
      options: {
        importLoaders: 1,
      },
    },
    {
      loader: require.resolve('postcss-loader'),
      options: {
        // Necessary for external CSS imports to work
        // https://github.com/facebookincubator/create-react-app/issues/2677
        ident: 'postcss',
        plugins: () => [
          require('postcss-flexbugs-fixes'),
          autoprefixer({
            browsers: [
              '>1%',
              'last 4 versions',
              'Firefox ESR',
              'not ie < 9', // React doesn't support IE8 anyway
            ],
            flexbox: 'no-2009',
          }),
        ],
      },
    },
    //敲黑板，划重点
    {
      loader: require.resolve('less-loader') // compiles Less to CSS
    }
  ],
}
```