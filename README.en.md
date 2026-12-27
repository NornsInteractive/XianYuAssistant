# XianYuAssistant

[简体中文 / upstream reference](README.md)

Java 21/Spring Boot 3.5.7 and Vue 3/Element Plus shop-assistance project. Credits: [IAMLZY2018](https://github.com/IAMLZY2018/XianYuAssistant), [xianyu-auto-reply](https://github.com/zhinianboke/xianyu-auto-reply). UI covers message/product/order views, opt-in reply/delivery rules and product knowledge base/AI answer testing. This is not a claim of authorized marketplace integration.

## Local evaluation
Docker 20.10+ or Java 21, SQLite 3.42+, Node/npm, Maven wrapper:
```bash
cd vue-code
npm install
npm run build
cd ..
./mvnw clean package -DskipTests
```
Start the built JAR from target/ (see upstream guide) on local port 12400. Confirm the dashboard without a real account. Use nonsensitive simulated product/response text, leave real message/reply/delivery automation disabled for tests and manually review rules before any permitted use. Only manage accounts you own with explicit authorization and platform permission; do not evade anti-abuse checks, send spam or expose cookies/customer data. Provider-backed AI may incur cost.
Keep /app/dbdata and /app/logs mounts and back up SQLite/vector store before updating an existing container. Troubleshoot startup using sanitized logs; platform login issues require normal platform verification, never bypassing. Upstream screenshots, release notes, detailed features and credits remain in Chinese README. [Apache 2.0 license](LICENSE), upstream intended learning/exchange scope. No fresh build or live account access tested.
