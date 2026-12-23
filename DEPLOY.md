# 景区门票预约与导览系统 · 部署说明

> 适用环境：Windows / Linux；JDK 11；Maven 3.8+；Tomcat 9.x；MySQL 8.x；Docker 20.10+
> 本项目固定 JavaEE8 / `javax.servlet.*`，不使用 `jakarta.*`，不使用 Tomcat10+。

## 1. 环境前提

| 组件 | 要求 | 验证版本 |
| --- | --- | --- |
| JDK | 11 | 11.0.22 |
| Maven | 3.8+ | 3.9.9 |
| Tomcat | 9.x | 9.0.116 |
| MySQL | 8.x | 8.0.39 |
| Docker | 20.10+ | 20.10 |

检查命令：`java -version`、`mvn -v`、`docker --version`。

## 2. 配置环境变量

复制 `config/application.properties.template` 为 `.env`，按需修改：

```bash
SCENIC_DB_URL=jdbc:mysql://db:3306/scenic?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai&useSSL=false&allowPublicKeyRetrieval=true
SCENIC_DB_USER=scenic_app
SCENIC_DB_PASSWORD=请修改为强密码
APP_PORT=8080
APP_CONTEXT=/scenic
```

> 不要把真实密码提交到 GitHub；仓库只保留 `.env.example` 与模板文件。

## 3. 构建

```bash
mvn clean package -DskipTests
```

产物：`target/scenic-ticket.war`。

## 4. Docker 部署（推荐）

```bash
# 初始化数据库（首次）
docker compose up -d db
docker exec -i scenic-mysql mysql -uroot -p<root密码> < db/init.sql

# 启动全部服务
docker compose up -d --build
```

服务说明：
- `scenic-mysql`：`mysql:8.0`，带 healthcheck
- `scenic-app`：`tomcat:9-jdk11`，挂载 WAR，`depends_on: service_healthy`

## 5. 外部 Tomcat9 部署（备选）

1. 停止 Tomcat9，删除旧 `webapps/scenic` 与旧 WAR；
2. 复制 `target/scenic-ticket.war` 到 `webapps`；
3. 启动 Tomcat9：`bin/startup.bat` 或 `bin/startup.sh`；
4. 访问 `http://localhost:8080/scenic/login.jsp`。

若 8080 被占用，修改 `conf/server.xml` 中 Connector 的 `port`。

## 6. 验证

```bash
curl http://<服务器IP>:8080/scenic/health
# 预期：{"status":"UP","db":"connected"}
```

浏览器打开 `http://<服务器IP>:8080/scenic/login.jsp`，使用 `staff / 123456` 登录，
新增一条预约后核销，确认列表状态变为“已核销”。

## 7. 常见问题

| 问题 | 定位 | 解决 |
| --- | --- | --- |
| `ClassNotFoundException: com.mysql.cj.jdbc.Driver` | 驱动未打包 | 确认 pom.xml 中 mysql-connector-j scope 为 runtime，重新构建 |
| `Access denied for user` | 账号或密码错误 | 检查 `.env` 中 SCENIC_DB_USER / PASSWORD |
| `Unknown database 'scenic'` | 未初始化 | 执行 `db/init.sql` |
| 404 | WAR 未解压或上下文错误 | 访问 `/scenic/`，检查 webapps 目录 |
| 容器反复重启 | MySQL 未就绪 | 已配置 healthcheck 与 depends_on，等待约 20 秒再访问 |
| JSP 报 jakarta 错误 | 混用了 Tomcat10/Jakarta JSTL | 必须使用 Tomcat9 + JSTL 1.2 |

## 8. 停止

`docker compose down`，或外部 Tomcat 执行 `shutdown.bat` / `shutdown.sh`。
