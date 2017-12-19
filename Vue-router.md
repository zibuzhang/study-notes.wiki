* 如果使用动态路由（例如：/user/:userName），只是路由参数发生改变，组件实例会被复用，因为两个路由都渲染同一个组件，比起销毁再创建，复用则显得更加高效。不过，这也意味着组件的生命周期钩子不会再次被调用。也就是说，复用组件时，想对路由参数的变化作出响应，可以通过watch或beforeRouteUpdate钩子函数（2.2版本提供）实现
    ```js
    {
        template: '...',
        // 方法1
        watch: {
            '$route' (to, from) {
                // 对路由变化作出响应...
            }
        },
        // 方法2
        beforeRouteUpdate (to, from, next) {
            // 对路由变化作出响应...
            // 不要忘记调用next()
        }
    }
    ```
* vue-router 使用[path-to-regexp](https://github.com/pillarjs/path-to-regexp)作为路径匹配引擎，所以支持很多高级的匹配模式，例如：
    ```js
    new VueRouter({
        mode: 'history',
        base: __dirname,
        routes: [
            { path: '/' },
            // params are denoted with a colon ":"
            { path: '/params/:foo/:bar' },
            // a param can be made optional by adding "?"
            { path: '/optional-params/:foo?' },
            // a param can be followed by a regex pattern in parens
            // this route will only be matched if :id is all numbers
            { path: '/params-with-regex/:id(\\d+)' },
            // asterisk can match anything
            { path: '/asterisk/*' },
            // make part of th path optional by wrapping with parens and add "?"
            { path: '/optional-group/(foo/)?bar' }
        ]
    })
    ```
* 路由匹配优先级：同一个路径可以匹配多个路由，此时，匹配的优先级就按照路由的定义顺序：谁先定义的，谁的优先级就最高。
* 路由定义中，可以`设置path为''`（0.7.x版本为path:'*'），匹配路由配置表中没有找到合适路径的所有子路由
* this.$router.push/replace方法的第一个参数是对象，在该对象中如果同时提供了path和params，params会被忽略（同样的规则也适用于template中router-link元素的to属性）。如果想使用动态路由，需要提供路由的name或手写完整的带有参数的path：
    ```js
    router.push({ name: 'user', params: { userId }}) // -> /user/123
    router.push({ path: `/user/${userId}` }) // -> /user/123
    // 这里的 params 不生效
    router.push({ path: '/user', params: { userId }}) // -> /user
    ```
* 命名视图：可以在界面中拥有多个单独命名的视图（`<router-view name="">`），如果 router-view 没有设置名字，那么默认为 default。`一个视图使用一个组件渲染`，因此对于同个路由，多个视图就需要多个组件。使用 components 进行配置
    ```html
    <router-view class="view one"></router-view>
    <router-view class="view two" name="a"></router-view>
    <router-view class="view three" name="b"></router-view>
    ```
    ```js
    {
        routes: [
            {
                path: '/',
                components: {
                    default: Foo,
                    a: Bar,
                    b: Baz
                }
            }
        ]
    }
    ```
* 重定向与别名的区别：重定向的意思是，当用户访问/a时，URL 将会被替换成/b，然后匹配路由为/b。/a 的别名是 /b，意味着，当用户访问 /b 时，URL 会保持为 /b，但是路由匹配则为 /a，就像用户访问 /a 一样。
* props配置项的作用：在组件中使用this.$route会使之与其对应路由形成高度耦合，从而使组件只能在某些特定的url上使用，限制了其灵活性，可以使用props将组件和路由解耦。
    ```js
    // 使用this.$route获取路由参数
    const User = {
        template: '<div>User {{ $route.params.id }}</div>'
    }
    const router = new VueRouter({
        routes: [
            { path: '/user/:id', component: User }
        ]
    })

    // 使用props配置项
    const User = {
        props: ['id'],
        template: '<div>User {{ id }}</div>'
    }
    const router = new VueRouter({
        routes: [
            // 只有一个<router-view>时，props的值类型为Boolean、Object、Function
            // No props, no nothing
            { path: '/', component: Hello },
            // Pass route.params to props
            { path: '/hello/:name', component: Hello, props: true }, 
            // static values
            { path: '/static', component: Hello, props: { name: 'world' }}, 
            // custom logic for mapping between route and props
            { path: '/dynamic/:years', component: Hello, props: (route) => ({ query: route.query.q }) }, ,

            // 对于包含命名视图的路由，你必须分别为每个命名视图添加props选项
            {
                path: '/user/:id',
                components: { default: User, sidebar: Sidebar },
                props: { default: true, sidebar: false }
            }
        ]
    })
    ```
* hash模式（默认）使用URL的hash来模拟一个完整的URL，缺点：地址栏不好看。  
  history 模式，这种模式充分利用 history.pushState API 来完成 URL 跳转而无须重新加载页面，缺点：需要在服务端增加一个覆盖所有情况的[候选资源](https://router.vuejs.org/zh-cn/essentials/history-mode.html)：如果 URL 匹配不到任何静态资源，则应该返回同一个 index.html 页面，这个页面就是你 app 依赖的页面
