# Backend

## 1. 目录用途

本目录用于承载统一 MCP 平台的后端代码，后续所有网关、Runtime、Connector、权限、审计、配置、任务调度等服务均在本目录下分模块建设。

## 2. 目录原则

- 后端代码与前端代码物理隔离
- 核心后端统一采用 `Go`
- 按服务、按领域、按职责拆分目录
- 公共组件集中沉淀，避免重复实现

## 3. 后续建议结构

```text
backend/
  cmd/
  internal/
  api/
  deployments/
  scripts/
  test/
```

## 4. 开发基线

详细规范见：

- `D:\MCP_Portal\docs\代码规范\后端代码规范.md`
- `D:\MCP_Portal\docs\代码规范\模块与目录规范.md`

