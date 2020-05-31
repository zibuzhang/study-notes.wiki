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
  history 模式，这种模式充分利用 history.pushState API 来完成 URL 跳转而无须重新加载页面，[而且当切换到新路由是，可以让页面滚动到顶部，或保持原先的位置](https://router.vuejs.org/zh-cn/advanced/scroll-behavior.html)。缺点：需要在服务端增加一个覆盖所有情况的[候选资源](https://router.vuejs.org/zh-cn/essentials/history-mode.html)：如果 URL 匹配不到任何静态资源，则应该返回同一个 index.html 页面，这个页面就是你 app 依赖的页面
* 生命周期钩子函数
    * 完整的导航流程
        1. 导航被触发。
        2. 在失活的组件里调用 beforeRouteLeave 钩子函数。
        3. 调用全局的 beforeEach 钩子函数。
        4. 在重用的组件里调用 beforeRouteUpdate 钩子函数 (2.2+)。
        5. 在路由配置里调用 beforeEnter。
        6. 解析异步路由组件。（比如：import('../components/Main.vue')）
        7. 在被激活的组件里调用 beforeRouteEnter。
        8. 调用全局的 beforeResolve 钩子函数 (2.5+)。
        9. 导航被确认。
        10. 调用全局的 afterEach 钩子。
        11. 触发 DOM 更新（开始调用组件的beforeCreate以及后续的生命周期函数）。
        12. 用创建好的实例调用 beforeRouteEnter 钩子函数中传给 next 的回调函数。
    * 全局
        * beforeEach：当一个导航触发时，全局前置钩子函数按照创建顺序调用。钩子函数是异步解析执行，此时导航在所有钩子函数 resolve 完之前一直处于等待中
            ```js
            const router = new VueRouter({ ... })

            router.beforeEach((to, from, next) => {
                // ...
            })

            /*
             * to: Route: 即将要进入的目标 路由对象
             * from: Route: 当前导航正要离开的路由
             * next: Function: 一定要调用该方法来 resolve 这个钩子（确保要调用 next 方法，否则钩子就不会被 resolved）。执行效果依赖 next 方法的调用参数。
                1. next(): 进行管道中的下一个钩子。如果全部钩子执行完了，则导航的状态就是 confirmed （确认的）。
                2. next(false): 中断当前的导航。如果浏览器的 URL 改变了（可能是用户手动或者浏览器后退按钮），那么 URL 地址会重置到 from 路由对应的地址。
                3. next('/') 或者 next({ path: '/' }): 跳转到一个不同的地址。当前的导航被中断，然后进行一个新的导航。
                4. next(error): (2.4.0+) 如果传入 next 的参数是一个 Error 实例，则导航会被终止且该错误会被传递给 router.onError() 注册过的回调。
             */
            ```
        * beforeResolve（2.5.0+）：在导航被确认之前，同时`在所有组件内钩子函数和异步路由组件被解析之后`，解析钩子函数就会被调用
        * afterEach：导航完后触发。afterEach里面的每个钩子函数没有 next 参数，也就是说，不会改变导航本身
    * 单个路由
        * beforeEnter：等效于beforeEach里面的钩子函数，参数与beforeEach里的子函数一致
            ```js
            const router = new VueRouter({
                routes: [{
                    path: '/foo',
                    component: Foo,
                    beforeEnter: (to, from, next) => {
                        // 参数同beforeEach里的子函数
                    }
                }]
            })
            ```
    * 组件：所有的钩子函数都接受三个参数：to, from, next
        * beforeRouteEnter：在渲染该组件的对应路由被 confirm 前调用，此时组件实例还没被创建，因此`在该函数中，不能获取组件实例this`。
            ```js
            beforeRouteEnter (to, from, next) {
                // 下面语句执行时会报错
                this.$route;

                // 在导航被确认的时候执行回调，并且会把组件实例作为回调方法的参数。
                next(vm => {
                    // 通过 `vm` 访问组件实例
                })
            }
            ```
        * beforeRouteUpdate(2.2.0+)：在url路径改变，且该组件被复用时调用（只是参数改变，配置的路由path没变）。该函数可以访问this。
        * beforeRouteLeave：导航离开该组件的对应路由时调用。该函数可以访问this。这个钩子函数通常用来禁止用户在还未保存修改前突然离开。可以通过 next(false) 来取消导航。如果在钩子函数使用Promise，在使用$router.go方法时，Promise里的callback不会被调用（push和replace没有这个问题）
* 路由与Ajax的结合
    * 导航完成之后获取：先完成导航，然后在接下来的组件生命周期钩子中（推荐用created函数，mounted有点儿晚，不建议在mounted中发送Ajax请求）获取数据。界面会先跳转，然后在数据获取期间显示『加载中』之类的指示。
    * 导航完成之前获取：导航完成前，在路由进入的钩子函数中（路由配置里的beforeEnter或组件里的beforeRouteEnter）获取数据，在数据获取成功后调用 next 执行导航。界面会停留在当前的界面，等待获取数据完成后再跳转，如果服务器返回时间过长，不建议这种方式。
* 当打包构建应用时，如果包很多，导致打包后js文件会变得非常大，影响页面加载。如果想把不同路由对应的组件分割成不同的代码块，然后当路由被访问的时候才加载对应组件，需要使用Vue的异步组件和Webpack的代码分割功能，即：[纯客户端路由懒加载](https://router.vuejs.org/zh-cn/advanced/lazy-loading.html)，[SSR端路由和代码分割](https://ssr.vuejs.org/zh/routing.html)
* Vue-router v3.1.x版本开始，如果使用this.$router对象的push、replace方法（不包含go方法）进行路由跳转，在组件的beforeRouteLeave钩子函数中，因一些业务需要，禁止跳转，如果执行next(false)，会在控制台抛出一个异常：`Uncaught (in promise) false`。官方给的理由是[push、replace返回promise](https://github.com/vuejs/vue-router/issues/2881#issuecomment-520554378)，false的话会返回catch，没有捕获catch导致抛出异常。解决方案：
    + ~~不调用next(false)。即满足要求时才调用next()~~。此方法行不通，如果调用了go(-1)/go(1)，不调用next(false)的话，虽然路由没有跳转，但浏览器的历史信息队列却弹出/推入了一条
    + 使用router-link代替this.$router.push。一定要确保router-link外层的所有节点click事件里没有调用push（例如：elementUI）
    + 在调用后增加promise的catch方法
    + 重写路由的方法，统一增加promise的catch方法
    ```js
    import VueRouter from 'vue-router'

    ['push', 'replace'].forEach(functionName => {
        const originalFunction = VueRouter.prototype[functionName];
        VueRouter.prototype[functionName] = function functionName(location, onResolve, onReject) {
            // 如果提供了正确的resolve，将resolve作为第二个参数传入（router-link元素就是这样做的）
            if (typeof onResolve === 'function') {
                return originalFunction.call(this, location, onResolve);
            }
            // 如果没有提供正确的reject，则赋予一个默认值
            if (typeof onReject !== 'function') {
                onReject = err => err;
            }
            // 增加catch，解决使用this.$router.push/this.$router.replace方法导航失败，控制台报错的问题
            return originalFunction.call(this, location).catch(onReject);
        };
    });
    ```
