上篇文章我们熟悉了dev环境下的配置和一些通用的放下，现在我们来看下vue-cli的生产环境的配置。

# 一、webpack.prod.conf.js配置

## check-version.js
首先进入package.json看下构建和打包的命令，可以看到，node执行了build目录下的build.js

![webpack4-1](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webpack4-1.png)

进入build.js文件：

![webpack4-2](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webpack4-2.png)

第二行，引入了check-version.js,这个文件配置了构建的版本检查和要求，进入check-verson.js文件

![webpack4-3](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webpack4-3.png)

![webpack4-4](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webpack4-4.png)

![webpack4-5](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webpack4-5.png)

在package.json里配置了版本的要求，在check-version.js文件里看到，引入了一些控制台操作的模块，比如chalk和shelljs,接着定义了版本的要求，在全局变量里搜索npm拿到当前的版本号，然后导出是否当前版本在要求的版本范围内。

## webpack.prod.conf.js

![webpack4-6](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webpack4-6.png)

生产环境中，引入使用的模块和插件 + 对base配置和prod配置做合并+开启Gzip判断 + 开启包分析判断 + 导出。 我们展开来看，首先来看扩展的prod配置：

![webpack4-7](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webpack4-7.png)

首先同样调取了之前分析的styleLoaders方法，(不了解可以查看上篇文章[webpack配置上](https://github.com/getElement/technical-article/wiki/%E9%80%90%E8%A1%8C%E9%98%85%E8%AF%BBvue-cli-webpack%E9%85%8D%E7%BD%AE(%E4%B8%8A)))，传入了config文件里的build配置（注意现在使用的是build配置不是dev配置)，接着配置了生产环境下的devtool和output输出地址，开启了一些生产环境下的插件。

![webpack4-8](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webpack4-8.png)

![webpack4-9](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webpack4-9.png)

使用到的插件列表：

* webpack.DefinePlugin   允许创建一个在编译时可以配置的全局常量
* webpack.optimize.UglifyJsPlugin   解析/压缩/美化所有的js chunk
* ExtractTextPlugin    将css提取到单独的文件
* new OptimizeCSSPlugin   压缩提取的css
* HtmlWebpackPlugin    产生具有正确的哈希缓存的index.html
* webpack.HashedModuleIdsPlugin    根据模块的相对路径生成一个四位数的hash作为模块id
* webpack.optimize.ModuleConcatenationPlugin    提升作用域（下篇文章会详细解析）
* webpack.optimize.CommonsChunkPlugin 拆分提取的js进入他属于的文件
* CopyWebpackPlugin   将单个文件或整个目录复制到构建目录。

![webpack4-10](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webpack4-10.png)

配置开启Gzip压缩
