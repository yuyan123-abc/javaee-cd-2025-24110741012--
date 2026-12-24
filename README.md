# 景区门票预约与导览系统

| 项目 | 内容 |
| --- | --- |
| 姓名 / 学号 | 黄钰艳 / 24110741012（24软件工程1班） |
| 题目编号 | （待填：问卷星抽题编号，以《选题确认单》为准） |
| 题目名称 | 景区门票预约与导览系统（门票／预约／导览／核销） |
| 技术基线 | JavaEE8（`javax.*`）／Tomcat9／JDK11／MySQL8 |

游客在线预约景区门票、浏览导览路线，入园时由工作人员核销电子凭证，后台可查看预约与核销状态。

## 技术栈

- JavaEE8：`javax.servlet.*`、JSP 2.3、JSTL 1.2、Servlet 4.0
- Tomcat9 / JDK11 / Maven 3.8+ / MySQL8
- JDBC + PreparedStatement + DAO 分层
- Docker 容器部署（Tomcat9 镜像 + MySQL8 容器）

> 本项目不使用 `jakarta.*`、不使用 Tomcat10+、不使用 SpringBoot。

## 核心功能

- 门票列表与库存展示（Ticket）
- 预约新增与状态查询（Reservation）
- 导览路线查看（Guide）
- 凭证核销与重复核销拦截（Checkin）
- Session 登录鉴权、UTF-8 编码过滤器、健康检查端点

## 业务规则

1. 预约日期不能早于当前日期；
2. 同一凭证核销后不可重复核销；
3. 门票库存为 0 时不允许新增预约。

## 本地开发启动

```bash
# 1. 初始化数据库
mysql -u root -p < db/init.sql
# 2. 构建
mvn clean package -DskipTests
# 3. 将 target/scenic-ticket.war 复制到 Tomcat9/webapps，启动 Tomcat
# 4. 访问
http://localhost:8080/scenic/login.jsp
```

演示账号：`staff / 123456`

## 部署

完整从零部署步骤见 [DEPLOY.md](DEPLOY.md)。

## 配对部署验证

本项目与搭档 `ascend-99`（class-grade-manager）完成了双向独立部署确认：搭档依据 [DEPLOY.md](DEPLOY.md) 在其 Docker 20.10 环境中从零启动本项目并走通登录、预约与核销主流程；本人也在本机独立部署了搭档项目。部署环境、命令级步骤、遇到的问题及排查过程详见实验六、实验七报告（`reports/` 目录）。

## 目录说明

```
db/                 建库脚本与初始化数据（init.sql）
docs/
  需求/             需求规格说明书（v0.1、v0.2）
  设计/             架构设计说明书、数据库设计说明书、接口清单
  测试/             测试用例集、测试报告（含缺陷登记与回归记录）
  AI_IDEA.md        AI 选题与生成过程记录
答辩材料/            答辩PPT大纲、演示脚本、AI使用说明、质询应答要点
src/                工程源码（web/service/dao/entity/util 分层）
config/             配置模板
reports/            实验一~八原始作业报告（过程素材）
AI_LOG.md           AI 协作逐条记录
工程总结报告.md      工程复盘与改进
DEPLOY.md           从零部署说明
```

## AI 工具使用声明

本项目为 AI 友好型课程作业，使用 **通义灵码（IDE 插件）** 与 **DeepSeek 网页版** 辅助生成 Servlet/DAO 骨架、SQL、JSP 片段及报错解释，并对架构方案、核心业务规则与部署配置进行过 AI 比选。所有 AI 产出均经人工审查、运行验证与修改，L2 级实质性协作逐条记录于 [AI_LOG.md](AI_LOG.md)，选题与冲突记录见 [docs/AI_IDEA.md](docs/AI_IDEA.md)。本人可完整解释全部核心代码与设计取舍。

## 文档导航

- 需求：[需求规格说明书](docs/需求/需求规格说明书.md)
- 设计：[架构设计说明书](docs/设计/架构设计说明书.md) · [数据库设计说明书](docs/设计/数据库设计说明书.md) · [接口清单](docs/设计/接口清单.md)
- 测试：[测试用例集](docs/测试/测试用例集.md) · [测试报告](docs/测试/测试报告.md)
- 部署：[DEPLOY.md](DEPLOY.md)
- 总结：[工程总结报告](工程总结报告.md) · [AI_LOG.md](AI_LOG.md)
- 答辩：[答辩PPT（.pptx）](答辩材料/景区门票预约与导览系统-答辩PPT.pptx) · [答辩PPT大纲](答辩材料/答辩PPT大纲.md) · [演示脚本](答辩材料/演示脚本.md) · [AI使用说明](答辩材料/AI使用说明.md) · [质询应答要点](答辩材料/质询应答要点.md) · [质询应答口播稿](答辩材料/质询应答口播稿.md)
