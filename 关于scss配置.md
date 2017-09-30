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


本来想直接保留.scss文件，但react-create-app不支持scss预处理，导致clone下来以后无法运行样式。

于是决定回退版本  
git reset --hard 478aec
再push
git push origin master
结果报错，要我先git pull，那我还回退来干嘛。。。。
怎么搞？

## 正确解决办法
git reset --hard <commit_id>
git push origin HEAD --force

## 其他
git reset –soft：回退到某个版本，只回退了commit的信息，不会恢复到index file一级。如果还要提交，直接commit即可
git reset –hard：彻底回退到某个版本，本地的源码也会变为上一个版本的内容

HEAD 最近一个提交
HEAD^ 上一次
<commit_id>  每次commit的SHA1值. 可以用git log 看到,也可以在页面上commit标签页里找到.




