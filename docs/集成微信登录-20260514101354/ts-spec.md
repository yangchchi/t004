# 技术规格（TS）：spec-1776666753027

## 元信息

- 流水线：集成微信登录-生产流水线
- 规格 ID：spec-1776666753027
- 关联 PRD：prd-1776666718565
- 状态：draft
- 更新时间：2026-05-14T02:12:06.864Z


---

# TS 正文（Markdown）

# TS

## 1. 技术栈
- 语言：TypeScript 5+
- 框架：Express.js + Zod

## 2. 数据模型

```typescript
// domain/user.ts
export interface User {
  id: string;
  phone: string | null;
  wechatOpenId: string | null;
  wechatUnionId: string | null;
  createdAt: Date;
  updatedAt: Date;
}

// domain/auth.ts
export interface AuthSession {
  state: string;
  createdAt: Date;
}

// dto/request.ts
import { z } from 'zod';

export const WechatCallbackRequestSchema = z.object({
  code: z.string().min(1),
  state: z.string().min(1)
});

export type WechatCallbackRequest = z.infer<typeof WechatCallbackRequestSchema>;

// dto/response.ts
export interface ApiResponse<T = unknown> {
  success: boolean;
  data?: T;
  message?: string;
}

export interface AuthUrlResponse {
  url: string;
}

export interface LoginSuccessResponse {
  user: {
    id: string;
    phone: string | null;
  };
  token: string;
}

// external/wechat.ts
export interface WechatAccessTokenResponse {
  access_token: string;
  expires_in: number;
  openid: string;
  unionid?: string;
}

export interface WechatUserInfoResponse {
  openid: string;
  unionid?: string;
  phoneNumber?: string;
}
```

## 3. API

### 3.1 获取微信授权URL
- 路径：`GET /auth/wechat/url`
- 请求：无
- 响应：
```typescript
{
  success: true,
  data: {
    url: string
  }
}
```
- 错误码：无

### 3.2 处理微信回调
- 路径：`GET /auth/wechat/callback`
- 请求参数：
```typescript
{
  code: string,
  state: string
}
```
- 响应：
```typescript
// 成功
{
  success: true,
  data: {
    user: {
      id: string,
      phone: string | null
    },
    token: string
  }
}

// 失败
{
  success: false,
  message: string
}
```
- 错误码：
  - 400: 参数验证失败
  - 401: 微信授权失败
  - 403: 非法请求 (state不匹配)
  - 422: 需要授权手机号才能完成注册

## 4. 核心流程

```typescript
// 流程1: 生成授权URL
function generateAuthUrl(): string {
  const state = generateRandomState();
  storeSession(state);
  
  return `https://open.weixin.qq.com/connect/oauth2/authorize?appid=${APP_ID}&redirect_uri=${encodeURIComponent(REDIRECT_URI)}&response_type=code&scope=snsapi_userinfo&state=${state}#wechat_redirect`;
}

// 流程2: 处理回调主流程
async function handleWechatCallback(code: string, state: string): Promise<LoginSuccessResponse> {
  // 1. 验证state
  if (!validateState(state)) {
    throw new Error('非法请求');
  }
  
  // 2. 获取access_token
  const tokenData = await fetchWechatAccessToken(code);
  
  // 3. 获取用户信息
  const wechatUser = await fetchWechatUserInfo(tokenData.access_token, tokenData.openid);
  
  // 4. 处理用户
  const result = await processUser(wechatUser);
  
  // 5. 生成登录态
  const token = generateJWT(result.user.id);
  
  return {
    user: {
      id: result.user.id,
      phone: result.user.phone
    },
    token
  };
}

// 流程3: 用户处理逻辑
async function processUser(wechatUser: WechatUserInfoResponse): Promise<{ user: User }> {
  // 规则1: 通过openid查找用户
  let user = await findUserByWechatId(wechatUser.openid, wechatUser.unionid);
  
  if (user) {
    return { user };
  }
  
  // 规则2: 有手机号的情况
  if (wechatUser.phoneNumber) {
    const phone = normalizePhoneNumber(wechatUser.phoneNumber);
    
    // 2.1 通过手机号查找用户
    user = await findUserByPhone(phone);
    
    if (user) {
      // 关联微信账号
      await linkWechatAccount(user.id, wechatUser.openid, wechatUser.unionid);
      return { user };
    }
    
    // 2.2 创建新用户
    user = await createUser({
      phone,
      wechatOpenId: wechatUser.openid,
      wechatUnionId: wechatUser.unionid
    });
    return { user };
  }
  
  // 规则3: 无手机号，新用户
  throw new Error('需要授权手机号才能完成注册');
}

// 工具函数
function normalizePhoneNumber(phoneWithCountryCode: string): string {
  // 移除+86前缀
  return phoneWithCountryCode.replace(/^\+86/, '');
}

function generateRandomState(): string {
  return crypto.randomBytes(16).toString('hex');
}
```

## 5. 异常处理
- 错误规则：
  1. 参数验证失败：返回400，message为Zod错误详情
  2. state验证失败：返回403，message="非法请求"
  3. 微信API调用失败：返回401，message="微信授权失败"
  4. 新用户无手机号：返回422，message="需要授权手机号才能完成注册"
  5. 数据库操作失败：返回500，message="系统错误"

## 6. 测试用例

### 用例1: 新用户授权手机号
- 输入：
```typescript
{
  code: 'valid_code',
  state: 'matching_state'
}
// Mock微信返回: openid='openid_001', phoneNumber='+8613812345678'
```
- 输出：
```typescript
{
  success: true,
  data: {
    user: { id: 'user_001', phone: '13812345678' },
    token: 'jwt_token_001'
  }
}
```

### 用例2: 老用户已绑定微信
- 输入：
```typescript
{
  code: 'valid_code',
  state: 'matching_state'
}
// Mock微信返回: openid='existing_openid'
// Mock数据库: User { id: 'old_user', wechatOpenId: 'existing_openid' }
```
- 输出：
```typescript
{
  success: true,
  data: {
    user: { id: 'old_user', phone: '13987654321' },
    token: 'jwt_token_002'
  }
}
```

### 用例3: state不匹配
- 输入：
```typescript
{
  code: 'valid_code',
  state: 'wrong_state'
}
```
- 输出：
```typescript
{
  success: false,
  message: '非法请求'
}
```

### 用例4: 新用户未授权手机号
- 输入：
```typescript
{
  code: 'valid_code',
  state: 'matching_state'
}
// Mock微信返回: openid='new_openid', phoneNumber: undefined
```
- 输出：
```typescript
{
  success: false,
  message: '需要授权手机号才能完成注册'
}
```

### 用例5: 无效的微信code
- 输入：
```typescript
{
  code: 'invalid_code',
  state: 'matching_state'
}
// Mock微信API返回400错误
```
- 输出：
```typescript
{
  success: false,
  message: '微信授权失败'
}
```

### 用例6: 手机号格式转换
- 测试函数：`normalizePhoneNumber`
- 输入：`'+8613812345678'`
- 输出：`'13812345678'`

---

## Machine-Readable JSON（附录）

```json

```
