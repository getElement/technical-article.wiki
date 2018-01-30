本文针对最新的vue-cli的webpack配置做了解读，对工程的配置和开发做出思考和探究。

***
首先通篇看下vue-cli的目录配置：
![webpack1](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck1.png)

build    config    node_modules    src    static    一些配置文件。

其中build和config⽂文件夹下存放的就是我们webpack和配置相关的文件，展开看下
![webpack1-2](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck1-2.png)

先对各个⽂文件有个⼤大概的了了解，然后我们依次来看：

***

# ⼀、package.json

我们知道启动⼀个项⽬目首先先查看package.json的配置，package.json会对包的基本信息，运行信息，依赖做展示和管理

![webapck1-3](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck1-3.png)

先把依赖折叠，我们看下其他的信息:

从⼊口node命令我们看到，启动项⽬目的命令为npm run dev，⽽dev的配置为webpack-dev-server --inline --progress –config build/webpack.dev.conf.js

意味着我们运⾏build⽬目录下的webpack.dev.conf.js，那我们进⼊目录下查看webpack.dev.conf.js具体有那些内容


# ⼆、webpack.baseconf.js
![webapck2-1](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck2-1.png)

通过概览整个⽂件我们得知：文件引⼊了⼀些配置和插件，然后配置了dev配置，并将dev配置导出。

其中，第19⾏，const devWebpackConfig = merge(baseWebpackConfig, {});调⽤merge⽅方法对base配置和dev配置做了合并，我们先进⼊baseconfig页⾯查看base做了哪些公⽤的配置

![webpack2-2](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck2-2.png)

base.conf.js引⼊入了了⼯工具函数，config⽂文件配置，和对项⽬目相关的⼊⼝、输出、路径、loader做了了基本的配置.这些都是webpack的基本配置选项，就不做赘述,详情见 [webpack官网](https://doc.webpack-china.org/configuration/)

展开来看：

![webpack2-3](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck2-3.png)

![webpack2-4](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck2-4.png)

其中59⾏⽤到了了utils的⼯工具⽅方法assetsPath ,可以看到assetsPath方法就是对静态文件和地址进行了拼接并返回拼接的字符串。

![webpack2-5](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck2-5.png)

再看base.conf.js⾥还用到很多抽离出来的config下的配置，我们进入config⽂件，看他配好了哪些参数⽤来调⽤。

根据文件头部的require，进⼊入config⽂件夹，打开index.js, 先折叠概览，发现config⽂件夹内对dev和build,分别做了dev和build的两份相关配置,先看dev:

![webpack2-6](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck2-6.png)

配置了我们常用的静态文件路径，host，端口，自动导航，错误整屏提示，监控文件的轮询开关，是否使用eslint校验代码等，在dev配置里开启devtool来增强调试。

![webpack2-7](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck2-7.png)

![webpack2-8](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck2-8.png)

参考config配置，可以对base.conf有了基本的了解。通⽤的配置在base⾥都进⾏了调⽤

# 三、webpack.dev.conf.js配置

了解了base的配置我们回头再来看dev.conf.js。我们展开devWebpackConfig⽅法： 

![webpack3-1](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck3-1.png)

![webpack3-2](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck3-2.png)

先引入了几个插件：
* html-webpack-plugin    用于生成html文件，动态将js插入到html中
* friendly-errors-webpack-plugin    清除webpack打包后的一些提示
* portfinder    在当前机器上查找可以打开端口的工具

接着配置了webapack module里的rules，使用了utils文件里的一个styleLoaders方法，我们进入utils里查看下这个方法

![webpack3-3](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck3-3.png)

调取了cssLoaders方法获取到需要配置的loader的匹配规则和使用的loader名，然后放入output中，导出给webpack配置使用，我们进入cssLoaders方法里面查看：

![webpack3-4](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck3-4.png)

![webpack3-5](https://github.com/getElement/technical-article/blob/master/webpack-vue-cli/image/webapck3-5.png)
可以看到，首先定义了两个集合cssLoader和postcssLoader，分别用来存放cssloader的规则、规则配置，和  增加兼容性浏览器前缀；接着定义了gennerateLoaders方法，配置loader的名字和规则，并对生产环境做了单独处理，返回一个loader和options的键值对集合；
然后分别对各个常用的loader做了配置，并做了错误处理。

关于生产环境的配置和webpack3的新特性查看下篇文章