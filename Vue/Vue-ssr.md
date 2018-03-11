* 什么是SSR（Server Side Render）？将同一个组件渲染为服务器端的 HTML 字符串，然后将字符串直接发送到浏览器，最后将静态标记"混合"为客户端上完全交互的应用程序
* 使用SSR需要注意的地方：
    1. 开发条件所限。浏览器特定的代码，只能在某些生命周期钩子函数(lifecycle hook)中使用；一些外部扩展库(external library)可能需要特殊处理，才能在服务器渲染应用程序中运行。
    1. 涉及构建设置和部署的更多要求。与可以部署在任何静态文件服务器上的完全静态单页面应用程序(SPA)不同，服务器渲染应用程序，需要处于 Node.js server 运行环境。
    1. 更多的服务器端负载。在 Node.js 中渲染完整的应用程序，显然会比仅仅提供静态文件的 server 更加大量占用 CPU 资源(CPU-intensive - CPU 密集)，因此如果你预料在高流量环境(high traffic)下使用，请准备相应的服务器负载，并明智地采用缓存策略
* SSR与预渲染(Prerendering)的区别：如果只是用来改善少数固定页面（例如 /, /about, /contact 等），那么你无需使用 web 服务器实时动态编译 HTML，而是使用预渲染方式，在构建时(build time)简单地生成针对特定路由的静态 HTML 文件(如果你使用 webpack，你可以使用 [prerender-spa-plugin](https://github.com/chrisvfritz/prerender-spa-plugin) 轻松地添加预渲染)。优点是设置预渲染更简单，并可以将你的前端作为一个完全静态的站点。
* 使用SSR代码范例：
    ```jsx
    // 内嵌方式
    const Vue = require('vue')
    const server = require('express')()
    const renderer = require('vue-server-renderer').createRenderer()
    server.get('*', (req, res) => {
        const app = new Vue({
            data: {
                url: req.url
            },
            template: `<div>访问的 URL 是： {{ url }}</div>`
        })
        renderer.renderToString(app, (err, html) => {
            if (err) {
                res.status(500).end('Internal Server Error')
                return
            }
            res.end(`
                <!DOCTYPE html>
                <html lang="en">
                    <head><title>Hello</title></head>
                    <body>${html}</body>
                </html>
            `)
        })
    })
    server.listen(8080)

    // 模板方式
    <!-- index.template.html -->
    <html>
        <head>
            <!-- 使用双花括号(double-mustache)进行 HTML 转义插值(HTML-escaped interpolation) -->
            <title>{{ title }}</title>
            <!-- 使用三花括号(triple-mustache)进行 HTML 不转义插值(non-HTML-escaped interpolation) -->
            {{{ meta }}}
        </head>
        <body>
            <!-- 这里将是应用程序 HTML 标记注入的地方 -->
            <!--vue-ssr-outlet-->
        </body>
    </html>

    const context = {
        title: 'hello',
        meta: `
            <meta ...>
            <meta ...>
        `
    }
    const Vue = require('vue')
    const server = require('express')()
    const renderer = require('vue-server-renderer').createRenderer({
        template: require('fs').readFileSync('./index.template.html', 'utf-8'),
        context
    })
    server.get('*', (req, res) => {
        const app = new Vue({
            data: {
                url: req.url
            },
            template: `<div>访问的 URL 是： {{ url }}</div>`
        })
        renderer.renderToString(app, context, (err, html) => {
            if (err) {
                res.status(500).end('Internal Server Error')
                return
            }
            res.end(html)
        })
    })
    server.listen(8080)
    ```
* 没有动态更新（数据响应）的原因：实际的渲染过程需要确定性，所以在服务器上“预取”数据("pre-fetching" data) - 这意味着在开始渲染时，应用程序就已经解析完成其状态。也就是说，将数据进行响应式的过程在服务器上是多余的，所以默认情况下禁用。禁用响应式数据，还可以避免将「数据」转换为「响应式对象」的性能开销。
* 生命周期钩子函数：由于没有动态更新，所有的生命周期钩子函数中，只有 beforeCreate 和 created 会在服务器端渲染(SSR)过程中被调用。这就是说任何其他生命周期钩子函数中的代码（例如 beforeMount 或 mounted），只会在客户端执行。
    > 注意：
    >1. 应该避免在 beforeCreate 和 created 生命周期中含有全局副作用的代码。例如使用 setInterval 设置 timer。在纯客户端(client-side only)的代码中，我们可以设置一个 timer，然后在 beforeDestroy 或 destroyed 生命周期时将其销毁。但是，由于在 SSR 期间并不会调用销毁钩子函数，所以 timer 将永远保留下来。为了避免这种情况，请将副作用代码移动到 beforeMount 或 mounted 生命周期中。
    >1. 仅浏览器可用的 API（比如：window、document等），应该在非beforeCreate或created生命周期钩子函数中惰性访问(lazily access)它们。否则直接访问的话，在node.js执行过程中会抛出错误
* 对于自定义指令的处理：
    1. 将自定义指令替换成组件
    1. 在创建服务器 renderer 时，使用 directives 选项提供"服务器端版本(server-side version)"
