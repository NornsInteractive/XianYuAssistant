# 闲鱼自动化管理系统

[English](README.en.md)

Java 21 / Spring Boot 3.5.7 / Vue 3 项目，面向账号、商品、消息、订单管理，含回复/发货规则、知识库和 AI 回答测试。原作者 [IAMLZY2018](https://github.com/IAMLZY2018/XianYuAssistant)，参考 [xianyu-auto-reply](https://github.com/zhinianboke/xianyu-auto-reply)。本仓库不代表平台官方认证或许可，使用必须符合平台规则及个人授权。

## 截图
![数据面板](docs/images/1.png)
![连接管理](docs/images/2.png)
![商品管理](docs/images/3.png)
![回复](docs/images/4.png)
![发货配置](docs/images/6.png)
![发货记录](docs/images/7.png)
![自动回复](docs/images/8.png)
![设置](docs/images/9.png)

## 本地开发与验证
使用 Java 21、SQLite 3.42+、Node.js/npm、Maven wrapper。建议隔离环境：
```bash
cd vue-code
npm install
npm run build
cd ..
./mvnw clean package -DskipTests
```
target/ 中的 JAR 用本地 Java 启动，默认 localhost:12400，确认后台可访问。使用 Docker 20.10+ 时请独立测试，备份原持久化 /app/dbdata 和 /app/logs；勿随意更改路径，保留 SQLite、知识库和日志。升级前停止服务并备份，检查版本。

先不连接真实账号，使用无个人信息的测试记录与回答测试，真实消息、自动发货和回复默认关闭。只管理自己拥有、明确获授权且平台允许的账号；不绕过正常登录验证、反滥用控制，不发送骚扰或未经许可的消息，不公开 Cookie、Token、API key 或客户数据。验证失败走平台正常认证。AI 供应商配置可能产生费用，先人工确认回答规则。

后端 Java-WebSocket、MyBatis-Plus、SQLite、Spring AI，前端 Vue/TypeScript/Element Plus/Vite/Pinia。历史 v1.1.0 和 v1.0.10 有商品同步、AI 测试、过期通知、响应式界面优化等；上游详情见 [上游项目](https://github.com/IAMLZY2018/XianYuAssistant)。[Apache 2.0 许可证](LICENSE)；原文定位学习交流。此次未运行生产账号或重新发布。
