---
name: pcm-dashboard
status: backlog
created: 2025-09-03T16:48:57Z
updated: 2025-09-03T17:46:36Z
progress: 0%
prd: .claude/prds/pcm-dashboard.md
github: https://github.com/nick0918964388/pcm-dashboard/issues/1
---

# Epic: pcm-dashboard

## Overview

PCM Dashboard 是一個基於Web的工程專案管理平台，採用現代化的三層架構設計。系統核心理念是"統一儀表板"，將分散的專案資訊整合到單一介面，透過模組化設計支援漸進式功能擴展。技術策略著重於簡化實作、快速交付，並預留外部系統整合的彈性介面。

## Architecture Decisions

### 核心技術選擇
- **Frontend**: React + TypeScript + Tailwind CSS
  - 理由：快速開發、組件重用性高、生態系完整
- **Backend**: Node.js + Express + TypeScript
  - 理由：團隊技能匹配、開發效率高、API設計簡潔
- **Database**: PostgreSQL + Prisma ORM
  - 理由：資料一致性需求、複雜查詢支援、長期資料保存
- **Authentication**: JWT + bcrypt
  - 理由：無狀態架構、簡單可靠、符合安全要求

### 設計模式
- **模組化架構**: 每個功能模組獨立開發和部署
- **API-First設計**: 前後端分離，支援未來擴展
- **配置驅動**: 外部系統整合透過配置檔管理
- **事件驅動**: 稽核日誌和通知系統使用事件機制

## Technical Approach

### Frontend Components
```
Layout System:
├── AuthLayout (登入頁面)
├── DashboardLayout (主要框架)
│   ├── Sidebar (專案選擇、導航)
│   ├── TopBar (使用者資訊、設定)
│   └── MainContent (動態模組載入)
└── Shared Components
    ├── KPICard (指標卡片)
    ├── ChartComponents (圖表元件)
    └── DataTable (資料表格)

State Management:
- Zustand (輕量化狀態管理)
- React Query (API狀態管理)
- Local Storage (使用者偏好設定)
```

### Backend Services
```
API Architecture:
├── /auth/* (身份驗證)
├── /projects/* (專案管理)
├── /dashboard/* (儀表板資料)
├── /hr/* (人力資源)
├── /schedule/* (時程管理)
├── /cost/* (成本管理)
├── /quality/* (品質管理)
├── /external/* (外部系統代理)
└── /admin/* (系統管理)

Data Models:
- User (使用者、權限)
- Project (專案基本資訊)
- ProjectData (各模組資料)
- AuditLog (稽核日誌)
- ExternalConfig (外部系統配置)
```

### Infrastructure
```
Deployment Stack:
├── Frontend: Static hosting (Nginx)
├── Backend: Node.js (PM2 process manager)
├── Database: PostgreSQL
├── File Storage: Local filesystem + backup
└── Monitoring: Application logs + health check

Security Layers:
├── HTTPS/TLS termination
├── JWT token validation middleware
├── Rate limiting (API protection)
├── Input sanitization & validation
└── SQL injection prevention (Prisma)
```

## Implementation Strategy

### Development Phases
1. **Phase 1 (MVP - 6週)**: 核心平台功能
2. **Phase 2 (4週)**: 資料整合與視覺化
3. **Phase 3 (4週)**: 外部系統整合與進階功能
4. **Phase 4 (2週)**: 效能最佳化與品質提升

### Risk Mitigation
- **外部API不穩定**: 實作cache機制和fallback顯示
- **效能需求**: 分頁載入、懶加載、資料快取
- **使用者採用**: 直觀UI設計、段階式功能開放

### Testing Approach
- **Unit Tests**: Jest + React Testing Library (80%+ coverage)
- **Integration Tests**: API endpoint testing
- **E2E Tests**: Playwright (關鍵使用者流程)
- **Performance Tests**: 負載測試關鍵API

## Tasks Created

- [ ] #2 - 專案基礎架構與開發環境建置 (parallel: false)
- [ ] #3 - 身份驗證系統與權限管理 (parallel: true)
- [ ] #4 - 專案選擇與基礎儀表板框架 (parallel: true)
- [ ] #5 - KPI儀表板與資料視覺化組件 (parallel: true)
- [ ] #6 - 人力資源管理模組 (刷卡資料整合) (parallel: true)
- [ ] #7 - 時程與成本管理模組 (parallel: true)
- [ ] #8 - 外部系統整合介面與代理服務 (parallel: true)
- [ ] #9 - 系統管理、稽核日誌與效能最佳化 (parallel: true)

**Total tasks**: 8
**Parallel tasks**: 7
**Sequential tasks**: 1
**Estimated total effort**: 300-380 hours (約16-20週)

## Dependencies

### External Dependencies
- **刷卡系統API**: HR模組資料來源
- **GPS追蹤系統**: 即時位置資料
- **環保監測設備**: 環境數據API
- **攝影機系統**: 即時影像串流URL
- **工安環保系統**: 外部連結整合

### Internal Dependencies
- **資料庫伺服器**: PostgreSQL 12+
- **Node.js環境**: v18+ LTS
- **網路基礎設施**: HTTPS支援
- **備份機制**: 定期資料備份策略

### Team Dependencies
- **前端開發**: React/TypeScript 技能
- **後端開發**: Node.js/API 設計經驗
- **資料庫管理**: PostgreSQL 管理能力
- **使用者訓練**: 系統操作培訓計畫

## Success Criteria (Technical)

### Performance Benchmarks
- 頁面初始載入 < 2秒
- API 回應時間 < 500ms (95th percentile)
- 資料庫查詢效率 < 100ms
- 同時50使用者無效能衰減

### Quality Gates
- 程式碼覆蓋率 > 80%
- 安全掃描無高風險漏洞
- 可用性測試通過率 > 95%
- 所有E2E測試通過

### Acceptance Criteria
- 所有PRD功能需求實作完成
- 稽核日誌記錄完整性驗證
- 外部系統整合功能測試
- 使用者權限控制驗證

## Estimated Effort

### Overall Timeline
- **總開發時程**: 16週 (4個月)
- **核心開發資源**: 2-3位全職開發者
- **專案管理**: 1位專案經理 (部分時間)

### Resource Requirements
- **Senior Full-stack Developer**: 1位 (全程)
- **Frontend Developer**: 1位 (前12週)
- **Backend/Database Developer**: 1位 (全程)
- **UI/UX Designer**: 1位 (前6週)

### Critical Path Items
1. **週1-2**: 架構設計與環境建置
2. **週3-6**: 身份驗證與基礎框架
3. **週7-10**: 核心儀表板功能
4. **週11-14**: 資料整合與外部系統
5. **週15-16**: 測試、最佳化與交付

---

*此Epic將作為pcm-dashboard技術實作的指導文件，所有開發任務將基於此架構展開。*