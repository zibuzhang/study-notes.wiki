### 事件

-   bind 与 catch 的区别：catch 会阻止事件的传播（捕获或冒泡）

```html
<!-- 点击inner view，执行顺序：1,2,3,4 -->
<view id="outer" bind:tap="handleTap4" capture-bind:tap="handleTap1">
    outer view <view id="inner" bind:tap="handleTap3" capture-bind:tap="handleTap2"> inner view </view>
</view>
<!-- 点击inner view，执行两个事件：1,2 -->
<view id="outer" bind:tap="handleTap4" capture-bind:tap="handleTap1">
    outer view <view id="inner" bind:tap="handleTap3" capture-catch:tap="handleTap2"> inner view </view>
</view>
<!-- 点击inner view，只执行：1 -->
<view id="outer" bind:catch="handleTap4" capture-bind:tap="handleTap1">
    outer view <view id="inner" bind:tap="handleTap3" capture-bind:tap="handleTap2"> inner view </view>
</view>
```

-   组件自定义事件，如无特殊声明都是非冒泡事件，如 form 的 submit 事件，input 的 input 事件，scroll-view 的 scroll 事件。

### 组件

-   组件的 properties 名区分大小写。定义时声明的属性名要与使用时 wxml 里写的属性 key 一样

### 其他

-   并非全量发布之后，用户就会立即更新到最新版的小程序，这是因为微信客户端存有旧版本小程序包缓存。用户在使用小程序时会优先打开本地的小程序包，微信客户端在某些特定的时机异步去更新最新的小程序包。一般我们认为全量发布的 24 小时后，所有用户才会真正使用到最新版的小程序。

-   如果一个页面被多次创建，并不会使得这个页面所在的 JS 文件被执行多次，而仅仅是根据初始数据多生成了一个页面实例（this），在页面 JS 文件中直接定义的变量，在所有这个页面的实例间是共享的。

    例如，若从页面 A 使用 wx.navigateTo 跳转到页面 B，再使用 wx.navigateTo 跳转到页面 A，此时页面栈中有三个页面：A、B、A。这时两个 A 页面的实例将共享它的 JS 文件中 Page 构造器以外直接定义的变量

*   提升初始渲染性能的方法：
    1. 减少data 的数据量。  
       原因如下：页面初始化的时间大致由页面初始数据通信时间和初始渲染时间两部分构成。其中，数据通信的时间指数据从逻辑层开始组织数据到视图层完全接收完毕的时间，data 数据量小于 64KB 时总时长可以控制在 30ms 内。传输时间与数据量大体上呈现正比关系，传输过大的数据将使这一时间显著增加。因而减少传输数据量是降低数据传输时间的有效方式。
    1. 减少 WXML 中节点的数量。因为时间开销大体上与节点树中节点的总量成正比关系

*   提升数据更新(重渲染)性能的方法：
    1. 不要过于频繁调用 setData，应考虑将多次 setData 合并成一次 setData 调用；
    1. 不要一次更新过多的数据，只更新有变化的数据，未发生改变的数据不使用 setData 更新（最典型的应用场景：带图片的分页展示列表）。setData 一次最多允许设置 1024k 数据；
    1. 数据通信的性能与 data 数据量有关，因而如果有一些数据字段不在界面中展示且数据结构比较复杂或包含长字符串，则不应声明在 data 中或使用 setData 来设置这些数据；

*   提升事件通信性能的方法：视图层将事件反馈给逻辑层时，需要一个通信过程，通信的方向是从视图层到逻辑层。因为这个通信过程是异步的，会产生一定的延迟，延迟时间与传输的数据量相关，数据量小于 64KB 时在 30ms 内。降低延迟时间的方法主要有两个。
    1.  去掉不必要的事件绑定（WXML 中的 bind 和 catch），从而减少通信的数据量和次数；
    1.  事件绑定时需要传输 target 和 currentTarget 的 dataset，因而不要在节点的 data 前缀属性中放置过大的数据。
