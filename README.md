# my-wechat-pay

Spring Boot 1.5 微信点餐/商城单体应用。

## 功能

买家商品、购物车、下单、订单查询；卖家登录、商品/分类/订单管理；公众号 OAuth 与 token；微信支付；WebSocket 订单通知；MySQL/JPA 持久化；Redis 会话与缓存。

## 目录

controller：买家、卖家、支付、微信接口；service：业务；dao/entity：数据访问和模型；aspect：卖家授权；converter/dto：订单转换；doc：API 和历史笔记。

## 启动

    mvn clean package
    mvn spring-boot:run

准备 MySQL、Redis、公众号和商户配置。依赖为旧版 Java 8/Spring Boot/WxJava，只建议在隔离环境恢复。