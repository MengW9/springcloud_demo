# springcloud_demo

简单的 Spring Cloud + Eureka 基础演示项目（无业务功能扩展）。

## 模块结构

```text
.
├── springcloud-eureka-server/          # Eureka 注册中心
├── springcloud-eureka-servicesupport/  # 服务提供方示例
└── springcloud-eureka-consumer/        # 服务消费方示例
```

## 启动顺序

1. 先启动 `springcloud-eureka-server`。
2. 再启动 `springcloud-eureka-servicesupport` 注册服务。
3. 最后启动 `springcloud-eureka-consumer` 调用服务。
