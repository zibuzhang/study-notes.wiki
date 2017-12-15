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
* template模板
    * 在template模板中，`<template>`元素作为不可见的包裹元素，可以通过v-for重复渲染元素，或用v-if来显示/隐藏`<template>`元素里的内容
        ```html
        <template v-if="ok">
            <h1>Title</h1>
            <p>Paragraph 1</p>
            <p>Paragraph 2</p>
        </template>
        ```
    * 自定义组件使用限制：像`<ul>、<ol>、<table>、<select>`这样的元素里允许包含的元素有限制，而另一些像`<li>、<tr>、<option>`这样的元素只能出现在某些特定元素的内部。  
    注意：如果使用来自以下来源之一的字符串模板，则没有这些限制：  
        * `<script type="text/x-template">`
        * JavaScript 内联模板字符串（JSX）
        * .vue 组件
        ```html
        <!-- 自定义组件 <my-row> 会被当作无效的内容，因此会导致错误的渲染结果 -->
        <table>
            <my-row>...</my-row>
        </table>

        <!-- 变通的方案 -->
        <table>
            <tr is="my-row"></tr>
        </table>
        ```
* data属性：对于自定义组件，在定义时，data一定是function。因为每创建一次当前组件，就会实例化（function返回一个新对象）一次，这样保证虽然是从同一个组件实例化的，但每个组件里的data又是独立的。如果不是function，就会出现从同一个组件实例化的多个子组件使用同一个data，一个组件的data属性改变了，所有其他实例化组件都改变的问题
* 计算属性与方法的区别  
    两种方式的最终结果确实是完全相同的。然而，不同的是`计算属性是基于它们的依赖进行缓存的`。计算属性只有在它的相关依赖发生改变时才会重新求值。这就意味着只要 data（含props和state）中的依赖还没有发生改变，多次访问同一个计算属性会立即返回之前的计算结果，而不必再次执行函数。  
    如果计算属性中没有对当前实例的data（含props和state）有任何依赖，则每当触发重新渲染时，将总会再次执行函数。  
    ```javascript
    computed: {
        // 该计算属性将不被缓存，因为Date.now()不是响应式依赖
        now() {
            return Date.now()
        }
    }
    ```
* Vue 不能检测以下变动
    * 数组
        1. 当你利用索引直接设置一个项时，例如：vm.items[indexOfItem] = newValue  
        解决方案：
            ```javascript
            // 方法一
            Vue.set(vm.items, indexOfItem, newValue)
            // 方法二
            vm.items.splice(indexOfItem, 1, newValue)
            ```
        1. 当你修改数组的长度时，例如：vm.items.length = newLength  
        解决方案：
            ```javascript
            vm.items.splice(newLength)
            ```
    * Vue 不能检测对象属性的添加或删除。也就是说，对于已经创建的Vue实例，Vue 不能直接动态添加/删除根级别的响应式属性
        ```javascript
        var vm = new Vue({
            data: {
                a: 1,
                userProfile: {
                    name: '张三'
                }
            }
        })

        // `vm.a` 现在是响应式的，`vm.b` 不是响应式的        
        vm.b = 2

        //如果想动态添加属性，可以通过Vue.set或this.$set方法
        Vue.set(vm.userProfile, 'age', 27)
        vm.$set(vm.userProfile, 'age', 27)
        //也可以给userProfile赋一个新的对象
        vm.userProfile = Object.assign({}, vm.userProfile, {
            age: 27,
            favoriteColor: 'Vue Green'
        })
        ```
* 指令
    * v-once，执行一次性绑定，当数据改变时，插值处的内容不会更新
    * v-html，将绑定的数据作为真正的HTML字符串输出。双大括号只会将数据解释为普通文本，而非 HTML 代码。请只对可信内容使用 HTML 插值，绝不要对用户提供的内容使用插值，否则容易导致[XSS攻击](https://en.wikipedia.org/wiki/Cross-site_scripting)  
        例如：```<p>Using v-html directive: <span v-html="rawHtml"></span></p>```
    * v-bind
        * :class可以使用对象或数组赋值，对象的value是boolean，数组里的项是string。如果赋值在子组件上，子组件在展示的时候直接应用。例如：
        ```javascript
        // 会被渲染成：<p class="foo bar baz boo">Hi</p>
        <my-component class="baz boo"></my-component>
        // isActive为true时，会被渲染成：<p class="foo bar active">Hi</p>
        <my-component v-bind:class="{ active: isActive }"></my-component>
        ```
    * v-show，不能用于 `<template>` 元素，下一个元素的 v-else 指令也不会识别
    * v-else，必须紧跟在带 v-if 或者 v-else-if 的元素的后面，否则它将不会被识别。同样 v-else-if 也必须紧跟在带 v-if 或者 v-else-if 的元素之后。    
    * key，表示两个元素是完全独立的，不要复用它们。因为Vue 会尽可能高效地渲染元素，通常会复用已有元素而不是从头开始渲染，所以会出现界面上某些元素属性的值一样的问题。例如：
    ```html
    <!-- 切换 loginType 将不会清除用户已经输入的内容。因为两个模板使用了相同的元素，<input> 不会被替换掉——仅仅是替换了它的 placeholder -->
    <template v-if="loginType === 'username'">
        <label>Username</label>
        <input placeholder="Enter your username">
    </template>
    <template v-else>
        <label>Email</label>
        <input placeholder="Enter your email address">
    </template>

    <!-- 增加key指令后，<input>不再被复用(因为key的值不一样)，<label> 元素仍然会被复用（label里面的展示内容会变），因为它们没有添加 key 属性。 -->
    <template v-if="loginType === 'username'">
        <label>Username</label>
        <input placeholder="Enter your username" key="username-input">
    </template>
    <template v-else>
        <label>Email</label>
        <input placeholder="Enter your email address" key="email-input">
    </template>
    ```
    * v-for
        * 当 v-if 与 v-for 一起使用时，v-for 具有比 v-if 更高的优先级。如果你的目的是有条件地跳过循环的执行，那么可以将 v-if 置于外层元素或`<template>`元素上
        * 建议尽可能在使用 v-for 时提供 :key，除非遍历输出的 DOM 内容非常简单，或者是刻意依赖默认行为以获取性能上的提升。
    * v-model
        * 对于需要使用输入法 (如中文、日文、韩文等) 时，v-model 不会在输入法组合文字过程中得到更新。如果你也想处理这个过程，请使用 input 事件。
        * 多个复选框作为一组时，v-model绑定到同一个数组即可
        * 如果 v-model 表达式的初始值未能匹配`<select>`的任何选项，`<select>`元素将被渲染为“未选中”状态。在 iOS 中，这会使用户无法选择第一个选项。因为这样的情况下，iOS 不会触发 change 事件。因此，可以提供一个值为空的禁用选项，或给v-model绑定的对象提供一个默认值
* 修饰符——"."后面的内容，例如：.prevent。
    * 使用修饰符时，顺序很重要；相应的代码会以同样的顺序产生。例如，用 @click.prevent.self 会阻止所有的点击，而 @click.self.prevent 只会阻止对元素自身的点击。
    * 事件修复符
        * .stop——停止冒泡
        * .prevent——阻止元素默认行为
        * .capture——内部元素触发的事件先在用此元素处理，然后才交由内部元素自身进行处理
        * .self——只捕获当前元素事件，不考虑内部元素冒泡触发
        * .once——事件将只会触发一次
    * 按键修饰符
        * .enter
        * .tab
        * .delete (捕获“删除”和“退格”键)
        * .esc
        * .space
        * .up
        * .down
        * .left
        * .right
        * .ctrl
        * .alt
        * .shift
        * .meta——在 Mac 系统键盘上，meta 对应 command 键 (⌘)。在 Windows 系统键盘 meta 对应 Windows 徽标键 (⊞)
        * .exact——只允许使用出现的系统修饰符对应的按键来触发事件
            ```html
            <!-- 即使 Alt 或 Shift 与 ctrl 被一同按下，然后点击时也会触发 -->
            <button @click.ctrl="onClick">A</button>

            <!-- 有且只有 Ctrl 被按下的时候才触发 -->
            <button @click.ctrl.exact="onCtrlClick">A</button>

            <!-- 没有任何系统修饰符被按下的时候才触发 -->
            <button @click.exact="onClick">A</button>
            ```
        * .left——鼠标左键
        * .right——鼠标右键
        * .middle——鼠标中键
    * v-model指令修饰符
        * .lazy
        * .number——将用户的输入值转为数值类型。尤其是即使 type="number" 时，`<input>`元素的值也总会返回字符串
        * .trim——过滤用户输入的首尾空白字符
* 组件
    * 父子组件通信关系图
    ![父子组件通信关系图](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/Vue-props-events.png)