# 什么是实体
实体通常代表一类现实世界的对象，例如客户、发票、CD 等。实体的实例称为对象。
# 实体种类
- 持久化实体 当实体被声明为可持久化时，将为该实体创建一个数据库表。这些类型的实体在域模型中用蓝色表示。有关持久实体的更多信息，请参阅[持久性](https://docs.mendix.com/refguide/persistability)
- 非持久化实体 非持久实体存储在运行时内存中，永远不会提交到数据库。这些类型的实体在域模型中为橙色。
- 外部实体 通过数据中心窗格在您的应用程序中使用来自其他应用程序的数据源。这些数据源在域模型中表示为外部实体，在域模型中显示为紫色实体容器。有关更多信息，请参阅[外部实体](https://docs.mendix.com/refguide/external-entities)。
# 生命周期
## 简介
下面解释了持久化和非持久化对象的生命周期，以及它们如何流经平台内存。为了理解非持久对象的行为，您需要了解一些事实：
- 非持久对象是被认为是临时的并且只存在于内存中的对象
- 未提交的已更改持久对象仅存在于内存中，其行为与非持久对象相似
- Mendix 平台会在对象不再“使用”时自动删除它们（“使用”的定义将在后面解释）
## 行为
- Mendix 中的非持久对象不保存在运行时服务器中，而是保存在Mendix 客户端中。这意味着没有服务器端垃圾收集。这简化了服务器端对象的处理，因为对象在服务器上存在时不会被垃圾收集。
- 对象将与对请求的响应一起返回给客户端。在请求上下文之外创建的对象（如调度事件执行）将在调度事件完成时自动丢弃。
## 客户端垃圾收集
Mendix 客户端有一个垃圾收集器。此垃圾收集器将通过删除不再使用或需要保留在内存中的对象来自动释放内存。对象在小部件中可见时使用。对于非持久化对象，这也意味着当其他使用过的对象引用它们时，它们被视为在使用中。未更改的持久对象在不使用时会从内存中删除，因为它们可以在必要时从 Mendix 数据库重新加载。
### 特殊情况
#### 与当前用户或会话关联的对象
当非持久化对象与当前用户或当前会话相关联时，它们（以及与它们关联的任何非持久化对象）不会被垃圾回收。因此，这可以作为对象保留请求的一种方式，尽管这应该谨慎使用，因为它很容易导致状态不断增长。
#### 作为网页参数的对象
作为在 Web 浏览器中关闭的页面的参数的对象仅在打开五个新页面后才会被垃圾收集。这意味着最终用户可以在他们的浏览器中使用后退按钮（次数有限）并且仍然看到他们之前看到的相同页面，即使参数是不可持久的。
# 自定义组件开发所涉及的实体案例讲解
## 创建
### 后端创建
[[/images/create_be.png|ttt]]
### 前端创建
```js
mx.data.create({
    entity: "MyFirstModule.Cat",
    callback: function(obj) {
        console.log("Object created on server");
    },
    error: function(e) {
        console.error("Could not commit object:", e);
    }
});
```
## 修改
## 提交
### 前端提交
```js
mx.data.commit({
    mxobj: obj,
    callback: function() {
        console.log("Object committed");
    },
    error: function(e) {
        console.error("Could not commit object:", e);
    }
});
```
## 回滚
## 删除
### 后端删除
[[/images/del_be.png|ttt]]
### 前端删除
```js
mx.data.remove({
    guid: "123456",
    callback: function() {
        console.log("Object removed");
    },
    error: function(e) {
        console.error("Could not remove object:", e);
    }
});
```