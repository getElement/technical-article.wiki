## 什么是ModuleConcatenationPlugin

根据官方的定义

> 过去 webpack 打包时的一个取舍是将 bundle 中各个模块单独打包成闭包。这些打包函数使你的 JavaScript 在浏览器中处理的更慢。相比之下，一些工具像 Closure Compiler 和 RollupJS 可以提升(hoist)或者预编译所有模块到一个闭包中，提升你的代码在浏览器中的执行速度。这个插件会在 webpack 中实现以上的预编译功能。

咋一看可能会无法理解，但是貌似这个插件对打包后的代码做了优化，那我们先看下旧的webpack2对文件是怎么进行打包的

## ModuleConcatenationPlugin对打包产生了什么影响

首先我准备了几个js文件 a.js, b.js, c.js, 和main.js:

a.js

    export default {
        a: '我是a'
    }

b.js

    export default {
        b: '我是b'
    }

c.js

    export default {
        c: '我是c'
    }

main.js

    import a from './a.js'
    import b from './b.js'
    import c from './c.js'
    console.log(a)
    console.log(b)
    console.log(c)

写了两个简单配置文件，一份使用webpack2，不开启ModuleConcatenationPlugin插件，一份使用ModuleConcatenationPlugin插件

webpack2

    const webpackconfig = {
      context: path.resolve(__dirname, '../'),
      entry: {
        app: './src/main.js'
      },
      output: {
        path: path.resolve(__dirname, '../dist'),
        filename: '[name].js',
        publicPath: '/'
      },
      module: {
        rules: [
          {
            test: /\.js$/,
            loader: 'babel-loader',
            include: [resolve('src'), resolve('test')]
          }
        ]
      }
    }

webpack3 

    const webpackconfig = {
      context: path.resolve(__dirname, '../'),
      entry: {
        app: './src/main.js'
      },
      output: {
        path: path.resolve(__dirname, '../dist'),
        filename: '[name].js',
        publicPath: '/'
      },
      module: {
        rules: [
          {
            test: /\.js$/,
            loader: 'babel-loader',
            include: [resolve('src'), resolve('test')]
          }
        ]
      },
      plugins: [
        new webpack.optimize.ModuleConcatenationPlugin() //开启插件
      ]
    }

好，分别使用webpack2，3进行打包，我们来看打包后地结果。

***

webpack2 打包后的结果

    /******/ (function(modules) { // webpackBootstrap
        ... 模块的加载、执行和缓存的逻辑，略
    /******/ })
    /************************************************************************/
    /******/ ([
    /* 0 */
    /***/ (function(module, __webpack_exports__, __webpack_require__) {

    "use strict";
    /* harmony default export */ __webpack_exports__["a"] = ({
        a: '我是a'
    });

    /***/ }),
    /* 1 */
    /***/ (function(module, __webpack_exports__, __webpack_require__) {

    "use strict";
    /* harmony default export */ __webpack_exports__["a"] = ({
        b: '我是b'
    });

    /***/ }),
    /* 2 */
    /***/ (function(module, __webpack_exports__, __webpack_require__) {

    "use strict";
    /* harmony default export */ __webpack_exports__["a"] = ({
        c: '我是c'
    });

    /***/ }),
    /* 3 */
    /***/ (function(module, __webpack_exports__, __webpack_require__) {

    "use strict";
    Object.defineProperty(__webpack_exports__, "__esModule", { value: true });
    /* harmony import */ var __WEBPACK_IMPORTED_MODULE_0__a_js__ = __webpack_require__(0);
    /* harmony import */ var __WEBPACK_IMPORTED_MODULE_1__b_js__ = __webpack_require__(1);
    /* harmony import */ var __WEBPACK_IMPORTED_MODULE_2__c_js__ = __webpack_require__(2);



    console.log(__WEBPACK_IMPORTED_MODULE_0__a_js__["a" /* default */]);
    console.log(__WEBPACK_IMPORTED_MODULE_1__b_js__["a" /* default */]);
    console.log(__WEBPACK_IMPORTED_MODULE_2__c_js__["a" /* default */]);

    /***/ })
    /******/ ]);

webpack3打包后结果

    /******/ (function(modules) { // webpackBootstrap
        ... 模块的加载、执行和缓存的逻辑，略
    /******/ })
    /************************************************************************/
    /******/ ([
    /* 0 */
    /***/ (function(module, __webpack_exports__, __webpack_require__) {

    "use strict";
    Object.defineProperty(__webpack_exports__, "__esModule", { value: true });

    // CONCATENATED MODULE: ./src/a.js
    /* harmony default export */ var a = ({
        a: '我是a'
    });
    // CONCATENATED MODULE: ./src/b.js
    /* harmony default export */ var b = ({
        b: '我是b'
    });
    // CONCATENATED MODULE: ./src/c.js
    /* harmony default export */ var c = ({
        c: '我是c'
    });
    // CONCATENATED MODULE: ./src/main.js



    console.log(a);
    console.log(b);
    console.log(c);

    /***/ })
    /******/ ]);

显而易见，这次 Webpack 将所有模块都放在了一个函数里，直观感受就是——函数声明少了很多，因此而带来的好处有：

1. 文件体积比之前更小。
2. 运行代码时创建的函数作用域也比之前少了，开销也随之变小。

项目中的模块越多，上述的两点提升就会越明显。

## ModuleConcatenationPlugin的原理是什么？

如果看官方文档，文档写了一个复杂的伪算法，感兴趣的可以研究下 [ModuleConcatenationPlugin](https://doc.webpack-china.org/plugins/module-concatenation-plugin/#src/components/Sidebar/Sidebar.jsx)

其实原理很简单：将所有模块的代码按照引用顺序放在一个函数作用域里，然后适当的重命名一些变量以防止变量名冲突。但是为了在 Webpack 中使用这个功能，你的代码必须是用 ES2015 的模块语法写的。

不支持 CommonJS 模块语法的原因是，这种模块语法中的模块是可以动态加载的，例如下面这段代码：

    var directory = './modules/'
    if (Math.random() > 0.1) {
      modules.exports = require(directory + 'a.js')
    } else {
      modules.exports = require(directory + 'b.js')
    }

这种情况下很难分析出模块之间的依赖关系及输出的变量。而 ES2015 的模块语法规定 import 和 export 关键字必须在顶层、模块路径只能用字符串字面量，这种“强制静态化”的做法使代码在编译时就能确定模块的依赖关系，以及输入和输出的变量，所以这种功能实现起来会更加简便。