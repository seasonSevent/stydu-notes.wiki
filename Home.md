# 关于前端学习的一些笔记

## css

* [垂直居中的几种方法](###垂直居中的几种方法)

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

3. `flex`

``` css
    .box {
        display: flex;
        justify-content: center;
        align-items: center;
    }
```

