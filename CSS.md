### 优先级
1. 优先级按照下面列表的顺序依次递增：
    * 元素选择器（type selectors）（例如：h1）和 伪元素（pseudo-elements）（例如：::before）
    * 类选择器（class selectors） (例如：.example)，属性选择器（attributes selectors）（例如：[type="radio"]），伪类（pseudo-classes）（例如：:hover）
    * ID选择器（例如：#example）
    * 给元素添加的内联样式 (例如：style="font-weight:bold") 总会覆盖外部样式表的任何样式 ，因此可看作具有最高优先级。
1. 通配选择符（universal selector）(*), 关系选择符（combinators） (+, >, ~, ' ')  和 否定伪类（negation pseudo-class）(:not()) 对优先级没有影响。（但是，在 :not() 内部声明的选择器是会影响优先级）。
1. 例外的 !important 规则
当在一个样式声明中使用一个!important 规则时，此声明将覆盖任何其他声明。虽然技术上!important与优先级无关，但它与与优先级直接相关。
    > 注：
    >    1. 使用 !important 是一个坏习惯，应该尽量避免，因为!important破坏了样式表中固有的级联规则，使得调试样式变得更加困难了。当两条相互冲突且都带有!important 规则的声明被应用到相同的元素上时，拥有更大优先级的声明将会被采用。
    >    1. 一些经验法则：
    >        * 一定要优化考虑使用样式规则的优先级来解决问题而不是使用!important
    >        * 只有在需要覆盖全站必须应用的样式，或外部 css（例如引用的 ExtJs 或者 YUI ）的特定页面中使用 !important
    >        * 永远不要在全站范围的 css 上使用 !important
    >        * 永远不要在你的插件中使用 !important

### 伪元素
1. 常用于增加icon
1. 不支持伪元素的html标签：input（在Chrome中，type为checkebox和radio居然支持，这个可能是一个bug吧）、textarea、select、img、iframe

### 其他
1. 想让两个form元素（比如：input和button）紧密挨着，可以将这两个元素都设置为相同方向的float，然后在这两个元素后面再添加一个元素，给新添加的元素设置clear: both清除浮动