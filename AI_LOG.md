# AI 协作记录（AI_LOG）

| 项目 | 内容 |
| --- | --- |
| 姓名 / 学号 | 黄钰艳 / 24110741012 |
| 使用工具 | 通义灵码（IDE 插件，2025.3 版本）、DeepSeek 网页版 |
| 使用分级 | L1 自由使用（补全/查语法/解释报错/测试骨架，README 已声明）；L2 须声明（架构比选、需求拆解、设计草案、核心业务规则、重构方案，逐条记录如下） |
| 工作流 | AI 生成 → 逐行审查（正确性/安全性/可维护性）→ 运行验证 → 记录 |

> 说明：本文件逐条记录实质性 AI 协作，条目与实验四~八及对应提交内容对应；原始选题与 prompt 详见 `docs/AI_IDEA.md`。

## 逐条记录

| # | 时间（实验） | 工具 | 目的 | 提示要点 | 产出摘要 | 采纳与修改情况 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 实验四 | 通义灵码 | 生成 `TicketListServlet` + `TicketDAO` 骨架 | "用 JavaEE8 的 javax.servlet.* 写 TicketListServlet 连接 MySQL8 查询 ticket 表转发 JSP" | 生成 `@WebServlet("/tickets")` 与 DAO 片段，但初始用 `jakarta.servlet.http.HttpServlet`，DAO 中密码硬编码 `123456` | 部分采纳：import 改回 `javax.*`；密码改为环境变量 `SCENIC_DB_PASSWORD`；补全 try-with-resources。验证 `mvn clean package` 通过 |
| 2 | 实验四 | DeepSeek | 生成 `db/init.sql` 建库脚本与初始化数据 | "按门票/预约/导览/核销/用户实体生成 MySQL8 建表语句与初始数据，使用 utf8mb4、InnoDB" | 生成 5 张表 DDL 与初始数据，但外键、默认值与约束不完整 | 采纳并逐项修改：①补齐外键 `reservation.ticket_id→ticket.id`、`checkin.reservation_id→reservation.id`；②`reservation.status` 设为 `NOT NULL DEFAULT '已预约'`；③`ticket.stock` 设为 `NOT NULL DEFAULT 0` 并在扣减 SQL 加 `AND stock>0` 防超卖；④统一 `utf8mb4` / `utf8mb4_unicode_ci` 与 InnoDB；⑤补充 3 条门票、2 条导览、1 个 staff 初始数据。产物 `db/init.sql`，执行后一键建库成功 |
| 3 | 实验四 | 通义灵码 | 生成 JSTL 列表 JSP 片段 | "用 JSTL 1.2 遍历门票列表" | 生成 `<c:forEach>` 列表片段 | 采纳，加入空列表提示与 UTF-8 编码 |
| 4 | 实验四 | 通义灵码 | 版本升级建议审查 | 询问是否升级 `jakarta.servlet-api 6.0` + Tomcat10、SpringBoot3 | 建议升级到 JakartaEE/SpringBoot3 | **拒绝**：违反 JavaEE8 基线，保留 `javax.servlet-api 4.0.1` + Tomcat9 + Maven WAR，登记于冲突记录 |
| 5 | 实验五 | DeepSeek | 生成核心业务规则代码 | "生成预约新增与库存扣减逻辑" | 生成 `ReservationService.create`，但允许预约过去日期 | 部分采纳：增加 `visitDate.isBefore(LocalDate.now())` 校验与姓名非空校验，形成 BR-01/02 |
| 6 | 实验五 | 通义灵码 | 代码安全审查 | "审查 DAO 的 SQL 与密码处理" | 指出字符串拼接 SQL 与硬编码密码 | 采纳：全部改 `PreparedStatement` 占位符，密码走环境变量；拒绝把密码写进 compose 的"简化"建议 |
| 7 | 实验五 | DeepSeek | 生成 Docker 部署配置草稿 | "生成 Docker Compose 一键部署 MySQL + 应用" | 生成 compose，但用 `mysql:latest` 且建议 SpringBoot3 镜像 | 部分采纳：固定 `mysql:8.0`、`tomcat:9-jdk11`，加 healthcheck 与 `depends_on: service_healthy` |
| 8 | 实验七 | 通义灵码 | 部署配置加固 | "JavaEE8 + Tomcat9 项目 Docker Compose 一键部署草稿" | 给出 `mysql:latest` 并建议 SpringBoot3 镜像 | 部分采纳：改为固定版本、外置环境变量、`${APP_PORT:-8080}`；拒绝 SpringBoot 镜像 |
| 9 | 实验七 | 通义灵码 | 部署后验证手段 | "如何快速验证容器部署成功" | 建议增加健康检查端点 | 采纳：新增 `HealthCheckServlet`（`/health` 返回 `{"status":"UP","db":"..."}`），`DEPLOY.md` 补 curl 命令 |

## 未采纳的 AI 建议汇总

| 建议 | 判断依据 | 处置 |
| --- | --- | --- |
| 升级 `jakarta.servlet-api 6.0` / Tomcat10 | 违反 JavaEE8 / `javax.*` 基线，破坏已有代码 | 拒绝 |
| 改用 SpringBoot 3 简化部署 | 课程要求传统 Servlet/JSP + WAR 分层 | 拒绝 |
| `mysql:latest` / `mysql:5.7` | 基线要求 MySQL8，latest 不可复现 | 改为 `mysql:8.0` |
| 把数据库密码写进 `docker-compose.yml` | 安全要求 + `DEPLOY.md` 不泄露凭据 | 拒绝，改环境变量注入 |
| DAO 字符串拼接 SQL / 硬编码密码 | SQL 注入与口令泄露风险 | 拒绝，改 `PreparedStatement` + 环境变量 |

## 合规声明

本项目未整包提交 AI 生成项目，未伪造运行结果、测试数据或提交时序，未照读 AI 生成的答辩脚本；所有 AI 产出均经人工审查、运行验证并记录修改，本人可解释全部核心代码的设计与调用链。
