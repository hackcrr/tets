# 统一 MCP 平台接口 / Tool 目录清单

## 1. 文档目的

本文档列出首批 ERP、HR、OA 的 Tool 目录清单，用于接口治理、权限审批、开发排期和 Agent 编排调用。

## 2. 目录说明

- `系统`：Tool 所属业务系统
- `Tool 名称`：统一命名
- `用途`：业务场景
- `负责人`：默认归属团队
- `风险等级`：L1/L2/L3
- `权限范围`：默认授权边界
- `状态`：draft / reviewing / published / deprecated

## 3. ERP Tool 清单

| 系统 | Tool 名称 | 用途 | 负责人 | 风险等级 | 权限范围 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| ERP | `supply.order.query` | 查询订单列表 | MCP 平台组 | L1 | 订单只读，按部门/客户范围 | draft |
| ERP | `supply.order.get` | 查询订单详情 | MCP 平台组 | L1 | 单订单只读 | draft |
| ERP | `supply.inventory.get` | 查询库存详情 | MCP 平台组 | L1 | 仓库只读 | draft |
| ERP | `supply.purchase.query` | 查询采购申请列表 | MCP 平台组 | L1 | 采购单只读 | draft |
| ERP | `supply.purchase.submit` | 提交采购申请 | 供应链平台主管 | L2 | 指定部门、指定金额阈值内 | draft |
| ERP | `supply.vendor.query` | 查询供应商信息 | MCP 平台组 | L1 | 供应商基础资料只读 | draft |
| ERP | `finance.summary.get` | 查询财务摘要 | 财务平台主管 | L2 | 汇总视图，敏感字段脱敏 | draft |

## 4. HR Tool 清单

| 系统 | Tool 名称 | 用途 | 负责人 | 风险等级 | 权限范围 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| HR | `hr.employee.get` | 获取员工详情 | HR 平台组 | L1 | 员工基础资料，字段脱敏 | draft |
| HR | `hr.employee.query` | 查询员工列表 | HR 平台组 | L1 | 按组织范围查询 | draft |
| HR | `hr.organization.query` | 查询组织架构 | HR 平台组 | L1 | 组织树只读 | draft |
| HR | `hr.position.query` | 查询岗位信息 | HR 平台组 | L1 | 岗位基础信息 | draft |
| HR | `hr.attendance.query` | 查询考勤记录 | HR 平台组 | L2 | 按本人或授权范围 | draft |
| HR | `hr.leave.submit` | 提交请假申请 | HR 平台组 | L2 | 员工本人或授权代理 | draft |
| HR | `hr.onboard.query` | 查询入职状态 | HR 平台组 | L2 | 仅授权对象 | draft |

## 5. OA Tool 清单

| 系统 | Tool 名称 | 用途 | 负责人 | 风险等级 | 权限范围 | 状态 |
| --- | --- | --- | --- | --- | --- | --- |
| OA | `office.approval.query` | 查询审批待办 | OA 平台组 | L1 | 当前用户待办 | draft |
| OA | `office.approval.detail` | 查询审批详情 | OA 平台组 | L1 | 单据详情只读 | draft |
| OA | `office.approval.submit` | 提交审批申请 | OA 平台组 | L2 | 受控流程提交流程 | draft |
| OA | `office.notice.send` | 发送通知 | OA 平台组 | L2 | 指定人员通知 | draft |
| OA | `office.notice.query` | 查询通知状态 | OA 平台组 | L1 | 通知记录只读 | draft |
| OA | `office.meeting.query` | 查询会议安排 | OA 平台组 | L1 | 会议日程只读 | draft |
| OA | `office.document.query` | 查询公文信息 | OA 平台组 | L2 | 受控文档范围 | draft |

## 6. 首批优先级建议

### 6.1 第一优先级

- `supply.order.query`
- `supply.inventory.get`
- `hr.employee.get`
- `hr.organization.query`
- `office.approval.query`

### 6.2 第二优先级

- `office.approval.submit`
- `office.notice.send`
- `hr.leave.submit`
- `supply.purchase.submit`

### 6.3 第三优先级

- 财务摘要查询
- 考勤查询
- 入职状态查询
- 会议和公文类能力

## 7. 权限范围建议

- 查询类 Tool 默认按组织、部门、角色、本人范围限制
- 写操作 Tool 默认按用户上下文和审批边界限制
- 敏感字段默认脱敏或不返回
- 批量类能力必须单独授权

## 8. 上线状态建议

- `draft`：已设计未开发
- `reviewing`：设计评审中
- `published`：已发布可调用
- `deprecated`：替代中
- `offline`：已下线

## 9. 目录使用方式

- 可直接导入平台 Tool 注册中心
- 可直接作为权限矩阵输入
- 可直接作为一期排期依据

