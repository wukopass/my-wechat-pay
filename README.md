# my-wechat-pay

基于 Spring Boot 1.5 的微信公众平台与微信支付练习项目。

## 技术栈

- Java 8 / Maven
- Spring Boot Web、JPA、Redis、WebSocket
- MySQL
- Freemarker
- WxJava 公众号 SDK
- Best Pay SDK

## 运行

```bash
mvn spring-boot:run
```

启动前请配置数据库、Redis、微信公众平台和支付商户参数。历史版本依赖较旧，建议使用独立测试环境。