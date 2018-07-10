* Vue与Vuex结合结构图
![结构图](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/Vue-vuex.png)
* Vuex 和单纯的全局对象有以下两点不同：
    1. Vuex 的状态存储是响应式的。当 Vue 组件从 store 中读取状态的时候，若 store 中的状态发生变化，那么相应的组件也会相应地得到高效更新。
    1. 你不能直接改变 store 中的状态。改变 store 中的状态的唯一途径就是显式地提交 (commit) mutation。这样使得我们可以方便地跟踪每一个状态的变化，从而让我们能够实现一些工具帮助我们更好地了解我们的应用。
* State
    * state最好使用function声明，function每次都能返回一个新的对象，这样避免state与其他对象引用同一个地址
    * 在组件内监听state的改变（watch或computed），是在mounted生命周期函数之后才会触发
    * mapState方法返回的是一个对象，可以接受的参数为字符串数组或对象：
        ```js
        import { mapState } from 'vuex'

        export default {
            // 可以传递字符串数组，等效于：mapState({count: 'count'})
            computed: mapState(['count']),

            // 也可以传递对象
            computed: {
                fullName() {
                    // ...
                },
                // 利用[对象展开运算符`将state与其他computed合并为一个对象
                ...mapState({
                    // 箭头函数可使代码更简练
                    count: state => state.count,

                    // 传字符串参数 'count' 等同于 `state => state.count`
                    countAlias: 'count',

                    // 为了能够使用 `this` 获取局部状态，必须使用常规函数
                    countPlusLocalState (state) {
                        return state.count + this.localCount
                    }
                })
            },
            mounted() {
                // 使用方法
                this.count;
                this.countAlias;
                this.countPlusLoaclState
            }
        }
        ```
        > 注：[ES6对象收缩展开运算符](https://github.com/sebmarkbage/ecmascript-rest-spread)
* Getter
    * 如果有多个组件需要用到相同的一个计算属性，可以把这个计算属性作为getter从组件中抽出来
    * gettter方法接收两个参数：state，getters（getters下的其他 getter，当前getter的兄弟）
        ```js
        getters: {    
            doneTodosCount: (state, getters) => {
                return getters.doneTodos.length
            }
        }
        // getter作为一个计算属性使用
        store.getters.doneTodosCount // -> 1
        ```
    * 通过让 getter 返回一个函数，来实现给 getter 传参。对 store 里的数组进行查询时非常有用。
        ```js
        getters: {            
            getTodoById: (state) => (id) => {
                return state.todos.find(todo => todo.id === id)
            }
        }
        // getter作为方法使用
        store.getters.getTodoById(2) // -> { id: 2, text: '...', done: false }
        ```
    * mapGetters是将 store 中的 getter 映射到局部计算属性
        ```js
        import { mapGetters } from 'vuex'

        export default {
            computed: {
               // 使用对象展开运算符将 getter 混入 computed 对象中
                ...mapGetters([
                    'doneTodosCount',
                    'anotherGetter',
                ])
            },
            computed: mapGetters({
                // 在组件的其他方法中可以使用`this.doneCount`来代替doneTodosCount
                doneCount: 'doneTodosCount'
            })
        }
        ```
* Mutation
    * 接收二个参数：state（必传），paramObject（额外参数，可不传）
    * 在mutation方法中更新state时，因为Vue的监听机制，要注意对state增、删属性操作，具体可以参考[Vue学习笔记](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/Vue.md)中，Vue 不能检测以下变动部分。
    * `mutation是同步函数`，因为异步不能正确捕捉到前一状态和后一状态的快照
    * 通过store.commit('mutationKey')调用
    * mapMutations是将组件中的 methods 映射为 store.commit 调用
        ```js
        import { mapMutations } from 'vuex'

        export default {
            // ...
            methods: {
                ...mapMutations([
                    // 将 `this.increment()` 映射为 `this.$store.commit('increment')`
                    'increment', 
                
                    // `mapMutations` 也支持载荷：将 `this.incrementBy(amount)` 映射为 `this.$store.commit('incrementBy', amount)`
                    'incrementBy' 
                ]),
                ...mapMutations({
                    // 将 `this.add()` 映射为 `this.$store.commit('increment')`
                    add: 'increment' 
                })
            }
        }
        ```
* Action
    * 与mutation的区别：
        1. Action 提交的是 mutation，而不是直接变更状态。
        1. Action 可以包含任意异步操作。
    * action方法接收两个参数：context（与store实例具有相同方法和属性，因为Modules，此对象不是store实例），paramObject（额外参数，可不传）
    * 通过 store.dispatch 方法分发
    * mapActions将组件的 methods 映射为 store.dispatch 调用
        ```js
        import { mapActions } from 'vuex'

        export default {
            methods: {
                ...mapActions([
                    // 将 `this.increment()` 映射为 `this.$store.dispatch('increment')`
                    'increment', 

                    // `mapActions` 也支持载荷：将 `this.incrementBy(amount)` 映射为 `this.$store.dispatch('incrementBy', amount)`
                    'incrementBy'
                ]),
                ...mapActions({
                    // 将 `this.add()` 映射为 `this.$store.dispatch('increment')`
                    add: 'increment' 
                })
            }
        }
        ```
    * 组合Action：如果一个action返回Promise，则store.dispatch仍旧返回Promise
        ```js
        actions: {
            actionA ({ commit }) {
                return new Promise((resolve, reject) => {
                    setTimeout(() => {
                        commit('someMutation')
                        resolve()
                   }, 1000)
                })
            },
            actionB ({ dispatch, commit }) {
                return dispatch('actionA').then(() => {
                    commit('someOtherMutation')
                })
            }
        }
        ```
        > 注：一个 store.dispatch 可以触发多个 action 函数。在这种情况下，只有当所有触发函数完成后，返回的 Promise 才会执行
* Module
    * 将 store 分割成模块（module）。每个模块拥有自己的 state、mutation、action、getter、甚至是嵌套子模块
        ```js
        const moduleA = {
            state: { ... },
            mutations: { ... },
            actions: { ... },
            getters: { ... }
        }

        const moduleB = {
            state: { ... },
            mutations: { ... },
            actions: { ... }
        }

        const store = new Vuex.Store({
            modules: {
                a: moduleA,
                b: moduleB
            }
        })

        store.state.a // -> moduleA 的状态
        store.state.b // -> moduleB 的状态
        ```
    * module内部的getter、mutation、action里state指向的都是当前所在module的state，如果要获取store里所有module的state，在action方法的context中提供了rootState属性，getter、mutation方法的第三个参数作为rootState使用
    * 在 store 创建之后，你可以使用 store.registerModule 方法注册模块。可以使用store.unregisterModule(moduleName) 来动态卸载模块（此方法不能卸载创建 store 时声明的模块）。
        ```js
        // 注册模块 `myModule`
        store.registerModule('myModule', { })
        // 注册嵌套模块 `nested/myModule`
        store.registerModule(['nested', 'myModule'], { })
        ```
* 严格模式
    * `不要在发布环境下启用严格模式！`严格模式会深度监测状态树来检测不合规的状态变更——请确保在发布环境下关闭严格模式，以避免性能损失。
    * 在严格模式下，组件中对state直接修改都会报错，尽量使用计算属性解决
        ```jsx
        <input v-model="message">

        computed: {
            message: {
                get () {
                    return this.$store.state.obj.message
                },
                set (value) {
                    this.$store.commit('updateMessage', value)
                }
            }
        }
        ```
    * 在严格模式下，state只能通过mutation修改，导致如下问题很难解决：
        1. 想改某一个属性值，需要写一个mutation，如果一个对象的属性很多，层次很深，怎么办？难道要写很多mutation？
        1. 动态增删state里对象属性，需要深度clone这个对象，然后重新赋给state同名属性。小对象好说，大对象呢？clone的代价会很大
        1. state里存放的对象里的某个属性被第三方插件（比如：ECharts）修改了，怎么办？