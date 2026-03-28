# Tool 元数据与命名标准

## 1. 文档目的

本文档用于规范统一 MCP 平台对外发布 Tool 和 Resource 时的元数据结构、命名规则、Schema 标准、版本规则和目录组织方式，确保平台输出能力在不同 Agent、不同业务域和不同版本之间保持一致、可理解、可治理。

## 2. 适用范围

适用于：

- 平台对外发布的全部 Tool
- 平台对外发布的全部 Resource
- Tool 能力包
- Tool 注册、审核、发布和下线流程

## 3. 设计原则

- 业务语义优先，不以底层接口名直接对外暴露
- 统一字段模型，便于平台治理和 Agent 理解
- 名称简洁明确，避免歧义
- 输入输出结构稳定，可兼容演进
- 可被权限、审计、版本管理体系直接消费

## 4. Tool 标准对象模型

每个 Tool 至少包含以下元数据字段：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | 是 | Tool 唯一名称 |
| `title` | 是 | 面向人可读的标题 |
| `description` | 是 | Tool 业务说明 |
| `domain` | 是 | 所属业务域 |
| `object` | 是 | 核心业务对象 |
| `action` | 是 | 核心动作 |
| `read_write_type` | 是 | 查询或操作 |
| `risk_level` | 是 | 风险等级 |
| `input_schema` | 是 | 输入参数结构 |
| `output_schema` | 是 | 输出结构 |
| `owner_team` | 是 | 归属团队 |
| `source_systems` | 是 | 来源系统列表 |
| `version` | 是 | 版本号 |
| `status` | 是 | 草稿、已发布、已下线 |
| `auth_scope` | 是 | 鉴权范围 |
| `audit_level` | 是 | 审计级别 |
| `tags` | 否 | 标签 |
| `examples` | 否 | 入参/出参样例 |
| `change_log` | 否 | 变更说明 |

## 5. Resource 标准对象模型

每个 Resource 至少包含以下字段：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `name` | 是 | Resource 唯一名称 |
| `title` | 是 | 标题 |
| `description` | 是 | 资源说明 |
| `domain` | 是 | 所属业务域 |
| `resource_type` | 是 | 资源类型 |
| `owner_team` | 是 | 归属团队 |
| `source_systems` | 是 | 来源系统 |
| `version` | 是 | 版本号 |
| `status` | 是 | 发布状态 |
| `auth_scope` | 是 | 权限范围 |

## 6. 命名标准

### 6.1 Tool 命名规则

统一格式：

`{domain}.{object}.{action}`

要求如下：

- 使用英文小写
- 使用英文句点分隔三段
- 不包含中文、空格和特殊字符
- 动作名使用明确业务动作，不使用模糊缩写
- 名称必须稳定，避免随实现细节变化

示例：

- `supply.order.query`
- `supply.order.detail_get`
- `manufacture.workorder.query`
- `hr.employee.get`
- `oa.approval.submit`
- `collaboration.notice.send`
- `exam.schedule.query`
- `translation.task.create`

### 6.2 Resource 命名规则

统一格式：

`{domain}.{object}.resource`

示例：

- `hr.organization.resource`
- `exam.rule.resource`
- `translation.language.resource`

### 6.3 不合规示例

- `getOrder`
- `ERP_Query_Order`
- `query.order`
- `system.api.call`
- `common.execute`

## 7. 域、对象、动作词汇表建议

### 7.1 域名建议

| 域名 | 含义 |
| --- | --- |
| `supply` | 供应链 |
| `manufacture` | 制造 |
| `office` | 行政办公 |
| `hr` | 人力资源 |
| `collaboration` | 协同沟通 |
| `exam` | 考试运营 |
| `translation` | 翻译协同 |
| `finance` | 财务 |

### 7.2 动作词建议

| 动作 | 适用场景 |
| --- | --- |
| `query` | 列表查询 |
| `get` | 单对象查询 |
| `create` | 新建 |
| `update` | 更新 |
| `submit` | 提交 |
| `approve` | 审批通过 |
| `reject` | 驳回 |
| `send` | 发送 |
| `cancel` | 取消 |
| `export` | 导出 |

### 7.3 命名约束

- `query` 用于分页列表查询
- `get` 用于按唯一键获取详情
- `create` 用于创建业务对象
- `submit` 用于提交流程或任务
- `approve` 仅用于审批通过动作

## 8. title 与 description 标准

### 8.1 title 要求

- 直接表达业务动作
- 面向业务人员可理解
- 不包含系统名、接口名、技术协议名

示例：

- 查询订单列表
- 获取员工详情
- 提交审批申请
- 创建翻译任务

### 8.2 description 要求

- 说明适用场景
- 说明输入意图和输出结果
- 写操作需说明副作用
- 高风险能力需提示审批或确认要求

示例：

`根据订单编号、客户或日期范围查询订单列表，返回标准化订单摘要信息，用于经营分析、客服查询和履约跟踪场景。`

## 9. 输入 Schema 标准

### 9.1 基本要求

- 使用结构化 Schema 描述
- 每个字段定义名称、类型、是否必填、说明、示例
- 枚举字段必须给出可选值
- 时间字段统一格式
- 分页字段使用统一命名

### 9.2 推荐分页字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `page_no` | integer | 页码，从 1 开始 |
| `page_size` | integer | 每页条数 |
| `sort_by` | string | 排序字段 |
| `sort_order` | string | `asc` 或 `desc` |

### 9.3 输入字段命名规则

- 使用英文小写加下划线
- 不使用拼音
- 不使用无语义缩写
- 布尔字段建议以 `is_`、`has_` 开头

## 10. 输出 Schema 标准

### 10.1 基本要求

- 输出优先结构化，不返回大段混乱文本
- 列表类返回统一分页结构
- 状态字段需配套含义说明
- 金额、数量、比例需标明单位

### 10.2 列表结构建议

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `page_no` | integer | 当前页 |
| `page_size` | integer | 每页数量 |
| `total` | integer | 总记录数 |
| `items` | array | 数据项列表 |

### 10.3 操作结果结构建议

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `success` | boolean | 是否成功 |
| `business_id` | string | 业务主键 |
| `status` | string | 操作后状态 |
| `message` | string | 结果说明 |

## 11. 风险等级标准

统一分为三级：

| 等级 | 含义 | 示例 |
| --- | --- | --- |
| `L1` | 低风险，只读或公开业务数据 | 组织架构查询、工单列表查询 |
| `L2` | 中风险，一般业务操作或受控数据读取 | 消息发送、一般状态更新 |
| `L3` | 高风险，敏感数据访问或关键业务写操作 | 审批通过、财务写入、批量导出 |

要求如下：

- 每个 Tool 必须标记风险等级
- `L3` Tool 必须补充审批或确认策略说明
- 风险等级影响授权、审计和调用策略

## 12. 读写类型标准

统一使用以下枚举：

- `read`
- `write`
- `async_write`
- `event`

说明如下：

- `read`：只读查询
- `write`：同步业务写操作
- `async_write`：异步提交类写操作
- `event`：事件订阅或异步触发能力

## 13. 认证与审计字段标准

每个 Tool 必须声明：

- `auth_scope`
- `data_scope_rule`
- `audit_level`
- `approval_required`

建议值如下：

| 字段 | 示例值 |
| --- | --- |
| `auth_scope` | `hr.employee.read` |
| `data_scope_rule` | `department_limited` |
| `audit_level` | `standard` |
| `approval_required` | `true` |

## 14. 标签标准

建议支持以下标签维度：

- 业务域标签
- 系统来源标签
- 风险标签
- 场景标签
- 是否推荐给 Agent

示例：

- `hr`
- `erp`
- `high-risk`
- `analysis`
- `agent-recommended`

## 15. 版本标准

### 15.1 版本格式

统一采用语义化版本：

`major.minor.patch`

### 15.2 版本规则

- 主版本：非兼容变更
- 次版本：兼容性新增
- 修订版本：缺陷修复

### 15.3 版本发布要求

- 每次发布必须记录变更说明
- 每次发布必须标明影响范围
- 旧版本退役必须提前通知

## 16. 状态标准

Tool 状态建议统一为：

- `draft`
- `reviewing`
- `published`
- `deprecated`
- `offline`

说明如下：

- `draft`：开发中
- `reviewing`：待审核
- `published`：已发布
- `deprecated`：待下线
- `offline`：已停止服务

## 17. 示例模板

### 17.1 Tool 示例

```json
{
  "name": "hr.employee.get",
  "title": "获取员工详情",
  "description": "根据员工编号获取员工基础资料，用于组织查询、审批校验和人员信息核对场景。",
  "domain": "hr",
  "object": "employee",
  "action": "get",
  "read_write_type": "read",
  "risk_level": "L1",
  "owner_team": "mcp-platform",
  "source_systems": ["hr"],
  "version": "1.0.0",
  "status": "published",
  "auth_scope": "hr.employee.read",
  "audit_level": "standard"
}
```

### 17.2 Resource 示例

```json
{
  "name": "hr.organization.resource",
  "title": "组织架构资源",
  "description": "提供组织、部门、岗位层级等静态资源信息。",
  "domain": "hr",
  "resource_type": "reference_data",
  "owner_team": "mcp-platform",
  "source_systems": ["hr"],
  "version": "1.0.0",
  "status": "published",
  "auth_scope": "hr.organization.read"
}
```

## 18. 审核清单

Tool 发布前至少检查：

- 名称是否符合规范
- 是否表达明确业务动作
- 输入输出 Schema 是否完整
- 风险等级是否合理
- 权限和审计字段是否齐全
- 描述是否足够让 Agent 正确选择
- 是否存在万能接口或过粗粒度风险

## 19. 结论

Tool 标准的核心不是“把接口注册出去”，而是“把业务能力用 Agent 可理解、平台可治理、系统可演进的方式表达出去”。因此元数据、命名、Schema、风险、权限、版本必须统一设计并强制执行。

