本来想直接保留.scss文件，但react-create-app不支持scss预处理，导致clone下来以后无法运行样式。
打算回退版本，但却被自己坑了，因为回退的那个版本除了删除.css文件，还改了其他代码，弄起来很麻烦。

react-scripts/webpack-config.dev.js

在test:/\.css$/后面添加
{
     test:/\.scss$/,
     loaders: ['style-loader', 'css-loader', 'sass-loader'],
 },

修改exclude

{
      exclude: [/\.js$/, /\.html$/, /\.json$/, /.scss$/],
      ...
}