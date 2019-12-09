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
        1. never 是所有类型的子类，没有类型是该类型的子类（除了 never 类型自己），即使 Any 也不能赋给 never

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

## 接口

```typescript
interface Person {
    firstName: string;
    lastName: string;
}

function greeter(person: Person) {
    return 'Hello, ' + person.firstName + ' ' + person.lastName;
}

let user = { firstName: 'Jane', lastName: 'User' };

document.body.textContent = greeter(user);
```

## 类

```typescript
class Student {
    fullName: string; // 与ES6类定义不同，ES6属性定义是写在constructor函数里的
    constructor(public firstName: string, public middleInitial: string, public lastName: string) {
        this.fullName = firstName + " " + middleInitial + " " + lastName;
    }
}

interface Person {
    firstName: string;
    lastName: string;
}

function greeter(person: Person) {
    return "Hello, " + person.firstName + " " + person.lastName;
}

let user = new Student("Jane", "M.", "User");

document.body.textContent = greeter(user);
```
