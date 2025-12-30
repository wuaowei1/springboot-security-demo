# Spring Boot 3.2.0 安全演示项目

这是一个使用 Spring Boot 3.2.0 和 Spring Security 实现的简单演示项目。

## 功能特性

- Spring Boot 3.2.0
- Spring Security 认证
- HTTP Basic 认证
- 用户名密码登录 (用户名: test, 密码: 123456)
- 需要认证的 HelloWorld API

## API 接口

### GET /hello

需要认证的 API 接口，返回 "Hello World" 字符串。

示例请求：
```bash
curl -u test:123456 http://localhost:8080/hello
```

## 运行项目

```bash
mvn spring-boot:run
```

## 访问应用

应用启动后，可以在 `http://localhost:8080` 访问。

要访问需要认证的 API，请使用 HTTP Basic 认证，用户名为 `test`，密码为 `123456`.

