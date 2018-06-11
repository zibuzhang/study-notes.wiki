## module
#### module.exports与exports的区别
1. module.exports 初始值为一个空对象 {}
1. exports 是指向module.exports初始值的引用，也就是说exports只是一个module.exports初始值的别名
1. 当module.exports被重新赋值的时候，exports不会自动改变
1. 模块真正导出的是module.exports，而不是exports。也就是说，如果module.exports被重新赋值，则exports不会导出任何东西