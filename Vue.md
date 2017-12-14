* 生命周期图示：初始化事件和实例生命周期、数据监听、编译模板、挂载实例到DOM、在数据变化时更新DOM等  
<img width="500" alt="生命周期图示" src="https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/Vue-lifecycle.png" />

* Vue 组件都是 Vue 实例。只有当Vue实例被创建时 data 中存在的属性是响应式的，如果你知道你会在晚些时候需要一个属性，但是一开始它为空或不存在，那么你仅需要设置为非undefined初始值
    ```javascript
    // 我们的数据对象
    var data = { 
        a: 1,
        // 下面这些都可以作为晚些时候需要的属性
        newTodoText: '',
        visitCount: 0,
        hideCompletedTodos: false,
        todos: [],
        error: null
    }

    // 该对象被加入到一个 Vue 实例中
    var vm = new Vue({
    data: data
    })

    // 他们引用相同的对象！
    vm.a === data.a // => true

    // 设置属性也会影响到原始数据
    vm.a = 2
    data.a // => 2

    // ... 反之亦然
    data.a = 3
    vm.a // => 3

    // 添加一个新的属性，那么对 b 的改动将不会触发任何视图的更新
    vm.b = 'hi'
    ```
* 计算属性与方法的区别  
    两种方式的最终结果确实是完全相同的。然而，不同的是`计算属性是基于它们的依赖进行缓存的`。计算属性只有在它的相关依赖发生改变时才会重新求值。这就意味着只要 data（含props和state）中的依赖还没有发生改变，多次访问同一个计算属性会立即返回之前的计算结果，而不必再次执行函数。  
    如果计算属性中没有对当前实例的data（含props和state）有任何依赖，则每当触发重新渲染时，将总会再次执行函数。
        ```
        computed: {
            // 该计算属性将不被缓存，因为Date.now()不是响应式依赖
            now: function () {
                return Date.now()
            }
        }
        ```

* 指令
    * v-once，执行一次性绑定，当数据改变时，插值处的内容不会更新
    * v-html，将绑定的数据作为真正的HTML字符串输出。双大括号只会将数据解释为普通文本，而非 HTML 代码。请只对可信内容使用 HTML 插值，绝不要对用户提供的内容使用插值，否则容易导致[XSS攻击](https://en.wikipedia.org/wiki/Cross-site_scripting)  
        例如：```<p>Using v-html directive: <span v-html="rawHtml"></span></p>```
* 修饰符——"."后面的内容，例如：.prevent