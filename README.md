# qnsdk-api
基于千牛PC端的API接口，二次开发者可以通过API轻松调用，实现千牛店铺，客服，会话，消息，转接，买家历史订单，三个月订单，足迹，咨询等相关的接口，二次开发可以用来实现智能客服等相关的产品。


# 千牛 SDK HTTP 接口文档

版本：2026-12-29。按当前 `qnsdk` 路由、参数校验和 JSON 类型整理，共 **29 个业务/运维接口**，另附 4 个可选宿主协议接口。所有示例 ID、昵称、文件路径和响应均为演示值；状态响应示例仅摘取关键字段。

# 疑问解答、联系方式
 交流QQ：1335704525
 
 解决一切扯皮问题！


## 1. 快速开始

完整解压运行包，双击 `start-sdk.cmd`。未登录时自动准备客户端二维码，手机扫码确认后自动加载业务桥接；已有兼容服务会复用。客户端重启后自动重新桥接。默认地址：`http://127.0.0.1:8891`。

1. `GET /healthz` 确认 HTTP 服务运行。
2. `GET /v1/status` 确认 `bridge.ok=true`，并检查所需业务桥接的 `connected`。全部配置恢复完成时 `bridgeRecovery.state=ready`，当前完整运行包为 16/16。
3. `GET /v1/shops` 取得卖家 `sellerUid`。
4. `GET /v1/conversations/active` 或买家列表取得完整 `conversationId`、`buyerId`。
5. 调用消息正文、资料、订单、商品等接口。

机器可读文件：[openapi.json](openapi.json)，OpenAPI 3.0.3，可作为 Apifox/Postman 等工具的导入源。本文和规范均覆盖业务 HTTP 接口；日常使用不需要可选 JavaScript 宿主。

## 2. 通用约定

| 项目 | 约定 |
|---|---|
| 传输 | 本机 HTTP，默认只监听 `127.0.0.1:8891` |
| 请求/响应 | JSON 使用 UTF-8；POST 建议统一 `Content-Type: application/json` |
| 鉴权 | 普通业务接口当前没有 API Key；默认供本机调用。宿主协议另有 Token |
| 来源限制 | 二维码、媒体发送、状态修改、转接、关闭等要求回环来源；有 Origin 时按代码校验同源。跨域页面可能返回 403 |
| ID | 买家、卖家、店铺、组、成员、消息 ID 用字符串保存，避免 JavaScript 大整数精度丢失 |
| 会话 ID | 示例 `123.1-456.1#11001@cntaobao`，应优先使用接口实际返回值 |
| URL 编码 | Query 中会话 ID 的 `#` 必须为 `%23`，推荐 URLSearchParams 或 urlencode；JSON body 中使用原始字符串 |
| 时间 | `readAt`、`requestTimestamp`、`messageTimestamp` 为 Unix 毫秒；原缓存 `snapshotUpdatedAt` 是日期字符串 |
| 成功结构 | 查询响应一般直接为业务对象，没有统一 `data` 包装，也不一定包含 `ok` |
| 可选字段 | SDK 未提供时可能省略；未知、不可用与明确 false/0 分别判断 |
| 主动查询 | 完整运行包默认 SDK 主动查询。`source=cache` 是显式旧数据选项，不保证实时 |
| 空数组 | HTTP 200 的空数组是成功的空结果；503/504 不是“没有数据” |
| 写请求 | 当前无 HTTP 幂等键，不自动重放发送、转接、状态修改或关闭请求。未知结果先读回核对 |
| 版本范围 | Windows x64，已验证千牛 9.97.97N 构建；原生历史、图片/视频及转接主要面向 `@cntaobao` |

正确编码的地址示例：

```text
http://127.0.0.1:8891/v1/conversations/messages?conversationId=123.1-456.1%2311001%40cntaobao&limit=50
```

## 3. 接口索引

| 编号 | 方法 | 路径 | 用途 |
|---|---|---|---|
| 1 | GET | `/healthz` | [HTTP 服务存活检查](#api-1) |
| 2 | GET | `/v1/status` | [SDK 与自动桥接状态](#api-2) |
| 3 | GET | `/v1/login/qrcode` | [读取客户端登录二维码](#api-3) |
| 4 | GET | `/v1/login/qrcode/image` | [取得二维码 PNG 图片](#api-4) |
| 5 | GET | `/v1/login/qrcode/view` | [打开二维码展示页](#api-5) |
| 6 | POST | `/v1/login/qrcode/refresh` | [刷新失效的客户端二维码](#api-6) |
| 7 | GET | `/v1/shops` | [查询当前店铺账号](#api-7) |
| 8 | GET | `/v1/accounts/status` | [查询账号在线状态](#api-8) |
| 9 | POST | `/v1/accounts/status` | [修改账号在线状态](#api-9) |
| 10 | GET | `/v1/buyers/profile` | [按 buyerId 查询客户资料](#api-10) |
| 11 | GET | `/v1/buyers/consulted-unordered` | [今日咨询未下单买家](#api-11) |
| 12 | GET | `/v1/buyers/consulted-unpaid` | [今日咨询未付款买家](#api-12) |
| 13 | GET | `/v1/buyers/all` | [全部已保存买家会话](#api-13) |
| 14 | GET | `/v1/conversations/active` | [查询当前接待会话](#api-14) |
| 15 | GET | `/v1/conversations/messages` | [查询会话消息正文与媒体](#api-15) |
| 16 | GET | `/v1/events` | [长轮询新消息事件](#api-16) |
| 17 | POST | `/v1/messages/text` | [发送文字消息](#api-17) |
| 18 | POST | `/v1/messages/image` | [发送本地图片](#api-18) |
| 19 | POST | `/v1/messages/video` | [发送本地 MP4 视频](#api-19) |
| 20 | GET | `/v1/orders/recent` | [近 3 个月订单](#api-20) |
| 21 | GET | `/v1/orders/history` | [历史订单](#api-21) |
| 22 | GET | `/v1/products/inquiry` | [咨询宝贝](#api-22) |
| 23 | GET | `/v1/products/last-purchase` | [上次购买](#api-23) |
| 24 | GET | `/v1/products/footprints` | [浏览足迹](#api-24) |
| 25 | GET | `/v1/transfer/groups` | [主动查询全部客服组](#api-25) |
| 26 | POST | `/v1/transfer/group` | [转接会话到客服组](#api-26) |
| 27 | GET | `/v1/team/members` | [查询团队成员](#api-27) |
| 28 | POST | `/v1/transfer/member` | [转接会话到团队成员](#api-28) |
| 29 | POST | `/v1/conversations/close` | [关闭当前接待会话](#api-29) |

## 4. 接口详情

<a id="api-1"></a>

### 4.1 HTTP 服务存活检查

`GET /healthz`

只说明 HTTP 服务正在运行，不代表千牛已登录或业务桥接就绪。

建议客户端超时：至少 5 秒。

请求示例：

```http
GET http://127.0.0.1:8891/healthz
```

成功 HTTP 状态：200。响应模型：[`Health`](#model-Health)。

```json
{
  "ok": true,
  "code": "running"
}
```

<a id="api-2"></a>

### 4.2 SDK 与自动桥接状态

`GET /v1/status`

此响应示例只列关键字段，其余桥接状态见数据模型。HTTP 200 仍可能包含 bridge.ok=false。bridge.services 是 SDK 通道列表，同一个 sellerUid 可有多个通道；店铺去重列表使用 /v1/shops。bridgeRecovery.state 常见 client_not_running、waiting_for_sdk、waiting_for_login、recovering、ready。客户端重启后服务会自动恢复桥接；不重放业务写入。

建议客户端超时：至少 8 秒。

请求示例：

```http
GET http://127.0.0.1:8891/v1/status
```

成功 HTTP 状态：200。响应模型：[`Status`](#model-Status)。

```json
{
  "bridge": {
    "ok": true,
    "code": "ready",
    "serviceCount": 1,
    "services": [
      {
        "channel": 0,
        "sellerUid": "456",
        "sellerNick": "示例店铺",
        "initialized": true
      }
    ]
  },
  "bridgeRecovery": {
    "enabled": true,
    "state": "ready",
    "ready": 16,
    "total": 16
  },
  "receiveSource": "client-event-log",
  "eventLogAvailable": true,
  "latestCursor": 0,
  "nativeHistory": {
    "connected": true
  },
  "loginQr": {
    "enabled": true,
    "readerAvailable": true,
    "autoLaunch": true,
    "autoSwitchToQR": true,
    "refreshSupported": true
  }
}
```

<a id="api-3"></a>

### 4.3 读取客户端登录二维码

`GET /v1/login/qrcode`

未运行时自动拉起安装好的千牛并切换二维码登录页；已显示时复用。请保持窗口可见，手机扫码确认由使用者完成。二维码不是登录成功证明，登录后查询 /v1/status。

建议客户端超时：至少 50 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `clientPid` | integer | 否 | 1..4294967295 | 千牛主进程 PID，多开时指定；仅适用于客户端二维码 source=window。 |
| `source` | string | 否 | window/web；默认 window | window 绑定千牛客户端。可选 web 是独立网页登录二维码，不承诺绑定桌面客户端，不作为默认登录流程。 |
| `qrId` | string | 否 | — | 仅 source=web 时，可带上次返回的 qrId 复用同一 web 二维码会话。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/login/qrcode
```

成功 HTTP 状态：200。响应模型：[`LoginQRCode`](#model-LoginQRCode)。

```json
{
  "ok": true,
  "code": "login_qr_captured",
  "clientPid": 1234,
  "clientBound": true,
  "clientLaunched": false,
  "qrPageSwitched": false,
  "refreshed": false,
  "mimeType": "image/png",
  "imageBase64": "PNG_BASE64",
  "imagePath": "/v1/login/qrcode/image?source=window&clientPid=1234",
  "width": 296,
  "height": 294,
  "source": "qianniu-login-window",
  "readAt": 1790000000000,
  "expirationKnown": false
}
```

<a id="api-4"></a>

### 4.4 取得二维码 PNG 图片

`GET /v1/login/qrcode/image`

成功为 PNG 二进制；失败为 JSON 错误。不要把错误响应保存为图片。

建议客户端超时：至少 50 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `clientPid` | integer | 否 | 1..4294967295 | 千牛主进程 PID，多开时指定；仅适用于客户端二维码 source=window。 |
| `source` | string | 否 | window/web；默认 window | window 绑定千牛客户端。可选 web 是独立网页登录二维码，不承诺绑定桌面客户端，不作为默认登录流程。 |
| `qrId` | string | 否 | — | 仅 source=web 时，可带上次返回的 qrId 复用同一 web 二维码会话。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/login/qrcode/image
```

成功 HTTP 状态：200。响应类型：`image/png`，失败时读取错误 JSON。

<a id="api-5"></a>

### 4.5 打开二维码展示页

`GET /v1/login/qrcode/view`

浏览器打开该地址。页面约每 8 秒检查一次，二维码失效后尝试刷新；登录完成后显示 SDK 已就绪或正在恢复。隐藏页面时暂停轮询。

建议客户端超时：至少 8 秒。

请求示例：

```http
GET http://127.0.0.1:8891/v1/login/qrcode/view
```

成功 HTTP 状态：200。响应类型：`text/html`，失败时读取错误 JSON。

<a id="api-6"></a>

### 4.6 刷新失效的客户端二维码

`POST /v1/login/qrcode/refresh`

空 JSON 对象 {} 为合法请求。只刷新客户端二维码，码仍有效时复用并返回 refreshed=false；手机继续扫码确认。可选 body.clientPid 指定客户端，不支持 source=web。

建议客户端超时：至少 50 秒。

JSON 请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `clientPid` | integer | 否 | 可省略，或 0 表示自动选择唯一主进程。 |

```json
{}
```

成功 HTTP 状态：200。响应模型：[`LoginQRCode`](#model-LoginQRCode)。

```json
{
  "ok": true,
  "code": "login_qr_captured",
  "clientPid": 1234,
  "clientBound": true,
  "clientLaunched": false,
  "qrPageSwitched": false,
  "refreshed": true,
  "mimeType": "image/png",
  "imageBase64": "PNG_BASE64",
  "imagePath": "/v1/login/qrcode/image?source=window&clientPid=1234",
  "width": 296,
  "height": 294,
  "source": "qianniu-login-window",
  "readAt": 1790000000000,
  "expirationKnown": false
}
```

<a id="api-7"></a>

### 4.7 查询当前店铺账号

`GET /v1/shops`

同卖家的多个 SDK 通道合并。基础账号来自 SDK；shopId、shopName 等附加资料来自已加载店铺缓存。detailsAvailable=false 时账号仍有效；detailsExpired=true 表示资料缓存已过期。opened 不是实时在线状态。

建议客户端超时：至少 30 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `sellerUid` | string | 否 | — | 卖家数字账号 ID。店铺、账号状态、接待列表可不填以查询所有账号；客户资料、买家分类、客服组和团队成员在多卖家时必须填写。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/shops
```

成功 HTTP 状态：200。响应模型：[`Shops`](#model-Shops)。

```json
{
  "shops": [
    {
      "sellerUid": "456",
      "sellerNick": "示例店铺",
      "initialized": true,
      "channels": [
        0,
        1,
        2
      ],
      "detailsAvailable": false,
      "detailsError": "shop details are not loaded"
    }
  ],
  "total": 1,
  "source": "qianniu-sdk-bridge"
}
```

<a id="api-8"></a>

### 4.8 查询账号在线状态

`GET /v1/accounts/status`

状态为 0 online 在线、1 suspended 挂起、2 offline 离线、3 logged_out 已退出；其它值为 unknown。与“停止辅助”、手机状态及 SDK 通道连接状态分别判断。

建议客户端超时：至少 45 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `sellerUid` | string | 否 | — | 卖家数字账号 ID。店铺、账号状态、接待列表可不填以查询所有账号；客户资料、买家分类、客服组和团队成员在多卖家时必须填写。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/accounts/status
```

成功 HTTP 状态：200。响应模型：[`AccountStatuses`](#model-AccountStatuses)。

```json
{
  "accounts": [
    {
      "sellerUid": "456",
      "sellerNick": "示例店铺",
      "status": "online",
      "statusText": "在线",
      "statusCode": 0
    }
  ],
  "total": 1,
  "source": "sdk-native-account-status",
  "readAt": 1790000000000
}
```

<a id="api-9"></a>

### 4.9 修改账号在线状态

`POST /v1/accounts/status`

必须明确 sellerUid，支持 online、suspended、offline。200 且 confirmed=true 才确认；原状态相同时 code=status_unchanged。202/status_pending 为已接受、待确认，继续 GET 核对。账号已退出需先登录，本接口不执行账号退出。

建议客户端超时：至少 45 秒。

JSON 请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `sellerUid` | string | 是 | 卖家数字账号 ID，字符串。 |
| `status` | string | 是 | online、suspended、offline、logged_out 或 unknown。 |

```json
{
  "sellerUid": "456",
  "status": "online"
}
```

成功 HTTP 状态：200 / 202。响应模型：[`AccountStatusChange`](#model-AccountStatusChange)。

```json
{
  "ok": true,
  "code": "status_changed",
  "accepted": true,
  "confirmed": true,
  "changed": true,
  "requestedStatus": "online",
  "previousStatus": "offline",
  "account": {
    "sellerUid": "456",
    "sellerNick": "示例店铺",
    "status": "online",
    "statusText": "在线",
    "statusCode": 0
  },
  "source": "sdk-native-account-status",
  "readAt": 1790000000000
}
```

<a id="api-10"></a>

### 4.10 按 buyerId 查询客户资料

`GET /v1/buyers/profile`

完整运行包默认主动查询基础资料及本店会员、粉丝、新老客身份，无需打开客户面板。基础成功时身份查询仍可能失败：HTTP 200、shopIdentity.available=false，附 error 并省略身份布尔值。不能将缺失字段当作 false。source=cache 只切换店铺身份部分的读取方式，基础资料仍由 SDK 查询。

建议客户端超时：至少 70 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `buyerId` | string | 是 | — | 买家数字账号 ID，不是昵称。 |
| `sellerUid` | string | 否 | — | 卖家数字账号 ID。店铺、账号状态、接待列表可不填以查询所有账号；客户资料、买家分类、客服组和团队成员在多卖家时必须填写。 |
| `source` | string | 否 | sdk/cache；默认 sdk | sdk 主动查询；cache 显式读取旧缓存。完整运行包默认 sdk，主动查询失败不静默回退缓存。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/buyers/profile?buyerId=123
```

成功 HTTP 状态：200。响应模型：[`BuyerProfile`](#model-BuyerProfile)。

```json
{
  "buyerId": "123",
  "sellerUid": "456",
  "sellerNick": "示例店铺",
  "nickname": "示例买家",
  "displayName": "示例买家",
  "domain": "cntaobao",
  "detailsAvailable": true,
  "attributes": {
    "userId": "123"
  },
  "source": "sdk-native-profile",
  "readAt": 1790000000000,
  "shopIdentity": {
    "available": true,
    "hasMembership": false,
    "isShopFans": false,
    "isNewCustomer": false,
    "isOldCustomer": true,
    "labels": [
      "非会员",
      "非粉丝",
      "老客"
    ],
    "source": "sdk-native-buyer-identity",
    "api": "mtop.taobao.qianniu.cs.user.query",
    "requestTimestamp": 1790000000000
  }
}
```

<a id="api-11"></a>

### 4.11 今日咨询未下单买家

`GET /v1/buyers/consulted-unordered`

每次从 SDK 取得快照，再在服务端分页。today 分类只表示今日；all 是账号保存的会话范围，不等于全店所有交易客户。truncated=true、totalKnown=false 时不能认为读完全部买家；total 省略。昵称资料补全失败时条目保留并标记 profileAvailable=false。

建议客户端超时：至少 70 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `sellerUid` | string | 否 | — | 卖家数字账号 ID。店铺、账号状态、接待列表可不填以查询所有账号；客户资料、买家分类、客服组和团队成员在多卖家时必须填写。 |
| `pageNum` | integer | 否 | 1..10000；默认 1 | 页码，从 1 开始。 |
| `pageSize` | integer | 否 | 1..100；默认 50 | 每页条数。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/buyers/consulted-unordered
```

成功 HTTP 状态：200。响应模型：[`BuyerListPage`](#model-BuyerListPage)。

```json
{
  "sellerUid": "456",
  "sellerNick": "示例店铺",
  "category": "consulted-unordered",
  "timeRange": "today",
  "buyers": [
    {
      "buyerId": "123",
      "conversationId": "123.1-456.1#11001@cntaobao",
      "nickname": "示例买家",
      "profileAvailable": true,
      "profileSource": "sdk-native-profile"
    }
  ],
  "count": 1,
  "total": 1,
  "totalKnown": true,
  "snapshotCount": 1,
  "pageNum": 1,
  "pageSize": 50,
  "hasMore": false,
  "truncated": false,
  "paginationMode": "sdk-snapshot",
  "sdkMethod": "ListTodayInfoAndRecentTradeData",
  "source": "sdk-native-buyers",
  "readAt": 1790000000000
}
```

<a id="api-12"></a>

### 4.12 今日咨询未付款买家

`GET /v1/buyers/consulted-unpaid`

每次从 SDK 取得快照，再在服务端分页。today 分类只表示今日；all 是账号保存的会话范围，不等于全店所有交易客户。truncated=true、totalKnown=false 时不能认为读完全部买家；total 省略。昵称资料补全失败时条目保留并标记 profileAvailable=false。

建议客户端超时：至少 70 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `sellerUid` | string | 否 | — | 卖家数字账号 ID。店铺、账号状态、接待列表可不填以查询所有账号；客户资料、买家分类、客服组和团队成员在多卖家时必须填写。 |
| `pageNum` | integer | 否 | 1..10000；默认 1 | 页码，从 1 开始。 |
| `pageSize` | integer | 否 | 1..100；默认 50 | 每页条数。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/buyers/consulted-unpaid
```

成功 HTTP 状态：200。响应模型：[`BuyerListPage`](#model-BuyerListPage)。

```json
{
  "sellerUid": "456",
  "sellerNick": "示例店铺",
  "category": "consulted-unpaid",
  "timeRange": "today",
  "buyers": [
    {
      "buyerId": "123",
      "conversationId": "123.1-456.1#11001@cntaobao",
      "nickname": "示例买家",
      "profileAvailable": true,
      "profileSource": "sdk-native-profile"
    }
  ],
  "count": 1,
  "total": 1,
  "totalKnown": true,
  "snapshotCount": 1,
  "pageNum": 1,
  "pageSize": 50,
  "hasMore": false,
  "truncated": false,
  "paginationMode": "sdk-snapshot",
  "sdkMethod": "ListTodayInfoAndRecentTradeData",
  "source": "sdk-native-buyers",
  "readAt": 1790000000000
}
```

<a id="api-13"></a>

### 4.13 全部已保存买家会话

`GET /v1/buyers/all`

每次从 SDK 取得快照，再在服务端分页。today 分类只表示今日；all 是账号保存的会话范围，不等于全店所有交易客户。truncated=true、totalKnown=false 时不能认为读完全部买家；total 省略。昵称资料补全失败时条目保留并标记 profileAvailable=false。

建议客户端超时：至少 70 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `sellerUid` | string | 否 | — | 卖家数字账号 ID。店铺、账号状态、接待列表可不填以查询所有账号；客户资料、买家分类、客服组和团队成员在多卖家时必须填写。 |
| `pageNum` | integer | 否 | 1..10000；默认 1 | 页码，从 1 开始。 |
| `pageSize` | integer | 否 | 1..100；默认 50 | 每页条数。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/buyers/all
```

成功 HTTP 状态：200。响应模型：[`BuyerListPage`](#model-BuyerListPage)。

```json
{
  "sellerUid": "456",
  "sellerNick": "示例店铺",
  "category": "all",
  "timeRange": "saved-conversations",
  "buyers": [
    {
      "buyerId": "123",
      "conversationId": "123.1-456.1#11001@cntaobao",
      "nickname": "示例买家",
      "profileAvailable": true,
      "profileSource": "sdk-native-profile"
    }
  ],
  "count": 1,
  "total": 1,
  "totalKnown": true,
  "snapshotCount": 1,
  "pageNum": 1,
  "pageSize": 50,
  "hasMore": false,
  "truncated": false,
  "paginationMode": "sdk-snapshot",
  "sdkMethod": "ListConversationByLastMsgTime",
  "source": "sdk-native-buyers",
  "readAt": 1790000000000
}
```

<a id="api-14"></a>

### 4.14 查询当前接待会话

`GET /v1/conversations/active`

默认原生 SDK 当前接待列表，不是全部历史会话，也不是当前选中的单个窗口。无须打开目标会话。昵称由匹配的客户端日志补充，没有可靠记录时可为空。正常空列表返回 200。

建议客户端超时：至少 50 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `sellerUid` | string | 否 | — | 卖家数字账号 ID。店铺、账号状态、接待列表可不填以查询所有账号；客户资料、买家分类、客服组和团队成员在多卖家时必须填写。 |
| `source` | string | 否 | sdk/cache；默认 sdk | sdk 主动查询；cache 显式读取旧缓存。完整运行包默认 sdk，主动查询失败不静默回退缓存。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/conversations/active
```

成功 HTTP 状态：200。响应模型：[`ActiveConversations`](#model-ActiveConversations)。

```json
{
  "conversations": [
    {
      "conversationId": "123.1-456.1#11001@cntaobao",
      "buyerId": "123",
      "nickname": "示例买家",
      "nicknameSource": "client-event-log",
      "sellerUid": "456",
      "sellerNick": "示例店铺"
    }
  ],
  "total": 1,
  "source": "sdk-native-reception",
  "readAt": 1790000000000
}
```

<a id="api-15"></a>

### 4.15 查询会话消息正文与媒体

`GET /v1/conversations/messages`

默认每次调用原生 SDK，不依赖打开目标会话。固定原生来源失败时明确报错，不静默退回缓存。按 newest-first 返回。hasMore=true 时以完整 nextBefore 继续；historyComplete 始终 false，不承诺全部云端历史。普通文字的 messageType 可省略；图片返回 imagePath/image，视频返回 videoPath/video，message 无文字时填可用媒体路径。详见下方媒体与分页说明。

建议客户端超时：至少 50 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `conversationId` | string | 是 | — | 完整会话 ID；通过查询参数发送时必须 URL 编码，尤其 # 应编码为 %23。 |
| `limit` | integer | 否 | 1..200；默认 50 | 本次最多读取的消息条数。 |
| `before` | string | 否 | — | 上一页 nextBefore 原样传入，只用于查询更早记录。刷新最新消息时省略。 |
| `source` | string | 否 | sdk/native/auto/cache/events；默认 sdk | sdk/auto 优先配置的原生历史；native 强制原生；cache 显式已加载缓存；events 为日志元数据。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/conversations/messages?conversationId=123.1-456.1%2311001%40cntaobao
```

成功 HTTP 状态：200。响应模型：[`ConversationMessages`](#model-ConversationMessages)。

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "messages": [
    {
      "conversationId": "123.1-456.1#11001@cntaobao",
      "messageId": "example-message-id",
      "direction": "incoming",
      "senderUid": "123",
      "recipientUid": "456",
      "message": "你好",
      "contentAvailable": true,
      "messageTimestamp": 1790000000000
    }
  ],
  "count": 1,
  "hasMore": false,
  "source": "sdk-native-history",
  "historyComplete": false,
  "order": "newest-first",
  "readAt": 1790000000000
}
```

<a id="api-16"></a>

### 4.16 长轮询新消息事件

`GET /v1/events`

实时来源为客户端日志，原生 SDK 事件回调尚未接入，事件正文可缺失。取得 conversationId 后再查询消息接口取正文。after=latest 返回空 events 和当前 nextCursor，可用于从现在开始订阅。每个调用方独立保存游标；确认处理成功后再推进。事件数字游标不能用于历史消息 before。

建议客户端超时：至少 35 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `after` | string | 否 | 默认 0 | 上次 nextCursor 的十进制字符串，或 latest 取得当前最新游标。 |
| `limit` | integer | 否 | 1..500；默认 100 | 最多事件条数。 |
| `waitMs` | integer | 否 | 0..25000；默认 0 | 无新事件时最长等待毫秒；推荐 25000。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/events
```

成功 HTTP 状态：200。响应模型：[`EventBatch`](#model-EventBatch)。

```json
{
  "events": [
    {
      "id": 1,
      "message": {
        "conversationId": "123.1-456.1#11001@cntaobao",
        "buyerUid": "123",
        "sellerUid": "456",
        "messageId": "example-message-id",
        "messageTimestamp": 1790000000000
      }
    }
  ],
  "nextCursor": 1
}
```

<a id="api-17"></a>

### 4.17 发送文字消息

`POST /v1/messages/text`

JSON 中 conversationId 保持原始 #、@，不要 URL 编码。202 为桥接接受的提交结果，检查实际回调字段；不代表买家已收件或已读。不要自动重试发送。

建议客户端超时：至少 45 秒。

JSON 请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `conversationId` | string | 是 | 完整千牛会话编号；不要自行截断或重组。 |
| `text` | string | 是 | 待发送文字。 |

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "text": "你好，请问有什么可以帮您？"
}
```

成功 HTTP 状态：202。响应模型：[`Response`](#model-Response)。

```json
{
  "ok": true,
  "code": "sent",
  "callbackReceived": true,
  "sdkResult": {
    "code": 0,
    "subcode": 0
  },
  "messageId": "example-message-id",
  "clientId": "example-client-id"
}
```

<a id="api-18"></a>

### 4.18 发送本地图片

`POST /v1/messages/image`

imagePath 是服务所在电脑的绝对盘符路径，支持中文和空格；不支持 URL、相对路径、UNC。按内容识别 PNG/JPEG/GIF，最大 20 MiB、1 亿像素。SDK 上传并发送，原文件保留；202 需匹配成功回调。send_result_unknown 先查历史再决定重试。

建议客户端超时：至少 45 秒。

JSON 请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `conversationId` | string | 是 | 完整千牛会话编号；不要自行截断或重组。 |
| `imagePath` | string | 是 | 服务电脑本地绝对路径；支持 PNG、JPEG、GIF，最大 20 MiB。 |

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "imagePath": "D:\\images\\demo.png"
}
```

成功 HTTP 状态：202。响应模型：[`Response`](#model-Response)。

```json
{
  "ok": true,
  "code": "sent",
  "callbackReceived": true,
  "sdkResult": {
    "code": 0,
    "subcode": 0
  },
  "messageId": "example-message-id",
  "clientId": "example-client-id",
  "imageSendMode": "native-sdk"
}
```

<a id="api-19"></a>

### 4.19 发送本地 MP4 视频

`POST /v1/messages/video`

videoPath 是服务电脑本地绝对盘符路径，仅接收通过基础结构校验的 MP4，最大 50 MiB；已验证 H.264，其他编码由 SDK 决定。202 表示匹配会话的 SDK 成功回调，不能据此判定买家已观看。建议调用方至少等待 150 秒，未知结果先查历史。

建议客户端超时：至少 150 秒。

JSON 请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `conversationId` | string | 是 | 完整千牛会话编号；不要自行截断或重组。 |
| `videoPath` | string | 是 | 服务电脑本地绝对 MP4 文件路径，最大 50 MiB。 |

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "videoPath": "D:\\videos\\demo.mp4"
}
```

成功 HTTP 状态：202。响应模型：[`Response`](#model-Response)。

```json
{
  "ok": true,
  "code": "sent",
  "callbackReceived": true,
  "sdkResult": {
    "code": 0,
    "subcode": 0
  },
  "messageId": "example-message-id",
  "clientId": "example-client-id",
  "videoSendMode": "native-sdk"
}
```

<a id="api-20"></a>

### 4.20 近 3 个月订单

`GET /v1/orders/recent`

默认通过已登录 SDK 主动请求，无需打开订单面板。订单元素保留上游实际字段并清理内部操作/安全标识，字段随平台变化；订单编号保持原精度。hasMore 仅在上游提供时返回。200 空数组为成功的空结果；失败不是空订单。cache 是显式旧面板/保存快照，不保证实时。

建议客户端超时：至少 45 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `conversationId` | string | 是 | — | 完整会话 ID；通过查询参数发送时必须 URL 编码，尤其 # 应编码为 %23。 |
| `pageNum` | integer | 否 | 1..10000；默认 1 | 页码，从 1 开始。 |
| `pageSize` | integer | 否 | 1..100；默认 10 | 每页条数。 |
| `source` | string | 否 | sdk/cache；默认 sdk | sdk 主动查询；cache 显式读取旧缓存。完整运行包默认 sdk，主动查询失败不静默回退缓存。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/orders/recent?conversationId=123.1-456.1%2311001%40cntaobao
```

成功 HTTP 状态：200。响应模型：[`OrderPage`](#model-OrderPage)。

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "orders": [],
  "count": 0,
  "pageNum": 1,
  "pageSize": 10,
  "api": "mtop.taobao.qianniu.cs.trade.query",
  "source": "sdk-native-orders",
  "requestTimestamp": 1790000000000
}
```

<a id="api-21"></a>

### 4.21 历史订单

`GET /v1/orders/history`

默认通过已登录 SDK 主动请求，无需打开订单面板。订单元素保留上游实际字段并清理内部操作/安全标识，字段随平台变化；订单编号保持原精度。hasMore 仅在上游提供时返回。200 空数组为成功的空结果；失败不是空订单。cache 是显式旧面板/保存快照，不保证实时。

建议客户端超时：至少 45 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `conversationId` | string | 是 | — | 完整会话 ID；通过查询参数发送时必须 URL 编码，尤其 # 应编码为 %23。 |
| `pageNum` | integer | 否 | 1..10000；默认 1 | 页码，从 1 开始。 |
| `pageSize` | integer | 否 | 1..100；默认 10 | 每页条数。 |
| `source` | string | 否 | sdk/cache；默认 sdk | sdk 主动查询；cache 显式读取旧缓存。完整运行包默认 sdk，主动查询失败不静默回退缓存。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/orders/history?conversationId=123.1-456.1%2311001%40cntaobao
```

成功 HTTP 状态：200。响应模型：[`OrderPage`](#model-OrderPage)。

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "orders": [],
  "count": 0,
  "pageNum": 1,
  "pageSize": 10,
  "api": "mtop.taobao.qianniu.cs.trade.history.query",
  "source": "sdk-native-orders",
  "requestTimestamp": 1790000000000
}
```

<a id="api-22"></a>

### 4.22 咨询宝贝

`GET /v1/products/inquiry`

默认主动 SDK 请求，无需打开商品面板。三个接口分别读取独立列表，咨询宝贝不使用足迹代替。当前没有 pageNum/pageSize。商品元素为上游实际字段，title/pic 会分别补充 itemName/imageUrl。footprints 的 hasMore、last-purchase 的 showRecentlyBought 仅上游提供时出现。

建议客户端超时：至少 45 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `conversationId` | string | 是 | — | 完整会话 ID；通过查询参数发送时必须 URL 编码，尤其 # 应编码为 %23。 |
| `source` | string | 否 | sdk/cache；默认 sdk | sdk 主动查询；cache 显式读取旧缓存。完整运行包默认 sdk，主动查询失败不静默回退缓存。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/products/inquiry?conversationId=123.1-456.1%2311001%40cntaobao
```

成功 HTTP 状态：200。响应模型：[`ProductList`](#model-ProductList)。

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "category": "inquiry",
  "items": [],
  "count": 0,
  "sourceField": "underInquiryItemList",
  "api": "mtop.taobao.qianniu.cs.item.record.query",
  "source": "sdk-native-products",
  "requestTimestamp": 1790000000000
}
```

<a id="api-23"></a>

### 4.23 上次购买

`GET /v1/products/last-purchase`

默认主动 SDK 请求，无需打开商品面板。三个接口分别读取独立列表，咨询宝贝不使用足迹代替。当前没有 pageNum/pageSize。商品元素为上游实际字段，title/pic 会分别补充 itemName/imageUrl。footprints 的 hasMore、last-purchase 的 showRecentlyBought 仅上游提供时出现。

建议客户端超时：至少 45 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `conversationId` | string | 是 | — | 完整会话 ID；通过查询参数发送时必须 URL 编码，尤其 # 应编码为 %23。 |
| `source` | string | 否 | sdk/cache；默认 sdk | sdk 主动查询；cache 显式读取旧缓存。完整运行包默认 sdk，主动查询失败不静默回退缓存。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/products/last-purchase?conversationId=123.1-456.1%2311001%40cntaobao
```

成功 HTTP 状态：200。响应模型：[`ProductList`](#model-ProductList)。

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "category": "last-purchase",
  "items": [],
  "count": 0,
  "sourceField": "recentlyBoughtItemList",
  "api": "mtop.taobao.qianniu.cs.item.record.query",
  "source": "sdk-native-products",
  "requestTimestamp": 1790000000000
}
```

<a id="api-24"></a>

### 4.24 浏览足迹

`GET /v1/products/footprints`

默认主动 SDK 请求，无需打开商品面板。三个接口分别读取独立列表，咨询宝贝不使用足迹代替。当前没有 pageNum/pageSize。商品元素为上游实际字段，title/pic 会分别补充 itemName/imageUrl。footprints 的 hasMore、last-purchase 的 showRecentlyBought 仅上游提供时出现。

建议客户端超时：至少 45 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `conversationId` | string | 是 | — | 完整会话 ID；通过查询参数发送时必须 URL 编码，尤其 # 应编码为 %23。 |
| `source` | string | 否 | sdk/cache；默认 sdk | sdk 主动查询；cache 显式读取旧缓存。完整运行包默认 sdk，主动查询失败不静默回退缓存。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/products/footprints?conversationId=123.1-456.1%2311001%40cntaobao
```

成功 HTTP 状态：200。响应模型：[`ProductList`](#model-ProductList)。

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "category": "footprints",
  "items": [],
  "count": 0,
  "sourceField": "footPointItemList",
  "api": "mtop.taobao.qianniu.cs.item.record.query",
  "source": "sdk-native-products",
  "requestTimestamp": 1790000000000
}
```

<a id="api-25"></a>

### 4.25 主动查询全部客服组

`GET /v1/transfer/groups`

每次主动查询全部可转接组范围，新建组后重新请求。按 hasMore/totalPages 遍历页码；不依赖先打开转交弹窗。memberCount 是组成员数；onlineMemberCount 仅在上游提供时出现，不能将缺失视为 0。

建议客户端超时：至少 45 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `sellerUid` | string | 否 | — | 卖家数字账号 ID。店铺、账号状态、接待列表可不填以查询所有账号；客户资料、买家分类、客服组和团队成员在多卖家时必须填写。 |
| `pageNum` | integer | 否 | 1..10000；默认 1 | 页码，从 1 开始。 |
| `pageSize` | integer | 否 | 1..100；默认 10 | 每页条数。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/transfer/groups
```

成功 HTTP 状态：200。响应模型：[`TransferGroupPage`](#model-TransferGroupPage)。

```json
{
  "sellerUid": "456",
  "sellerNick": "示例店铺",
  "groups": [
    {
      "groupId": "789",
      "groupName": "售前客服",
      "memberCount": 2
    }
  ],
  "count": 1,
  "total": 1,
  "pageNum": 1,
  "pageSize": 10,
  "totalPages": 1,
  "hasMore": false,
  "api": "mtop.taobao.qianniu.cloudkefu.dispatchgroups.get",
  "source": "sdk-native-transfer-groups",
  "queryScope": "all-transfer-groups",
  "readAt": 1790000000000
}
```

<a id="api-26"></a>

### 4.26 转接会话到客服组

`POST /v1/transfer/group`

目标 groupId 从客服组接口取得。先验证组存在且会话由当前卖家接待，再提交一次。dryRun=true 仅验证，200/transfer_ready 且 accepted=false；实际提交成功为 202/transfer_accepted，只表示 SDK 接受。未知结果先核对接待状态，不直接重发。

建议客户端超时：至少 70 秒。

JSON 请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `conversationId` | string | 是 | 完整千牛会话编号；不要自行截断或重组。 |
| `groupId` | string | 是 | 目标组数字 ID，字符串，从客服组接口取得。 |
| `reason` | string | 否 | UTF-8 最多 1024 字节。 |
| `dryRun` | boolean | 否 | true 只做前置验证，不实际转接或关闭。 |

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "groupId": "789",
  "reason": "转售前处理",
  "dryRun": false
}
```

成功 HTTP 状态：200 / 202。响应模型：[`GroupTransferResult`](#model-GroupTransferResult)。

```json
{
  "ok": true,
  "code": "transfer_accepted",
  "accepted": true,
  "conversationId": "123.1-456.1#11001@cntaobao",
  "sellerUid": "456",
  "callbackReceived": true,
  "sdkResult": {
    "code": 0,
    "subcode": 0
  },
  "readAt": 1790000000000,
  "groupId": "789",
  "groupName": "售前客服",
  "source": "sdk-native-group-transfer"
}
```

<a id="api-27"></a>

### 4.27 查询团队成员

`GET /v1/team/members`

原生 SDK 主动查询团队子账号，不承诺包含主账号；以 includesMainAccount 为准。subStatus/dispatchStatus 为上游原始编号。hasMore 按返回条数与 pageSize 推定，不能用它替代上游总数。

建议客户端超时：至少 45 秒。

查询参数：

| 参数 | 类型 | 必填 | 范围/默认值 | 说明 |
|---|---|---|---|---|
| `sellerUid` | string | 否 | — | 卖家数字账号 ID。店铺、账号状态、接待列表可不填以查询所有账号；客户资料、买家分类、客服组和团队成员在多卖家时必须填写。 |
| `pageNum` | integer | 否 | 1..10000；默认 1 | 页码，从 1 开始。 |
| `pageSize` | integer | 否 | 1..200；默认 200 | 每页条数。 |

请求示例：

```http
GET http://127.0.0.1:8891/v1/team/members
```

成功 HTTP 状态：200。响应模型：[`TeamMemberPage`](#model-TeamMemberPage)。

```json
{
  "sellerUid": "456",
  "sellerNick": "示例店铺",
  "members": [
    {
      "memberId": "789",
      "nickname": "示例店铺:客服A",
      "mainAccountId": "456"
    }
  ],
  "count": 1,
  "pageNum": 1,
  "pageSize": 200,
  "hasMore": false,
  "paginationMode": "page-size",
  "includesMainAccount": false,
  "api": "mtop.taobao.mmp.subuser.page.get",
  "source": "sdk-native-team",
  "readAt": 1790000000000
}
```

<a id="api-28"></a>

### 4.28 转接会话到团队成员

`POST /v1/transfer/member`

memberId 从团队成员接口取得。不能转给当前账号；目标成员与当前接待会话必须通过 SDK 前置校验。dryRun=true 只验证，200/transfer_ready；实际成功为 202/transfer_accepted，不等同于目标已接待。

建议客户端超时：至少 70 秒。

JSON 请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `conversationId` | string | 是 | 完整千牛会话编号；不要自行截断或重组。 |
| `memberId` | string | 是 | 团队成员数字账号 ID，从团队接口取得。 |
| `reason` | string | 否 | UTF-8 最多 1024 字节。 |
| `dryRun` | boolean | 否 | true 只做前置验证，不实际转接或关闭。 |

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "memberId": "789",
  "reason": "请协助处理",
  "dryRun": false
}
```

成功 HTTP 状态：200 / 202。响应模型：[`MemberTransferResult`](#model-MemberTransferResult)。

```json
{
  "ok": true,
  "code": "transfer_accepted",
  "accepted": true,
  "conversationId": "123.1-456.1#11001@cntaobao",
  "sellerUid": "456",
  "callbackReceived": true,
  "sdkResult": {
    "code": 0,
    "subcode": 0
  },
  "readAt": 1790000000000,
  "memberId": "789",
  "memberNickname": "示例店铺:客服A",
  "source": "sdk-native-member-transfer"
}
```

<a id="api-29"></a>

### 4.29 关闭当前接待会话

`POST /v1/conversations/close`

dryRun=true 仅验证。SDK 关闭后重新查询接待列表：200/conversation_closed 且 confirmed=true 为已确认；已不在接待列表返回 200/conversation_not_active、submitted=false；202/close_pending 表示已提交但未确认，继续 GET /v1/conversations/active 核对。

建议客户端超时：至少 50 秒。

JSON 请求体：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `conversationId` | string | 是 | 完整千牛会话编号；不要自行截断或重组。 |
| `dryRun` | boolean | 否 | true 只做前置验证，不实际转接或关闭。 |

```json
{
  "conversationId": "123.1-456.1#11001@cntaobao",
  "dryRun": false
}
```

成功 HTTP 状态：200 / 202。响应模型：[`ConversationCloseResult`](#model-ConversationCloseResult)。

```json
{
  "ok": true,
  "code": "conversation_closed",
  "conversationId": "123.1-456.1#11001@cntaobao",
  "sellerUid": "456",
  "submitted": true,
  "confirmed": true,
  "active": false,
  "source": "sdk-native-conversation-close",
  "readAt": 1790000000000
}
```

## 5. 消息正文、媒体与增量获取

### 历史分页

第一次请求不带 before，默认最新 50 条。`hasMore=true` 时，完整保存 `nextBefore`，使用同一个 conversationId、source 继续读取更早记录。不要解析、拼接或自行生成游标；不要与 `/v1/events` 的数字游标混用。

刷新新消息时重新请求最新页，省略 before；旧 HTTP 响应不会自动更新。SDK 本地页耗尽不能证明取得全部云端历史，所以 historyComplete 始终 false。

### 图片与视频

| 类型 | 判断 | 取值 |
|---|---|---|
| 普通文字 | messageType 可省略，contentAvailable=true | message |
| 图片 | messageType=image | imagePath，或 image.url/localPath/sdkPath；message 无文字时填路径 |
| 视频 | messageType=video | videoPath，或 video.url/localPath；message 无文字时填路径 |
| 商品推荐卡片 | messageType=product_recommendation | card.items 及实际模板的 message、contentSource |
| 系统提示 | messageType=system_notice，systemGenerated=true | message，自动回复应跳过 |
| 未取得正文 | contentAvailable=false | 不将空 message 当作买家发送空白文本 |

图片和视频地址只有 SDK 实际提供时才返回；本机路径不保证文件已经下载。视频签名 URL 必须原样保留查询参数，地址可能失效。只有封面或 mediaId 时不把封面冒充视频地址。接口不自动下载媒体。

图片消息示例（messageTimestamp 等通用字段省略）：

```json
{"messageType":"image","message":"https://example.invalid/image.jpg","contentAvailable":true,"imagePath":"https://example.invalid/image.jpg","image":{"url":"https://example.invalid/image.jpg","width":800,"height":600}}
```

视频消息示例：

```json
{"messageType":"video","message":"https://example.invalid/video.mp4?sign=example","contentAvailable":true,"videoPath":"https://example.invalid/video.mp4?sign=example","video":{"url":"https://example.invalid/video.mp4?sign=example","mediaId":"example-media-id","coverURL":"https://example.invalid/cover.jpg"}}
```

### 新消息接入顺序

1. 需要只监听后续消息时，先 GET `/v1/events?after=latest`，保存 nextCursor；已有消费进度则从持久化游标继续。
2. GET `/v1/events?after=上次游标&limit=100&waitMs=25000`，HTTP 超时应长于 25 秒。
3. 收到事件后，以事件里的 conversationId 请求 `/v1/conversations/messages` 最新页，读取正文/媒体，按 messageId 或 clientId 去重。
4. 业务处理成功后持久化 nextCursor，再轮询下一批。SDK 暂未出现对应正文时允许稍后补查，不要直接把缺失正文当作完成。

事件来源为客户端日志，可能只含会话、ID、时间，不能承诺完整推送或完整正文。需要刷新当前会话时，也可定时重新请求消息最新页。服务重启可以从持久化事件游标续读，但不能用事件接口恢复全部历史。

## 6. 错误与结果确认

服务处理的错误一般为：

```json
{"ok":false,"code":"bridge_unavailable","message":"SDK bridge is unavailable"}
```

未知路由或错误 HTTP 方法可能由 Go 路由器返回纯文本 404/405；先检查 HTTP 状态和 Content-Type，再解析 JSON。

| HTTP / code | 含义与处理 |
|---|---|
| 400 / invalid_request、invalid_conversation、invalid_* | JSON、会话 ID、分页或参数错误；检查 # 编码、必填字段和范围 |
| 401 / history_host_unauthorized | 仅可选宿主协议 Token 错误 |
| 403 / loopback_required、*_origin_denied | 调用来源不满足回环或同源要求 |
| 404 / account_not_found | 指定卖家未初始化；检查 shops 和登录状态 |
| 404 / image_not_found、video_not_found | 服务电脑不存在该本地文件 |
| 409 / seller_uid_required | 多个卖家已初始化，必须指定 sellerUid |
| 409 / cursor_out_of_range、conversation_not_active | 游标超前或会话不在当前接待范围；按具体 code 核对 |
| 413 / image_too_large、video_too_large | 超过 20 MiB 图片或 50 MiB 视频限制 |
| 415 / unsupported_image、unsupported_video、json_required | 媒体内容/类型或 JSON Content-Type 不支持 |
| 429 / send_busy、*_busy | 并发操作繁忙，本次未提交；稍后重试前核对业务状态 |
| 502 / *_failed、*_result_unknown | SDK 拒绝、返回不合法或提交结果未知；保留 sdkResult，先查历史/状态，不能盲目重发 |
| 503 / bridge_unavailable、sdk_not_ready、*_unavailable | 客户端未登录、桥接恢复中、SDK/平台失败；查询 status，不能当空列表 |
| 504 / *_timeout、*_expired | 查询超时或任务执行前过期；写操作是否可重试必须按具体 code 和读回结果判断 |

`bridge_unavailable` 中“找不到管道”通常表示目标客户端退出或桥接尚未恢复。服务保持运行，查看 bridgeRecovery 及对应业务 connected；长期不恢复时检查客户端版本、登录状态、Windows 权限及服务日志。

图片/视频成功的 202 应检查 callbackReceived=true、sdkResult.code=0；文字 202 为提交结果。转接 202 是 SDK 接受；状态修改和关闭会话需 confirmed=true 才确认。服务不会自动重放这些写请求，接口目前没有 idempotency key。

## 7. 调用示例

### PowerShell：编码会话、读取消息与分页

```powershell
$base = 'http://127.0.0.1:8891'
$conversationId = '123.1-456.1#11001@cntaobao' # 换成实际接口返回值
$cid = [uri]::EscapeDataString($conversationId)
$page = Invoke-RestMethod "$base/v1/conversations/messages?conversationId=$cid&limit=50" -TimeoutSec 50
$page.messages
if ($page.hasMore) {
    $before = [uri]::EscapeDataString($page.nextBefore)
    $older = Invoke-RestMethod "$base/v1/conversations/messages?conversationId=$cid&limit=50&before=$before" -TimeoutSec 50
}
```

### PowerShell：发送本地图片

以下请求会实际发送；先替换会话 ID 和服务电脑上的路径，再执行。

```powershell
$body = @{conversationId='123.1-456.1#11001@cntaobao';imagePath='D:\images\demo.png'} | ConvertTo-Json
Invoke-RestMethod 'http://127.0.0.1:8891/v1/messages/image' -Method Post -ContentType 'application/json; charset=utf-8' -Body ([Text.Encoding]::UTF8.GetBytes($body)) -TimeoutSec 45
```

发送文字将接口改为 `/v1/messages/text`，请求体使用 text；视频改为 `/v1/messages/video`，使用 videoPath 且 TimeoutSec 至少 150。

### Python：读取客户、订单和商品

```python
import requests
base = 'http://127.0.0.1:8891'
cid = '123.1-456.1#11001@cntaobao'
r = requests.get(base+'/v1/buyers/profile', params={'buyerId':'123','sellerUid':'456'}, timeout=70)
r.raise_for_status()
profile = r.json()
identity = profile.get('shopIdentity', {})
if identity.get('available'):
    print(identity.get('labels', []))

for path in ['/v1/orders/recent', '/v1/products/inquiry', '/v1/products/footprints']:
    r = requests.get(base+path, params={'conversationId':cid}, timeout=45)
    r.raise_for_status()
    print(r.json())
```

### JavaScript：正确 URL 编码

```javascript
const query = new URLSearchParams({conversationId:'123.1-456.1#11001@cntaobao',limit:'50'});
const response = await fetch('http://127.0.0.1:8891/v1/conversations/messages?'+query);
if (!response.ok) throw new Error(await response.text());
const page = await response.json();
```

此例适用于支持 fetch 的本机服务程序；浏览器页面仍受同源和接口来源校验约束。

## 8. 可选 JavaScript 历史宿主协议

原生 SDK 日常调用不需要此协议。仅自建授权 JavaScript 宿主接入时使用，均为 POST，要求回环连接与 `X-Qianniu-SDK-Token`。Token 从本机配置读取，不随发布包分发。有 Origin 时只允许协议配置的来源（当前为 null 或 https://qn.taobao.com）。OPTIONS 仅用于预检。

| 接口 | JSON 请求 | 成功响应 |
|---|---|---|
| /v1/sdk/history/register | sellerUid | sessionId、leaseMs=90000 |
| /v1/sdk/history/poll | sessionId | request 为待执行任务；25 秒无任务返回 null |
| /v1/sdk/history/result | sessionId、requestId，以及 response 或 error | ok=true |
| /v1/sdk/history/unregister | sessionId | ok=true |

poll 任务包含 requestId、method、params、expiresAt；当前 method=im.singlemsg.GetLocalHisMsg，params 含 cid.ccode、count、msgid、msgtime。宿主只处理有效租约内任务，结果按 requestId 回传。会话过期返回 409/history_session_expired，重新注册；未知、过期或重复结果返回相应 409。OpenAPI 文件以普通调用方业务接口为范围，该可选协议以本节及 sdk_host 协议实现为准。

## 9. 响应数据模型

下列表格字段来自当前 Go JSON 定义。可选字段省略时不代表 false 或 0；字段的业务含义优先以对应接口说明为准。平台订单、商品元素为开放对象，不编造固定字段。

<a id="model-Account"></a>

### Account

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `channel` | integer | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `sellerUid` | string | 否 | 卖家数字账号 ID，字符串。 |
| `sellerNick` | string | 否 | 卖家登录昵称。 |
| `initialized` | boolean | 否 | 该账号 SDK 是否已初始化。 |

<a id="model-AccountStatusChange"></a>

### AccountStatusChange

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `ok` | boolean | 否 | 当前操作是否成功/已接受，需结合确认字段。 |
| `code` | string | 否 | 接口操作结果码，具体含义见接口说明。 |
| `accepted` | boolean | 否 | SDK 接受操作；不等同于转接后目标已接待。 |
| `confirmed` | boolean | 否 | 已读回并确认目标状态；false 时继续查询核对。 |
| `changed` | boolean | 是 | 是否实际发生状态变化。 |
| `requestedStatus` | string | 否 | 本次请求的目标状态。 |
| `previousStatus` | string | 否 | 执行前读取的状态。 |
| `account` | AccountStatusInfo | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `readAt` | integer | 否 | 本次读取完成时间，Unix 毫秒。 |
| `verificationError` | string | 是 | 读回未能确认的原因。 |

<a id="model-AccountStatusInfo"></a>

### AccountStatusInfo

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `sellerUid` | string | 否 | 卖家数字账号 ID，字符串。 |
| `sellerNick` | string | 否 | 卖家登录昵称。 |
| `status` | string | 否 | online、suspended、offline、logged_out 或 unknown。 |
| `statusText` | string | 否 | 状态中文说明。 |
| `statusCode` | integer | 否 | 0 在线、1 挂起、2 离线、3 已退出；其它值保留为 unknown。 |

<a id="model-AccountStatuses"></a>

### AccountStatuses

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `accounts` | array<AccountStatusInfo> | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `total` | integer | 否 | 查询范围内总数；具体完整性以 totalKnown 等字段为准。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `readAt` | integer | 否 | 本次读取完成时间，Unix 毫秒。 |

<a id="model-ActiveConversation"></a>

### ActiveConversation

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `conversationId` | string | 否 | 完整千牛会话编号；不要自行截断或重组。 |
| `buyerId` | string | 是 | 买家数字账号 ID，字符串。 |
| `nickname` | string | 否 | 客户或成员昵称；没有可靠来源时可能为空。 |
| `nicknameSource` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `sellerUid` | string | 否 | 卖家数字账号 ID，字符串。 |
| `sellerNick` | string | 是 | 卖家登录昵称。 |
| `timestamp` | integer | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `snapshotUpdatedAt` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-ActiveConversations"></a>

### ActiveConversations

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `conversations` | array<ActiveConversation> | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `total` | integer | 否 | 查询范围内总数；具体完整性以 totalKnown 等字段为准。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `readAt` | integer | 是 | 本次读取完成时间，Unix 毫秒。 |

<a id="model-BridgeRecoveryStatus"></a>

### BridgeRecoveryStatus

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `enabled` | boolean | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `state` | string | 否 | 恢复状态，见 status 接口说明。 |
| `clientPid` | integer | 是 | 绑定的千牛主进程 PID。 |
| `message` | string | 是 | 消息正文；图片/视频无文字时可为可用媒体路径。错误或操作响应中为说明文字。 |
| `ready` | integer | 否 | 已就绪桥接数量。 |
| `total` | integer | 否 | 查询范围内总数；具体完整性以 totalKnown 等字段为准。 |
| `lastCheckedAt` | integer | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `lastRecoveredAt` | integer | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `recoveryCount` | integer | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `bridges` | array<RecoveryBridgeStatus> | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-BuyerListItem"></a>

### BuyerListItem

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `buyerId` | string | 否 | 买家数字账号 ID，字符串。 |
| `conversationId` | string | 否 | 完整千牛会话编号；不要自行截断或重组。 |
| `nickname` | string | 否 | 客户或成员昵称；没有可靠来源时可能为空。 |
| `displayName` | string | 是 | SDK 提供的显示名称。 |
| `avatar` | string | 是 | SDK 或本地已加载资料提供的头像地址。 |
| `profileAvailable` | boolean | 否 | 此买家条目是否补全 SDK 客户资料；false 不删除已确认买家。 |
| `profileSource` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-BuyerListPage"></a>

### BuyerListPage

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `sellerUid` | string | 否 | 卖家数字账号 ID，字符串。 |
| `sellerNick` | string | 是 | 卖家登录昵称。 |
| `category` | string | 否 | 当前查询分类。 |
| `timeRange` | string | 否 | today 为今日分类；saved-conversations 为账号保存的会话范围。 |
| `buyers` | array<BuyerListItem> | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `count` | integer | 否 | 当前页或当前列表条数，不是总数。 |
| `total` | integer | 是 | 查询范围内总数；具体完整性以 totalKnown 等字段为准。 |
| `totalKnown` | boolean | 否 | false 时 total 省略，不能将 snapshotCount 当全量总数。 |
| `snapshotCount` | integer | 否 | 本次 SDK 快照中已读取的买家数量。 |
| `pageNum` | integer | 否 | 请求页码，从 1 开始。 |
| `pageSize` | integer | 否 | 每页条数。 |
| `hasMore` | boolean | 否 | 是否还有更早记录或下一页；部分上游接口未提供时省略。 |
| `truncated` | boolean | 否 | SDK 快照是否截断；true 时分页不能证明已取得全部买家。 |
| `paginationMode` | string | 否 | 分页方式，如 sdk-snapshot 或 page-size。 |
| `sdkMethod` | string | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `readAt` | integer | 否 | 本次读取完成时间，Unix 毫秒。 |

<a id="model-BuyerProfile"></a>

### BuyerProfile

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `buyerId` | string | 否 | 买家数字账号 ID，字符串。 |
| `sellerUid` | string | 否 | 卖家数字账号 ID，字符串。 |
| `sellerNick` | string | 否 | 卖家登录昵称。 |
| `nickname` | string | 否 | 客户或成员昵称；没有可靠来源时可能为空。 |
| `displayName` | string | 是 | SDK 提供的显示名称。 |
| `avatar` | string | 是 | SDK 或本地已加载资料提供的头像地址。 |
| `domain` | string | 否 | 账号域，当前客户资料为 cntaobao。 |
| `detailsAvailable` | boolean | 否 | 附加资料是否取得；店铺、客户基础资料应分别检查。 |
| `attributes` | object | 否 | SDK 实际返回的白名单账号属性。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `readAt` | integer | 否 | 本次读取完成时间，Unix 毫秒。 |
| `shopIdentity` | BuyerShopIdentity | 是 | 本店会员、粉丝、新老客信息；必须独立检查 available。 |

<a id="model-BuyerShopIdentity"></a>

### BuyerShopIdentity

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `available` | boolean | 否 | 此部分信息是否可用；false 时不能把缺失标记当作 false。 |
| `hasMembership` | boolean | 是 | 是否本店会员，仅 available=true 且字段存在时有效。 |
| `isShopFans` | boolean | 是 | 是否本店粉丝，仅字段存在时有效。 |
| `isNewCustomer` | boolean | 是 | 是否新客，仅字段存在时有效。 |
| `isOldCustomer` | boolean | 是 | 是否老客，仅字段存在时有效。 |
| `labels` | array<string> | 是 | 上游实际提供的文字标签。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `api` | string | 否 | 对应上游接口名称。 |
| `requestTimestamp` | integer | 是 | 上游请求开始时间，Unix 毫秒。 |
| `error` | string | 是 | 当前部分信息不可用的原因。 |
| `cached` | boolean | 是 | 使用保存的旧快照时为 true。 |
| `stale` | boolean | 是 | 旧快照不保证实时性。 |

<a id="model-ConversationCloseResult"></a>

### ConversationCloseResult

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `ok` | boolean | 否 | 当前操作是否成功/已接受，需结合确认字段。 |
| `code` | string | 否 | 接口操作结果码，具体含义见接口说明。 |
| `message` | string | 是 | 消息正文；图片/视频无文字时可为可用媒体路径。错误或操作响应中为说明文字。 |
| `conversationId` | string | 否 | 完整千牛会话编号；不要自行截断或重组。 |
| `sellerUid` | string | 否 | 卖家数字账号 ID，字符串。 |
| `dryRun` | boolean | 是 | true 只做前置验证，不实际转接或关闭。 |
| `submitted` | boolean | 否 | 关闭会话任务是否已提交。 |
| `confirmed` | boolean | 否 | 已读回并确认目标状态；false 时继续查询核对。 |
| `active` | boolean | 是 | 读回时是否仍在当前接待列表；无法确认时省略。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `readAt` | integer | 否 | 本次读取完成时间，Unix 毫秒。 |

<a id="model-ConversationMessage"></a>

### ConversationMessage

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `conversationId` | string | 否 | 完整千牛会话编号；不要自行截断或重组。 |
| `messageId` | string | 是 | 上游消息编号，保持字符串。 |
| `clientId` | string | 是 | SDK 客户端消息编号，保持字符串。 |
| `direction` | string | 否 | incoming 客户消息；outgoing 卖家消息；system 已识别系统提示。 |
| `senderUid` | string | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `senderNick` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `recipientUid` | string | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `recipientNick` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `message` | string | 否 | 消息正文；图片/视频无文字时可为可用媒体路径。错误或操作响应中为说明文字。 |
| `contentAvailable` | boolean | 否 | 是否成功取得文字、已识别卡片内容或媒体地址。false 不代表空白文字消息。 |
| `messageTimestamp` | integer | 否 | 原始消息时间戳，Unix 毫秒。 |
| `messageType` | string | 是 | 仅识别成功时提供，如 image、video、product_recommendation、system_notice；普通文字可省略。 |
| `contentSource` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `templateId` | integer | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `card` | ProductRecommendationCard | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `systemGenerated` | boolean | 是 | 已识别系统生成内容；自动回复通常应跳过。 |
| `imagePath` | string | 是 | 可用图片地址或本机路径，优先 SDK 提供的 HTTP(S) 地址。 |
| `image` | MessageImage | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `videoPath` | string | 是 | SDK 提供的视频 URL 或本机路径；保留完整签名查询参数。 |
| `video` | MessageVideo | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-ConversationMessages"></a>

### ConversationMessages

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `conversationId` | string | 否 | 完整千牛会话编号；不要自行截断或重组。 |
| `messages` | array<ConversationMessage> | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `count` | integer | 否 | 当前页或当前列表条数，不是总数。 |
| `hasMore` | boolean | 否 | 是否还有更早记录或下一页；部分上游接口未提供时省略。 |
| `nextBefore` | string | 是 | 不透明历史游标；原样保存，并作为同一会话、同一来源下一次请求的 before。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `historyComplete` | boolean | 否 | 当前始终 false；本地 SDK 历史不能证明覆盖全部云端历史。 |
| `order` | string | 否 | SDK 历史为 newest-first；日志观察结果为 newest-observed-first。 |
| `readAt` | integer | 是 | 本次读取完成时间，Unix 毫秒。 |

<a id="model-Event"></a>

### Event

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `id` | integer | 否 | 事件数字序号。 |
| `message` | Message | 否 | 消息正文；图片/视频无文字时可为可用媒体路径。错误或操作响应中为说明文字。 |

<a id="model-EventBatch"></a>

### EventBatch

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `events` | array<Event> | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `nextCursor` | integer | 否 | 事件数字游标；由每个调用方独立持久化，下次作为 after。 |

<a id="model-GroupTransferResult"></a>

### GroupTransferResult

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `ok` | boolean | 否 | 当前操作是否成功/已接受，需结合确认字段。 |
| `code` | string | 否 | 接口操作结果码，具体含义见接口说明。 |
| `message` | string | 是 | 消息正文；图片/视频无文字时可为可用媒体路径。错误或操作响应中为说明文字。 |
| `accepted` | boolean | 否 | SDK 接受操作；不等同于转接后目标已接待。 |
| `dryRun` | boolean | 是 | true 只做前置验证，不实际转接或关闭。 |
| `conversationId` | string | 否 | 完整千牛会话编号；不要自行截断或重组。 |
| `sellerUid` | string | 否 | 卖家数字账号 ID，字符串。 |
| `groupId` | string | 否 | 目标组数字 ID，字符串，从客服组接口取得。 |
| `groupName` | string | 否 | 客服组名称。 |
| `callbackReceived` | boolean | 否 | 是否收到 SDK 回调。发送图片、视频需结合 sdkResult 判断。 |
| `sdkResult` | SendResult | 是 | SDK 返回的 code、subcode；成功通常为 0/0。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `readAt` | integer | 否 | 本次读取完成时间，Unix 毫秒。 |

<a id="model-Health"></a>

### Health

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `ok` | boolean | 否 | 当前操作是否成功/已接受，需结合确认字段。 |
| `code` | string | 否 | 接口操作结果码，具体含义见接口说明。 |

<a id="model-HistoryHostStatus"></a>

### HistoryHostStatus

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `connected` | boolean | 否 | 对应通道是否就绪，不代表业务状态。 |
| `sellerUids` | array<string> | 否 | 当前已连接的卖家账号 ID 列表。 |

<a id="model-ImageBridgeStatus"></a>

### ImageBridgeStatus

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `connected` | boolean | 否 | 对应通道是否就绪，不代表业务状态。 |
| `code` | string | 是 | 接口操作结果码，具体含义见接口说明。 |
| `mode` | string | 是 | 桥接能力模式。 |

<a id="model-LoginQRCapability"></a>

### LoginQRCapability

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `enabled` | boolean | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `readerAvailable` | boolean | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `webEnabled` | boolean | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `defaultSource` | string | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `autoLaunch` | boolean | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `autoSwitchToQR` | boolean | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `refreshSupported` | boolean | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `refreshMode` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-LoginQRCode"></a>

### LoginQRCode

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `ok` | boolean | 否 | 当前操作是否成功/已接受，需结合确认字段。 |
| `code` | string | 否 | 接口操作结果码，具体含义见接口说明。 |
| `clientPid` | integer | 是 | 绑定的千牛主进程 PID。 |
| `clientBound` | boolean | 否 | 是否绑定千牛客户端，默认 window 来源应为 true。 |
| `clientLaunched` | boolean | 否 | 本次是否由服务拉起客户端。 |
| `qrPageSwitched` | boolean | 否 | 本次是否已确认切换到扫码页。 |
| `refreshed` | boolean | 否 | 本次是否确认执行失效二维码刷新；码仍有效时可能为 false。 |
| `refreshMode` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `qrId` | string | 是 | 可选 web 来源二维码会话编号。 |
| `imageURL` | string | 是 | 可选 web 来源的上游图片地址。 |
| `mimeType` | string | 否 | 成功媒体类型。 |
| `imageBase64` | string | 否 | 二维码 PNG 的 Base64；页面显示可拼接 data:image/png;base64,。 |
| `imagePath` | string | 否 | 可用图片地址或本机路径，优先 SDK 提供的 HTTP(S) 地址。 |
| `width` | integer | 否 | 像素宽度。 |
| `height` | integer | 否 | 像素高度。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `readAt` | integer | 否 | 本次读取完成时间，Unix 毫秒。 |
| `expirationKnown` | boolean | 否 | 是否掌握可靠过期时间；false 时不要根据 readAt 自行推断有效期。 |

<a id="model-MemberTransferResult"></a>

### MemberTransferResult

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `ok` | boolean | 否 | 当前操作是否成功/已接受，需结合确认字段。 |
| `code` | string | 否 | 接口操作结果码，具体含义见接口说明。 |
| `message` | string | 是 | 消息正文；图片/视频无文字时可为可用媒体路径。错误或操作响应中为说明文字。 |
| `accepted` | boolean | 否 | SDK 接受操作；不等同于转接后目标已接待。 |
| `dryRun` | boolean | 是 | true 只做前置验证，不实际转接或关闭。 |
| `conversationId` | string | 否 | 完整千牛会话编号；不要自行截断或重组。 |
| `sellerUid` | string | 否 | 卖家数字账号 ID，字符串。 |
| `memberId` | string | 否 | 团队成员数字账号 ID，从团队接口取得。 |
| `memberNickname` | string | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `callbackReceived` | boolean | 否 | 是否收到 SDK 回调。发送图片、视频需结合 sdkResult 判断。 |
| `sdkResult` | SendResult | 是 | SDK 返回的 code、subcode；成功通常为 0/0。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `readAt` | integer | 否 | 本次读取完成时间，Unix 毫秒。 |

<a id="model-Message"></a>

### Message

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `conversationId` | string | 否 | 完整千牛会话编号；不要自行截断或重组。 |
| `buyerUid` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `sellerUid` | string | 是 | 卖家数字账号 ID，字符串。 |
| `messageId` | string | 是 | 上游消息编号，保持字符串。 |
| `clientId` | string | 是 | SDK 客户端消息编号，保持字符串。 |
| `message` | string | 是 | 消息正文；图片/视频无文字时可为可用媒体路径。错误或操作响应中为说明文字。 |
| `messageTimestamp` | integer | 是 | 原始消息时间戳，Unix 毫秒。 |

<a id="model-MessageImage"></a>

### MessageImage

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `url` | string | 是 | SDK 实际提供的远端媒体地址。 |
| `localPath` | string | 是 | SDK 提供的本机路径；文件不保证已下载。 |
| `sdkPath` | string | 是 | SDK 原始图片 URI。 |
| `fileId` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `width` | integer | 是 | 像素宽度。 |
| `height` | integer | 是 | 像素高度。 |
| `size` | integer | 是 | SDK 提供的文件字节大小。 |
| `suffix` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `isOriginal` | boolean | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-MessageVideo"></a>

### MessageVideo

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `url` | string | 是 | SDK 实际提供的远端媒体地址。 |
| `localPath` | string | 是 | SDK 提供的本机路径；文件不保证已下载。 |
| `mediaId` | string | 是 | SDK 媒体编号，保持字符串。 |
| `duration` | integer | 是 | SDK 原始时长数值；当前不换算或承诺单位。 |
| `width` | integer | 是 | 像素宽度。 |
| `height` | integer | 是 | 像素高度。 |
| `size` | integer | 是 | SDK 提供的文件字节大小。 |
| `coverURL` | string | 是 | 视频封面 URL，不是视频地址。 |
| `caption` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-NativeHistoryStatus"></a>

### NativeHistoryStatus

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `connected` | boolean | 否 | 对应通道是否就绪，不代表业务状态。 |
| `sellerUids` | array<string> | 否 | 当前已连接的卖家账号 ID 列表。 |
| `code` | string | 是 | 接口操作结果码，具体含义见接口说明。 |

<a id="model-OrderPage"></a>

### OrderPage

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `conversationId` | string | 否 | 完整千牛会话编号；不要自行截断或重组。 |
| `orders` | array<object> | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `count` | integer | 否 | 当前页或当前列表条数，不是总数。 |
| `pageNum` | integer | 否 | 请求页码，从 1 开始。 |
| `pageSize` | integer | 是 | 每页条数。 |
| `hasMore` | boolean | 是 | 是否还有更早记录或下一页；部分上游接口未提供时省略。 |
| `api` | string | 否 | 对应上游接口名称。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `requestTimestamp` | integer | 否 | 上游请求开始时间，Unix 毫秒。 |
| `cached` | boolean | 是 | 使用保存的旧快照时为 true。 |
| `stale` | boolean | 是 | 旧快照不保证实时性。 |
| `readError` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-ProductList"></a>

### ProductList

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `conversationId` | string | 否 | 完整千牛会话编号；不要自行截断或重组。 |
| `category` | string | 否 | 当前查询分类。 |
| `items` | array<object> | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `count` | integer | 否 | 当前页或当前列表条数，不是总数。 |
| `hasMore` | boolean | 是 | 是否还有更早记录或下一页；部分上游接口未提供时省略。 |
| `showRecentlyBought` | boolean | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `sourceField` | string | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `api` | string | 否 | 对应上游接口名称。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `requestTimestamp` | integer | 否 | 上游请求开始时间，Unix 毫秒。 |

<a id="model-ProductRecommendationCard"></a>

### ProductRecommendationCard

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `title` | string | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `text` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `templateId` | integer | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `items` | array<RecommendedProduct> | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-RecommendedProduct"></a>

### RecommendedProduct

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `itemId` | string | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `title` | string | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `subtitle` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `price` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `extraPrice` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `url` | string | 是 | SDK 实际提供的远端媒体地址。 |
| `imageUrl` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-RecoveryBridgeStatus"></a>

### RecoveryBridgeStatus

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `name` | string | 否 | 上游提供的成员名称。 |
| `state` | string | 否 | 恢复状态，见 status 接口说明。 |

<a id="model-Response"></a>

### Response

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `ok` | boolean | 否 | 当前操作是否成功/已接受，需结合确认字段。 |
| `code` | string | 是 | 接口操作结果码，具体含义见接口说明。 |
| `message` | string | 是 | 消息正文；图片/视频无文字时可为可用媒体路径。错误或操作响应中为说明文字。 |
| `callbackReceived` | boolean | 是 | 是否收到 SDK 回调。发送图片、视频需结合 sdkResult 判断。 |
| `serviceCount` | integer | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `services` | array<Account> | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `bridgeVersion` | integer | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `bridgeBuild` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `memoryReadMode` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `imageSendMode` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `videoSendMode` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `sdkResult` | SendResult | 是 | SDK 返回的 code、subcode；成功通常为 0/0。 |
| `messageId` | string | 是 | 上游消息编号，保持字符串。 |
| `clientId` | string | 是 | SDK 客户端消息编号，保持字符串。 |

<a id="model-SendResult"></a>

### SendResult

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `code` | integer | 否 | 接口操作结果码，具体含义见接口说明。 |
| `subcode` | integer | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-Shop"></a>

### Shop

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `sellerUid` | string | 否 | 卖家数字账号 ID，字符串。 |
| `sellerNick` | string | 否 | 卖家登录昵称。 |
| `initialized` | boolean | 否 | 该账号 SDK 是否已初始化。 |
| `channels` | array<integer> | 否 | 同卖家去重合并后的 SDK 通道编号。 |
| `detailsAvailable` | boolean | 否 | 附加资料是否取得；店铺、客户基础资料应分别检查。 |
| `shopId` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `shopName` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `avatar` | string | 是 | SDK 或本地已加载资料提供的头像地址。 |
| `opened` | boolean | 是 | 原缓存的店铺标记，不表示实时在线状态。 |
| `detailsSource` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `detailsTimestamp` | integer | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `detailsExpiresAt` | integer | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `detailsExpired` | boolean | 是 | 店铺缓存资料是否超过原有效期。 |
| `detailsError` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |

<a id="model-Shops"></a>

### Shops

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `shops` | array<Shop> | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `total` | integer | 否 | 查询范围内总数；具体完整性以 totalKnown 等字段为准。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |

<a id="model-Status"></a>

### Status

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `bridgeRecovery` | BridgeRecoveryStatus | 否 | 客户端自动恢复状态及 ready/total 进度。 |
| `bridge` | Response | 否 | 基础文字桥接状态；services 可能含同账号多个通道。 |
| `receiveSource` | string | 否 | 实时事件当前为 client-event-log。 |
| `eventLogAvailable` | boolean | 否 | 客户端事件日志文件是否可读。 |
| `latestCursor` | integer | 否 | 当前最新事件数字游标。 |
| `receiveError` | string | 是 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `historyHost` | HistoryHostStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `nativeHistory` | NativeHistoryStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `imageBridge` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `videoBridge` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `buyerProfile` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `nativeOrders` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `nativeProducts` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `buyerShopIdentity` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `nativeReception` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `accountStatus` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `transferGroups` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `memberTransfer` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `conversationClose` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `groupTransfer` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `teamMembers` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `buyerLists` | ImageBridgeStatus | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `loginQr` | LoginQRCapability | 否 | 二维码组件能力和自动拉起/切换/刷新能力。 |

<a id="model-TeamMember"></a>

### TeamMember

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `memberId` | string | 否 | 团队成员数字账号 ID，从团队接口取得。 |
| `nickname` | string | 否 | 客户或成员昵称；没有可靠来源时可能为空。 |
| `name` | string | 是 | 上游提供的成员名称。 |
| `mainAccountId` | string | 否 | 主账号数字 ID。 |
| `departmentId` | string | 是 | 部门编号。 |
| `subStatus` | integer | 是 | 团队接口返回的原始子账号状态值，不强行映射为账号在线状态。 |
| `dispatchStatus` | integer | 是 | 团队接口返回的原始分配状态值。 |

<a id="model-TeamMemberPage"></a>

### TeamMemberPage

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `sellerUid` | string | 否 | 卖家数字账号 ID，字符串。 |
| `sellerNick` | string | 否 | 卖家登录昵称。 |
| `members` | array<TeamMember> | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `count` | integer | 否 | 当前页或当前列表条数，不是总数。 |
| `pageNum` | integer | 否 | 请求页码，从 1 开始。 |
| `pageSize` | integer | 否 | 每页条数。 |
| `hasMore` | boolean | 否 | 是否还有更早记录或下一页；部分上游接口未提供时省略。 |
| `paginationMode` | string | 否 | 分页方式，如 sdk-snapshot 或 page-size。 |
| `includesMainAccount` | boolean | 否 | 该团队列表是否含主账号。 |
| `api` | string | 否 | 对应上游接口名称。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `readAt` | integer | 否 | 本次读取完成时间，Unix 毫秒。 |

<a id="model-TransferGroup"></a>

### TransferGroup

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `groupId` | string | 否 | 目标组数字 ID，字符串，从客服组接口取得。 |
| `groupName` | string | 否 | 客服组名称。 |
| `memberCount` | integer | 是 | 组成员数量。 |
| `onlineMemberCount` | integer | 是 | 上游提供的在线成员数量。 |

<a id="model-TransferGroupPage"></a>

### TransferGroupPage

| 字段 | 类型 | 可省略 | 说明 |
|---|---|---|---|
| `sellerUid` | string | 否 | 卖家数字账号 ID，字符串。 |
| `sellerNick` | string | 否 | 卖家登录昵称。 |
| `groups` | array<TransferGroup> | 否 | 按字段名返回的 SDK/服务信息；具体语义见所属接口。 |
| `count` | integer | 否 | 当前页或当前列表条数，不是总数。 |
| `total` | integer | 否 | 查询范围内总数；具体完整性以 totalKnown 等字段为准。 |
| `pageNum` | integer | 否 | 请求页码，从 1 开始。 |
| `pageSize` | integer | 否 | 每页条数。 |
| `totalPages` | integer | 否 | 总页数。 |
| `hasMore` | boolean | 否 | 是否还有更早记录或下一页；部分上游接口未提供时省略。 |
| `api` | string | 否 | 对应上游接口名称。 |
| `source` | string | 否 | 本次数据来源；主动 SDK 与缓存来源分别标识。 |
| `queryScope` | string | 否 | 客服组查询范围，当前为 all-transfer-groups。 |
| `readAt` | integer | 否 | 本次读取完成时间，Unix 毫秒。 |



### 声明
###  本项目仅供技术研究，请勿用于非法用途，如有任何人凭此做何非法事情，均于作者无关，特此声明。
