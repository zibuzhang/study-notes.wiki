* 生命周期图示：初始化事件和实例生命周期、数据监听、编译模板、挂载实例到DOM、在数据变化时更新DOM等  
<img width="500" alt="生命周期图示" src="https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/Vue-lifecycle.png" />
    > 注：如果有子组件，create是从外到内，mount是从内到外。在父组件beforeMount之后调用子组件的beforeCreate,created、beforeMount、mounted，然后再调用父组件的mounted

* Vue异步执行DOM更新的原因(如果想立即更新，可以调用Vue.nextTick或在组件中调用this.$nextTick方法)
    1. 只要观察到数据变化，Vue 将开启一个队列，并缓冲在同一事件循环中发生的所有数据改变。如果同一个 watcher 被多次触发，只会被推入到队列中一次。这种在缓冲时去除重复数据对于避免不必要的计算和 DOM 操作上非常重要。然后，在下一个的事件循环“tick”中，Vue 刷新队列并执行实际 (已去重的) 工作。
    1. 如果两个异步请求刷新界面，第二个比第一个返回的快，那么界面会出现第二个被第一个请求返回的内容覆盖的问题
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
* render
    * 可以使用JSX语法编写render函数里的内容
        ```jsx
        import AnchoredHeading from './AnchoredHeading.vue'

        new Vue({
            el: '#demo',
            // h不能替换，将h作为 createElement 的别名是 JSX 所要求的，如果在作用域中没有h或失去作用，在应用中会报错
            render (h) {
                return (
                    <AnchoredHeading level={1}>
                        <span>Hello</span> world!
                    </AnchoredHeading>
                )
            }
        })
        ```
    * createElement 函数参数。第一个必填，第二个和第三个可以提供任意一个（比如：函数提供了两个实参，第一个实参是String，第二个实参是第三个参数），也可以都提供
        * 第一个参数tag：{String | Object | Function} HTML 标签字符串，组件选项对象，返回值类型为 String/Object 的函数
        * 第二个参数data：{Object} 包含模板相关属性的数据对象
            ```js
            {
                // 和`v-bind:class`一样的 API
                'class': {
                    foo: true,
                    bar: false
                },
                // 和`v-bind:style`一样的 API
                style: {
                    color: 'red',
                    fontSize: '14px'
                },
                // 正常的 HTML 特性
                attrs: {
                    id: 'foo'
                },
                // 组件使用v-bind指令绑定的属性
                props: {
                    myProp: 'bar'
                },
                // DOM 属性
                domProps: {
                    innerHTML: 'baz'
                },
                // 事件监听器基于 `on`
                // 所以不再支持如 `v-on:keyup.enter` 修饰器
                // 需要手动匹配 keyCode。
                on: {
                    click: this.clickHandler
                },
                // 仅对于组件，用于监听原生事件，而不是组件内部使用 `vm.$emit` 触发的事件。
                nativeOn: {
                    click: this.nativeClickHandler
                },
                // 自定义指令。注意事项：不能对绑定的旧值设值
                // Vue 会为您持续追踪
                directives: [{
                    name: 'my-custom-directive',
                    value: '2',
                    expression: '1 + 1',
                    arg: 'foo',
                    modifiers: {
                        bar: true
                    }
                }],
                // Scoped slots in the form of
                // { name: props => VNode | Array<VNode> }
                scopedSlots: {
                    default: props => createElement('span', props.text)
                },
                // 如果组件是其他组件的子组件，需为插槽指定名称
                slot: 'name-of-slot',
                // 其他特殊顶层属性
                key: 'myKey',
                ref: 'myRef'
            }
            ```
        * 第三个参数children：{String | Array{String | renderObject} 子节点 (VNodes)，使用字符串来生成“文本节点”或用`createElement()`构建数组的子项(`组件树中的所有子VNodes必须是唯一的，不能有重复`)
            ```js
            {
                props: {
                    level: {
                    type: Number,
                    required: true
                    }
                },
                render: function (createElement) {
                    // create kebabCase id
                    var headingId = getChildrenTextContent(this.$slots.default)
                        .toLowerCase()
                        .replace(/\W+/g, '-')
                        .replace(/(^\-|\-$)/g, '')

                    return createElement(
                        'h' + this.level,
                        [
                            'Hello',
                            createElement('a', {
                                attrs: {
                                    name: headingId,
                                    href: '#' + headingId
                                }
                            }, this.$slots.default)
                        ]
                    )
                }
            }

            // 错误：有重复的 VNodes
            {
                render: function (createElement) {
                    var myParagraphVNode = createElement('p', 'hi')
                    return createElement('div', [myParagraphVNode, myParagraphVNode])
                }
            }
            ```
    * v-if/v-else、v-for、v-model指令，需要使用javascript原生代码自己编写。
        ```js
        render: function (createElement) {
            if (this.items.length) {
                return createElement('ul', this.items.map(function (item) {
                return createElement('li', item.name)
                }))
            } else {
                return createElement('p', 'No items found.')
            }
        }

        render: function (createElement) {
            var self = this
            return createElement('input', {
                domProps: {
                value: self.value
                },
                on: {
                input: function (event) {
                    self.value = event.target.value
                    self.$emit('input', event.target.value)
                }
                }
            })
        }
        ```
    * 事件&按键修饰符
        * .passive、.capture 和 .once事件修饰符, Vue 提供了相应的前缀  

            Modifier(s) | Prefix 
            ----------- | ------
            .passive    | & 
            .capture    | ! 
            .once       | ~ 
            .capture.once or .once.capture | ~! 

            ```js
            // 例如
            on: {
                '!click': this.doThisInCapturingMode,
                '~keyup': this.doThisOnce,
                `~!mouseover`: this.doThisOnceInCapturingMode
            }
            ```
        * 其他的修饰符，可以在事件处理函数中使用事件方法来解决  
        
            Modifier(s)	| Equivalent in Handler
            ----- | -----
            .stop|event.stopPropagation()
            .prevent|event.preventDefault()
            .self|if (event.target !== event.currentTarget) return
            Keys：.enter, .13|if (event.keyCode !== 13) return (change 13 to another key code for other key modifiers)
            Modifiers Keys: .ctrl, .alt, .shift, .meta|if (!event.ctrlKey) return (change ctrlKey to altKey, shiftKey, or metaKey, respectively)
* data属性：对于自定义组件，在定义时，data一定是function。因为每创建一次当前组件，就会实例化（function返回一个新对象）一次，这样保证虽然是从同一个组件实例化的，但每个组件里的data又是独立的。如果不是function，就会出现从同一个组件实例化的多个子组件使用同一个data，一个组件的data属性改变了，所有其他实例化组件都改变的问题
* 计算属性
    * 在生命周期函数中的执行顺序：在created之后，beforeMount之前。如果在watch中监听了计算属性，watch会调用计算属性，执行顺序就变成beforeCreated之后，created之前了。
    * 底层也是监听属性（只监听data、props、state），但对基类属性重新赋予新的对象不响应，比如：基类有一个属性重新赋予一个新的对象，计算属性获取到的仍然是旧的对象，也不能响应基类属性使用数组方法对原有属性数组进行改变
    * 与方法的区别  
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
* watch：
    * 可以直接提供一个监听方法，对某个属性（data属性、计算属性）进行监听
    * 监听的属性可以使用字符串，可以用于解决监听的计算属性中某个链式对象为null或undefined，导致报错的情况。比如：
    ```javascript
    data() {
        return {
            controller: null
        }
    },
    computed: {
        propName: vm => vm.controller.propName
    },
    watch: {
        propName() {} // error: propName is not property of null
        'controller.propName'() {} // success
    }
    ```
    * 设置deep:true进行深度监听（这对监听一个对象的子属性很有用）
    * 如果只是修改对象的属性值（包含数组对象），Vue不再保留旧的对象（即使用深度监听也一样），也就是说当监听的对象发生改变时，在handler里拿到的newValue和oldValue引用的都是newValue的地址空间。如果替换成新的对象，Vue则会提供新旧两个对象。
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
        * 使用v-bind，则赋予的内容会做为javascript表达式执行并计算
            ```html
            <!-- 传递了一个字符串 "1" -->
            <comp some-prop="1"></comp>

            <!-- 传递真正的数值 1-->
            <comp v-bind:some-prop="1"></comp>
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
        * 如果 v-model 表达式的初始值未能匹配`<select>`的任何选项，`<select>`元素将被渲染为“未选中”状态。在 iOS 中，这会使用户无法选择第一个选项。因为这样的情况下，iOS 不会触发 change 事件。因此，可以提供一个值为空的禁用选项，或给v-model绑定的对象提供一个有效的默认值
        * v-model是双向绑定，props里传递的是value，emit提交的是input事件
            ```html
            <input v-model="something">            
            <!-- 这不过是以下示例的语法糖： -->
            <input :value="something" @input="something=$event.target.value">
            <!-- 在自定义组件中，也可以使用v-model -->
            <currency-input v-model="something"></currency-input>
            <!-- 等效于 -->
            <currency-input :value="something" @input="something=$event.target.value"></currency-input>            
            ```
            ```js
            // 可以在子组件设置model来指定props的属性名和emit的事件名（v2.2.0 新增）
            Vue.component('my-checkbox', {
                model: {
                    prop: 'checked',    // 用checked属性代替value属性
                    event: 'change'     // 用change事件代替input事件
                },
                props: {
                    checked: Boolean,
                    // 这样就允许拿 `value` 这个 key 做其它事了
                    value: String
                },
                methods: {
                    byChecked(event) {
                        this.$emit('change', event.target.value);
                    }
                }
            })
            ```
            ```html
            <my-checkbox v-model="foo" value="some value"></my-checkbox>
            <!-- 等效于 -->
            <my-checkbox :checked="foo" @change="val => { foo = val }" value="some value"></my-checkbox>
            ```
* 修饰符——"."后面的内容，例如：.prevent。
    * 使用修饰符时，顺序很重要；相应的代码会以同样的顺序产生。例如，用 @click.prevent.self 会阻止所有的点击，而 @click.self.prevent 只会阻止对元素自身的点击。
    * 事件修复符
        * .stop——停止冒泡
        * .prevent——阻止元素默认行为
        * .capture——内部元素触发的事件先在用此元素处理，然后才交由内部元素自身进行处理
        * .self——只捕获当前元素事件，不考虑内部元素冒泡触发
        * .once——事件将只会触发一次
        * .native——监听原生DOM事件，而不是v-on绑定的事件。例如：
            ```html
            <!-- 监听原生click事件 -->
            <my-component v-on:click.native="doTheThing"></my-component>
            ```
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
    * v-bind指令修饰符
        * .sync——从 2.3.0 起我们重新引入的.sync修饰符只是作为一个编译时的语法糖存在。在1.x中，.sync修饰符是对一个 prop 进行“双向绑定”，当一个子组件改变了一个带 .sync 的 prop 的值时，这个变化也会同步到父组件中所绑定的值。这很方便，但也会导致问题，因为它破坏了单向数据流。由于子组件改变 prop 的代码和普通的状态改动代码毫无区别，当光看子组件的代码时，你完全不知道它何时悄悄地改变了父组件的状态。另外这在 debug 复杂结构的应用时会带来很高的维护成本
            ```html
            <!-- 在 2.3.0以后的版本中，.sync修饰符实际代码效果 -->
            <comp :foo.sync="bar"></comp>
            <!-- 会转换成 -->
            <comp :foo="bar" @update:foo="val => bar = val"></comp>            
            ```
            ```js
            // 当子组件需要更新 foo 的值时，它需要显式地触发update:foo更新事件
            this.$emit('update:foo', newValue)
            ```
* 组件
    * 父子组件通信关系图  
    ![父子组件通信关系图](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/Vue-props-events.png)
    **`注意在 JavaScript 中对象和数组是引用类型，指向同一个内存空间，如果 props 是一个对象或数组，在子组件内部改变它会影响父组件的状态。如果你这么做了，Vue 会在控制台给出警告`**
    * 子组件的components和prop，可以使用 kebab-case (短横线分隔命名)、camelCase (驼峰式命名) 或 PascalCase (单词首字母大写命名)。`在 HTML 模板中（包括子组件名和v-bind的属性名），请使用 kebab-case。对于子组件的emit事件，在父组件的HTML模板中，一定要与子组件emit事件名相同，这点与props不一致。`
        ```jsx
        // 在组件定义中
        template: "
            <kebab-cased-component></kebab-cased-component>
            <camel-cased-component></camel-cased-component>
            <pascal-cased-component></pascal-cased-component>
        ",
        props: ['myMessage'],
        components: {
            // 使用 kebab-case 注册
            "kebab-cased-component": { /* ... */ },
            // 使用 camelCase 注册
            camelCasedComponent: { /* ... */ },
            // 使用 PascalCase 注册
            PascalCasedComponent: { /* ... */ }
        }
        ```
    * 如果你想把一个对象的所有属性作为 props 进行传递，可以使用不带任何参数的 v-bind (即用 v-bind 而不是 v-bind:prop-name)。例如:
        ```js
        <!-- 假设todo对象这样定义 -->
        todo: {
            text: 'Learn Vue',
            isComplete: false
        }
        ```
        ```html
        <todo-item v-bind="todo"></todo-item>

        <!-- 等价于 -->
        <todo-item v-bind:text="todo.text" v-bind:is-complete="todo.isComplete"></todo-item>
        ```
    * 可以对props传递的值进行验证
        ```js
        Vue.component('example', {
            props: {                
                propA: Number,
                // 可能是多种类型
                propB: [String, Number],
                // 必传且是字符串
                propC: {
                    type: String,
                    required: true
                },
                // 数值且有默认值
                propD: {
                    type: Number,
                    default: 100
                },
                // 数组/对象的默认值应当由一个工厂函数返回
                propE: {
                    type: Object,
                    default() {
                        return { message: 'hello' }
                    }
                },
                // 自定义验证函数
                propF: {
                    validator(value) {
                        return value > 10
                    }
                }
            }
        })
        ```
        > 注意：
        >* type支持的值：String、Number、Boolean、Function、Object、Symbol、Array、null（允许任何类型）  
        >* prop 会在组件实例创建之前进行校验，所以在 default 或 validator 函数里，诸如 data、computed 或 methods 等实例属性还无法使用。
    * 父组件传递给子组件的值会覆盖子组件本身设定的值。即例如传递 type="large" 将会覆盖子组件模板中定义的type="date"。但 class 和 style 特性会更聪明一些，这两个特性的值都会做合并 (merge) 操作，而不是覆盖操作
    * 不提供name的solt称为“匿名插槽”，也是子组件的默认插槽，作为找不到匹配的内容片段的备用插槽。如果没有默认插槽，这些找不到匹配的内容片段将被抛弃
        ```html
        <!-- 父组件模板 -->
        <app-layout>
            <h1 slot="header">这里可能是一个页面标题</h1>

            <p>主要内容的一个段落。</p>
            <p>另一个主要段落。</p>

            <p slot="footer">这里有一些联系信息</p>
        </app-layout>
        
        <!-- 子组件模板 -->
        <div class="container">
            <header>
                <slot name="header"></slot>
            </header>
            <main>
                <slot></slot>
            </main>
            <footer>
                <slot name="footer"></slot>
            </footer>
        </div>

        <!-- 渲染结果 -->
        <div class="container">
            <header>
                <h1>这里可能是一个页面标题</h1>
            </header>
            <main>
                <p>主要内容的一个段落。</p>
                <p>另一个主要段落。</p>
            </main>
            <footer>
                <p>这里有一些联系信息</p>
            </footer>
        </div>
        ```
    * 作用域插槽(slot-scope)：使父组件能够拿到子组件绑定在slot元素上的属性。slot-scope="props"中的props跟子组件props选项没关系，scope的值只是一个临时对象（这个对象是子组件的`<slot>`标签属性集合），它可以是任何名称。从v2.5.0开始，slot-scope 能被用在任意元素或组件中而不再局限于`<template>`
    * :is可以使用字符串(组件名）或者对象（Vue实例或Vue配置项）赋值
        ```html
        <component v-bind:is="currentView"></component>
        ```
        ```js
        // 字符串赋值
        var vm = new Vue({
            el: '#example',
            data: {
                currentView: 'home'
            },
            components: {
                home: { /* ... */ },
                posts: { /* ... */ },
                archive: { /* ... */ }
            }
        })

        // 对象赋值
        var Home = {
            template: '<p>Welcome home!</p>'
        }

        var vm = new Vue({
            el: '#example',
            data: {
                currentView: Home
            }
        })
        ```
    * 组件之间循环引用。如果使用Vue.component()方法注册的组件（这种是全局注册），Vue框架会自己解决这个问题，如果使用webpack或browserify模块化管理工具，会报错：Failed to mount component: template or render function not defined. 该错误是因为组件之间循环引用导致管理工具不知道先导入哪个。解决方案是，在其中一个组件中，不直接import，在该组件的beforeCreate 生命周期钩子中才去注册所需要的子组件：
        ```js
        // treeFolder组件中动态注册子组件treeFolderContent
        beforeCreate() {
            this.$options.components.TreeFolderContents = require('./tree-folder-contents.vue')
        }
        ```
* 过渡/动画
    * Vue 在插入、更新或者移除 DOM 时，提供多种不同方式的应用过渡效果。包括以下工具：
        * 在 CSS 过渡和动画中自动应用 class
        * 可以配合使用第三方 CSS 动画库，如 Animate.css
        * 在过渡钩子函数中使用 JavaScript 直接操作 DOM
        * 可以配合使用第三方 JavaScript 动画库，如 Velocity.js
    * 当插入或删除包含在 transition 组件中的元素时，Vue 将会做以下处理：
        1. 自动嗅探目标元素是否应用了 CSS 过渡或动画，如果是，在恰当的时机添加/删除 CSS 类名。
        2. 如果过渡组件提供了 JavaScript 钩子函数，这些钩子函数将在恰当的时机被调用。
        3. 如果没有找到 JavaScript 钩子并且也没有检测到 CSS 过渡/动画，DOM 操作 (插入/删除) 在下一帧中立即执行。(注意：此指浏览器逐帧动画机制，和 Vue 的 nextTick 概念不同)
    * 在进入/离开的过渡中，会有 6 个 class 切换，也可以通过设置transition元素的属性指定class（可以在属性值中设置第三方css动画的class名称）。
        1. v-enter（对应的属性：enter-class）：定义进入过渡的开始状态。在元素被插入时生效，在下一个帧移除。
        2. v-enter-active（对应的属性：enter-active-class）：定义过渡的状态。在元素整个过渡过程中作用，在元素被插入时生效，在 transition/animation 完成之后移除。这个类可以被用来定义过渡的过程时间，延迟和曲线函数。
        3. v-enter-to（对应的属性：enter-to-class）: 2.1.8版及以上 定义进入过渡的结束状态。在元素被插入一帧后生效 (于此同时 v-enter 被删除)，在 transition/animation 完成之后移除。
        4. v-leave（对应的属性：leave-class）: 定义离开过渡的开始状态。在离开过渡被触发时生效，在下一个帧移除。
        5. v-leave-active（对应的属性：leave-active-class）：定义过渡的状态。在元素整个过渡过程中作用，在离开过渡被触发后立即生效，在 transition/animation 完成之后移除。这个类可以被用来定义过渡的过程时间，延迟和曲线函数。
        6. v-leave-to（对应的属性：leave-to-class）: 2.1.8版及以上 定义离开过渡的结束状态。在离开过渡被触发一帧后生效 (于此同时 v-leave 被删除)，在 transition/animation 完成之后移除。  
        ![过渡/动画切换](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/Vue-transition.png)
        > 注意：对于这些在 enter/leave 过渡中切换的类名，v- 是这些类名的前缀。使用transition元素时，增加name属性可以重置前缀，比如：增加name="my-transition"，那么v-enter会被替换为my-transition-enter。
    * transition的钩子函数：
        beforeEnter(el)
        enter(el, done)
        afterEnter(el)
        enterCancelled(el)
        beforeLeave(el)
        leave(el, done)
        afterLeave(el)
        leaveCancelled(el)
        > 注意：
        >* 当只用 JavaScript 过渡的时候， 在 enter 和 leave 中，回调函数 done 是必须的 。否则，它们会被同步调用，过渡会立即完成  
        >* 推荐对于仅使用 JavaScript 过渡的transition元素添加 v-bind:css="false"，Vue 会跳过 CSS 的检测。可以避免过渡过程中 CSS 的影响。
    * 过渡模式
        1. in-out：新元素先进行过渡，完成之后当前元素过渡离开
        1. out-in：当前元素先进行过渡，完成之后新元素过渡进入
        ```html
        <transition name="fade" mode="out-in">
        <!-- ... the buttons ... -->
        </transition>
        ```
    * 列表过渡——`<transition-group>`
        * 不同于`<transition>`，它会以一个真实元素呈现：默认为一个`<span>`。你也可以通过 tag 属性更换为其他元素。
        * 内部元素**总是需要提供唯一的key属性值**（这是由v-for指令决定的）
        * 进入和离开的过渡使用的 CSS 类名与`<transition>`一致
        * 新增加定位过渡class：v-move——在元素的改变定位的过程中应用
        * 列表过渡是Vue 使用了一个叫 FLIP 简单的动画队列，可以使用 transforms 将元素从之前的位置平滑过渡新的位置。
            > 注意：使用 FLIP 过渡的元素不能设置为 display: inline 。作为替代方案，可以设置为 display: inline-block 或者放置于 flex 中
* 混合。当组件和混合对象含有同名选项时，这些选项将以恰当的方式混合。
    1. 同名钩子函数将混合为一个数组，因此都将被调用。另外，混合对象的钩子将在组件自身钩子之前调用 
    ```js
    var mixin = {
        created: function () {
            console.log('混合对象的钩子被调用')
        }
    }

    new Vue({
        mixins: [mixin],
        created: function () {
            console.log('组件钩子被调用')
        }
    })

    // => "混合对象的钩子被调用"
    // => "组件钩子被调用"
    ```
    1. 值为对象的选项，例如 methods, components 和 directives，将被混合为同一个对象。两个对象的属性键名冲突时，取组件对象的键值对
    ```js
    var mixin = {
    methods: {
        foo: function () {
        console.log('foo')
        },
        conflicting: function () {
        console.log('from mixin')
        }
    }
    }

    var vm = new Vue({
    mixins: [mixin],
    methods: {
        bar: function () {
        console.log('bar')
        },
        conflicting: function () {
        console.log('from self')
        }
    }
    })

    vm.foo() // => "foo"
    vm.bar() // => "bar"
    vm.conflicting() // => "from self"
    ```
* 自定义指令
    * 在 Vue2.0 中，代码复用和抽象的主要形式是组件。如果需要对普通 DOM 元素进行底层操作，才会用到自定义指令
    * 自定义指令可以全局注册（Vue.directive()），也可以在组件里局部注册(directives: {})
    * 自定义指令定义对象可以提供如下几个钩子函数 (均为可选)：
        * bind：只调用一次，指令第一次绑定到元素时调用。在这里可以进行一次性的初始化设置。
        * inserted：被绑定元素插入父节点时调用 (仅保证父节点存在，但不一定已被插入文档中)。
        * update：所在组件的 VNode 更新时调用，但是可能发生在其子 VNode 更新之前。指令的值可能发生了改变，也可能没有。但是你可以通过比较更新前后的值来忽略不必要的模板更新。
        * componentUpdated：指令所在组件的 VNode 及其子 VNode 全部更新后调用。
        * unbind：只调用一次，指令与元素解绑时调用。
    * 自定义指令钩子函数的参数：
        * el：指令所绑定的元素，可以用来直接操作 DOM 。
        * binding：一个对象，包含以下属性：
        * name：指令名，不包括 v- 前缀。
        * value：指令的绑定值，例如：v-my-directive="1 + 1" 中，绑定值为 2。
        * oldValue：指令绑定的前一个值，仅在 update 和 componentUpdated 钩子中可用。无论值是否改变都可用。
        * expression：字符串形式的指令表达式。例如 v-my-directive="1 + 1" 中，表达式为 "1 + 1"。
        * arg：传给指令的参数，可选。例如 v-my-directive:foo 中，参数为 "foo"。
        * modifiers：一个包含修饰符的对象。例如：v-my-directive.foo.bar 中，修饰符对象为 { foo: true, bar: true }。
        * vnode：Vue 编译生成的虚拟节点。移步 VNode API 来了解更多详情。
        * oldVnode：上一个虚拟节点，仅在 update 和 componentUpdated 钩子中可用。
        > 注意：除了 el 之外，其它参数都应该是只读的，切勿进行修改。如果需要在钩子之间共享数据，建议通过元素的 dataset 来进行
* 过滤器
    * 过滤器可以用在两个地方：双花括号插值和 v-bind 表达式 (后者从 2.1.0+ 开始支持)
    * 过滤器可以全局注册（Vue.filter()），也可以在组件里局部注册(filters: {})
        ```html
        <!-- 在双花括号中 -->
        <div>{{ message | capitalize }}</div>
        <!-- 在 `v-bind` 中 -->
        <div v-bind:id="rawId | formatId"></div>
        ```
        ```js
        filters: {
            capitalize: function (value) {
                if (!value) return ''
                value = value.toString()
                return value.charAt(0).toUpperCase() + value.slice(1)
            }
        }

        Vue.filter('capitalize', function (value) {
            // capitalize过滤器函数定义
        })
        ```
    * 过滤器可以串联：表达式 message 的值将作为参数传入到filterA函数中。然后继续调用过滤器函数filterB，将 filterA 的结果传递到 filterB 中。
        ```js
        {{ message | filterA | filterB }}
        ```
    * 过滤器是 JavaScript 函数，因此可以接收多个参数。无论传递了几个参数，在函数体中接收的第一个参数永远是表达式值或上一个过滤器返回的值
        ```html
        <!-- filterA函数会接受三个参数：message的值，'arg1'，arg2的值 -->
        <div>{{ message | filterA('arg1', arg2) }}</div>
        ```
* Vue.component和Vue.extend方法的区别：Vue.extend返回的是Vue组件构造器（说白了，extend方法就是将JSON转换成Vue能够识别的组件配置）。Vue.component返回的也是组件构造器（不是Vue实例），该方法用于生成Vue组件类，方法内部会自动调用Vue.extend
    ```js
    var constructor = Vue.extend({ /* ... */ };
    // 全局注册组件，传入一个扩展过的构造器
    Vue.component('my-component', constructor))

    // 全局注册组件，传入一个选项对象 (自动调用 Vue.extend)
    Vue.component('my-component', { /* ... */ })

    // 获取注册的组件 (始终返回构造器)
    var MyComponent = Vue.component('my-component')

    // 这两种方法都是创建Vue实例
    new MyComponent();
    new Vue(MyComponent);
    ```