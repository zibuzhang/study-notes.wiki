### 发布路径
1. output配置项释疑：
    ```js
    output: {
        path: '../dist',         // 将打包后的文件放到哪个个目录
        filename: '[name].js',  // 最终生成的文件
        publicPath: '/website/' // 服务器的完成路径（含虚拟目录）
    }
    ```

### 检测打包后JS文件构成
1. package.json中增加webpack-bundle-analyzer包，并运行npm install进行安装
1. 在webpack配置中，增加如下代码：
    ```js
    const BundleAnalyzerPlugin = require('webpack-bundle-analyzer');

    // 往webpack的config增加一个plugin 
    webpack.config = {
        plugins: [
            new BundleAnalyzerPlugin.BundleAnalyzerPlugin()
        ]
    }

    // 也可以用js脚本来实现，下面的代码实现的是：如果是生产环境，则进行打包分析
    if (process.env.NODE_ENV === 'production') {
        const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin
        webpackConfig.plugins.push(new BundleAnalyzerPlugin())
    }
    ```
> 注：打包分析插件会占用8888端口，运行前请确保本机的8888端口未被占用

### 压缩打包文件
1. 直接引用压缩后的min文件
    * 在生产环境的webpack配置文件中，给resolve配置项增加alias，alias指向min文件。`一定要在别名后增加$，否则报引用错误`
    ```js
    resolve: {
        alias: {
            'core-js$': 'core-js/client/core.min.js',
            'moment$': 'moment/min/moment.min.js',
            'vue$': 'vue/dist/vue.min.js',
            'vuex$': 'vuex/dist/vuex.min.js',
            'vue-router$': 'vue-router/dist/vue-router.min.js'
        }
    }
    ```
    * 在html文件中使用script标签引用min文件，然后在webpack配置中，用externals属性标识一下
1. 压缩成gzip格式（服务器端一定要支持静态压缩）
    * package.json中增加compression-webpack-plugin包，并运行npm install进行安装
    * 往webpack配置的plugins里增加一个plugin
    ```js
    const CompressionWebpackPlugin = require('compression-webpack-plugin')

    webpackConfig.plugins.push(
        new CompressionWebpackPlugin({
        asset: '[path].gz[query]',
        algorithm: 'gzip',
        test: new RegExp(
            '\\.(' +
            ['js', 'css'].join('|') +
            ')$'
        ),
        threshold: 10240,
        minRatio: 0.8
        })
    )
    ```