# 基于SpringBoot+Vue的商超进销存信息管理系统设计

**项目编号** `A-082`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-082，基于SpringBoot+Vue的商超进销存信息管理系统设计」。具体材料以回复为准。

## 项目简介

本系统是一套面向中小型商超企业的进销存信息管理系统，采用B/S架构（前后端分离），实现采购、入库、销售、退货、库存管理等核心业务流程的数字化管理，并提供数据统计分析和决策支持功能。

**技术栈**　Spring Boot + MyBatis（后端）、Vue3 + Element Plus（前端）、MySQL（数据库）。

#### 适用角色

- **超级管理员（admin）**　拥有所有权限，可管理用户、角色、菜单等系统配置。
- **采购员**　负责供应商管理、采购订单管理。
- **仓库管理员**　负责入库、出库、库存盘点、库存预警。
- **销售员**　负责销售订单管理、退货管理。
- **角色列表（分页、搜索**　角色名称）。
- 新增角色（角色名称、角色标识、描述）。
- "先删后增"策略简化了菜单分配的更新逻辑，避免了复杂的差异比对操作。事务注解确保删除和插入操作的原子性，防止中间状态导致的数据不一致。

#### 核心功能

**用户管理**

- **用户列表（分页、搜索**　用户名/角色/状态）。
- 新增用户（用户名、密码、真实姓名、手机号、邮箱、角色、状态）。

**菜单管理**

新增菜单（菜单名称、路径、图标、排序、父级菜单、类型：目录/菜单）。菜单根据角色权限动态获取。注：菜单管理和分配菜单中隐藏"菜单管理"选项。

新增分类（分类名称、父级分类、排序、描述）。

新增商品（商品编码、名称、分类、规格、单位、进价、售价、图片上传、描述、状态）。

新增供应商（名称、联系人、电话、邮箱、地址、描述）。

新增客户（名称、联系人、电话、邮箱、地址、会员等级、描述）。

**采购订单管理**

- **采购订单列表（分页、搜索**　订单号/供应商/状态/日期范围）。
- **新增采购订单（供应商、采购商品明细**　商品、数量、单价、金额、备注）。
- 编辑采购订单（待审核状态下）。
- **采购订单状态**　待审核→已审核→已入库。

**采购入库**

- **入库单列表（分页、搜索**　入库单号/日期范围）。
- 根据已审核的采购订单生成入库单。
- 确认入库（自动更新库存数量）。

- **新增销售订单（客户、销售商品明细**　商品、数量、单价、金额）。

**销售退货管理**

- **新增退货单（关联销售订单、退货商品明细**　商品、数量、原因）。
- 确认退货入库（自动增加库存）。

- **显示**　商品信息、当前库存、预警阈值、库存状态。

预警状态标识（正常/偏低/紧急）。

新增盘点单（选择盘点商品、录入实际数量）。

**数据统计模块（首页仪表盘）**

- **采购统计图（柱状图）**　近7天/30天采购金额统计。
- **库存预警统计（饼图）**　正常/偏低/紧急库存占比。
- **今日数据概览（数字卡片）**　今日销售额、今日采购额、库存总量、预警商品数。
- **近期采购/销售对比（双轴图）**　采购与销售金额对比趋势。

上传/更换头像（上传组件，同步显示在右上角）。

#### 业务流程与规则

- **确认入库**　仓库管理员收到实际到货的商品后，在系统中对采购入库单进行确认入库操作，核对商品的品种和数量。

- **管理员审核**　管理员对销售订单进行审核，检查订单信息是否准确。审核通过后订单状态变更为"已审核"，审核驳回则退回销售员修改。

- **管理员审核**　管理员审核退货申请，判断退货是否合理。审核通过则进入退货入库环节，审核驳回则退货流程终止。

- **调整库存**　盘点确认后，系统根据盘点差异自动调整库存数量，使系统库存与实际库存保持一致，同时生成库存变动记录。

用户登录是系统所有业务操作的前提，登录成功后系统会根据用户角色动态加载菜单权限。

#### 系统设计

ECharts：百度开源的数据可视化库，支持折线图、柱状图、饼图等多种图表类型，配置灵活，渲染性能优秀，适合构建数据看板。

## 界面截图

[![演示视频 00:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/01.jpg)
[![用户登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-082/10.jpg)

图片来自项目原始截图、演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-082」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
