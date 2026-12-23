# AI 使用说明（答辩提交材料）

| 项目 | 内容 |
| --- | --- |
| 姓名 / 学号 | 黄钰艳 / 24110741012 |
| 使用工具 | 通义灵码（IDE 插件，2025.3）、DeepSeek 网页版 |
| 使用分级 | L1 自由使用已在 README 声明；L2 实质性协作逐条记录于 `AI_LOG.md` |

## 1. 用了哪些工具、用在哪

- **代码骨架生成**：Servlet、DAO、Entity 模板与 JSP/JSTL 列表片段（通义灵码）；
- **SQL 与报错解释**：建表语句、初始化数据、`ClassNotFoundException` 等报错解释（DeepSeek / 通义灵码）；
- **方案比选与部署配置**：架构方案对比、docker-compose 草稿、部署加固建议。

## 2. 工作流（生成—审查—验证—记录）

AI 生成 → 逐行人工审查（正确性 / 安全性 / 可维护性）→ 运行验证（`mvn clean package`、功能回归、外部访问验证）→ 在 `AI_LOG.md` 记录 prompt 摘要、AI 输出、人工修改点与理由。未经审查与验证的代码绝不写入结论。

## 3. 主要人工修改（体现不是照抄）

| AI 原始输出 | 人工修改 | 理由 |
| --- | --- | --- |
| `jakarta.servlet.http.HttpServlet` | 改回 `javax.servlet.*` | 课程基线禁止 `jakarta.*`，Tomcat9 不兼容 |
| DAO 字符串拼接 SQL、硬编码 `password=123456` | 改 `PreparedStatement` + 环境变量 `SCENIC_DB_PASSWORD` | 防注入、防口令泄露 |
| `ReservationService` 允许预约过去日期 | 增加 `visitDate.isBefore(LocalDate.now())` 校验 | 业务规则 BR-01 |
| `mysql:latest` / `mysql:5.7` | 固定 `mysql:8.0`、`tomcat:9-jdk11` | 基线要求、可复现 |
| 密码写进 compose"简化部署" | 拒绝，改 `.env` 环境变量注入 | 安全与可复现要求 |

## 4. 明确拒绝的 AI 建议

升级 `jakarta.servlet-api 6.0` + Tomcat10、改用 SpringBoot 3、使用 `mysql:latest`、密码硬编码、SQL 字符串拼接——均因违反 JavaEE8 基线或安全要求而拒绝，并记录于 `docs/AI_IDEA.md` 冲突表与 `AI_LOG.md`。

## 5. 合规声明

未整包提交 AI 生成项目，未伪造运行结果、测试数据与提交时序，未照读 AI 生成的答辩陈述与问答脚本；本人能完整解释全部核心代码的设计、调用链与取舍理由。

> 完整逐条记录见 [AI_LOG.md](../AI_LOG.md) 与 [docs/AI_IDEA.md](../docs/AI_IDEA.md)。
