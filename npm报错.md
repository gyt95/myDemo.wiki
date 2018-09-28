#### npm run build时提示 NODE_ENV不是内部或外部命令,也不是可运行的程序
```
解决办法：安装across-env:npm install cross-env –save-dev 
在运行命令加前缀：在NODE_ENV=xxxxxxx前面添加cross-env就可以了。 

如：
"build": "rm -rf ./static/* && cross-env NODE_ENV=production webpack --config webpack.config.js -p --progress --colors"
```