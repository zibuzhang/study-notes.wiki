* Number & Math
    * 增加Number.isFinite和Number.isNaN方法。与全局方法 isFinite()和 isNaN()的区别在于，传统方法先调用 Number() 将非数值的值转为数值，再进行判断，而这两个新方法只对数值有效，非数值一律返回false。
        ```js
        isFinite(25) // true
        isFinite("25") // true
        Number.isFinite(25) // true
        Number.isFinite("25") // false

        isNaN(NaN) // true
        isNaN("NaN") // true
        Number.isNaN(NaN) // true
        Number.isNaN("NaN") // false
        ```
    * 增加Number.parseInt()和Number.parseFloat()方法
    * 增加Number.isInteger() 用来判断一个值是否为整数。在 JavaScript 内部，整数和浮点数是同样的储存方法，所以 3 和 3.0 被视为同一个值。
    * 增加Math.trunc 方法，用于去除一个数的小数部分，返回整数部分（不四舍五入）。
        ```js
        Math.trunc(4.1) // 4
        Math.trunc(4.9) // 4
        Math.trunc(-4.1) // -4
        Math.trunc(-4.9) // -4
        ```
    * 增加Math.sign 方法，用来判断一个数到底是正数、负数、还是零。如果参数为正数，返回 +1；参数为负数，返回 -1；参数为 0，返回 0；参数为 NaN，返回 NaN。
* 字符串
    * JavaScript 内部，字符以 UTF-16 的格式储存，每个字符固定为 2 个字节。对于那些需要 4 个字节储存的字符（Unicode 码点大于 0xFFFF 的字符），JavaScript 会认为它们是两个字符
    * 字符串实例的 codePointAt 方法是测试一个字符由两个字节还是由四个字节组成的最简单方法
        ```js
        function is32Bit(c) {
            return c.codePointAt(0) > 0xFFFF;
        }

        is32Bit("𠮷") // true
        is32Bit("a") // false
        ```
    * String.fromCharPoint 方法，用于从码点返回对应字符
        ```js
        // "𠮷"
        String.fromCodePoint(0x20BB7)
        ```
    * 字符串实例的 at 方法，可以识别 Unicode 编号大于 0xFFFF 的字符，返回正确的字符
        ```js
        '𠮷'.charAt(0)
        // '\uD842'。charAt 方法返回的是 UTF-16 编码的第一个字节

        '𠮷'.at(0)
        // '𠮷'
        ```
    * 增加了几个判断指定字符/串是否存在的方法。这三个方法都支持第二个参数，表示开始搜索的位置。
        * includes()：返回布尔值，表示是否找到了参数字符串。
        * startsWith()：返回布尔值，表示参数字符串是否在源字符串的头部。
        * endsWith()：返回布尔值，表示参数字符串是否在源字符串的尾部
    * 增加 repeat(n) 方法，该方法返回一个新字符串，表示将原字符串重复 n 次。    
* 正则表达式
    * u 修饰符
        * 解决“通配符：.”、“量词（如：{1,3}）”、“预定义字符（如：\S）”无法匹配四字节字符的问题
            ```js
            var s = "𠮷";

            /^.$/.test(s) // false
            /^.$/u.test(s) // true

            /a{2}/.test('aa') // true
            /a{2}/u.test('aa') // true
            /𠮷{2}/.test('𠮷𠮷') // false
            /𠮷{2}/u.test('𠮷𠮷') // true

            /^\S$/.test(s) // false
            /^\S$/u.test(s) // true
            ```
        * Unicode字符表示法（\u后面跟大括号）,必须使用u修饰符才能识别
            ```js
            /\u{61}/.test('a') // false
            /\u{61}/u.test('a') // true
            /\u{20BB7}/u.test('𠮷') // true
            ```
    * y 修饰符
        * 它的作用与 g 修饰符类似，也是全局匹配，后一次匹配都从上一次匹配成功的下一个位置开始，不同之处在于，g 修饰符只要剩余位置中存在匹配就可，而 y 修饰符确保匹配必须从剩余的字符的第一个位置开始。
            ```js
            var s = "aaa_aa_a";
            var r1 = /a+/g;
            var r2 = /a+/y;

            r1.exec(s) // ["aaa"]
            r2.exec(s) // ["aaa"]

            r1.exec(s) // ["aa"]
            r2.exec(s) // null  // 因为剩余字符从“_”开始，所以y修饰符无法匹配“a+”

            // 修改一下正则表达式
            var r = /a+_/y;

            r.exec(s) // ["aaa_"]
            r.exec(s) // ["aa_"]
            ```
        * 正则对象多了 sticky 属性，表示是否设置了 y 修饰符。
            ```js
            r.sticky // true
            ```
* Array
    * Array.from：将两类对象转为真正的数组：类似数组的对象（array-like object）和可遍历（iterable）的对象（包括ES6新增的数据结构 Set 和 Map）。  
        第1个参数：要转换的对象  
        第2个参数（可选）：作用类似于数组的 map 方法，用来对每个元素进行处理。
        ```js
        // 将函数的 arguments 对象，转为数组。
        function foo() {
            var args = Array.from( arguments );
        }
        foo( "a", "b", "c" );

        // 任何有 length 属性的对象，都可以通过 Array.from 方法转为数组。
        Array.from({ 0: "a", 1: "b", 2: "c", length: 3 });
        // [ "a", "b" , "c" ]
        ```
    * Array.of：将一组值，转换为数组。是弥补数组构造函数 Array() 的不足。因为参数个数不少于 2 个，Array() 才会返回由参数组成的新数组
        ```js
        Array() // []
        Array(3) // [undefined, undefined, undefined]
        Array(3,11,8) // [3, 11, 8]
        ```
    * 数组实例的 find() 和 findIndex()：找出第一个符合条件的数组成员或该成员所在的索引。  
        第一个参数：是一个回调函数（回调函数接受三个参数，依次为当前的值、当前的位置和原数组），所有数组成员依次执行该回调函数，直到找出第一个返回值为 true 的成员，然后返回该成员。如果没有符合条件的成员，则返回 undefined  
        第二个参数（可选）：用来绑定回调函数的 this 对象
    * 数组实例的 fill()：使用给定值，填充一个数组。此方法用于数组的初始化非常方便。数组中已有的元素，会被全部抹去  
        第一个参数：要填充的内容  
        第二个和第三个参数（可选）：用于指定填充的起始位置和结束位置。
        ```js
        ['a', 'b', 'c'].fill(7)
        // [7, 7, 7]

        new Array(3).fill(7)
        // [7, 7, 7]

        ['a', 'b', 'c'].fill(7, 1, 2)
        // ['a', 7, 'c']
        ```
    * 数组实例的 entries()，keys() 和 values()： 用于遍历数组。它们都返回一个遍历器：keys() 是对键名（索引）的遍历、values() 是对键值（数组项）的遍历，entries() 是对键值对（索引，数组项）的遍历
* Object
    * Object.is()：用来比较两个值是否严格相等。它与严格比较运算符（===）的行为基本一致，不同之处只有两个：一是 +0 不等于 -0，二是 NaN 等于自身
        ```js
        +0 === -0 //true
        NaN === NaN // false

        Object.is(+0, -0) // false
        Object.is(NaN, NaN) // true
        ```
    * Object.assign 方法用来将源对象（source）的所有可枚举属性，复制到目标对象（target）  
        第一个参数是目标对象，从第二个参数开始都是源对象。只要有一个参数不是对象，就会抛出 TypeError 错误。
        * 为对象添加属性和方法
            ```js
            class Point {
                constructor(x, y) {
                    Object.assign(this, {x, y});
                }
            }

            Object.assign(SomeClass.prototype, {
                someMethod(arg1, arg2) {
                    ···
                },
                anotherMethod() {
                    ···
                }
            });

            // 等同于下面的写法
            SomeClass.prototype.someMethod = function (arg1, arg2) {
                ···
            };
            SomeClass.prototype.anotherMethod = function () {
                ···
            };
            ```
        * 克隆对象。不过，只能克隆原始对象自身的值，不能克隆它继承的值，或者嵌套对象（数组里嵌套对象）
            ```js
            // 如果希望clone时，保持原有继承链，可以使用如下方法
            function clone(origin) {
                let originProto = Object.getPrototypeOf(origin);
                return Object.assign(Object.create(originProto), origin);
            }
            ```
        * 合并多个对象
            ```js
            const merge = (...sources) => Object.assign({}, ...sources);
            ```
        * 为属性指定默认值
            ```js
            const DEFAULTS = {
                logLevel: 0,
                outputFormat: 'html'
            };

            function processContent(options) {
                let options = Object.assign({}, DEFAULTS, options);
            }
            ```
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
* 解构
    * 先计算再赋值。例如：
        ```
        let [a, b] = [0, 1];
        [a, b] = [b, a+b]
        console.log(a)  //1
        console.log(b)  //1
        ```
    * 如果解构不成功，变量的值就等于 undefined。
        ```js
        // 以下几种情况都属于解构不成功，foo 的值都会等于 undefined
        var [foo] = [];
        var [foo] = 1;
        var [foo] = false;
        var [foo] = NaN;
        var [bar, foo] = [1];        
        ```
    * 如果对 undefined 或 null 进行解构，会报错
        ```js
        // 报错
        let [foo] = undefined;
        let [foo] = null;
        ```
    * 解构不仅可以用于数组，还可以用于对象。两者的区别：数组的元素是按次序排列的，变量的取值由它的位置决定；而对象的属性没有次序，变量必须与属性同名，才能取到正确的值。
        ```js
        let [x, y] = [1, 2, 3];
        x // 1
        y // 2

        let [a, [b], d] = [1, [2, 3], 4];
        a // 1
        b // 2
        d // 4

        var { bar, foo } = { foo: "aaa", bar: "bbb" };
        foo // "aaa"
        bar // "bbb"

        var { baz } = { foo: "aaa", bar: "bbb" };
        baz // undefined
        ```
    * 如果解构用于对象，且变量名与属性名不同，如果想赋值成功，需要做如下修改：
        ```js
        var { bar: baz } = { foo: "aaa", bar: "bbb" };
        baz // "bbb"
        ```
    * 对象的解构赋值，可以很方便地将现有对象的方法，赋值到某个变量。比如：
        ```js
        // 将 Math 对象的对数、正弦、余弦三个方法，赋值到对应的变量上，使用起来就会方便很多
        let { log, sin, cos } = Math;
        ```
    * 字符串的解构
        ```js
        const [a, b, c, d, e] = 'hello';
        a // "h"
        b // "e"
        c // "l"
        d // "l"
        e // "o"

        // 类似数组的对象都有一个 length 属性，因此还可以对这个属性解构赋值
        let {length : len} = 'hello';
        len // 5
        ```
    * 解构赋值用途
        * 交换变量的值
            ```js
            [x, y] = [y, x];
            ```
        * 接收函数返回的多个值
            ```js
            // 返回一个数组
            function example() {
                return [1, 2, 3];
            }
            var [a, b, c] = example();

            // 返回一个对象
            function example() {
                return {
                    foo: 1,
                    bar: 2
                };
            }
            var { foo, bar } = example();
            ```
        * 将一组函数参数与变量名对应起来
            ```js
            // 参数是一组有次序的值
            function f([x, y, z]) { ... }
            f([1, 2, 3])

            // 参数是一组无次序的值
            function f({x, y, z}) { ... }
            f({x:1, y:2, z:3})
            ```
        * 提取 JSON 数据
            ```js
            var jsonData = {
                id: 42,
                status: "OK",
                data: [867, 5309]
            }

            let { id, status, data: number } = jsonData;

            console.log(id, status, number)
            // 42, OK, [867, 5309]
            ```
        * 利用解构+默认值，解决函数体中对参数是否为空的判断
            ```js
            jQuery.ajax = function (url, {
                async = true,
                beforeSend = function () {},
                cache = true,
                complete = function () {},
                crossDomain = false,
                global = true,
                // ... more config
            }) {
                // 避免了在函数体内部再写var async = arguments[1].async || true;这样的语句
            };
            ```
        * for of遍历时可以获取键值对对象的键或值
            ```js
            // 获取键值对
            for (let [key, value] of map) {
                console.log(key + " is " + value);
            }
            // 获取键名
            for (let [key] of map) {
                // ...
            }

            // 获取键值
            for (let [,value] of map) {
                // ...
            }
            ```
        * 导入模块中部分内容
            ```js
            import { mapGetters, mapActions} from vuex
            ```
* 默认值
    * 默认值只适用于解构赋值和定义函数的形参
    * 默认值只有实际的值是undefined才起作用，null是作为有效值使用
        ```js
        var [x = 1] = [undefined];
        x // 1

        var [x = 1] = [null];
        x // null

        function f({ a, b = 0 } = { a: "1" }): void {
            console.log(a, b);
        }
        f({ a: "yes" }); // 输出：yes 0
        f(); // 输出：1 0, 不传递参数，函数f的参数默认值是{a: "1"}，参数默认值未提供b属性，b使用参数默认值0
        f({}); // error，解构失败，函数f参数要求a属性
        ```
* Rest & Spread（...运算符）
    * Spread展开类的话，只得到了一个空对象，如果展开类实例化后的对象，只能展开属性，方法获取不到
        ```js
        class C {
            constructor(){
                this.p1 = 1;
            }

            p2() {}
        }
        let b;
        b = { ...C } // b={}

        let c = new C();
        b = { ...c };
        b.p1; // 1
        b.p2(); // error
        ```
    * "..."后面必须跟数组。用于解析数组里的每一个元素（代替arguments）
        ```js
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
    * “...”出现在赋值语句“=”的左边，“=”右侧则提供多个元素。反之，“...”出现在赋值语句“=”的右边，“=”左侧则提供多个元素
        ```js
        let [head, ...tail] = [1, 2, 3, 4];
        head // 1
        tail // [2, 3, 4]

        let [a, , c] = ...tail;
        a // 2
        c // 4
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
    * 当你 import * 时，导入的其实是一个模块命名空间对象，模块将它的所有属性都导出了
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
* Set
    * 与数组的区别：Set对象存储的每个值都是唯一的，而普通数组的任意值可以重复。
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
* Map
    * 与Object对象的区别：
        + Object对象有原型链，也就是说他有默认的propertype在对象上面，除非使用Object.create(null)创建一个没有原型的对象；
        + Object对象只能用String或Symbol作为key值，但Map对象key值可以是任何类型(String，Number，Boolean，Object，Function，undefined，NaN，null，Map，Set，Symbol); 
        + Map对象可以通过size属性获取到Map的长度，要获取Object的长度，可以用Object.keys(obj)+Object.getOwnPropertySymbols(obj)两个方法得到的数组length相加，或者使用Reflect.ownKeys(obj)方法得到数组的length；
        + Map对象实例中数据的排序是根据用户push的顺序进行排序的，而Object实例中key,value的顺序按照先排数字开头的key值，然后是字符串开头的key值)；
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