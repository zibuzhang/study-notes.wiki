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