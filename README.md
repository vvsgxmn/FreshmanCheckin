# 基于SpringBoot+Vue的新生入学报到系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向高校迎新场景的数字化入学报到平台，针对线下报到核验排队久、财务缴费与绿色通道审批繁琐、宿舍床位分配不透明、抵校接站调度缺乏实时行程数据以及现场咨询拥堵等问题，将传统的线下集中办理拆解为“线上前置办理 + 线下扫码一键核验”协同模式。新生在抵校前即可在线完成信息采集、费用缴纳或绿色通道申请、自主选宿与抵校行程登记，管理端实时掌握各学院报到进度并完成材料预审与现场核验，形成完整迎新闭环。

系统采用 Spring Boot、MyBatis-Plus、MySQL 与 Vue 3、TypeScript 前后端分离架构，通过 JWT 令牌与路由守卫严格隔离新生与管理员双端权限。内置报到进度联动引擎自动生成 CK 前缀电子报到码并实时同步五大环节状态，支持事务级宿舍床位防超卖与性别隔离分配、绿色通道审批自动缓缴学费及 ECharts 多维数据看板，适合作为毕业设计、课程设计与高校迎新业务参考。

## 主要功能模块

- **统一认证与角色分流**：支持学号/账号密码登录与新生自主注册，注册时自动初始化五大报到环节与电子报到码；通过 JWT 令牌、后端接口拦截器与前端路由守卫严格隔离新生端与管理端权限
- **新生报到首页与电子核验码**：展示个人学籍名片、专属 CK 前缀电子报到核验码及总体报到进度条，通过五大环节状态卡片快捷跳转对应办理页，并同步浏览最新置顶迎新公告
- **信息采集与档案审核**：新生核对只读学籍信息，填报身份证、生源地与紧急联系人并上传一寸证件照及录取通知书照片；管理员查验双证材料并执行核验通过或驳回，驳回意见实时回显至新生端
- **费用缴纳与账单管理**：汇总个人应收、已缴与待缴金额，支持学费、住宿费、教材费及体检医保费账单在线模拟缴费；管理员可按新生开具新账单、检索全校缴费记录并执行线下收款核销
- **绿色通道申请与联动审批**：新生可按助学贷款、学费缓缴或困难补助类型提交申请并上传证明材料；管理员审核通过后，系统在同一事务内自动将未缴学费账单置为缓缴状态并同步完成缴费环节
- **宿舍选配与房源退宿管控**：新生按楼栋与性别筛选全校房源并在线一键选宿，系统基于事务与性别隔离规则自动分配首个空闲床位并展示同寝室友；管理员支持房源增删改查及退宿释放床位
- **抵校行程登记与接站调度**：新生填报交通方式、抵达站点、车次航班、预计抵校时间、随行行李及校车接站需求；接站人员按交通方式与状态筛选行程，依次标记抵站与完成接站入校
- **电子报到码现场核验**：迎新点管理员通过电子报到码、学号或姓名快速检索新生，直观核对前四项线上环节完成情况与总进度，一键现场确认完成核验并记录经办人与核验时间
- **迎新数据可视化看板**：管理端展示应报到人数、总体报到率、宿舍床位占用与累计实收学杂费四大 KPI 及待办提醒，集成 ECharts 呈现学院报到进度、五大环节完成情况与抵校交通分布
- **迎新指南与咨询答疑**：支持公告分类筛选、关键词检索、置顶发布、草稿管理与封面上传并累计浏览量；新生可在线提交报到疑问并查阅常见答疑精选，管理员集中回复与维护问题记录
- **用户账号与个人中心**：管理员支持全量用户检索、新增编辑账号、分配角色与启停状态；新生与管理员均可在个人设置中上传更换头像、修改姓名手机号及重置登录密码

## 技术架构

- **后端**：Spring Boot + MyBatis-Plus + JWT
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/freshmancheckin/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/freshmancheckin/%E6%96%B0%E7%94%9F%E6%8A%A5%E5%88%B0%E9%A6%96%E9%A1%B5.png" alt="新生报到首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/freshmancheckin/%E4%BF%A1%E6%81%AF%E9%87%87%E9%9B%86.png" alt="信息采集" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/freshmancheckin/%E8%B4%B9%E7%94%A8%E7%BC%B4%E7%BA%B3.png" alt="费用缴纳" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/freshmancheckin/%E5%AE%BF%E8%88%8D%E9%80%89%E9%85%8D.png" alt="宿舍选配" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/freshmancheckin/%E7%AE%A1%E7%90%86%E5%91%98%E6%95%B0%E6%8D%AE%E7%9C%8B%E6%9D%BF.png" alt="管理员数据看板" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/freshmancheckin/%E6%96%B0%E7%94%9F%E6%A1%A3%E6%A1%88%E5%AE%A1%E6%A0%B8.png" alt="新生档案审核" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/freshmancheckin/%E7%8E%B0%E5%9C%BA%E6%A0%B8%E9%AA%8C.png" alt="现场核验" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/freshmancheckin/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/freshmancheckin/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/freshmancheckin/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
