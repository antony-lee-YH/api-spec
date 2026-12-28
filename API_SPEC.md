# 取得 Access Token (Microsoft Entra ID)

呼叫受保護的 aocc-ie Web App 前，取得 Access Token 的規格。

---
<br>

## Version

| Version | Date | Author | Description |
|---|---|---|---|
| 1.0.0 | 2026-12-17 | AOCC | 首版規格：向 Entra ID 取得 Access Token，並帶 Token 呼叫 Web App |

---
<br>

## API Version History

| Version | API URI | Status |
|---|---|---|
| v1.0 | `https://login.microsoftonline.com/301f59c4-c269-4a66-8a8c-f5daab211fa3/oauth2/v2.0/token` | Current version |

---
<br><br>

# API Specification


---

<br>

## A. Request & URL Specification

### A.1 取得 Access Token

#### A.1.1 API URL

```
https://login.microsoftonline.com/301f59c4-c269-4a66-8a8c-f5daab211fa3/oauth2/v2.0/token
```

備註：URL 路徑中的 `301f59c4-c269-4a66-8a8c-f5daab211fa3` 為公司的 Entra ID 租用戶 ID（Tenant ID），為固定值。

#### A.1.2 Method

```
POST
```

#### A.1.3 Header

| Name | Value | Required | Description |
|---|---|---|---|
| `Content-Type` | `application/x-www-form-urlencoded` | Y | Body 格式 |

#### A.1.4 Request Example

```
POST https://login.microsoftonline.com/301f59c4-c269-4a66-8a8c-f5daab211fa3/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id=b8927506-e4f5-4b3e-a0af-ffa6971763fe
&client_secret=<client_secret>
&scope=api://b8927506-e4f5-4b3e-a0af-ffa6971763fe/.default
```

---

<br>

## B. Payload Specification

### B.1 取得 Access Token（對應 A.1）

#### B.1.1 Request Body

Body 格式為 `x-www-form-urlencoded`。

| Name | Required | Description |
|---|---|---|
| `grant_type` | Y | 固定值為 `client_credentials` |
| `client_id` | Y | aocc-ie 的應用程式（用戶端）識別碼，固定值為 `b8927506-e4f5-4b3e-a0af-ffa6971763fe` |
| `client_secret` | Y | 由 aocc-ie 負責人提供，**每 90 天更換一次** |
| `scope` | Y | 指定要呼叫 aocc-ie 這支 Web App，固定值為 `api://b8927506-e4f5-4b3e-a0af-ffa6971763fe/.default` |

注意：`client_secret` 為機敏資訊，請勿寫入程式碼、版本控制或對外文件。

#### B.1.2 Response Body

| Name | Type | Description |
|---|---|---|
| `token_type` | string | 固定為 `Bearer` |
| `expires_in` | number | Token 有效秒數，約 3599 秒（約 1 小時） |
| `access_token` | string | Access Token，呼叫 Web App 時以 `Authorization: Bearer <access_token>` 帶上 |

---

<br>

## C. Examples

### C.1 成功 (200 OK)

```jsonc
// → Client：向 Entra ID 取得 Access Token
// POST https://login.microsoftonline.com/301f59c4-c269-4a66-8a8c-f5daab211fa3/oauth2/v2.0/token
// grant_type=client_credentials&client_id=b8927506-e4f5-4b3e-a0af-ffa6971763fe&client_secret=<client_secret>&scope=api://b8927506-e4f5-4b3e-a0af-ffa6971763fe/.default

// ← Entra ID：回傳 Access Token
{
  "token_type": "Bearer",
  "expires_in": 3599,
  "access_token": "<access_token>"
}

// → Client：帶 Access Token 呼叫 Web App
// GET https://dev-aocc-ai-agent-master.azurewebsites.net/
// Authorization: Bearer <access_token>

// ← Web App：200 OK
{ "message": "ok" }
```

### C.2 失敗：未帶 Token (401 Unauthorized)

```jsonc
// → Client：未帶 Authorization header（Postman: Auth type = No Auth）
// GET https://dev-aocc-ai-agent-master.azurewebsites.net/

// ← Web App：401 Unauthorized
```

### C.3 失敗：Token 無效或已過期 (401 Unauthorized)

```jsonc
// → Client：帶了錯誤或已過期的 Token（Token 約 1 小時過期）
// GET https://dev-aocc-ai-agent-master.azurewebsites.net/
// Authorization: Bearer <invalid_or_expired_access_token>

// ← Web App：401 Unauthorized
// 處理方式：重新依 A.1 向 Entra ID 取得新的 Access Token
```
