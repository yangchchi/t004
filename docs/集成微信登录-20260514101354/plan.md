# 微信授权登录 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: 按顺序完成每个Task，遵循TDD原则（先写测试后实现），每个步骤完成后验证其输出，确保所有测试通过后再进入下一个Task。

**Goal:** 实现微信授权登录功能，支持新老用户自动匹配与注册，降低用户注册门槛，确保登录流程成功率>99%。

**Architecture:** Express.js 后端，包含认证路由、用户服务、微信API客户端。采用分层架构：路由层处理HTTP请求与响应，服务层封装业务逻辑，数据访问层处理用户存储，外部服务层封装微信API调用。

**Tech Stack:** TypeScript 5+, Express.js, Zod (用于请求验证)，JWT (用于生成登录态)，crypto (用于生成随机state)。

---

## 0. 执行约定（必须先完成）

**Files:** `package.json`, `tsconfig.json`, `README.md`

- [ ] **Step 1: 环境与依赖检查**
  Run: `npm list express zod jsonwebtoken && node --version`
  Expected: 列出所需包及版本，Node版本符合预期（如>=18）。若缺失，则 `npm install express zod jsonwebtoken @types/express @types/node typescript ts-node-dev --save-dev`

- [ ] **Step 2: 项目结构与初始化**
  Run: 检查或创建以下目录结构：`src/` 下含 `routes/`, `services/`, `models/`, `utils/`, `external/`, `tests/`。初始化 TypeScript 配置。
  Expected: 目录结构建立，`tsconfig.json` 存在且配置正确（`"target": "ES2022"`, `"module": "commonjs"`, `"outDir": "./dist"`）。

---

### Task 1: 建立数据模型与基础工具

**Files:**
- Create: `src/domain/user.ts`, `src/domain/auth.ts`
- Create: `src/dto/request.ts`, `src/dto/response.ts`, `src/external/wechat.ts`
- Create: `src/utils/crypto.ts`
- Test: `tests/utils/crypto.test.ts`

- [ ] **Step 1.1: 实现领域模型接口**
  Run: 根据 TS 中定义，创建 `src/domain/user.ts` 和 `src/domain/auth.ts`，导出 `User` 和 `AuthSession` 接口。
  Expected: 接口定义与 TS 完全一致，无语法错误。

- [ ] **Step 1.2: 实现 DTO 与外部接口定义**
  Run: 创建 `src/dto/request.ts`, `src/dto/response.ts`, `src/external/wechat.ts`，分别定义 `WechatCallbackRequestSchema`、`ApiResponse` 等类型和接口。
  Expected: Zod Schema 和 TypeScript 接口定义正确，能直接导入使用。

- [ ] **Step 1.3: 实现并测试密码学工具函数**
  Run: 在 `src/utils/crypto.ts` 中实现 `generateRandomState()` 函数。在 `tests/utils/crypto.test.ts` 中编写测试，验证生成的 state 长度和随机性。
  Expected: `generateRandomState` 返回一个32字符的十六进制字符串。测试通过。

---

### Task 2: 实现微信 API 客户端与服务层

**Files:**
- Create: `src/external/wechat-api-client.ts`
- Create: `src/services/user.service.ts`
- Create: `src/services/auth.service.ts`
- Test: `tests/external/wechat-api-client.test.ts`, `tests/services/user.service.test.ts`, `tests/services/auth.service.test.ts`

- [ ] **Step 2.1: 实现微信 API 客户端（模拟）**
  Run: 创建 `src/external/wechat-api-client.ts`，实现 `fetchWechatAccessToken` 和 `fetchWechatUserInfo` 函数。**先实现为模拟函数**，根据输入 `code` 返回预定义的成功/失败数据。
  Expected: 函数签名正确，能模拟 TS 中定义的 `WechatAccessTokenResponse` 和 `WechatUserInfoResponse`。为 `valid_code` 和 `invalid_code` 分别返回成功和失败数据。

- [ ] **Step 2.2: 实现并测试用户服务**
  Run: 创建 `src/services/user.service.ts`，实现 `findUserByWechatId`, `findUserByPhone`, `createUser`, `linkWechatAccount` 函数。**先实现为内存模拟**（如使用 Map 存储用户）。
  Expected: 函数能按业务规则（规则1、规则2）查询和操作用户数据。编写单元测试覆盖新用户创建、老用户查找、手机号关联等场景。

- [ ] **Step 2.3: 实现并测试认证服务核心流程**
  Run: 创建 `src/services/auth.service.ts`，实现 `generateAuthUrl`, `validateState`, `processUser`（包含手机号格式化）和 `handleWechatCallback` 函数骨架。依赖上一步的模拟服务。
  Expected: `processUser` 函数逻辑严格遵循 FS 中的规则1、2、3。`normalizePhoneNumber` 函数能正确去除 `+86` 前缀。编写单元测试覆盖 TS 中列出的6个测试用例。

---

### Task 3: 实现 Express 路由与中间件

**Files:**
- Create: `src/routes/auth.routes.ts`
- Create: `src/middleware/validation.middleware.ts`
- Create: `src/middleware/error.middleware.ts`
- Modify: `src/app.ts` 或 `src/index.ts` (主应用文件)
- Test: `tests/routes/auth.routes.test.ts` (使用 supertest)

- [ ] **Step 3.1: 实现请求验证中间件**
  Run: 创建 `src/middleware/validation.middleware.ts`，实现一个通用中间件，使用 `WechatCallbackRequestSchema` 验证请求查询参数，失败时按 TS 规范返回 400 错误。
  Expected: 中间件能正确拦截无效参数，并返回格式化的 Zod 错误信息。

- [ ] **Step 3.2: 实现错误处理中间件**
  Run: 创建 `src/middleware/error.middleware.ts`，实现一个错误处理中间件，能捕获不同种类的错误（如 `Error('非法请求')`）并映射为 TS 中定义的相应 HTTP 状态码和 JSON 响应。
  Expected: 错误 `message` 与状态码对应关系正确：403 -> “非法请求”，401 -> “微信授权失败”，422 -> “需要授权手机号才能完成注册”，500 -> “系统错误”。

- [ ] **Step 3.3: 实现认证路由**
  Run: 创建 `src/routes/auth.routes.ts`，实现两个 GET 端点：`/auth/wechat/url` 和 `/auth/wechat/callback`。回调端点需使用验证中间件，并调用 `auth.service` 中的函数。
  Expected: 路由定义正确，`/auth/wechat/url` 返回 `{ url: string }`。`/auth/wechat/callback` 集成验证、业务逻辑和错误处理。

- [ ] **Step 3.4: 集成路由与编写API测试**
  Run: 在主应用文件中挂载路由和中间件。使用 `supertest` 编写 `tests/routes/auth.routes.test.ts`，对两个端点进行集成测试，模拟各种成功和失败场景。
  Expected: 应用能正常启动。所有集成测试通过，响应格式与示例完全一致。

---

### Task 4: 集成与配置

**Files:**
- Create: `src/config/index.ts`
- Modify: `src/services/auth.service.ts`, `src/external/wechat-api-client.ts`
- Create: `.env.example`, `README.md` (配置说明部分)

- [ ] **Step 4.1: 实现配置管理**
  Run: 创建 `src/config/index.ts`，从环境变量读取 `APP_ID`、`APP_SECRET`、`REDIRECT_URI`、`JWT_SECRET`。提供默认值或开发环境示例。
  Expected: 配置能安全加载，在缺失关键配置时给出明确错误提示。

- [ ] **Step 4.2: 替换模拟为真实/可配置实现**
  Run: 修改 `src/services/auth.service.ts`，将 `storeSession` 和 `validateState` 的实现从内存改为可持久化方案（如 Redis，或为简化仍用内存但注明）。修改 `src/external/wechat-api-client.ts`，将模拟函数替换为真实的 HTTP 请求到微信 API（使用 `node-fetch` 或 `axios`），使用从配置读取的 `APP_ID` 和 `APP_SECRET`。
  Expected: 微信客户端能根据配置构造真实请求 URL。`state` 的存储与验证逻辑清晰。

- [ ] **Step 4.3: 完善文档与环境配置**
  Run: 创建 `.env.example` 文件，列出所有必需的环境变量。更新 `README.md`，包含项目简介、如何设置微信开放平台应用、如何配置环境变量、如何运行和测试。
  Expected: 新开发者能根据 `README.md` 成功配置并启动项目。

---

## 全局验收标准（完成本计划前必须全部满足）

- [ ] **业务功能完整**：支持通过微信授权URL发起登录、处理回调、匹配新老用户、自动创建账号（需手机号）、生成JWT登录态。
- [ ] **安全规则满足**：`state` 参数防篡改机制有效；新用户未授权手机号时被正确阻止。
- [ ] **接口规范符合**：`/auth/wechat/url` 和 `/auth/wechat/callback` 两个API的请求响应格式、HTTP状态码、错误信息与 FS/TS 定义完全一致。
- [ ] **数据处理正确**：从微信获取的带国家码手机号（如`+8613812345678`）在入库前被正确转换为标准格式（`13812345678`）。
- [ ] **测试覆盖充分**：单元测试覆盖所有核心业务逻辑（用户匹配规则、手机号格式化、state生成）；集成测试覆盖所有API成功与失败场景（对应TS中的6个测试用例）；所有测试通过。
- [ ] **配置与文档**：关键配置（微信AppID/Secret、JWT密钥、回调地址）可通过环境变量管理；项目包含清晰的 `README.md` 说明如何部署和配置。