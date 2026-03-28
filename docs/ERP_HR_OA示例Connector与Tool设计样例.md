# ERP / HR / OA 示例 Connector + Tool 设计样例

## 1. 目的

本文档给出 ERP、HR、OA 三类核心系统接入统一 MCP 平台时的示例设计稿，用于指导首批 Connector 与 Tool 落地。

设计目标：

- 让下游系统接入方式统一
- 让北向 Agent 能稳定、可控地调用
- 让 Tool 的命名、元数据、Schema、权限和风险等级具备样板
- 让后续系统接入可以按同一模板复制

## 2. 通用约定

### 2.1 样例范围

本文档中的示例均以“企业内部常见能力”为假设，不绑定某一家具体厂商。

### 2.2 通用规则

- 每个系统对应一个主 Connector
- 每个 Connector 只负责一个业务域或一个系统
- Tool 以业务语义命名，不暴露底层接口细节
- 查询类 Tool 默认只读，写操作 Tool 必须明确风险等级和确认要求
- 所有示例均应接入统一日志、审计、监控、限流和权限体系

### 2.3 推荐字段

每个示例至少应具备以下元数据：

- `connector_code`
- `system_code`
- `connector_type`
- `auth_mode`
- `owner_team`
- `capabilities`
- `tools`
- `risk_level`

## 3. ERP 示例

### 3.1 业务定位

ERP 侧重点通常包括订单、库存、采购、供应商、发货、收货、财务摘要等能力。首批建议优先开放查询类能力，再逐步开放受控写操作。

### 3.2 Connector 设计

| 字段 | 示例值 |
| --- | --- |
| `connector_code` | `erp-api-connector` |
| `system_code` | `erp` |
| `connector_type` | `API Connector` |
| `auth_mode` | `OAuth2` / `AppKey+签名` |
| `owner_team` | `mcp-platform` |
| `source_mode` | `REST API` + `只读数据库视图` |
| `risk_profile` | `中` |
| `timeout_ms` | `3000` |
| `retry_policy` | `2次重试，指数退避` |

### 3.3 Connector 能力拆分

- 订单查询
- 库存查询
- 采购申请提交
- 供应商基础信息查询

### 3.4 Tool 设计样例

#### Tool 1: 查询订单列表

| 字段 | 内容 |
| --- | --- |
| `name` | `supply.order.query` |
| `title` | 查询订单列表 |
| `domain` | `supply` |
| `object` | `order` |
| `action` | `query` |
| `read_write_type` | `read` |
| `risk_level` | `L1` |
| `description` | 按订单号、客户、日期范围查询订单列表，供经营分析、履约跟踪和客服查询使用。 |

输入示例：

```json
{
  "order_no": "SO20260326001",
  "customer_name": "华东客户",
  "date_from": "2026-03-01",
  "date_to": "2026-03-31",
  "page_no": 1,
  "page_size": 20
}
```

输出示例：

```json
{
  "success": true,
  "page_no": 1,
  "page_size": 20,
  "total": 128,
  "items": [
    {
      "order_no": "SO20260326001",
      "customer_name": "华东客户",
      "status": "confirmed",
      "amount": 158000,
      "currency": "CNY"
    }
  ]
}
```

#### Tool 2: 获取库存详情

| 字段 | 内容 |
| --- | --- |
| `name` | `supply.inventory.get` |
| `title` | 获取库存详情 |
| `domain` | `supply` |
| `object` | `inventory` |
| `action` | `get` |
| `read_write_type` | `read` |
| `risk_level` | `L1` |
| `description` | 根据物料编码和仓库编码获取库存详情，用于补货判断和库存分析。 |

输入示例：

```json
{
  "material_code": "MAT-10086",
  "warehouse_code": "WH-001"
}
```

输出示例：

```json
{
  "success": true,
  "material_code": "MAT-10086",
  "warehouse_code": "WH-001",
  "available_qty": 820,
  "reserved_qty": 120,
  "unit": "PCS"
}
```

#### Tool 3: 提交采购申请

| 字段 | 内容 |
| --- | --- |
| `name` | `supply.purchase.submit` |
| `title` | 提交采购申请 |
| `domain` | `supply` |
| `object` | `purchase` |
| `action` | `submit` |
| `read_write_type` | `write` |
| `risk_level` | `L2` |
| `description` | 根据需求明细提交采购申请，适用于受控采购协同场景。 |
| `approval_required` | `true` |

输入示例：

```json
{
  "requester_id": "u1001",
  "department_code": "D001",
  "items": [
    {
      "material_code": "MAT-10086",
      "quantity": 50,
      "unit": "PCS",
      "required_date": "2026-04-10"
    }
  ],
  "reason": "生产补货"
}
```

输出示例：

```json
{
  "success": true,
  "purchase_request_no": "PR20260326008",
  "status": "submitted"
}
```

### 3.5 典型 Agent 场景

- 经营分析 Agent 查询订单和库存
- 供应链助手查询补货缺口
- 采购协同 Agent 发起受控采购申请

## 4. HR 示例

### 4.1 业务定位

HR 侧重点通常包括员工信息、组织架构、岗位、考勤、请假、入离职状态等。首批建议优先开放组织和员工基础信息，再根据权限开放请假等操作类能力。

### 4.2 Connector 设计

| 字段 | 示例值 |
| --- | --- |
| `connector_code` | `hr-api-connector` |
| `system_code` | `hr` |
| `connector_type` | `API Connector` |
| `auth_mode` | `OAuth2` / `AppKey+签名` |
| `owner_team` | `mcp-platform` |
| `source_mode` | `REST API` + `只读组织视图` |
| `risk_profile` | `中` |
| `timeout_ms` | `2500` |
| `retry_policy` | `2次重试，指数退避` |

### 4.3 Connector 能力拆分

- 员工信息查询
- 组织架构查询
- 请假申请提交
- 考勤信息查询

### 4.4 Tool 设计样例

#### Tool 1: 获取员工详情

| 字段 | 内容 |
| --- | --- |
| `name` | `hr.employee.get` |
| `title` | 获取员工详情 |
| `domain` | `hr` |
| `object` | `employee` |
| `action` | `get` |
| `read_write_type` | `read` |
| `risk_level` | `L1` |
| `description` | 根据员工编号查询员工基础资料，用于身份校验、组织判断和审批校验。 |

输入示例：

```json
{
  "employee_id": "E10086"
}
```

输出示例：

```json
{
  "success": true,
  "employee_id": "E10086",
  "employee_name": "张三",
  "department_code": "D001",
  "department_name": "供应链中心",
  "job_title": "采购主管",
  "status": "active"
}
```

#### Tool 2: 查询组织架构

| 字段 | 内容 |
| --- | --- |
| `name` | `hr.organization.query` |
| `title` | 查询组织架构 |
| `domain` | `hr` |
| `object` | `organization` |
| `action` | `query` |
| `read_write_type` | `read` |
| `risk_level` | `L1` |
| `description` | 查询公司、部门、岗位层级结构，用于 Agent 做权限判断和组织路由。 |

输入示例：

```json
{
  "parent_department_code": "D001",
  "include_children": true
}
```

输出示例：

```json
{
  "success": true,
  "items": [
    {
      "department_code": "D001",
      "department_name": "供应链中心",
      "parent_department_code": "D000"
    }
  ]
}
```

#### Tool 3: 提交请假申请

| 字段 | 内容 |
| --- | --- |
| `name` | `hr.leave.submit` |
| `title` | 提交请假申请 |
| `domain` | `hr` |
| `object` | `leave` |
| `action` | `submit` |
| `read_write_type` | `write` |
| `risk_level` | `L2` |
| `description` | 提交员工请假申请，支持 Agent 代填和协同流转，但需带用户上下文和审批校验。 |
| `approval_required` | `true` |

输入示例：

```json
{
  "employee_id": "E10086",
  "leave_type": "annual_leave",
  "start_time": "2026-04-15T09:00:00+08:00",
  "end_time": "2026-04-15T18:00:00+08:00",
  "reason": "个人事务"
}
```

输出示例：

```json
{
  "success": true,
  "leave_request_no": "LV20260326005",
  "status": "submitted"
}
```

### 4.5 典型 Agent 场景

- HR 助手查询员工和组织信息
- 审批协同 Agent 校验审批人归属
- 员工自助 Agent 提交请假申请

## 5. OA 示例

### 5.1 业务定位

OA 侧重点通常包括审批流、待办、通知、公文、会议、公告等。首批建议优先开放待办查询和审批查询，再逐步开放通知发送和受控提交能力。

### 5.2 Connector 设计

| 字段 | 示例值 |
| --- | --- |
| `connector_code` | `oa-api-connector` |
| `system_code` | `oa` |
| `connector_type` | `API Connector` |
| `auth_mode` | `OAuth2` / `AppKey+签名` |
| `owner_team` | `mcp-platform` |
| `source_mode` | `Workflow API` + `Notification API` |
| `risk_profile` | `中` |
| `timeout_ms` | `2500` |
| `retry_policy` | `2次重试，指数退避` |

### 5.3 Connector 能力拆分

- 审批待办查询
- 审批详情查询
- 审批提交
- 通知发送

### 5.4 Tool 设计样例

#### Tool 1: 查询审批待办

| 字段 | 内容 |
| --- | --- |
| `name` | `office.approval.query` |
| `title` | 查询审批待办 |
| `domain` | `office` |
| `object` | `approval` |
| `action` | `query` |
| `read_write_type` | `read` |
| `risk_level` | `L1` |
| `description` | 查询当前用户或指定角色的审批待办列表，用于审批协同和运营提醒。 |

输入示例：

```json
{
  "user_id": "u1001",
  "status": "pending",
  "page_no": 1,
  "page_size": 20
}
```

输出示例：

```json
{
  "success": true,
  "page_no": 1,
  "page_size": 20,
  "total": 15,
  "items": [
    {
      "approval_no": "AP20260326010",
      "title": "采购申请审批",
      "applicant_name": "张三",
      "status": "pending"
    }
  ]
}
```

#### Tool 2: 提交审批

| 字段 | 内容 |
| --- | --- |
| `name` | `office.approval.submit` |
| `title` | 提交审批申请 |
| `domain` | `office` |
| `object` | `approval` |
| `action` | `submit` |
| `read_write_type` | `write` |
| `risk_level` | `L2` |
| `description` | 提交流程审批申请，适用于受控办公协同场景。 |
| `approval_required` | `true` |

输入示例：

```json
{
  "flow_code": "purchase_request",
  "applicant_id": "u1001",
  "title": "采购申请",
  "form_data": {
    "amount": 12000,
    "reason": "生产补货"
  }
}
```

输出示例：

```json
{
  "success": true,
  "approval_no": "AP20260326011",
  "status": "submitted"
}
```

#### Tool 3: 发送通知

| 字段 | 内容 |
| --- | --- |
| `name` | `office.notice.send` |
| `title` | 发送通知 |
| `domain` | `office` |
| `object` | `notice` |
| `action` | `send` |
| `read_write_type` | `write` |
| `risk_level` | `L2` |
| `description` | 通过 OA 或协同通道向指定人员发送通知，用于待办提醒和结果通知。 |
| `approval_required` | `false` |

输入示例：

```json
{
  "recipient_ids": ["u1001", "u1002"],
  "title": "审批提醒",
  "content": "您有一条待审批单据，请及时处理。"
}
```

输出示例：

```json
{
  "success": true,
  "message_id": "MSG20260326009",
  "status": "sent"
}
```

### 5.5 典型 Agent 场景

- 审批协同 Agent 汇总待办
- 通知助手发送审批提醒
- 办公助手发起审批流程

## 6. 推荐落地顺序

建议首批落地顺序如下：

1. ERP 查询类 Tool
2. HR 基础查询类 Tool
3. OA 待办和审批查询 Tool
4. OA 通知类 Tool
5. ERP / HR / OA 的受控写操作 Tool

## 7. 统一验收要点

- Tool 命名是否符合标准
- 输入输出是否结构化且可被 Agent 理解
- Connector 是否仅做系统适配，不承载业务编排
- 是否完成权限、审计、限流、脱敏
- 是否给出风险等级和审批要求

## 8. 结论

这套样例的目标不是覆盖所有能力，而是给出可复制的标准模板。后续接入 MES、考试系统、翻译系统时，可以直接沿用同样的 Connector 分层、Tool 命名和审批方式。

