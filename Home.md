# 关于前端学习的一些笔记

## css

* [垂直居中的几种方法](#垂直居中的几种方法)
* [grid实现底部置顶](#grid实现底部置底)
* [column实现瀑布流](#column实现瀑布流)
* [border实现三角形](#border实现三角形)

---

### 垂直居中的几种方法

 1. `position` + `margin` 

``` css
    .box {
        max-width: 100vw;
        min-height: 100vh;
        position: relative;
    }

    .children {
        position: absolute;
        width: 100px;
        height: 100px;
        top: 50%;
        left: 50%;
        margin: -50px 0 0 -50px;
    }
```

 2. `position` + `transform` 

``` css
    .box {
        position: relative;
        max-width: 100vw;
        min-height: 100vh;
    }

    .children {
        position: absolute;
        width: 100px;
        height: 100px;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
    }
```

### `grid`实现底部置底

``` html
    <!-- 页面布局 -->
    <body>
        <header></header>
        <main></main>
        <footer></footer>
    </body>
```

```css
    /* css样式 */
    body{
        min-height:100vh;
        display:grid;
        grid-template-rows:auto 1fr auto;
    } 

    footer{
        grid-row-start:3;
        grid-row-end:4;
    };
```

### `column`实现瀑布流

```css
    /* 
        column-count:100px 4; 控制列的宽度和数量
        column-gap控制列之间的间距
        counter-reset: string 创建或重置一个或多个计数器 和counter-increment一起使用 
        注意的是counter-reset 后面的名字要和counter-increment 后面的名字一样
    */
    .gallery{
        column-count:3;
        column-gap:5px; 
        counter-reset:item-counter;
    }
    /* 
        break-inside:avoid; 来避免主框中中断点
        break-inside:auto | avoid | avoid-page | avoid-column | avoid-region
        auto
        允许(既不禁止也不强制)在主框中插入任何中断(页、列或区域)。
        avoid-page
        避免主框中任何页的中断点
        avoid-column
        避免主框中任何列的中断点
        avoid-region 
        避免原则框内的任何区域中断。
    */
    .gallery-item{
        box-sizing:border-box;
        break-inside:avoid;
        counter-increment:item-counter;
    }
```

### `border`实现三角形

```css
    /* 
        border的每个方向都是一个三角形，所以我们将border任意三个方向都透明就可以实现三角形
    */
    div{
        width:0;
        border-width:10px 20px;
        border-style:solid;
        border-color:#000 transparent transparent transparent;
    }
```