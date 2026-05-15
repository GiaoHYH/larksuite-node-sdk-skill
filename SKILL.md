---
name: larksuite-node-sdk-skill
description: "飞书/Lark 开放平台官方 Node.js SDK (@larksuiteoapi/node-sdk) 操作技能包。封装飞书开放平台全量 OpenAPI、事件订阅(EventDispatcher)、长连接(WSClient)、卡片回调、token 自动管理。覆盖 IM、Calendar、Drive、Docx、Sheets、Bitable、Wiki、Contact、Approval、Attendance、CoreHR、VC、Mail、Task、AI、Authen 等 30+ 业务域。**触发词**：larksuiteoapi、lark-sdk、node-sdk、飞书开放平台、Lark Open API、tenant_access_token、user_access_token、EventDispatcher、WSClient、卡片回调"
---

# Lark/飞书 Node SDK Skill (@larksuiteoapi/node-sdk)

> 飞书/Lark 开放平台 **官方** Node.js SDK 封装,等价于直接调用 https://open.feishu.cn / https://open.larksuite.com 全量 OpenAPI。本 skill 是**通用底座**:当无更精细的业务 skill(如 `lark-base-skill`、`lark-calendar-skill`)可用,或用户明确要求"用 node-sdk / @larksuiteoapi/node-sdk 调用"时使用。

---

## 1. 何时使用本 Skill

### 1.1 触发条件

**应使用本 skill**:
- 用户明确点名要用 `@larksuiteoapi/node-sdk` / `lark-sdk` / `node-sdk` 调用飞书 API
- 用户要在自己的 Node.js 项目里集成飞书开放平台
- 用户要监听飞书事件(EventDispatcher / WSClient 长连接)
- 用户要处理飞书消息卡片回调
- 用户要调用的 OpenAPI 没有更精细的 skill 覆盖

**不应使用本 skill**(优先使用对应专用 skill):
- 多维表格 → `lark-base-skill`
- 日历 → `lark-calendar-skill`
- 文档 docx → `lark-docs-skill`
- 电子表格 → `lark-sheet-skill`
- 通讯录 → `lark-contact-skill`
- 邮件 → `lark-mail-skill`
- 任务 → `lark-task-skill`
- 妙记 → `lark-minutes-skill`
- VC 视频会议 → `lark-vc-skill`
- IM 消息读取 / 群管理 → `lark-im-reader` / `im-chat-manager`

### 1.2 前置约束

1. **凭证三件套**: `appId` + `appSecret` 必须就绪;调用 user_access_token 类接口需额外提供 `userAccessToken`
2. **租户区分**:
   - 飞书国内: `Domain.Feishu` (https://open.feishu.cn)
   - Lark 海外: `Domain.Lark` (https://open.larksuite.com)
3. **Token 类型选择**: 默认 `appAccessToken`/`tenantAccessToken`,涉及个人数据(我的日历/我的文档)必须 `userAccessToken`
4. **凭证仅来自环境变量**: `APP_ID` / `APP_SECRET` / `ENCRYPT_KEY` / `VERIFICATION_TOKEN`,严禁硬编码
5. **避免重复造轮子**: 优先使用专用 skill,本 skill 仅作兜底

---

## 2. SDK 核心模块

| 模块 | 用途 | 入口 |
|------|------|------|
| `Client` | OpenAPI 调用客户端,挂载所有业务域 | `new lark.Client({...})` |
| `EventDispatcher` | HTTP 事件回调分发器(用于 webhook) | `new lark.EventDispatcher({...}).register({...})` |
| `WSClient` | WebSocket 长连接事件订阅(无需公网) | `new lark.WSClient({...}).start({eventDispatcher})` |
| `AESCipher` | 事件回调解密 | `new lark.AESCipher(key).decrypt(...)` |
| `Domain` | 区域域名枚举 | `lark.Domain.Feishu` / `lark.Domain.Lark` |
| `LoggerLevel` | 日志级别 | `lark.LoggerLevel.debug` 等 |
| `withTenantToken` / `withUserAccessToken` / `withHelpdeskCredential` | 单次请求覆盖 token | RequestOption |

### 2.1 Client 初始化

```javascript
const lark = require('@larksuiteoapi/node-sdk');

const client = new lark.Client({
  appId: process.env.APP_ID,
  appSecret: process.env.APP_SECRET,
  appType: lark.AppType.SelfBuild,        // SelfBuild 自建 / ISV 商店
  domain: lark.Domain.Feishu,             // Feishu 国内 / Lark 海外
  loggerLevel: lark.LoggerLevel.info,     // fatal/error/warn/info/debug/trace
  disableTokenCache: false,               // 默认 false,SDK 自动管理 token
});
```

### 2.2 业务域速查(Client 上挂载的命名空间)

| 命名空间 | 主要能力 | 常用方法举例 |
|---------|---------|------------|
| `client.im` | 消息、群、Pin、URL 预览 | `message.create/list/reply/update/delete`、`chat.create/members.create` |
| `client.contact` | 通讯录: 用户、部门、职级、用户组 | `user.batchGetId`、`user.list`、`department.children` |
| `client.calendar` | 日历、日程、参会人、忙闲 | `calendarEvent.create`、`freebusy.list` |
| `client.bitable` | 多维表格 | `appTableRecord.create/search`、`appTableField.list` |
| `client.sheets` | 电子表格 | `spreadsheetSheet.find`、`spreadsheetSheetFilter.create` |
| `client.docx` | 新版云文档 | `documentBlock.create/list`、`document.rawContent` |
| `client.drive` | 云盘文件、权限、上传下载 | `file.upload_all`、`permissionMember.create` |
| `client.wiki` | 知识库 | `space.list`、`spaceNode.move` |
| `client.task.v2` | 任务 v2 | `task.create`、`tasklist.create` |
| `client.approval` | 审批 | `instance.create`、`task.approve` |
| `client.attendance` | 考勤 | `userTask.query` |
| `client.corehr` | 飞书人事 | `employee.list` |
| `client.vc` | 视频会议 | `meeting.invite`、`reserve.apply` |
| `client.mail` | 邮箱、邮件组 | `mailgroup.create` |
| `client.helpdesk` | 服务台 | `ticket.list` |
| `client.aily` | Aily 智能伙伴 | `ailyAppSession.create` |
| `client.search.v2` | 搜索 | `message.create` (搜索消息) |
| `client.translation` | 翻译 | `text.translate` |
| `client.optical_char_recognition` | OCR | `image.basicRecognize` |
| `client.speech_to_text` | 语音转文字 | `speech.fileRecognize` |
| `client.authen` | 用户身份验证、获取 user_access_token | `accessToken.create`、`userInfo.get` |
| `client.tenant` | 租户信息 | `tenant.query` |

> 完整列表参考 SDK 类型定义。每个业务域采用 `client.<domain>.<resource>.<method>` 三级命名,与官方 OpenAPI 路径一一对应。

---

## 3. 用户意图路由

| 用户意图 | 调用方式 |
|---------|---------|
| 发消息给某人/群 | `client.im.message.create({ params:{ receive_id_type }, data:{ receive_id, msg_type, content } })` |
| 回复消息 | `client.im.message.reply({ path:{ message_id }, data:{ msg_type, content } })` |
| 拉取群成员 | `client.im.chat.members.get({ path:{ chat_id } })` |
| 建群 | `client.im.chat.create({ data:{ chat_mode, user_id_list, ... } })` |
| 通过 email 反查 user_id | `client.contact.user.batchGetId({ params:{ user_id_type:'open_id' }, data:{ emails:[...] } })` |
| 拉部门下所有用户 | `client.contact.user.findByDepartment({ params:{ department_id, page_size:50 } })` |
| 建日程 | `client.calendar.calendarEvent.create({ path:{ calendar_id }, data:{...} })` |
| 查忙闲 | `client.calendar.freebusy.list({ data:{ time_min, time_max, user_id_list } })` |
| 上传文件到云盘 | `client.drive.file.upload_all({ data:{ file_name, parent_type, parent_node, size, file:fs.createReadStream(...) } })` |
| 下载云盘文件 | `await (await client.drive.file.download({ path:{ file_token } })).writeFile('out.bin')` |
| 建多维表格记录 | `client.bitable.appTableRecord.create({ path:{ app_token, table_id }, data:{ fields } })` |
| 搜索多维表格记录 | `client.bitable.appTableRecord.search({ path:{ app_token, table_id }, data:{ filter, sort } })` |
| 新建文档(docx) | `client.docx.document.create({ data:{ folder_token, title } })` |
| 拿文档纯文本 | `client.docx.document.rawContent({ path:{ document_id } })` |
| 建任务 | `client.task.v2.task.create({ data:{ summary, due, members } })` |
| 提交审批 | `client.approval.v4.instance.create({ data:{ approval_code, form, user_id } })` |
| OCR 图片 | `client.optical_char_recognition.v1.image.basicRecognize({ data:{ image } })` |
| 翻译文本 | `client.translation.v1.text.translate({ data:{ source_language, target_language, text } })` |
| 用 user_access_token 调接口 | 在请求第二参传 `lark.withUserAccessToken(uat)` |
| 切到 Lark 海外环境 | Client 构造时 `domain: lark.Domain.Lark` |
| 订阅事件 (HTTP webhook) | `EventDispatcher` + Express/Koa 路由挂载 |
| 订阅事件 (长连接,无公网) | `WSClient` + `start({ eventDispatcher })` |
| 处理消息卡片回调 | `dispatcher.register({ 'card.action.trigger': async (data) => {...} })` |

---

## 4. 标准范式

### 4.1 三参数结构(Client 调用统一签名)

```javascript
client.<domain>.<resource>.<method>(
  {
    params: { /* query params */ },
    path:   { /* path params */ },
    data:   { /* request body */ },
  },
  // 第二参 RequestOption(可选): 覆盖 token / 设置 lang / 自定义 headers
  lark.withUserAccessToken(uat)
);
```

### 4.2 切换 Token 范围

```javascript
// 默认: app_access_token / tenant_access_token (SDK 自动)
await client.im.message.create(payload);

// 临时改用 user_access_token (访问个人数据必须)
await client.im.message.create(payload, lark.withUserAccessToken(uat));

// 临时改用其他租户 token
await client.contact.user.list(payload, lark.withTenantToken(tat));
```

### 4.3 流式上传/下载

```javascript
const fs = require('fs');

// 上传
const up = await client.drive.file.upload_all({
  data: {
    file_name: 'a.png',
    parent_type: 'explorer',
    parent_node: 'fldrxxx',
    size: fs.statSync('./a.png').size,
    file: fs.createReadStream('./a.png'),
  },
});

// 下载(返回 IGetReadableStream,需调 .writeFile / .pipe)
const stream = await client.drive.file.download({ path: { file_token: up.data.file_token } });
await stream.writeFile('/tmp/a.png');
```

### 4.4 分页(SDK 内置 Iterator)

```javascript
// 方式 1: 手动循环
let pageToken;
do {
  const res = await client.bitable.appTableRecord.list({
    path: { app_token, table_id },
    params: { page_token: pageToken, page_size: 100 },
  });
  pageToken = res.data.page_token;
  // process res.data.items
} while (pageToken);

// 方式 2: SDK 提供的 *.WithIterator
for await (const item of await client.bitable.appTableRecord.listWithIterator({
  path: { app_token, table_id },
  params: { page_size: 100 },
})) {
  console.log(item);
}
```

### 4.5 事件订阅 - HTTP Webhook

```javascript
const lark = require('@larksuiteoapi/node-sdk');
const express = require('express');

const dispatcher = new lark.EventDispatcher({
  encryptKey: process.env.ENCRYPT_KEY,
  verificationToken: process.env.VERIFICATION_TOKEN,
}).register({
  'im.message.receive_v1': async (data) => {
    console.log('msg:', data.message.content);
    return { code: 0 };
  },
  'card.action.trigger': async (data) => {
    return { toast: { type: 'success', content: '已收到' } };
  },
});

const app = express();
app.use('/webhook', lark.adaptExpress(dispatcher, { autoChallenge: true }));
app.listen(3000);
```

### 4.6 事件订阅 - 长连接(无公网)

```javascript
const wsClient = new lark.WSClient({
  appId: process.env.APP_ID,
  appSecret: process.env.APP_SECRET,
  domain: lark.Domain.Feishu,
  loggerLevel: lark.LoggerLevel.info,
});

wsClient.start({
  eventDispatcher: new lark.EventDispatcher({}).register({
    'im.message.receive_v1': async (data) => {
      // ...
    },
  }),
});
```

---

## 5. 凭证与安全

| 变量 | 必填场景 | 来源 |
|------|---------|------|
| `APP_ID` | 所有调用 | 开发者后台 → 凭证与基础信息 |
| `APP_SECRET` | 所有调用 | 开发者后台 → 凭证与基础信息 |
| `USER_ACCESS_TOKEN` | 访问个人范围数据 | OAuth 授权回调 / SDK `client.authen.accessToken.create` |
| `ENCRYPT_KEY` | 启用了事件加密 | 开发者后台 → 事件订阅 → 加密策略 |
| `VERIFICATION_TOKEN` | 事件订阅签名校验 | 开发者后台 → 事件订阅 |

**绝对禁止**:
- 把 `APP_SECRET` / `USER_ACCESS_TOKEN` 写进代码或日志
- 把凭证 commit 到 git
- 在错误日志里打印整个 request payload(可能包含 token)

---

## 6. 调试与排障

| 现象 | 可能原因 | 处置 |
|------|---------|------|
| `99991663` / `99991664` / `99991665` / `99991668` | tenant/app token 过期 | SDK 默认会自动重试,如 `disableTokenCache:true` 请关闭 |
| `99991401` | user_access_token 过期 | 走 OAuth 刷新流程 `client.authen.accessToken.refresh` |
| `1254xxx` 权限错误 | 应用未开通对应权限 / 未发布 | 开发者后台开通权限范围,版本发布后生效 |
| `1061xxx` 多维表格相关 | app_token / table_id 错或字段类型不匹配 | 先 `appTableField.list` 校验 |
| `1660xxx` IM 相关 | receive_id_type 与 receive_id 不一致 | `receive_id_type` 必须与 ID 类型一致 |
| 海外租户 404 / 权限错 | domain 配错 | Lark 用户必须 `domain: lark.Domain.Lark` |
| 事件签名校验失败 | encryptKey / verificationToken 不一致 | 与开发者后台保持一致;时钟同步 |
| 长连接断开重连频繁 | 网络抖动 / 单进程多实例 | 同一 appId 限单实例长连接 |

打开 `loggerLevel: lark.LoggerLevel.debug` 可看到完整 HTTP 请求/响应。

---

## 7. 开箱即用范例

> 下方代码段均为完整可运行脚本,使用前先安装依赖并设置环境变量:
>
> ```bash
> npm install @larksuiteoapi/node-sdk express
> export APP_ID=cli_xxx
> export APP_SECRET=xxx
> # 海外租户额外: export LARK_DOMAIN=Lark
> ```
>
> 把对应代码段保存为 `.js` 后 `node xxx.js` 执行即可。

### 7.1 初始化 + 校验凭证 + 看部门

```javascript
// init-and-whoami.js
const lark = require('@larksuiteoapi/node-sdk');

async function main() {
  const client = new lark.Client({
    appId: process.env.APP_ID,
    appSecret: process.env.APP_SECRET,
    appType: lark.AppType.SelfBuild,
    domain: process.env.LARK_DOMAIN === 'Lark' ? lark.Domain.Lark : lark.Domain.Feishu,
    loggerLevel: lark.LoggerLevel.info,
  });

  const tenantInfo = await client.tenant.tenant.query();
  console.log('Tenant:', JSON.stringify(tenantInfo.data, null, 2));

  const dept = await client.contact.department.children({
    path: { department_id: '0' },
    params: { page_size: 5, department_id_type: 'open_department_id' },
  });
  console.log('Top departments:', dept.data?.items?.map(d => d.name));
}

main().catch(err => {
  console.error('Error:', err.response?.data || err.message);
  process.exit(1);
});
```

### 7.2 发消息(支持 email / open_id / chat_id,文本与卡片)

```javascript
// send-message.js
// 用法:
//   node send-message.js email a@b.com text "hello"
//   node send-message.js chat_id oc_xxx interactive ./card.json
const fs = require('fs');
const lark = require('@larksuiteoapi/node-sdk');

async function main() {
  const [receiveIdType, receiveId, msgType, payload] = process.argv.slice(2);
  if (!receiveIdType || !receiveId || !msgType || !payload) {
    console.error('Usage: send-message.js <receive_id_type> <receive_id> <msg_type> <content|file>');
    process.exit(1);
  }

  let content;
  if (msgType === 'text') {
    content = JSON.stringify({ text: payload });
  } else if (msgType === 'interactive') {
    content = fs.readFileSync(payload, 'utf-8');
  } else {
    content = payload;
  }

  const client = new lark.Client({
    appId: process.env.APP_ID,
    appSecret: process.env.APP_SECRET,
    domain: process.env.LARK_DOMAIN === 'Lark' ? lark.Domain.Lark : lark.Domain.Feishu,
  });

  const res = await client.im.message.create({
    params: { receive_id_type: receiveIdType },
    data: { receive_id: receiveId, msg_type: msgType, content },
  });
  console.log('Sent:', res.data);
}

main().catch(err => {
  console.error('Error:', err.response?.data || err.message);
  process.exit(1);
});
```

### 7.3 云盘上传 + 反向下载验证

```javascript
// upload-and-download.js
// 用法: node upload-and-download.js <local_file> <parent_folder_token>
const fs = require('fs');
const path = require('path');
const lark = require('@larksuiteoapi/node-sdk');

async function main() {
  const [localFile, parentNode] = process.argv.slice(2);
  if (!localFile || !parentNode) {
    console.error('Usage: upload-and-download.js <local_file> <parent_folder_token>');
    process.exit(1);
  }

  const client = new lark.Client({
    appId: process.env.APP_ID,
    appSecret: process.env.APP_SECRET,
    domain: process.env.LARK_DOMAIN === 'Lark' ? lark.Domain.Lark : lark.Domain.Feishu,
  });

  const stat = fs.statSync(localFile);
  const upRes = await client.drive.file.upload_all({
    data: {
      file_name: path.basename(localFile),
      parent_type: 'explorer',
      parent_node: parentNode,
      size: stat.size,
      file: fs.createReadStream(localFile),
    },
  });
  const fileToken = upRes.data?.file_token;
  console.log('Uploaded, file_token:', fileToken);

  const stream = await client.drive.file.download({ path: { file_token: fileToken } });
  const out = `/tmp/dl_${path.basename(localFile)}`;
  await stream.writeFile(out);
  console.log('Downloaded back to:', out);
}

main().catch(err => {
  console.error('Error:', err.response?.data || err.message);
  process.exit(1);
});
```

### 7.4 多维表格全量翻页

```javascript
// list-bitable-records.js
// 用法: node list-bitable-records.js <app_token> <table_id>
const lark = require('@larksuiteoapi/node-sdk');

async function main() {
  const [appToken, tableId] = process.argv.slice(2);
  if (!appToken || !tableId) {
    console.error('Usage: list-bitable-records.js <app_token> <table_id>');
    process.exit(1);
  }

  const client = new lark.Client({
    appId: process.env.APP_ID,
    appSecret: process.env.APP_SECRET,
    domain: process.env.LARK_DOMAIN === 'Lark' ? lark.Domain.Lark : lark.Domain.Feishu,
  });

  const all = [];
  let pageToken;
  do {
    const res = await client.bitable.appTableRecord.list({
      path: { app_token: appToken, table_id: tableId },
      params: { page_token: pageToken, page_size: 100 },
    });
    all.push(...(res.data?.items || []));
    pageToken = res.data?.page_token;
    console.log(`fetched ${all.length} / total ${res.data?.total ?? '?'}`);
  } while (pageToken);

  console.log(JSON.stringify(all.slice(0, 5), null, 2));
  console.log(`Total records: ${all.length}`);
}

main().catch(err => {
  console.error('Error:', err.response?.data || err.message);
  process.exit(1);
});
```

### 7.5 事件订阅 - HTTP Webhook 服务

```javascript
// event-webhook-server.js
// 开发者后台 → 事件订阅 → 请求 URL: https://your.host/webhook
const express = require('express');
const lark = require('@larksuiteoapi/node-sdk');

const dispatcher = new lark.EventDispatcher({
  encryptKey: process.env.ENCRYPT_KEY,
  verificationToken: process.env.VERIFICATION_TOKEN,
  loggerLevel: lark.LoggerLevel.info,
}).register({
  'im.message.receive_v1': async (data) => {
    console.log('[message]', data.message?.message_id, data.message?.content);
    return { code: 0 };
  },
  'card.action.trigger': async (data) => {
    console.log('[card.action]', JSON.stringify(data.action));
    return { toast: { type: 'success', content: '已收到' } };
  },
  'im.chat.member.user.added_v1': async (data) => {
    console.log('[member.added]', data.users?.map(u => u.name));
    return { code: 0 };
  },
});

const app = express();
app.use('/webhook', lark.adaptExpress(dispatcher, { autoChallenge: true }));

const port = Number(process.env.PORT || 3000);
app.listen(port, () => console.log(`Webhook listening on :${port}`));
```

### 7.6 事件订阅 - 长连接客户端(无需公网)

```javascript
// event-ws-client.js
// 开发者后台 → 事件订阅 → 订阅方式选"使用长连接接收"
const lark = require('@larksuiteoapi/node-sdk');

const wsClient = new lark.WSClient({
  appId: process.env.APP_ID,
  appSecret: process.env.APP_SECRET,
  domain: process.env.LARK_DOMAIN === 'Lark' ? lark.Domain.Lark : lark.Domain.Feishu,
  loggerLevel: lark.LoggerLevel.info,
});

const eventDispatcher = new lark.EventDispatcher({}).register({
  'im.message.receive_v1': async (data) => {
    console.log('[ws message]', data.message?.message_id, data.message?.content);
    return { code: 0 };
  },
  'card.action.trigger': async (data) => {
    console.log('[ws card.action]', JSON.stringify(data.action));
    return { toast: { type: 'success', content: '已收到' } };
  },
});

wsClient.start({ eventDispatcher });

console.log('WSClient started, waiting for events...');
process.on('SIGINT', () => { console.log('bye'); process.exit(0); });
```

---

## 8. 依赖与版本

```json
{
  "dependencies": {
    "@larksuiteoapi/node-sdk": "^1.63.1",
    "express": "^4.19.2"
  }
}
```

- 锁定主版本 1.x,SDK 遵循语义化版本,小版本只增能力不破坏 API
- Node.js ≥ 14
- TypeScript 用户可直接 `import * as lark from '@larksuiteoapi/node-sdk'`,SDK 自带类型定义