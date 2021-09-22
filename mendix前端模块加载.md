# 加载 mendix 库

```ts
// @ts-ignore
window.require(["mendix/lib/MxContext"], (MxContext) => {
  const context = new MxContext();
  if (!node.isRoot()) {
    context.setContext(props.entity, node.model.guid);
  }

  // @ts-ignore
  window.mx.ui.action(props.datasourceMicroflow, {
    context,
    // @ts-ignore
    callback(objs) {
      resolve(handleData(objs));
    },
  });
});
```

[参考代码](https://github.com/mendixCN/widgets-resources-cn/blob/ee9d6618325899f99e433236a51221939049524b/packages/pluggableWidgets/ant-menu-web/src/AntMenu.tsx#L24-L38)

# 加载外部库
```js
require(["https://ajax.googleapis.com/ajax/libs/d3js/7.0.0/d3.min.js"], function(d3){
  debugger;
});
```
# 加载样式
新建一个样式文件 `index.scss`
[参考](https://github.com/mendixCN/widgets-resources-cn/blob/4439ec5d3aec2b2244678fa0cd4058aa0ecee7c2/packages/pluggableWidgets/ant-table-web/src/components/TableWrapper.tsx#L5)

## 样式隔离
```ts
@import "../../node_modules/antd/dist/antd";
.ant-table-web {
    @import "./Table.scss";
    @import "./virtual-table";
}
```
## 外部
[参考](https://github.com/mendixCN/widgets-resources-cn/blob/4439ec5d3aec2b2244678fa0cd4058aa0ecee7c2/packages/pluggableWidgets/ant-table-web/src/ui/index.scss#L1)
## 内部
[参考](https://github.com/mendixCN/widgets-resources-cn/blob/4439ec5d3aec2b2244678fa0cd4058aa0ecee7c2/packages/pluggableWidgets/ant-table-web/src/ui/index.scss#L6)
