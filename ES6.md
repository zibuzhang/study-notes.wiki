* 箭头函数并不绑定 this，arguments，super(ES6)，抑或 new.target(ES6)。在箭头函数中这些关键字的作用域，是箭头函数上一层的作用域
* 新增加的计算属性，是指定义对象属性的key是动态的。例如：
    ```
    var a = 'abc'
    var obj = {
        // Sets the prototype. "__proto__" or '__proto__' would also work.
        __proto__: theProtoObj,
        // Computed Property
        ['propName_' + abc]: somethingElse,
        // Shorthand for ‘handler: handler’
        handler,
        // Methods
        toString() {
        // Super calls
        return "d " + super.toString();
        },
        // Computed (dynamic) property names
        [ "prop_" + (() => 42)() ]: 42
    };
    ```
* 如果函数的实参是对象，且在函数中使用不到这个实参对象的全部属性，可以定义只用到的属性名。例如：
    ```
    function g({value: x}) {
        console.log(x);
    }
    g({name: '张三', value: 5})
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