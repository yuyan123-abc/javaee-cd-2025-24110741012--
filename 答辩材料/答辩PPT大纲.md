# 答辩 PPT 大纲 · 景区门票预约与导览系统

| 项目 | 内容 |
| --- | --- |
| 姓名 / 学号 | 黄钰艳 / 24110741012 |
| 题目编号 | （待填：问卷星抽题编号） |
| 答辩时长 | 共 10 分钟：陈述与演示 6 分钟（其中设计陈述 3 分钟 + 系统演示 2 分 20 秒）+ 质询 4 分钟 |
| 对应评分项 | 陈述与设计说明 6 分 · 系统演示与运行验证 10 分 · 质询应答 14 分 |

> 建议做 7 页 PPT，设计陈述按 3 分钟控时（约每页 25 秒），演示部分切到浏览器，不要照读 PPT。

## 第 1 页 · 封面（开场 40 秒内）
- 题目：景区门票预约与导览系统
- 姓名、学号、班级、题目编号、指导老师
- 一句话定位：面向景区入园窗口，实现"门票→预约→导览→核销"业务闭环

## 第 2 页 · 业务背景与需求取舍（陈述）
- 场景：景区窗口工作人员代为办理预约与入园核销
- 核心角色：工作人员 STAFF（单角色）
- **主动放弃的范围及理由**：在线支付、游客自助注册、短信通知、多景区后台——不在必备功能内，控制范围、集中做好闭环
- 必备功能 6 项 + 健康检查扩展 1 项；业务规则 BR-01~04

## 第 3 页 · 总体架构与数据流（陈述，配一张图）
- 三层架构：Web（9 个 `@WebServlet` + 2 个 Filter）→ Service（ReservationService / CheckinService）→ DAO（4 个 DAO + DBUtil）→ MySQL8
- 控制层不直连数据库；JSP 视图放 `WEB-INF/views` 不直接暴露
- 一笔预约的数据流：`/reservations/add` → `ReservationService.create`（校验 BR-01/02/03）→ `ReservationDAO.insert` + `TicketDAO.decreaseStock` → 重定向 `/reservations`

## 第 4 页 · 关键技术决策与代价（陈述，ADR 摘要）
| 决策 | 放弃的方案 | 理由 / 代价 |
| --- | --- | --- |
| JavaEE8 Servlet+JSP+JDBC | SpringBoot3 | 基线固定 `javax.*`/Tomcat9；代价是样板代码多，但调用链可控 |
| 手写 JDBC + PreparedStatement | MyBatis/Hibernate | 5 张表，ORM 收益低；参数化 SQL 明确防注入 |
| HttpSession + Filter 鉴权 | Spring Security | 单角色够用；代价是账号暂硬编码，待接入 `app_user` |
| Docker Compose + healthcheck | 本机手工部署 | 固化版本、搭档可独立复现；解决启动竞态 |

## 第 5 页 · 数据库与接口设计（陈述）
- 5 张表：`ticket`、`reservation`、`checkin`、`guide`、`app_user`；E-R 关系：ticket 1—N reservation，reservation 1—0/1 checkin
- 3NF、外键保证引用完整性、主键与外键索引匹配查询
- 接口：8 个路由统一 UTF-8、业务错误用 `error` 属性返回中文提示、`/health` 返回 JSON

## 第 6 页 · 测试与部署验证（陈述）
- 21 个测试用例覆盖主流程、BR-01~04、异常边界与部署复现；登记并闭环 6 项缺陷
- Docker 一键部署，经搭档 `ascend-99` 独立复现成功（双向部署）
- **已知改进点（实事求是）**：预约与扣库存未纳入同一事务、账号硬编码，列为后续加固

## 第 7 页 · AI 使用说明（陈述，主动说明）
- 工具：通义灵码 + DeepSeek；工作流：AI 生成 → 逐行审查 → 运行验证 → 记录
- 用在：Servlet/DAO/SQL/JSP 骨架、报错解释、部署配置比选
- **拒绝的 AI 建议**：JakartaEE/Tomcat10、SpringBoot3、`mysql:latest`、密码硬编码、SQL 拼接
- 留痕：`AI_LOG.md`（9 条）与 `docs/AI_IDEA.md`；本人可解释全部核心代码

## 演示环节提示（切浏览器，2 分 20 秒）
按 [演示脚本.md](演示脚本.md) 走通一条主流程，并准备评委指定操作（新增/查询/异常输入）。

## 质询环节准备（4 分钟，评委≥3 问）
高频问题与答法见 [质询应答要点.md](质询应答要点.md)，重点准备：需求来源、架构取舍、代码调用链、测试结论、AI 使用、安全与合规。
