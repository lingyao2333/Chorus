# 同光 Chorus 产品规格书

## 一、产品定位

**同光 (Chorus)** 是基于鸿元基座构建的企业级智能协同平台。
- 企业人格系统：培育企业、部门、个人角色人格
- 多 Agent 协作：模拟真实组织架构
- 数据归属：企业所有，离职带走基础信息

---

## 二、人格系统

### 2.1 企业人格层级

```
┌─────────────────────────────────────┐
│          企业人格 (Chorus Enterprise)        │
├─────────────────────────────────────┤
│                                        │
│  ┌────────────────────────────────┐   │
│  │      公司人格 (Company Persona)     │   │
│  │  • 品牌调性                       │   │
│  │  • 价值观                       │   │
│  │  • 服务理念                      │   │
│  └────────────────────────────────┘   │
│                │                          │
│     ┌──────────┼──────────┐              │
│     ▼          ▼          ▼              │
│  ┌────┐    ┌────┐    ┌────┐           │
│  │部门A│    │部门B│    │部门C│           │
│  │人格 │    │人格 │    │人格 │           │
│  └──┬──┘    └──┬──┘    └──┬──┘           │
│     │          │          │              │
│     ▼          ▼          ▼              │
│  ┌──────┐  ┌──────┐  ┌──────┐         │
│  │成员人格│  │成员人格│  │成员人格│         │
│  │在企业 │  │在企业 │  │在企业 │         │
│  └──────┘  └──────┘  └──────┘         │
└─────────────────────────────────────────┘
```

### 2.2 人格构成

```go
// 企业人格
type CompanyPersona struct {
    CompanyID   string
    BrandVoice  string        // 品牌调性
    Values     []string        // 核心价值观
    Culture    string          // 企业文化描述
    Style      WritingStyle   // 文风语气
}

// 部门人格
type DeptPersona struct {
    DeptID     string
    DeptName   string
    Style      WritingStyle   // 部门风格
    Members    []MemberPersona
}

// 成员人格 (企业在职身份)
type MemberPersona struct {
    UserID     string
    Role       string        // 职位角色
    Style      WritingStyle  // 在企业的表达风格
    Skills     []string     // 核心技能
    WorkHistory []WorkEvent  // 工作经历
}
```

### 2.3 人格交互

```
用户请求
    │
    ▼
加载企业人格 ◄──► 部门人格 ◄──► 成员人格
    │
    ▼
上下文组合 ◄──► 企业知识库 ◄──► 历史案例
    │
    ▼
生成响应 (融合企业风格)
    │
    ▼
返回 (企业规范内)
```

---

## 三、数据归属

### 3.1 所有权模型

| 数据类型 | 归属 | 离职带走 | 说明 |
|---------|------|---------|------|
| 个人基础信息 | 企业 | ✅ | 姓名、职位、联系方式 |
| 工作产出文档 | 企业 | ❌ | 离职删除 |
| 企业人格数据 | 企业 | ❌ | 不可带走 |
| 个人隐私信息 | 个人 | ✅ | 独立存储 |
| 个人习惯偏好 | 个人 | ✅ | 可导出 |
| 成员人格 (企业身份) | 企业 | ❌ | 仅在职期间有效 |

### 3.2 数据隔离

```go
type DataIsolation struct {
    // 企业数据区 (企业存储)
    EnterpriseZone struct {
        CompanyData    []byte  // 加密存储
        AgentData     []byte
        PersonaData   []byte
    }

    // 个人数据区 (用户保管)
    PersonalZone struct {
        PrivateKey   string  // 用户私钥
        PersonalMemories []byte
    }
}
```

---

## 四、核心功能

### 4.1 企业人格培育

```go
// 创建企业人格
POST /api/v1/company/persona
{
    "company_id": "xxx",
    "voice": "专业、高效、务实",
    "values": ["客户第一", "创新", "协作"],
    "culture": "工程师文化，扁平化管理"
}

// 创建部门人格
POST /api/v1/dept/persona
{
    "dept_id": "product",
    "style": "产品导向、数据驱动"
}

// 成员入职时创建成员人格
POST /api/v1/member/persona
{
    "user_id": "user123",
    "role": "产品经理",
    "skills": ["需求分析", "项目管理"]
}
```

### 4.2 企业级协作

```go
// 创建跨部门任务
POST /api/v1/tasks
{
    "title": "新产品发布",
    "persona": "product_lead",  // 负责人人格
    "stakeholders": ["sales_persona", "marketing_persona"]
}

// 企业级对话
POST /api/v1/enterprise/chat
{
    "message": "帮我起草一份产品发布计划",
    "scope": "company",       // company/dept/member
    "persona": "product_head"
}
```

### 4.3 企业知识管理

```go
// 上传企业文档
POST /api/v1/knowledge
{
    "title": "产品手册",
    "type": "manual",
    "persona": "product_dept"  // 归属部门人格
}

// 企业内部分享
POST /api/v1/share
{
    "target": "dept_a",  // 共享给部门
    "content": "xxx"
}
```

---

## 五、三端协同

### 5.1 移动端 (Chorus Go)

| 功能 | 说明 |
|------|------|
| 发布任务 | 快速发起协作任务 |
| 观察处理 | 查看处理进度 |
| 企业对话 | 快速与企业人格交互 |
| 部门看板 | 查看团队状态 |
| 通知推送 | 任务变更提醒 |

```swift
// Chorus Go 移动端
struct MobileClient {
    // 企业会话
    chatWithCompany(message: String) async -> CompanyResponse

    // 发起任务
    createTask(title: String, persona: String) -> Task

    // 部门看板
    deptDashboard(dept: String) -> Dashboard
}
```

### 5.2 Web 端 (Chorus Hub)

| 功能 | 说明 |
|------|------|
| 企业配置 | 人格设置、知识库管理 |
| 任务看板 | 甘特图、燃尽图 |
| 对话管理 | 企业级会话记录 |
| 报表分析 | 协作效率分析 |

### 5.3 桌面端 (Chorus Studio)

| 功能 | 说明 |
|------|------|
| 完善人格培育 | 深度配置企业人格 |
| 本地模型 | 企业敏感数据本地推理 |
| 知识库管理 | 文档批量导入 |
| 系统集成 | 企业 IM、审批流对接 |

---

## 六、集成架构

### 6.1 企业微信/钉钉集成

```go
// 消息推送
POST /api/v1/webhook/enterprise
{
    "channel": "wechat",
    "persona": "support_agent",
    "template": "task_notification"
}
```

### 6.2 审批流集成

```go
// 触发审批
POST /api/v1/approval/trigger
{
    "type": "expense",  // expense/leave/purchase
    "persona": "finance_head"
}
```

---

## 七、安全体系

### 7.1 企业级安全

```go
// 细粒度权限
type EnterprisePermissions struct {
    UserID      string
    CompanyID   string
    DeptAccess  []string   // 可访问的部门
    PersonaEdit []string   // 可编辑的人格
    KnowledgeUpload bool     // 上传知识权限
}

// 数据加密
Encryption {
    atRest: true    // 静态加密
    inTransit: true  // 传输加密
    keyManagement: "enterprise_kms"
}
```

### 7.2 审计日志

```go
// 完整操作记录
type AuditLog struct {
    UserID    string
    Action   string  // persona_edit/knowledge_upload/task_create
    Resource string
    Changes  map[string]any
    CompanyID string
}
```

---

## 八、技术规格

### 8.1 推荐配置

| 场景 | CPU | 内存 | 存储 |
|------|-----|------|------|
| 小型 (50人) | 4核 | 8GB | 100GB SSD |
| 中型 (200人) | 8核 | 16GB | 500GB SSD |
| 大型 (1000人+) | 16核 | 32GB | 1TB SSD |

### 8.2 部署方式

- **SaaS**: 多租户隔离
- **私有化**: K8s 部署
- **混合**: 敏感数据本地，非敏感 SaaS

---

## 九、定价模式

| 套餐 | 人数 | 价格 | 说明 |
|------|------|------|------|
| 团队版 | 10人 | ¥999/月 | 基础协作 |
| 企业版 | 50人 | ¥3999/月 | 完整功能 |
| 旗舰版 | 无限制 | ¥9999/月 | 全功能 + SLA |

---

## 十、联系方式

- 技术支持: enterprise@chorus.ai
- 商务合作: sales@chorus.ai
- 官方网站: https://chorus.example.com
