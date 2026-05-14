# 功能规格（FS）：spec-1776666753027

## 元信息

- 流水线：集成微信登录-生产流水线
- 规格 ID：spec-1776666753027
- 关联 PRD：prd-1776666718565
- 状态：draft
- 更新时间：2026-05-14T02:12:06.864Z


---

# FS 正文（Markdown）

# FS

## 1. 目标
为系统集成微信授权登录功能，解决用户快速注册与登录问题。成功标准：用户可通过微信扫码或授权手机号，在系统内完成登录或注册流程。

## 2. 角色与场景
- 用户：所有未登录或新注册的终端用户。
- 使用场景：用户在Web或移动端登录页，选择“微信登录”入口。

## 3. 功能
### 功能点1：微信授权码获取与用户信息解析
- 输入：微信OAuth2授权码 `wx_code`。
- 规则：
  - IF 收到 `wx_code`，THEN 调用微信API（`/sns/oauth2/access_token`）换取 `access_token` 和 `openid`。
  - IF 换取成功，THEN 调用微信API（`/sns/userinfo`）获取用户基本信息（如昵称、头像）。
  - IF 用户授权了手机号，THEN 调用微信API（`/wxa/business/getuserphonenumber`）获取加密手机号并解密。
- 输出：一个包含 `openid`, `unionid`（如有）, `nickname`, `avatar`, `phone_number` 的用户信息对象 `wechat_user_info`。
- 验收标准：系统能正确解析出微信用户的唯一标识 `openid` 和手机号 `phone_number`。

### 功能点2：用户匹配与状态判断
- 输入：`wechat_user_info`（来自功能点1）。
- 规则：
  - IF `openid` 或 `unionid` 在用户表中已存在，THEN 获取关联的本地用户ID。
  - IF 本地用户ID存在，THEN 检查该用户的 `is_active` 字段。
    - IF `is_active` == true，THEN 执行【功能点3：用户直接登录】。
    - IF `is_active` == false 或 用户不存在，THEN 执行【功能点4：创建并激活新用户】。
- 输出：执行下一步操作的指令（登录或创建用户）。
- 验收标准：能准确判断用户是否存在及是否激活，并路由到正确的流程。

### 功能点3：用户直接登录
- 输入：已激活的本地用户ID。
- 规则：
  - IF 输入为已激活的本地用户ID，THEN 为该用户生成系统会话（如JWT Token）并记录登录日志。
- 输出：系统登录成功的响应，包含 `access_token`、用户基础资料、重定向URL。
- 验收标准：用户获得有效Token，可访问需要登录的页面。

### 功能点4：创建并激活新用户
- 输入：`wechat_user_info`（来自功能点1），且判定用户不存在或未激活。
- 规则：
  - IF `wechat_user_info.phone_number` 在用户表中已存在，THEN 将此微信账号与现有手机号账户绑定（更新 `openid`/`unionid`）。
  - IF `wechat_user_info.phone_number` 在用户表中不存在，THEN 使用微信昵称、头像、手机号创建新用户记录。
  - THEN 将新创建或绑定的用户 `is_active` 设置为 true。
  - THEN 执行【功能点3：用户直接登录】。
- 输出：新创建或更新的用户记录，并执行登录流程。
- 验收标准：新用户记录被正确创建或绑定，且状态为激活，并完成自动登录。

## 4. 规则补充
- 全局业务规则（if-then）
  - IF 调用任何微信API返回错误，THEN 终止流程，向用户前端展示“微信服务暂时不可用”。
  - IF 获取到的 `phone_number` 为空，THEN 终止流程，向用户前端展示“需要授权手机号才能登录”。
  - IF 创建用户时，`phone_number` 已存在但关联了其他微信 `openid`，THEN 终止流程，向用户前端展示“该手机号已被其他微信账号绑定”。

## 5. 示例（必须）
### 正常：
**场景：新用户首次微信登录**
Input: 有效的 `wx_code`，且用户授权了手机号。
Output:
1.  获取到 `wechat_user_info`：`{openid: “abc123″, phone_number: “13800138000″}`。
2.  判断用户不存在，使用手机号创建新用户。
3.  生成 `access_token: “jwt_token_xyz”`，重定向至首页。

**场景：老用户再次登录**
Input: 有效的 `wx_code`，该 `openid` 已绑定激活用户。
Output:
1.  获取到 `wechat_user_info`，匹配到已存在用户。
2.  直接生成 `access_token: “jwt_token_xyz”`，重定向至首页。

### 异常：
**场景：微信API调用失败**
Input: 有效的 `wx_code`。
Output: 前端页面提示：“微信服务暂时不可用，请稍后重试。”

**场景：用户未授权手机号**
Input: 有效的 `wx_code`，但用户未授权手机号。
Output: 前端页面提示：“需要授权手机号才能完成登录。”

**场景：手机号已被其他微信绑定**
Input: 有效的 `wx_code`，`phone_number` 为 “13800138000”，但该手机号在系统中已绑定另一个 `openid`。
Output: 前端页面提示：“该手机号已被其他微信账号绑定。”
