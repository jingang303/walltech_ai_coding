# CRM 客户跟进管理系统

> 一款专为销售团队设计的客户关系管理工具，帮助企业高效管理客户信息、跟踪销售进度、统计销售人员KPI数据。

---

## 📋 项目简介

CRM客户跟进管理系统是一个前后端分离的全栈Web应用，提供客户信息管理、跟进记录追踪、销售KPI统计等核心功能，帮助销售人员更好地跟进客户，提升转化率。

### 🎯 核心功能

| 模块 | 功能描述 |
|------|----------|
| **客户管理** | 客户信息的增删改查、模糊搜索 |
| **跟进记录** | 电话沟通、线上会议、上门拜访、邮件往来的完整记录 |
| **KPI统计** | 按销售人员统计跟进数据，可视化图表展示 |
| **时间线展示** | 以时间线形式展示客户的完整跟进历史 |

---

## 💡 开发思路与过程

由于时间有限，我采用了 **AI辅助开发** 的方式来完成这个项目。以下是我的完整开发思路：

### 第一步：产品分析（产品经理视角）

拿到需求后，我首先站在产品经理的角度进行分析：

- **目标用户是谁？** → 企业销售团队、销售经理
- **产品解决什么问题？** → 客户信息管理混乱、跟进记录难以追踪、KPI统计困难
- **核心功能有哪些？** → 客户CRUD、跟进记录管理、KPI数据统计
- **功能层次如何划分？** → 客户列表页 → 客户详情页 → KPI仪表盘

通过这一步，我明确了系统的整体框架和功能边界。

### 第二步：技术选型（技术专家视角）

作为计算机科班出身，我对前后端技术都有一定了解。基于个人技术栈和项目需求，我做出了以下选择：

- **后端**：Java + Spring Boot 3.x（我最熟悉的语言和框架）
- **前端**：Vue 3 + Element Plus（现代化的前端方案，组件丰富）
- **数据库**：MySQL 8.0（成熟稳定的关系型数据库）
- **架构**：前后端分离 + RESTful API

### 第三步：AI辅助编码

确定技术栈后，我采用了 AI 辅助的方式进行开发：

1. **编写 Prompt**：使用 DeepSeek 生成了一份详细的需求描述文档（TXT格式），包含功能需求、技术要求、数据库设计等
2. **代码生成**：将需求文档提交给 Claude，由 Claude 进行代码编写
3. **获取成果**：Claude 返回了完整的前端代码、后端代码以及数据库初始化脚本

### 第四步：本地运行与调试

由于本地已配置好 Java、Maven、Node.js、MySQL 等开发环境，我将生成的代码部署到本地进行运行和调试。

### 第五步：功能测试与验收

对系统的各项功能进行了测试：
- ✅ 客户的新增、编辑、删除、搜索
- ✅ 跟进记录的添加和展示
- ✅ KPI数据统计和可视化

测试结果符合预期，实现了我想要的功能效果。

---

## 🛠️ 技术栈

| 层级 | 技术 |
|------|------|
| 后端框架 | Spring Boot 3.2.0 |
| ORM | Spring Data JPA |
| 数据库 | MySQL 8.0 |
| 前端框架 | Vue 3.4 + Composition API |
| UI组件库 | Element Plus 2.4 |
| 构建工具 | Maven / Vite |

---

## 📁 项目结构

```
crm-system/
├── backend/                      # 后端项目（Spring Boot）
│   ├── src/main/java/.../
│   │   ├── config/               # 配置类（跨域等）
│   │   ├── controller/           # 控制器层
│   │   ├── entity/               # 实体类
│   │   ├── repository/           # 数据访问层
│   │   ├── service/              # 业务逻辑层
│   │   └── CrmApplication.java   # 启动类
│   └── pom.xml
│
├── frontend/                     # 前端项目（Vue 3）
│   ├── src/
│   │   ├── api/                  # API接口封装
│   │   ├── router/               # 路由配置
│   │   ├── views/                # 页面组件
│   │   └── App.vue
│   └── package.json
│
├── sql/
│   └── init.sql                  # 数据库初始化脚本
│
└── README.md
```

---

## 📄 API 接口

### 客户管理

| 方法 | 路径 | 描述 |
|------|------|------|
| GET | `/api/customers` | 获取客户列表 |
| GET | `/api/customers/{id}` | 获取客户详情 |
| POST | `/api/customers` | 新增客户 |
| PUT | `/api/customers/{id}` | 更新客户 |
| DELETE | `/api/customers/{id}` | 删除客户 |

### 跟进记录

| 方法 | 路径 | 描述 |
|------|------|------|
| GET | `/api/follow-ups/customer/{id}` | 获取客户的跟进记录 |
| POST | `/api/follow-ups` | 新增跟进记录 |
| GET | `/api/follow-ups/kpi` | 获取销售KPI数据 |

---

## 🗄️ 数据库设计

### 客户表 (customers)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT | 主键 |
| name | VARCHAR | 客户名称 |
| company | VARCHAR | 所属公司 |
| phone | VARCHAR | 联系电话 |
| email | VARCHAR | 邮箱 |
| remark | TEXT | 备注 |

### 跟进记录表 (follow_up_records)

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT | 主键 |
| customer_id | BIGINT | 客户ID |
| type | ENUM | 跟进类型（电话/会议/拜访/邮件） |
| content | TEXT | 跟进内容 |
| follow_date | DATE | 跟进日期 |
| sales_person | VARCHAR | 销售人员 |
| next_step | VARCHAR | 下一步计划 |

---

## 🚀 运行方式

```bash
# 1. 初始化数据库
mysql -u root -p < sql/init.sql

# 2. 启动后端（修改 application.properties 中的数据库密码）
cd backend && mvn spring-boot:run

# 3. 启动前端
cd frontend && npm install && npm run dev

# 4. 访问系统
http://localhost:3000
```

---

## 📝 总结

由于时间有限，本项目可能还存在一些不足之处。但通过这次开发，我体验了从需求分析、技术选型到 AI 辅助编码的完整流程，也验证了 AI 工具在提升开发效率方面的巨大潜力。

感谢您的阅读！
