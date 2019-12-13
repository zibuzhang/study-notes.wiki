### DOM事件
1. mouseover/mouseout与mouseenter/mouseleave的区别：前者子组件也会触发事件，后者不会；也就是说，前者事件子组件会冒泡，后者不会
    ```html
    <html>
        <ul id="test">
            <li>item 1</li>
            <li>item 2</li>
           <li>item 3</li>
        </ul>
        <script>
            var test = document.getElementById("test");
            // 当指针移动到这个无序列表上时，这个处理函数只会被执行一次
            test.addEventListener("mouseenter", function( event ) {   
                event.target.style.color = "purple";

                // 在短暂的延时之后重置颜色
                setTimeout(function() {
                    event.target.style.color = "";
                }, 500);
            }, false);
  
            // 当指针在不同的列表项之间移动时，这个处理函数就会被执行
            test.addEventListener("mouseover", function( event ) {   
                event.target.style.color = "orange";

                // 在短暂的延时之后重置颜色
                setTimeout(function() {
                    event.target.style.color = "";
                }, 500);
            }, false);
        </script>
    </html>
    ```
1. 如果定义mouseleave的元素有子元素，且该子元素内没有内容造成高度为0，则mouseleave事件会绑定到body上（原因未找到），解决方案是：彻底干掉该子元素(下面的实例使用Vue的v-if指令实现)
    ```html
    <div class="search-condition" @mouseleave="hideConditionComponent">
        <div>
            <input type="text" :placeholder="placeholder" readonly :value="selectedCondition.name">
            <i :class="{'triangle-down': !isShowConditionComponent, 'triangle-up': isShowConditionComponent}"></i>
        </div>
        <div v-show="isShowConditionComponent" v-if="conditionComponent">
            <div class="search-condition-mask" @click="hideConditionComponent"></div>
            <component class="search-condition-component" :is="conditionComponent" @hide="conditionComponentOnClose" />
        </div>
    </div>
    ```
### Javascript技巧
- setTimeout异步处理
    ```js
    for (var i = 0; i < 10; i++) {
        // 输出10个10，并不会输出0-9
        setTimeout(function() { console.log(i); }, 100 * i);
    }
    // 解决方案1
    for (var i = 0; i < 10; i++) {
        (function(i) {
            setTimeout(function() { console.log(i); }, 100 * i);
        })(i);
    }
    // 解决方案2
    for (var i = 0; i < 10; i++) {
        setTimeout(f(i), 100 * i);
    }
    var f = (i) => { return () => console.log(i) }
    // 解决方案3（利用let块作用域特性实现）
    for (let i = 0; i < 10 ; i++) {
        setTimeout(function() { console.log(i); }, 100 * i);
    }
    ```