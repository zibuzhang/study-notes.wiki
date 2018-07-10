### 配置文件(.babelrc)

#### 支持的Plugin列表：[地址](https://www.babeljs.cn/docs/plugins/#转译-plugin)

#### Presets
1. Presets是babel提供的插件组合包
1. 官方稳定Presets：babel-preset-latest、babel-preset-env(常用)、babel-preset-react、babel-preset-flow
    1. babel-preset-latest包含babel-preset-es2015，babel-preset-es2016和babel-preset-es2017三个Presets
    1. babel-preset-env：没有选项的默认行为与babel-preset-latest相同
    1. babel-preset-react包含babel-plugin-preset-flow、babel-plugin-syntax-jsx、babel-plugin-transform-react-jsx、babel-plugin-transform-react-display-name插件
    1. babel-preset-flow包含transform-flow-strip-types插件
1. 实验阶段Presets
    1. Stage 0 - 稻草人: 只是一个想法，可能是babel插件，不一定是Presets。
    1. Stage 1 - 提案: 初步尝试。
    1. Stage 2 - 初稿: 完成初步规范。
    1. Stage 3 - 候选: 完成规范和浏览器初步实现。
    1. Stage 4 - 完成: 将被添加到下一年度发布。
1. modules选项：将ES6模块语法转换为另一种模块类型
    1. 可选值："amd" | "umd" | "systemjs" | "commonjs" | false， 默认为 "commonjs".
    1. 将其设置为 false 就不会转换模块

#### 执行顺序
1. plugins→presets
1. plugins是从上到下执行
1. presets是从下到上执行

#### 其他
1. 如果plugin或preset是babel-plugin/preset-开头，在plugins和presets配置项里，可以不写头部信息（比如：babel-preset-env写成env）
1. plugin