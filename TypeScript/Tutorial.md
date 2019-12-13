## 类型定义

-   支持的类型

    -   boolean
    -   number
        1. 数值类型与 javascript 一致，都是浮点类型数值
        1. 数值类型的值可以是二进制、八进制、十进制、十六进制
            ```typescript
            let decimal: number = 6;
            let binary: number = 0b1010;
            let octal: number = 0o744;
            let hex: number = 0xf00d;
            ```
    -   string
        1. `string不是number的子类，这两种类型没有继承关系`，编译器会自动将 number 转换成 string，也可以通过类型强制转换
        1. 支持单引号或双引号
        1. 支持模板字符串(“`”作为开始和结束)
            ```typescript
            let fullName: string = `Bob Bobbington`;
            let age: number = 37;
            let sentence: string = `Hello, my name is ${fullName}.I'll be ${age + 1} years old next month.`;
            ```
    -   Array
        1. 纯数组声明方式，以下两种方式皆可
            ```typescript
            let list: number[] = [1, 2, 3];
            let list: Array<number> = [1, 2, 3];
            ```
        1. 混合类型，也叫 Tuple 类型（固定元素数量，但数组中类型不统一），使用时要注意类型匹配，且不能超出索引范围
            ```typescript
            let x: [string, number];
            x = ['hello', 10]; // OK
            x = [10, 'hello']; // Error
            console.log(x[0].substring(1)); // OK
            console.log(x[1].substring(1)); // Error, 'number'不存在'substring'方法
            x[3] = 'world'; // Error, 索引3 并不在于类型'[string, number]'中.
            ```
    -   Enum
        1. 枚举值默认从 0 开始，可以手动设置任意一个值
            ```typescript
            enum Color1 {
                Red,
                Green,
                Blue
            } // Green的值是1，Blue的值是2
            enum Color2 {
                Red = 1,
                Green,
                Blue
            } // Green的值是2，Blue的值是3
            enum Color3 {
                Red = 1,
                Green = 2,
                Blue = 4
            }
            ```
        1. 使用枚举的方法
            ```typescript
            enum Color {
                Red,
                Green,
                Blue
            }
            let c: Color = Color.Green;
            let colorName: string = Color[2]; // colorName值是Blue
            ```
    -   Object
    -   Any
        1. 有时候我们当我们开发应用程序的时候并不知道变量的类型（例如：用户输入的内容或第三方库），这是就需要忽略编译检测，使用动态执行检测
        1. 与 Object 不同，Object 是强类型，其方法是固定的，Any 类型只有在执行的时候才知道编写的方法是否可用，编译的时候都认为是正确的
    -   Void
        1. 一般用于方法返回值，表示该方法无返回
        1. 如果变量定义成 Void，则只能赋值 null 或 undefined
            ```typescript
            let unusable: void = undefined;
            unusable = null; // OK 如果 `--strictNullChecks`未设置
            ```
    -   Null && Undefined
        1. null 和 undefined 是其他类型的子类，也就是说，可以赋值给任意类型变量
        1. strictNullChecks：如果设置了这个标记，null 或 undefined 只能赋值给 Any 类型
    -   Never

        1. 用于函数返回，表示该函数永不返回任何值或用于抛出错误
        1. 没有类型是 never 类型的子类（除了 never 类型自己），即使 any 也不能赋给 never

            ```typescript
            // 函数返回never必须有不可到达的终点
            function error(message: string): never {
                throw new Error(message);
            }

            // 编译器推断fail函数返回never类型
            function fail() {
                return error('Something failed');
            }

            // 函数返回never必须有不可到达的终点
            function infiniteLoop(): never {
                while (true) {}
            }
            ```

-   类型联合声明（“|”）

    ```typescript
    let s: string | null | undefined = null;
    ```

-   类型强制转换

    ```typescript
    let someValue: any = 'this is a string';

    let strLength: number = (<string>someValue).length;
    // 或
    let strLength: number = (someValue as string).length;
    ```

-   类型声明

    -   var
        1. 作用域：同 javascript，var 声明的变量是函数作用域内有效
        1. 允许在同一个作用域内声明多次不会报错，实际上只引用一个
        1. 可声明地点：var 关键词可以在 Typescript 如下区域内声明：function、module、namespace、全局作用域
    -   let：

        1. 作用域：块作用域（“{}“）。注：函数的形参（包括 catch 中声明的 e 参数）的作用域同 let 作用域，只能在函数中使用
        1. 必须先声明再使用，否则会报错

        ```typescript
        a++; // ⚠️illegal to use 'a' before it's declared;
        let a;

        function foo() {
            // 此处编译不报错
            return a;
        }

        // 运行时会报错
        // ❌illegal call 'foo' before 'a' is declared
        foo();

        let a;
        ```

        1. 不允许在`同一个作用域`内多次声明

        ```typescript
        // 下面两个例子都是错误的
        let x = 10;
        let x = 20; // error

        function g() {
            let x = 100;
            var x = 100; // error
        }

        // 这个例子是正确的，因为i分别处于不同作用域
        let sum = 0;
        for (let i = 0; i < matrix.length; i++) {
            var currentRow = matrix[i];
            for (let i = 0; i < currentRow.length; i++) {
                sum += currentRow[i];
            }
        }
        ```

    -   const

        1. 作用域：块作用域，与 let 作用域一样，区别是不能再次赋值。
        1. 如果 const 声明的是引用类型（比如：Object），可以再次对属性赋值（可以设置 Object 的 readonly 设置不可再赋值）

        ```typescript
        const numLivesForCat = 9;
        numLivesForCat = 0; // error
        const kitty = {
            name: 'Aurora',
            numLives: numLivesForCat
        };

        // error
        kitty = {
            name: 'Danielle',
            numLives: numLivesForCat
        };

        // 以下都是正确的
        kitty.name = 'Rory';
        kitty.name = 'Kitty';
        kitty.name = 'Cat';
        kitty.numLives--;
        ```

## 关键字

-   readonly

    -   接口和类都可以定义只读属性，在定义时赋完初始值后，不能再次给该属性赋值，对于接口而言，虽然定义时不能赋值，但 readonly 起到了验证传递的实例对象属性的作用。另：Typescript 提供了一个 ReadOnlyArray 接口，该接口类型是只读数组接口，不能通过索引、length 以及 Array 的方法进行修改

        ```typescript
        interface Person {
            firstName: string;
            lastName: string;
            fullName?: string;
            readonly age: number; // 只读属性，验证是否传递了age属性
        }

        function greeter(person: Person) {
            person.fullName = person.firstName + ' ' + person.lastName;
            person.age = 10; // error
            return `Hello, ${person.fullName}`;
        }

        let user = { firstName: 'Jane', lastName: 'User', age: 30 };

        console.log(greeter(user));
        ```

    -   readonly 也可以设置给类的构造函数的形参，该参数编译器会自动作为类的 public 属性。如果 readonly 设置的属性是引用类型，在构造函数中给该参数重新设置新的对象是无效的，但修改了该值的某个属性值是有效的

        ```typescript
        class Octopus {
            readonly numberOfLegs: number = 8;
            constructor(readonly name: { a: number; b: number }) {
                name.a = 1; // 有效
                name = { a: 9, b: 2 }; // 无效

                /** 编译后代码
                    this.name = name;
                    this.numberOfLegs = 8;
                    name.a = 1; // 因为this.name和name都指向同一个地址，所以修改有效
                    name = {a: 9, b: 2}; // name指向了新的地址，this.name没变
                */
            }
        }

        class o2 extends Octopus {
            abc() {
                this.name; // 可以访问
            }
        }

        console.log(new Octopus({ a: 0, b: 8 }));
        ```

## 接口

-   接口是一种全抽象的抽象类，不能实例化
-   接口继承

    ```typescript
    interface Shape {
        color: string;
    }

    interface PenStroke {
        penWidth: number;
    }

    class Control {
        private state: any;
    }
    class Control2 {
        private state2: any;
    }

    // 接口可以继承多个类或接口
    interface Square extends Shape, PenStroke, Control, Control2 {
        sideLength: number;
    }

    let square = {} as Square;
    square.color = 'blue';
    square.sideLength = 10;
    square.penWidth = 5.0;
    ```

-   抽象方法

    -   定义方法
        ```typescript
        interface ISearchFunc {
            (source: string, subString: string): boolean; // 接口即是抽象方法，定义了参数以及返回值
        }
        ```
    -   实参只需要匹配参数个数/位置、类型和返回值，参数名可以不一致
        ```typescript
        let mySearch: ISearchFunc;
        mySearch = function(src: string, sub: string): boolean {
            let result = src.search(sub);
            return result > -1;
        };
        ```
    -   混合定义

        ```typescript
        interface Counter {
            (start: number): string; // 直接抽象方法
            interval: number; // 向对象一样，也有自己的子属性
            reset(): void; // 向对象一样，也有自己的子方法
        }

        function getCounter(): Counter {
            let counter = function(start: number) {} as Counter;
            counter.interval = 123;
            counter.reset = function() {};
            return counter;
        }

        let c = getCounter();
        c(10);
        c.reset();
        c.interval = 5.0;
        ```

-   索引签名（index signatures）`慎用，否则就失去了接口检测的意义`

    -   属性名任意，属性名的类型只能是 string 或 number，不能是其他类型或联合类型（string|number）。如果属性名类型是 number，且只有索引签名这一个属性定义，实参可以是 Array

        ```typescript
        interface StringArray {
            [i: number]: string; // 索引签名，“i”可以改成任意名称
        }

        let myArray: StringArray;
        myArray = ['Bob', 'Fred'];
        myArray = { 8: 'a', 0: 'z' };

        // 使用时必须以索引的形式使用
        console.log(myArray[0]); // 输出z
        console.log(myArray[8]); // 输出a
        console.log(myArray['8']); // error，索引表达式不是number类型
        ```

    -   属性值类型任意，编译器会根据提供的实参自动匹配
    -   如果属性名类型是 string，属性值类型是 any，该接口可以匹配任何实例化对象

        ```typescript
        // 如下代码会编译通过，并执行
        interface ISquareConfig {
            color?: string;
            width?: number;
            [p: string]: any; // 索引签名，“p”可以改成任意名称，该属性会匹配除了color和width以外的所有属性
        }

        function createSquare(config: ISquareConfig): { color: string; area: number } {
            // 输出{ colour: "red", abc: undefined, width: 100 }
            console.log(config);

            if (!config.color) {
                config.color = 'white';
            }
            if (!config.width) {
                config.width = 0;
            }

            return { color: config.color, area: config.width * 10 };
        }

        let mySquare = createSquare({ colour: 'red', abc: undefined, width: 100 });
        ```

    -   如果索引签名的属性名类型与其他属性名类型匹配，属性值类型也得匹配，除非是索引签名属性值类型的子类（注：string 不是 number 的子类，这两种类型没有继承关系）。如果提供了两种索引签名定义（string 和 number），编译器会按照 string 定义检测

        ```typescript
        // 如下代码会编译通过，并执行
        interface ISquareConfig {
            color: string; // error，属性值类型是string与索引签名属性值number不匹配
            width?: number; // error，width属性可以不提供，此时值类型是undefined，与索引签名属性值不匹配
            [p: string]: number;
            [i: number]: string; // error，属性值类型是string与索引签名属性值number不匹配
        }

        class Animal {
            name: string;
        }
        class Dog extends Animal {
            breed: string;
        }

        interface NotOkay {
            [x: number]: Animal; // error，Animal类型无法赋给字符串索引类型Dog
            [x: string]: Dog;
        }
        interface Okay {
            [x: number]: Dog;
            [x: string]: Animal;
        }
        ```

## 类

-   类定义

    ```typescript
    class Student {
        fullName: string; // 与ES6类定义不同，ES6属性定义是写在constructor函数里的
        constructor(public firstName: string, public middleInitial: string, public lastName: string) {
            this.fullName = firstName + ' ' + middleInitial + ' ' + lastName;
        }
    }

    interface Person {
        firstName: string;
        lastName: string;
    }

    function greeter(person: Person) {
        return 'Hello, ' + person.firstName + ' ' + person.lastName;
    }

    let user = new Student('Jane', 'M.', 'User');

    document.body.textContent = greeter(user);
    ```

-   public、protected、private

    -   public 是默认属性，可以在任何地方访问
    -   protected，只能在类和继承类里访问，实例化对象也不能访问。如果构造函数设置了 protected，则该类只能被继承，无法被实例化
    -   private，只能在类内部方法里访问

-   get、set

    ```typescript
    const fullNameMaxLength = 10;

    class Employee {
        private _fullName: string;

        get fullName(): string {
            return this._fullName;
        }

        set fullName(newName: string) {
            if (newName && newName.length > fullNameMaxLength) {
                throw new Error('fullName has a max length of ' + fullNameMaxLength);
            }

            this._fullName = newName;
        }
    }

    let employee = new Employee();
    employee.fullName = 'Bob Smith';
    if (employee.fullName) {
        console.log(employee.fullName);
    }
    ```

-   static

    -   可以设置属性也可以设置方法，使用方法：类名.属性或方法名
    -   未设置 readonly 的话，在任何地方还可以对静态属性或方法重新赋值，但要与原先定义的类型匹配

-   abstract

    -   用于设置抽象类、抽象属性和抽象方法，抽象方法需要继承类实现（抽象属性用于验证实参），接口就是全抽象的抽象类
    -   抽象类不能直接实例化

-   继承

    -   只能继承一个类
    -   private 属性在继承类中无法访问，protected 和 public 属性可以
    -   可以通过 super 关键字调用父类方法

        ```typescript
        class Animal {
            name: string;
            constructor(theName: string) {
                this.name = theName;
            }
            move(distanceInMeters: number = 0) {
                console.log(`${this.name} moved ${distanceInMeters}m.`);
            }
        }

        class Snake extends Animal {
            constructor(name: string) {
                super(name);
            }
            move(distanceInMeters = 5) {
                console.log('Slithering...');
                super.move(distanceInMeters);
            }
        }

        class Horse extends Animal {
            constructor(name: string) {
                super(name);
            }
            move(distanceInMeters = 45) {
                console.log('Galloping...');
                super.move(distanceInMeters);
            }
        }

        let sam = new Snake('Sammy the Python');
        let tom: Animal = new Horse('Tommy the Palomino');

        sam.move();
        tom.move(34);
        ```

-   实现接口（必须对接口的属性和方法赋值）

    ```typescript
    interface ClockInterface {
        currentTime: Date;
        setTime(d: Date): void;
    }

    class Clock implements ClockInterface {
        currentTime: Date = new Date();
        setTime(d: Date) {
            this.currentTime = d;
        }
        constructor(h: number, m: number) {}
    }
    ```
