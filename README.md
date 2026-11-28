# Zincoid

个人站点后端：Spring Boot 服务，为独立前端 [Zincoid-vue](https://github.com/Zincoid/Zincoid-vue) 提供 REST API（`/api`）、文件（`/uploads`）和缩略图（`/thumbnails`），并负责 Markdown 渲染、JWT 鉴权与文件访问控制。线上地址：[zincoid.online](https://zincoid.online)。

## 技术栈

Java 25 · Spring Boot 4.1 · MyBatis-Plus · MySQL · JJWT · MapStruct · Lombok · Flexmark · GitHub API · Spring Mail

Maven 项目，使用 Maven Wrapper（`mvnw`），无需预装 Maven。

## 功能

- 用户与鉴权：注册 / 登录、JWT + HttpOnly Cookie、BCrypt、邮箱验证码
- 文章：Markdown 渲染（Flexmark）、评论、点赞
- 动态与聊天：@ 提及、图片 / 文件上传、SSE 实时消息、@ai 自动回复
- 仓库：代码 / 媒体 / 文件仓库、访问授权、GitHub 信息抓取
- 后台管理：用户、数据、系统配置
- 文件：缩略图生成、按权限控制访问

## 配置

profile 配置放在项目根目录（**不在** `src/main/resources`），不会被打进 jar：

| 文件 | 用途 | Git |
| --- | --- | --- |
| `application-dev.yml` | 本地开发 | 忽略 |
| `application-prod.yml` | 生产部署 | 忽略 |
| `application-prod.yml.template` | 复制为 `application-prod.yml` 后填写 | 跟踪 |

`application.yml` 保留在 classpath，默认激活 `prod`，并引用 `${zincoid.*}` 里的值。

Spring Boot 会从**工作目录**加载外部配置（`./application.yml`、`./application-{profile}.yml`、`./config/`），优先级高于 classpath，所以要在配置文件所在目录启动。

## 开发

> 需要 **JDK 25+**，并先在 MySQL 建好库。

```bash
# 1. 在 application-dev.yml 中填写数据库等配置
# 2. 在项目根目录启动，确保外部配置被加载
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

默认监听 `http://localhost:8080`（由 `zincoid.port` 决定）。前端 `Zincoid-vue` 的 Vite 开发服务器会把 `/api`、`/uploads`、`/thumbnails` 代理到这里。

## 构建

```bash
./mvnw package -DskipTests
# 产物：target/zincoid-backend.jar
```

## 部署

```bash
# 1. 打包
./mvnw package -DskipTests

# 2. 上传 jar 和生产配置到同一目录
scp target/zincoid-backend.jar application-prod.yml \
    zincoid@zn-server:/home/zincoid/application/zincoid/

# 3. 在服务器上从该目录启动（prod 是默认 profile）
screen -dmS zn bash -c "cd /home/zincoid/application/zincoid && java -jar zincoid-backend.jar"
```

查看 / 进入会话：`screen -ls`、`screen -r zn`（暂时退出用 `Ctrl-A`，再按 `D`）。

> `./application-prod.yml` 按**工作目录**解析，而不是 jar 所在目录；也可以加 `--spring.config.additional-location=file:/home/zincoid/application/zincoid/` 显式指定。

前端静态文件由 nginx 托管（配置在 `/home/zincoid/nginx`），`/api`、`/uploads`、`/thumbnails` 反代到 `localhost:8080`；HTTPS 证书由 acme.sh + Let's Encrypt 自动续期。

## 目录结构

```
src/main/java/com/zincoid/me/
├── controller/     # REST 接口
├── service/        # 业务逻辑
├── mapper/         # MyBatis-Plus Mapper
├── model/          # PO / VO / DTO / 枚举
├── converter/      # MapStruct 转换
├── module/         # 核心组件（JWT、AI 工具等）
├── configuration/  # Web / MyBatis 等配置
├── interceptor/    # 鉴权、文件访问拦截器
├── filter/         # 请求过滤器
├── exception/      # 全局异常处理
├── validation/     # 自定义校验
└── utils/          # 工具类

src/main/resources/
├── application.yml # 主配置（激活 profile、引用 ${zincoid.*}）
└── mysql/          # schema.sql
```
