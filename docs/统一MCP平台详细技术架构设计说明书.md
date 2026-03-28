# 统一 MCP 平台详细技术架构设计说明书

## 1. 文档目的

本文档用于说明统一 MCP 平台的详细技术架构、服务拆分、组件关系、调用链路、部署拓扑和数据流转方式，并给出技术选型建议。

## 2. 架构目标

- 支撑高并发 Tool 调用
- 支撑多系统、多协议接入
- 支撑多 Agent 并发编排
- 保持低延迟、可扩展、可治理
- 让 Connector 和 Tool 能独立演进

## 3. 技术选型建议

### 3.1 核心结论

建议核心后端采用 `Go` 作为主实现语言。

### 3.2 采用 Go 的原因

- 高并发场景下协程模型成熟
- 启动快、资源占用低，适合微服务和容器化
- 编译产物单一，便于交付和灰度
- 对 HTTP、gRPC、流量治理、网关服务支持成熟
- 适合做 Connector、MCP Runtime、权限网关、审计服务

### 3.3 推荐使用边界

- `Go`：MCP 核心服务、Connector、Tool 调用链、权限网关、审计链路、配置中心客户端
- `前端`：管理后台、运营门户、开发者门户
- `脚本/任务`：离线维护任务、数据治理脚本

### 3.4 其他语言建议

- 如团队现有强 Java 体系，可用于少量历史系统适配或内部后台
- 如已存在成熟 Node 前端栈，可用于门户层
- 不建议核心运行时多语言混杂

## 4. 总体架构

建议采用“控制面 + 数据面”分层架构。

### 4.1 控制面

- Connector 管理
- Tool 管理
- 权限和审批
- 配置和版本
- 审计和监控

### 4.2 数据面

- MCP Server 请求处理
- Tool 路由
- Connector 调用
- 下游系统访问
- 异步事件处理

## 5. 服务拆分

### 5.1 平台核心服务

1. `mcp-api-gateway`
2. `mcp-runtime`
3. `connector-registry`
4. `tool-registry`
5. `auth-policy-service`
6. `audit-log-service`
7. `metrics-service`
8. `developer-portal`

### 5.2 Connector 服务

- `connector-erp`
- `connector-hr`
- `connector-oa`
- 后续可按系统扩展

### 5.3 辅助服务

- 配置中心
- 消息队列
- 缓存服务
- 元数据存储
- 审计存储

## 6. 组件关系

```mermaid
flowchart LR
    A["Agent 编排平台"] --> B["MCP API Gateway"]
    B --> C["MCP Runtime"]
    C --> D["Tool Registry"]
    C --> E["Auth Policy Service"]
    C --> F["Connector Registry"]
    F --> G["ERP Connector"]
    F --> H["HR Connector"]
    F --> I["OA Connector"]
    G --> J["ERP 系统"]
    H --> K["HR 系统"]
    I --> L["OA 系统"]
    C --> M["Audit Log Service"]
    C --> N["Metrics Service"]
```

## 7. 调用链路

### 7.1 典型调用流程

1. Agent 平台发起 Tool 调用
2. `mcp-api-gateway` 做基础鉴权和限流
3. `mcp-runtime` 加载 Tool 元数据
4. `auth-policy-service` 校验应用、Agent、用户、数据范围
5. `connector-registry` 解析目标 Connector
6. `connector` 发起下游系统调用
7. 结果映射后返回给 Agent
8. `audit-log-service` 和 `metrics-service` 记录全链路数据

### 7.2 高风险调用流程

对于 L3 Tool：

- 在调用前增加二次确认或审批流检查
- 在调用后记录更完整的审计上下文
- 需要更严格限流和异常告警

## 8. 领域分层

### 8.1 接入层

- 接收外部请求
- 做协议适配
- 做基础鉴权和限流

### 8.2 编排层

- 选择 Tool
- 做调用路由
- 做能力聚合

### 8.3 适配层

- 将标准调用转为系统调用
- 处理协议、字段和格式差异

### 8.4 治理层

- 权限控制
- 审计
- 监控
- 配额

## 9. 数据设计

### 9.1 元数据存储

建议存储：

- 系统元数据
- Connector 元数据
- Tool 元数据
- 权限矩阵
- 审批记录

### 9.2 审计存储

建议存储：

- 调用时间
- 调用主体
- Tool 名称
- 输入摘要
- 输出摘要
- 结果码
- 风险等级

### 9.3 缓存设计

- Tool 元数据缓存
- 权限缓存
- 热点只读结果缓存

## 10. 部署拓扑

建议采用 Kubernetes 容器化部署。

```mermaid
flowchart TB
    U["Agent 平台"] --> IG["Ingress / Gateway"]
    IG --> R1["mcp-runtime x N"]
    R1 --> CR["Connector Registry"]
    R1 --> TR["Tool Registry"]
    R1 --> AP["Auth Policy Service"]
    R1 --> AL["Audit Log Service"]
    R1 --> MS["Metrics Service"]
    CR --> C1["ERP Connector x N"]
    CR --> C2["HR Connector x N"]
    CR --> C3["OA Connector x N"]
    C1 --> S1["ERP"]
    C2 --> S2["HR"]
    C3 --> S3["OA"]
```

## 11. 性能设计

- 核心服务无状态化
- 连接器池化和短连接优化
- Tool 元数据本地缓存
- 只读查询支持缓存
- 限流、熔断、降级默认开启
- 连接超时与重试参数可配置

## 12. 安全设计

- 统一身份认证
- 应用、Agent、用户三级身份识别
- 数据分级与字段脱敏
- 高风险动作审批控制
- 全链路审计

## 13. 可扩展性设计

- 新系统通过新增 Connector 扩展
- 新业务能力通过新增 Tool 扩展
- 新 Agent 通过权限矩阵扩展
- 新部署环境通过配置扩展

## 14. 推荐结论

若目标是高性能、微服务、可扩展、便于容器化交付，`Go` 是更适合 MCP 核心平台的主语言。建议核心控制面和数据面统一采用 Go 实现，降低运行时复杂度并提升长期可维护性。

