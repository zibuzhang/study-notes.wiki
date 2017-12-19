# 标题
   # 这是 <h1> 一级标题
   ## 这是 <h2> 二级标题
   ### 这是 <h3> 三级标题
   #### 这是 <h4> 四级标题
   ##### 这是 <h5> 五级标题
   ###### 这是 <h6> 六级标题

如果你想要给你的标题添加 id 或者 class，请在标题最后添加 {#id .class1 .class2}。需要注意的是，这是一个`MPE 扩展的特性`。例如：

   # 这个标题拥有 1 个 id {#my_id}
   # 这个标题有 2 个 classes {.class1 .class2}

# 字体
*这会是 斜体 的文字*
_这会是 斜体 的文字_

**这会是 粗体 的文字**
__这会是 粗体 的文字__

_你也 **组合** 这些符号_

~~这个文字将会被横线删除~~  

# 列表
* 无序列表
    * Item 1  
    * Item 2  
    * Item 2a  
    * Item 2b  
* 有序列表
    1. Item 1
    1. Item 2
    1. Item 3
    1. Item 3a
    1. Item 3b

# 添加图片
* 放置一个html标签（如：img、svg等）
<svg aria-hidden="true" class="octicon octicon-mark-github" height="24" version="1.1" viewBox="0 0 16 16" width="24"><path fill-rule="evenodd" d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0 0 16 8c0-4.42-3.58-8-8-8z"></path></svg>
* ![GitHub Logo](https://github.com/)

# 链接
直接写url：http://github.com 或[GitHub](http://github.com)

# 引用
正如 Kanye West 所说：
> We're living the future so the present is our past.

# 分割线
如下，三个或者更多的

---

连字符

***

星号

___

下划线

# 行内代码
我觉得你应该在这里使用`<addr>` 才对。

# 代码块
你可以在你的代码上面和下面添加 ``` 来表示代码块。

* 语法高亮：你可以给你的代码块添加任何一种语言的语法高亮

    例如，给 ruby 代码添加语法高亮：

    ```ruby
    require 'redcarpet'
    markdown = Redcarpet.new("Hello World!")
    puts markdown.to_html
    ```
    
* 你可以给你的代码块设置一个或多个 class（`MPE扩展特性`）。例如，添加代码行数：line-numbers）到一个 代码块：

    ```javascript {.line-numbers .class-name}
    function add(x, y) {
        return x + y
    }
    ```

# 任务列表
- [x] @mentions, #refs, [links](), **formatting**, and ~~tags~~ supported
- [x] list syntax required (any unordered or ordered list supported)
- [x] this is a complete item
- [x] this is an incomplete item

# 表格
* 标准表格
    First Header | Second Header
    ------------ | -------------
    Content from cell 1 | Content from cell 2
    Content in the first column | Content in the second column
* 跨列（`MPE扩展特性`）：> 或 空单元格(不是空格)
    | First Header | Second Header |
    | --- | --- |
    | >  | Content from cell 2 |
    | Content in the first column ||
* 跨行（`MPE扩展特性`）
    | First Header | Second Header |
    | --- | --- |
    | Content from cell | Content from cell 2 |
    | ^ | Content in the second column |

# 扩展的语法（`MPE扩展特性`）

* Emoji & Font-Awesome
只适用于 markdown-it parser 而不适用于 pandoc parser。缺省下是启用的。你可以在插件设置里禁用此功能。  
:smile:  
:fa-car:  
* 上标  
30^  
th^  
* 下标  
H~2~O  
* 脚注  
Content [^1]  
[^1]: Hi! This is a footnote
* 缩略  
    *[HTML]: Hyper Text Markup Language  
    *[W3C]:  World Wide Web Consortium.The HTML specification is maintained by the W3C.
* 标记  
==marked==
* CriticMarkup  
CriticMarkup 缺省是禁用的，你可以通过插件设置来启动它。有关 CriticMarkup 的更多信息，请查看 CriticMarkup 用户指南。CriticMarkup 仅可用于 markdown-it parser，不与 pandoc parser 兼容。
这里有 5 种基本语法：
    * 添加 {++ ++}
    * 删除 {-- --}
    * 替换 {~~ ~> ~~}
    * 注释 {>> <<}
    * 高亮 {== ==}{>> <<}  
