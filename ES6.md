* ES6对象定义声明。例如：
    ```
    var a = 'abc'
    var obj = {
        // 属性名直接写，或者用单引号、双引号括起来都可以"__proto__" or '__proto__'
        __proto__: theProtoObj,
        // 如果属性名与赋值对象名称一样，可以只写一个名字，下面的代码等效于handler: handler
        handler,
        // 方法声明
        toString() {
            // super关键字，父类对象引用
            return "d " + super.toString();
        },
        // 新增加的计算属性，是指定义对象属性的key是动态的
        ['propName_' + abc]: somethingElse,
        // 动态计算属性
        [ "prop_" + (() => 42)() ]: 42,
        // 借助|get|和|set|可以定义访问器。
        // getter 不能接受参数
        get propName() { ... },
        // setter 至少接受一个参数
        set propName(arg) { ... },
        // 只需在标准函数的基础上添加一个“*”，就可以声明一个生成器函数。
        *genMethod(args) { ... }        
    };
    ```
* lambda：箭头函数
    * 如果只是返回一个空属性对象，需要用小括号把大括号括起来
        ```
        // 为与你玩耍的每一个小狗创建一个新的空对象
        var chewToys = puppies.map(puppy => {}); // 这样写会报 Bug！
        var chewToys = puppies.map(puppy => ({}));
        ```
    * 箭头函数并不绑定 this，arguments，super(ES6)，抑或 new.target(ES6)。在箭头函数中这些关键字的作用域，继承自外围作用域（箭头函数上一层的作用域）
* new.target
    * 作用是获取当前 new 的目标函数，如果函数不是被 new 执行的则为 undefined
        ```
        var A = function A() {
            if(!(this instanceof A)) throw 'Constructor A requires "new"';            
        };

        // 然而这依然可以通过 call 或 apply 调用，来规避instanceof的检查
        var a = A.call(Object.create(A.prototype))

        //判断 new.target 是否存在，就可以检查当前函数是不是通过 new 关键字执行的
        var A = function A() {
            if(!new.target) throw 'Constructor A requires "new"';    
        };
        ```
    * class 关键字本身就已经包含的 new 检查的功能，所以 new.target 更大的意义是用于让构造器知道当前到底 new 的是哪个类
        ```
        class A {
            constructor() {
                console.log(new.target.name);
            }
        }

        class B extends A { 
            constructor() { 
                super(); 
            } 
        }

        var a = new A(); // logs "A"
        var b = new B(); // logs "B"
        ```
* "..."后面必须跟数组。用于解析数组里的每一个元素（代替arguments）
    ```
        function f(x, ...y) {
            // y is an Array
            return x * y.length;
        }
        f(3, "hello", true) === 6

        function f(x, y, z) {
            return x + y + z;
        }
        // Pass each elem of array as argument
        f(...[1,2,3]) === 6
    ```
* let和const的作用域是{}范围内，var和Symbol作用域是function内
    ```
        function f() {        
            let x, key = Symbol();
            {
                // this is ok since it's a block scoped name
                const x = "sneaky";
                // error, was just defined with `const` above
                x = "foo";

                const y = 1121312;
            }

            // error, y is not defined
            console.log(y);

            // this is ok since it was declared with `let`
            x = "bar";
            // error, already declared above in this block
            let x = "inner";
        }

        // error, key is not defined
        console.log(key)
    ```
* import 
    * 当你 import *时，导入的其实是一个模块命名空间对象，模块将它的所有属性都导出了
    ```
    import * as cows from 'cows';
    // 使用方法
    cows.methodName()
    ```
* export 
    * 可以放在文件首行，也可以放在末尾，混合的export也可以，只要保证export的名称唯一
        ```
        export {detectCats, Kittydar};
        
        function detectCats(canvas, options) { ... }
        class Kittydar { ... }
        ```
    * 如果在一个module中，在export时使用default关键字，导入时就可以任意定义名称
        ```
        // 导出
        export {myObject as default};
        // 或
        export default myObject

        //导入
        import _ from 'lodash'
        // 或
        import { default as _ } from 'lodash'
        ```
    * `导出的同时可以导入。注意名称一定不要有重复`
        ```
        // world-foods.js - 来自世界各地的好东西
        // 导入"sri-lanka"并将它导出的内容的一部分重新导出
        export {Tea, Cinnamon} from "sri-lanka";
        // 导入"equatorial-guinea"并将它导出的内容的一部分重新导出
        export {Coffee, Cocoa} from "equatorial-guinea";
        // 导入"singapore"并将它导出的内容全部导出
        export * from "singapore";
        ```
* Symbol("description")：
    + Symbol是新增加的类型（可以通过typeof关键词判断），用来生成唯一的key。
    + description被称作描述，只用于调试时输出显示。即使二个有相同描述的Symbol也不相等
    + Symbol被创建后就不可变更，你不能为它设置属性
    + 虽然Symbol和String很类似，但Symbol不能被自动转换为字符串，需要显示调用toString方法
    + 判断一个Symbol键是否在对象中，可以使用if(key in Obj)方式判断。
    + for-in循环只会遍历对象的字符串键，Symbol键直接跳过，Object.keys(obj)和Object.getOwnPropertyNames(obj)也是一样。Object.getOwnPropertySymbols(obj)可以列出对象的Symbol键。另一个新的API：Reflect.ownKeys(obj)，会同时返回字符串键和Symbol键。
    + 有三种获取symbol的方法：
        * 调用Symbol()。正如我们上文中所讨论的，这种方式每次调用都会返回一个新的唯一symbol。
        * 调用Symbol.for(string)。这种方式会访问symbol注册表，其中存储了已经存在的一系列symbol。这种方式与通过Symbol()定义的独立symbol不同，symbol注册表中的symbol是共享的。如果你连续三十次调用Symbol.for("cat")，每次都会返回相同的symbol。注册表非常有用，在多个web页面或同一个web页面的多个模块中经常需要共享一个symbol。
        * 使用标准定义的symbol，例如：Symbol.iterator。标准根据一些特殊用途定义了少许的几个symbol。
* 解构。
    * 先计算再赋值。例如：
        ```
        let [a, b] = [0, 1];
        [a, b] = [b, a+b]
        console.log(a)  //1
        console.log(b)  //1
        ```
    * 解构用于对象、数组和迭代器，如果解构null或undefined会报错，解构系统对象（如：NaN），得到的是undefined
    * 解构的应用场景：import时可以只加载包里想要的对象；函数的形参不必写全（见下面的例子）；函数可以返回一个数组或对象，外层使用解构来接（比如：var [foo, bar] = returnMultipleValues();）；用for of遍历时可以把想要的参数写上（比如：map对象——for( var [key, value] of mapObj)）；
        ```
            // 如果函数的实参是对象，且在函数中使用不到这个实参对象的全部属性，可以定义只用到的属性名
            function g({value: x}) {
                console.log(x);
            }
            g({name: '张三', value: 5})
        ```
* Set
    * new Set(iterable)：从任何可遍历数据中提取元素，可以直接构造出一个新的Set集合。用途：`集合去重`；把数组转化为集合；也可以传递一个生成器，函数会逐个遍历它，并把生成的值收录为一个集合；也可以用来复制一个已有的集合
    * 调用add方法添加已有元素，不会有任何反映，也不报错
    * 调用delete方法删除不存在的元素，不会有任何反映，也不报错
    * Set的数据存储结构专门为包含性检测操作作了优化。
        ```
        // 检查"zythum"是不是一个单词
        arrayOfWords.indexOf("zythum") !== -1 // 慢
        setOfWords.has("zythum") // 快
        ```
    * 不能像数组那样通过索引访问Set集合里的项
    * 遍历 Map
或 Set 对象的顺序就是元素的插入顺序
* WeakMap 和 WeakSet
    * 设计这两种弱集合的原因：
        ```
        if (movingSet.has(element)) {
            smoothAnimations(element);
        }
        movingSet.add(element);
        ```
         Map 和 Set 都为内部的每个键或值保持了强引用，也就是说，如果一个 DOM 元素被移除了，回收机制无法取回它占用的内存，除非 movingSet 中也删除了它。在最理想的情况下，库在善后工作上对使用者都有复杂的要求，所以，这很可能引发内存泄露。
    * WeakSet 的值和 WeakMap 的键必须是对象。
    * WeakSet 和 WeakMap这两个弱集合都不可迭代
* iterator可以使所有对象都可迭代。我个人认为应该是对那些不能用for；for in；for of迭代的对象有用。或者把多个迭代部分都具有的逻辑代码抽出来，使用生成器生成一个新的集合对象，这样可以使代码简练
* Generator生成器
    * Generator生成器函数返回的是一个可迭代的对象
    * 如果在生成器内用yield遍历一个迭代器，可以使用yield*简写
        ```
            function* concat(iter1, iter2) {
                for (var value of iter1) {
                    yield value;
                }
                for (var value of iter2) {
                    yield value;
                }
            }

            // 可以简写成：
            function* concat(iter1, iter2) {
                yield* iter1;
                yield* iter2;
            }
        ```
* Proxy
    * 代理的行为：将代理的所有内部方法转发至目标。简单来说，代理就是为 JavaScript 内部算法提供钩子的全能对象。如果调用proxy.Enumerate()，就会返回 target.Enumerate()。
    ```
        // 创建代理对象，target：目标对象，handler：句柄对象
        var proxy = new Proxy(target, handler);
    ```
    * 新创建的代理会尽可能与目标的行为一致。但它们也不完全相同：proxy !== target。
    * [句柄对象](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Proxy#Methods_of_the_handler_object)可以`覆写任意代理的`<font style="color:red">内部方法</font>。举个例子，你可以定义一个 handler.set()方法来拦截所有给对象属性赋值的行为
    ```
        var target = {};
        var handler = {
            set: function (target, key, value, receiver) {
                throw new Error("请不要为这个对象设置属性。 ");
            }
        };
        var proxy = new Proxy(target, handler);
        // Error: 请不要为这个对象设置属性。
        proxy.name = "angelina";        
    ```
    * 代理的用处：
        * 代理可以帮助你观察或记录对象的访问，当调试代码时助你一臂之力，测试框架也可以用代理来创建模拟对象（mock object）。
        * 代理可以帮助你强化普通对象的能力，例如：惰性属性填充（）
