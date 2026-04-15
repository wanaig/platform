# ECG Intelligence Platform

心电智能分析平台 - 前后端分离项目

## 项目结构

```
ecg-platform/
├── backend/          # Spring Boot 后端 (Java 17)
├── frontend/         # Vue 3 前端 (Node.js 20+)
└── README.md
```

## 快速启动

### 前置条件

- JDK 17+
- Node.js 20+
- MySQL 8.0

### 后端启动

```bash
cd backend
# 初始化数据库 (见 sql/init.sql)
./mvnw spring-boot:run
# 或用 IDE 直接运行 EcgIntelligenceApplication
```

后端默认端口：**8080**

### 前端启动

```bash
cd frontend
npm install
npm run dev
```

前端默认端口：**5173**，开发时自动代理 `/api` 请求到 `http://localhost:8080`

### 构建生产版本

```bash
cd frontend
npm run build
# 产物在 frontend/dist/
```

## 技术栈

| 端   | 技术 |
|------|------|
| 后端 | Spring Boot 3.5 + MyBatis + MySQL |
| 前端 | Vue 3 + Vite + Element Plus + ECharts + Pinia |

## 文档

- 后端 API 设计：`backend/docs/backend-api-design.md`
- 数据库脚本：`backend/sql/init.sql`