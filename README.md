# 乐器租赁与维修工单管理系统

**项目编号** `040`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 040，乐器租赁与维修工单管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

系统面向乐器门店、培训机构或社团，管理一物一码乐器、配件、租赁预约、线下押金与租金、出库交接、续租、归还验收、损坏赔偿、保养和维修工单。系统不接入线上支付。

#### 适用角色

- **客户**　浏览可租乐器、提交预约、续租、报修、归还和查看线下费用台账。
- **门店营业员**　审核预约、登记押金/租金、办理交接、归还检查和退还押金状态。
- **维修技师**　接单、检测、报价、维修、试奏检验和记录零件。
- **门店管理员**　维护乐器、价格、仓位、保养计划、备件库存、权限和统计。

#### 核心功能

- **乐器台账**　编号、类型、品牌、型号、级别、尺寸、购置价、成色、附件、仓位和状态。
- **乐器预留**　审核通过后锁定乐器和配件，线下押金未登记前不得出库。
- **出库交接**　记录外观、功能、编号、配件、已有划痕、照片和双方确认。
- **续租管理**　客户申请新归还日，系统检查后续预约与保养冲突，生成补租金。

关联区域展示租赁乐器与租赁与维修工单的上下游关系。点击关联编号在新页签或抽屉打开详情。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **出入库检查单**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **维修生命周期**　单独呈现“乐器状态评分与维护周期”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

空状态说明产生原因和下一步操作，例如“当前筛选条件下无记录，清空筛选或新建租赁与维修工单”。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **租赁**　待审核→待押金→待交接→租用中→待归还验收→已完成。
- 续租只有在无后续冲突且未存在未处理故障时可通过。
- 押金状态只能在归还验收、逾期和赔偿处理完成后转为已退还。

- **主流程**　预约租赁→合同确认→出库检查→租赁中→归还验收→维修/入库。

**创新点：乐器状态评分与维护周期**

系统根据外观、音准、关键部件、累计租期、维修次数和最近保养时间生成状态分，低于阈值时禁止再次出租并自动创建保养建议。结果页同时展示“推荐结果、主要影响因素、未满足条件、可改进项”，不能只显示红黄绿标签。看板统计推荐采纳率、人工调整率和后续业务结果，用于验证创新模块是否有效。

#### 系统设计

**技术要求**

乐器图片、身份材料、交接、损坏、维修前后照片和线下收款凭证使用上传。租金、押金、逾期费和赔偿使用后端精确计算，只记录线下状态。

#### 可演示的业务场景

**统计与验收**

统计乐器类型、利用率、租期、逾期率、租金台账、损坏率、维修费用、高频故障和客户评价。验收覆盖可租日历、乐器/配件锁定、线下押金、出库交接、续租冲突、租期报修、归还对比、赔偿和维修验收。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/040/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「购买项目 040」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
