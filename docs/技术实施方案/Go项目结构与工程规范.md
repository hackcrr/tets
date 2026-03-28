# Go 项目结构与工程规范

## 1. 目标

本文档用于定义统一 MCP 平台的 Go 工程目录结构、模块组织方式和基础工程规范，确保多人协作时结构一致、职责清晰。

## 2. 总体原则

- 单一仓库管理核心平台代码
- 按服务和领域划分目录
- 公共能力沉淀到内部包
- 避免循环依赖和工具类膨胀

## 3. 建议目录结构

```text
mcp-platform/
  cmd/
    mcp-gateway/
    mcp-runtime/
    tool-registry/
    connector-registry/
    auth-policy/
    audit-log/
    connector-erp/
    connector-hr/
    connector-oa/
  internal/
    app/
    domain/
    service/
    repository/
    transport/
    middleware/
    config/
    model/
    cache/
    mq/
    audit/
    auth/
    obs/
  api/
    openapi/
    grpc/
    schema/
  deployments/
    k8s/
    helm/
  scripts/
  docs/
```

## 4. 分层建议

### 4.1 `cmd`

职责：

- 程序入口
- 配置装配
- 依赖注入

### 4.2 `internal/domain`

职责：

- 领域对象
- 领域规则
- 核心模型

### 4.3 `internal/service`

职责：

- 业务服务逻辑
- Tool 调用编排
- Connector 路由

### 4.4 `internal/repository`

职责：

- 数据库访问
- 缓存访问
- 配置访问

### 4.5 `internal/transport`

职责：

- HTTP handler
- gRPC handler
- MCP 接口适配

### 4.6 `internal/middleware`

职责：

- 鉴权
- 限流
- Trace
- Recover
- 日志

## 5. 工程规范建议

- 统一错误码定义
- 统一日志结构
- 统一上下文字段传递
- 统一配置加载方式
- 统一健康检查与就绪检查

## 6. 配置规范

建议按服务划分配置：

- `server`
- `database`
- `redis`
- `mq`
- `auth`
- `audit`
- `connector`

## 7. 代码组织建议

- Connector 的协议适配单独目录管理
- Tool 元数据与 Schema 不直接散落在业务逻辑中
- 审计、权限、缓存作为公共组件复用

## 8. 测试建议

- 单元测试放在同目录
- 集成测试放在独立目录或测试套件
- 契约测试覆盖 Tool Schema 和 Connector 返回结构

## 9. 结论

Go 工程应优先保证结构稳定和长期协作可维护性，不建议在一期阶段引入过多工程花活或过度复杂的目录层次。

