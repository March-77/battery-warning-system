# Battery Warning System

基于微服务与领域驱动设计实现的新能源汽车电池预警系统。系统接收车辆电池信号，根据电池类型和预警规则计算风险等级，并通过消息队列异步更新预警结果。

## 系统模块

| 模块 | 端口 | 职责 |
| --- | ---: | --- |
| `service-gateway` | 8080 | 接收信号、查询车辆与预警信息，对外提供 API |
| `service-rule` | 8081 | 管理并匹配不同电池类型的预警规则 |
| `service-signal` | 8082 | 持久化电池信号到 MySQL 和 Redis |
| `service-vehicle` | 8083 | 查询车辆、电池类型和健康信息 |
| `service-warning` | 8084 | 定时或手动生成预警，并发送到 RocketMQ |

`domain-api-*` 模块定义服务间的领域模型和 Dubbo 接口，`common-core` 提供公共对象与基础能力。

## 技术栈

- Java 8、Spring Boot 2.7
- Apache Dubbo、Nacos
- MySQL、Redis、RocketMQ
- MyBatis-Plus、Maven

## 处理流程

```mermaid
sequenceDiagram
    participant G as Gateway
    participant S as Signal
    participant W as Warning
    participant V as Vehicle
    participant R as Rule
    participant MQ as RocketMQ
    participant DB as MySQL / Redis

    G->>S: 上报电池信号
    S->>DB: 保存信号
    W->>S: 定时读取信号
    W->>V: 查询车辆与电池类型
    W->>R: 匹配预警规则
    W->>MQ: 发布预警结果
    MQ-->>G: 更新最新预警缓存
```

## 本地运行

### 1. 准备依赖

- JDK 8+
- Maven 3.8+
- MySQL 8
- Redis
- Nacos
- RocketMQ

执行 [`脚本/数据库脚本.sql`](脚本/数据库脚本.sql) 初始化数据库，并根据本地环境修改各服务的 `application.yml`。

### 2. 构建

```bash
mvn clean package -DskipTests
```

### 3. 启动服务

先启动 Nacos、MySQL、Redis 和 RocketMQ，再依次启动：

1. `service-rule`
2. `service-signal`
3. `service-vehicle`
4. `service-warning`
5. `service-gateway`

也可以使用 IDE 分别运行各模块的 `*Application` 类。

## 示例与截图

- [`脚本/上报脚本.py`](脚本/上报脚本.py)：模拟上报电池信号
- [`脚本/查询脚本.py`](脚本/查询脚本.py)：查询预警结果
- [`运行截图`](运行截图)：Nacos、上报和查询示例

## 配置说明

仓库中的配置适用于本地开发。生产环境应通过环境变量或配置中心管理数据库密码、Redis 密码、注册中心地址和消息队列凭据。
