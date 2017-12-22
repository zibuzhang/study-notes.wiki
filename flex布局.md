* flex与inline-flex的区别：flex 使弹性容器成为块级元素。inline-flex 使弹性容器成为单个不可分的行内级元素。有点儿像DIV与SPAN的区别
* flex不会影响到孙子节点，也就是说，flex只影响一层父子，子元素里的元素不受父元素的flex影响。如果希望影响，需要在子元素中再次设置display: flex。
* flex布局图
![flex布局](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/flex.png)
    > 说明：
    > * 主轴（main axis，水平方向），交叉轴（cross axis，垂直方向）。主轴的开始位置（与边框的交叉点）叫做main start，结束位置叫做main end；交叉轴的开始位置叫做cross start，结束位置叫做cross end。
    > * 项目默认沿主轴排列。单个项目占据的主轴空间叫做main size，占据的交叉轴空间叫做cross size。
* flex容器可以设置的属性
    * flex-direction：决定项目的排列方向
        1. row（默认值）：主轴为水平方向，起点在左端。
        1. row-reverse：主轴为水平方向，起点在右端。
        1. column：主轴为垂直方向，起点在上沿。
        1. column-reverse：主轴为垂直方向，起点在下沿。
    * flex-wrap：项目如何换行
        1. nowrap：不换行
        1. wrap：换行
        1. wrap-reverse：倒置换行。第二行在第一行上面
    * flex-flow：是flex-direction属性和flex-wrap属性的简写，默认值为row nowrap。
    * justify-content：项目在主轴上的对齐方式
        1. flex-start（默认值）：左对齐
        1. flex-end：右对齐
        1. center： 居中
        1. space-between：两端对齐，左右两侧没有间隔。
        1. space-around：每个项目两侧的间隔相等，左右两侧有间隔。所以，项目之间的间隔比项目与边框的间隔大一倍。
        ![justify-content](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/flex-justify-content.png)
    * align-items：项目在交叉轴上的对齐方式
        1. flex-start：交叉轴的起点对齐。
        1. flex-end：交叉轴的终点对齐。
        1. center：交叉轴的中点对齐。
        1. baseline: 项目的第一行文字的基线对齐。
        1. stretch（默认值）：如果项目未设置高度或设为auto，将占满整个容器的高度。
        ![align-items](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/flex-align-items.png)
    * align-content：定义了多根轴线的对齐方式。如果项目只有一根轴线，该属性不起作用。
        1. flex-start：与交叉轴的起点对齐。
        2. flex-end：与交叉轴的终点对齐。
        3. center：与交叉轴的中点对齐。
        4. space-between：与交叉轴两端对齐，左右两侧没有间隔，轴线之间的间隔平均分布。
        5. space-around：每根轴线两侧的间隔都相等，左右两侧有间隔。所以，轴线之间的间隔比轴线与边框的间隔大一倍。
        6. stretch（默认值）：轴线占满整个交叉轴。
        ![align-content](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/flex-align-content.png)
    * flex项目可以设置的属性
        * order：定义项目的排列顺序。数值越小，排列越靠前，默认为0。
        * flex-grow：定义项目的放大比例，默认为0，即如果存在剩余空间，也不放大。如果所有项目的flex-grow属性都为1，则它们将等分剩余空间（如果有的话）。如果一个项目的flex-grow属性为2，其他项目都为1，则前者占据的剩余空间将比其他项多一倍。
        ![flex-grow](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/flex-flex-grow.png)
        * flex-shrink：定义了项目的缩小比例，默认为1，即如果空间不足，该项目将缩小。如果所有项目的flex-shrink属性都为1，当空间不足时，都将等比例缩小。如果一个项目的flex-shrink属性为0，其他项目都为1，则空间不足时，前者不缩小。
        ![flex-shrink](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/flex-flex-shrink.jpg)        
        * flex-basis：定义了在分配多余空间之前，项目占据的主轴空间（main size）。浏览器根据这个属性，计算主轴是否有多余空间。它的默认值为auto，即项目的本来大小。如果设定固定值（比如：100px），项目将占据固定空间
        * flex：是flex-grow, flex-shrink 和 flex-basis的简写，默认值为0 1 auto。后两个属性可选。该属性有两个快捷值：auto (1 1 auto) 和 none (0 0 auto)
        * align-self：允许单个项目有与其他项目不一样的对齐方式，覆盖align-items属性。默认值为auto，表示继承父元素的align-items属性，如果没有父元素，则等同于stretch。该属性有6个值，除了auto，其他都与align-items属性完全一致
* 范例
    [dynamic with header and footer](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/dynamic_with_header_and_footer.html)
    ![效果图](https://raw.githubusercontent.com/wiki/zibuzhang/study-notes/image/flex-dynamic-with-header-and-footer.png)