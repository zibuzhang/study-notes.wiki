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
