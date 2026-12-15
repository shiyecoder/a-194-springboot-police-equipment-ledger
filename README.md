# 基于SpringBoot+Vue的警用装备台账管理系统设计与实现

**项目编号** `A-194`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-194，基于SpringBoot+Vue的警用装备台账管理系统设计与实现」。具体材料以回复为准。

## 项目简介

本系统旨在实现警用装备入库、出库、盘点、养护、溯源、统计的全流程数字化管理，替代传统人工台账管理模式，解决信息更新滞后、数据统计效率低、装备溯源困难、台账易出现人为误差等问题，提升装备台账管理的精准度和工作效率。

因此，开发一套集装备入库、出库、盘点、养护、溯源、统计于一体的警用装备台账管理系统，对于提升装备管理效率、保障装备安全使用具有重要的现实意义。

#### 适用角色

- **系统管理员**　拥有系统全部权限，负责用户管理、角色权限配置、系统参数设置、数据字典维护等。
- **装备管理员**　负责装备的入库登记、出库审批、库存盘点、养护管理、报废处理等日常台账管理工作。
- **普通民警**　可申请领用/归还装备、查看个人装备记录、提交装备报修等。
- **新增角色**　创建角色并分配菜单权限（勾选可访问的功能菜单）。
- **权限校验**　前端根据角色动态渲染菜单。后端接口做权限校验，防止越权访问。

#### 核心功能

- **装备详情**　查看装备的完整信息，包含全部流转记录（入库、出库、领用、归还、养护、报废等历史）。

- **分类列表**　树形结构展示装备分类（支持二级分类），如：武器类-手枪、防护类-防弹衣、通信类-对讲机、交通类-警车配件等。

**入库管理模块**

- **入库单列表**　分页展示所有入库记录，支持按时间范围、装备名称、入库类型等筛选。
- **新增入库单**　录入入库信息：入库单号（自动生成）、入库类型（采购入库/调拨入库/归还入库/其他）、装备选择、入库数量、入库仓库、供应商/来源、经办人、入库日期、备注。

- **新增出库单**　录入出库信息：出库单号（自动生成）、出库类型（领用出库/调拨出库/报废出库/其他）、装备选择、出库数量、出库仓库、领用人/去向单位、经办人、出库日期、备注。

**领用与归还管理模块**

- **领用记录**　展示所有领用记录，显示领用人、装备、数量、领用日期、预计归还日期、状态（领用中/已归还）。
- **归还登记**　装备管理员对已领用装备进行归还登记，记录归还日期、装备状况，自动生成入库单。

- **创建盘点任务**　选择盘点仓库、盘点范围（全部/按分类），生成盘点单，自动填入系统账面数量。

**装备养护管理模块**

- **养护计划列表**　展示所有装备的养护计划，支持按装备名称、养护状态、到期时间筛选。
- **养护到期提醒**　系统自动计算养护到期日，首页看板展示7天内即将到期的养护任务。
- **养护记录登记**　记录每次养护的执行情况：养护日期、养护人员、养护内容、装备状况、备注。

**装备溯源查询模块**

- **装备全生命周期查询**　输入装备编号或名称，以时间线形式展示该装备从入库到当前的全部流转记录。
- **流转记录包含**　入库记录、出库记录、领用记录、归还记录、养护记录、盘点记录、报废记录。

- **日志记录**　自动记录关键操作：登录/登出、装备增删改、入库/出库操作、审批操作、用户管理等。

#### 系统设计

- **其他**　Lombok、Hutool工具库、POI（Excel导出）、Knife4j（接口文档）。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![用户登录页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/01.jpg)
[![系统管理员主界面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/02.jpg)

[![数据看板首页截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/03.jpg)
[![装备信息管理页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-194/10.jpg)

图片来自项目原始截图、项目文档中的界面图。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
