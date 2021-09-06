
# 大家一起来-自定义组件-高德地图-Amap
**开发者：刘文高 Jason**
![Amap1.gif](https://file.bbscloud.com/6b28643d6aac4215a29c60a3c36d0cac/post/2021/09/03/593679123637862400.gif)


![Amap2.gif](https://file.bbscloud.com/6b28643d6aac4215a29c60a3c36d0cac/post/2021/09/03/593679151026667520.gif)
## 下载与源码：
https://github.com/mendixCN/widgets-resources-cn
## 简介：高德地图
与真实世界联通 - 高德开放平台为开发者赋能，将地图精致地呈现在您的应用中，无论基于哪种平台，都可以通过高德开放平台API和SDK，轻松地完成地图的构建工作

Mendix 为了适配中国大区的软件商业需求场景，高德地图在地图方向自定义组件开发具有重要意义。
## 高德地图的优势：
**坚实的数据底盘**
依托高德地图多年数据沉淀及亿万线上用户，为高德地图产品矩阵提供坚实的数据基础
提供各个行业的解决方案，包括物流，出行，海外，游戏，电商，o2o等解决方案。
**卓越的服务性能：**
- 超1000亿的定位量
- 超12亿的月活跃设备
- 为30万+的应用提供服务。
## Acknowledgement
感谢刘文高老师的组件分享
## 组件简介与描述

组件名称：AMap（高德地图）
组件类型：Map 

组件特性：
- 可配置的地图经纬度和zoom的数值绑定；
- 可在地图上添加 ‘点标记’；
- 可配置是否启动和展示标记；
- 可设置启动后默认展示的中心位置；
- 可配置是否开启拾取模式开关。

## 使用指南：
将地图拖入data view 中；
Data View 设置数据源为 如图所示data model 设置。
绑定中心坐标的数据源。
![2.jpg](https://file.bbscloud.com/6b28643d6aac4215a29c60a3c36d0cac/post/2021/09/03/593678075716173824.jpg?x-oss-process=image/resize,limit0,m_lfit,w_750)
若要使用地图中‘地理位置标记功能’ 可以通过，编辑或添加data model 如图所示的properties的结构属性来设置。然后将属性绑定在data Source上
![2.png](https://file.bbscloud.com/6b28643d6aac4215a29c60a3c36d0cac/post/2021/09/03/593678090975051776.png?x-oss-process=image/resize,limit0,m_lfit,w_750)
## 配置
### 通用
**开关**
坐标拾取模式开关：设置坐标是否可以拾取标记点
**中心位置**
地理纬度：绑定纬度的data model 属性；数据类型: decimal
地理经度：绑定经度的data model 属性；数据类型: decimal
缩放级别：可绑定缩放级别的data model 属性；、
缩放级别：可手动输入缩放级别（在没有配置缩放级别的data model 属性的时候）
### 点标记
启用标记：是否启用标记点功能；
显示标记：是否在地图上显示标记点；

**数据源**
标记数据源：选择绑定数据源类型
标记标题：绑定model 属性中的标题属性 数据类型: String
标记经度：选择model属性中的标记点地理经度 数据类型: decimal
标记纬度：选择model属性中的标记点地理纬度 数据类型: decimal
## 操作截图
![image.png](https://file.bbscloud.com/6b28643d6aac4215a29c60a3c36d0cac/post/2021/09/03/593678754748825600.png?x-oss-process=image/resize,limit0,m_lfit,w_750)
![image.png](https://file.bbscloud.com/6b28643d6aac4215a29c60a3c36d0cac/post/2021/09/03/593678817814380544.png?x-oss-process=image/resize,limit0,m_lfit,w_750)
## 结果展示
![image.png](https://file.bbscloud.com/6b28643d6aac4215a29c60a3c36d0cac/post/2021/09/03/593678987574640640.png?x-oss-process=image/resize,limit0,m_lfit,w_750)

![Amap1.gif](https://file.bbscloud.com/6b28643d6aac4215a29c60a3c36d0cac/post/2021/09/03/593679123637862400.gif)


![Amap2.gif](https://file.bbscloud.com/6b28643d6aac4215a29c60a3c36d0cac/post/2021/09/03/593679151026667520.gif)