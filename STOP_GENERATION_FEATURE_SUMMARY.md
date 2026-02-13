# 停止生成功能开发总结（前后端联动 + 后端 Abort）

## 1. 目标与背景

### 1.1 背景问题

在聊天流式输出场景中，原先前端虽然能关闭 SSE 连接，但只是“停止展示”。
后端模型推理仍可能继续执行，导致：

1. 不必要的 token 消耗与计算成本。
2. 服务端并发资源被占用。
3. 用户感知“已停”与系统实际执行状态不一致。

### 1.2 目标

本次改造目标是将“停止生成”从纯前端交互升级为“前后端真实中断”：

1. 前端有明确可见的 `停止生成` 按钮。
2. 点击后同时关闭前端流并请求后端中断推理。
3. 后端基于 `AbortController` 真正取消流式生成。
4. 保持异常/中断路径可控，避免错误噪音和状态错乱。

### 1.3 非目标

1. 不改造历史消息协议和数据库模型。
2. 不引入队列系统或分布式任务编排。
3. 不做多租户级别的配额与优先级控制。

---

## 2. 改造范围

### 2.1 后端（AI-Chat-Be）

1. `src/ai/ai.service.ts`
2. `src/chat/chat.service.ts`
3. `src/chat/chat.controller.ts`

### 2.2 前端（AI-Chat）

1. `packages/ai-chat-pc/src/apis/chat.ts`
2. `packages/ai-chat-pc/src/components/AIRichInput/index.tsx`
3. `packages/ai-chat-pc/src/components/AIRichInput/streamControl.ts`
4. `packages/ai-chat-pc/src/components/AIRichInput/streamControl.test.ts`

---

## 3. 方案设计

## 3.1 设计原则

1. **单会话单中断控制器**：每个 chatId 对应一个 `AbortController`。
2. **显式生命周期管理**：创建、替换、清理都在 `ChatService` 内集中处理。
3. **中断不是错误**：abort 路径不应抛 500，不污染错误日志。
4. **双保险停止**：前端本地立刻停流；后端接口异步中断推理。

### 3.2 核心机制

1. 发送消息前，为当前 `chatId` 初始化新 `AbortController`。
2. 将 `controller.signal` 传递给 OpenAI SDK 流式请求。
3. `POST /chat/stop/:id` 调用 `ChatService.stopGeneration(chatId)`。
4. stop 时执行：
   - `controller.abort()`
   - 清理 controller 映射
   - 通过 SSE 推送 `type: 'stopped'`（可选通知）
5. 流处理主循环捕获 abort，识别为中断并正常结束。

---

## 4. 时序流程

### 4.1 正常生成流程

1. 前端 `sendMessage`。
2. 后端 `useGeminiToChat` 创建 controller 并发起流式推理。
3. 后端 chunk-by-chunk 发送 SSE `type: 'chunk'`。
4. 完成后 SSE 发送 `type: 'complete'`，保存最终消息。
5. `finally` 清理 controller。

### 4.2 停止生成流程

1. 用户点击前端 `停止生成`。
2. 前端立即：
   - 关闭当前 SSE 连接
   - 结束输入 loading
3. 前端异步请求 `POST /chat/stop/:id`。
4. 后端找到 controller 并 `abort()`。
5. 后端流循环被中断，识别 abort 后退出（不抛 500）。
6. 后端可发送 SSE `type: 'stopped'`，用于统一状态收敛。

---

## 5. 接口与协议变更

### 5.1 新增后端接口

`POST /chat/stop/:id`

返回示例：

```json
{
  "msg": "已停止生成",
  "data": { "stopped": true }
}
```

当没有活跃生成任务：

```json
{
  "msg": "当前没有正在生成的响应",
  "data": { "stopped": false }
}
```

### 5.2 SSE 消息类型补充

新增 `type: 'stopped'`（可选）。

前端在 `onmessage` 中兼容处理：接收到后结束 loading 并清理连接。

---

## 6. 关键实现说明

### 6.1 后端：`AiService` 支持 signal

文件：`AI-Chat-Be/src/ai/ai.service.ts`

改动点：

1. `getMain(...)` 增加 `signal?: AbortSignal` 参数。
2. `openai.chat.completions.create(...)` 第二参数传入 `{ signal }`。

作用：让 SDK 层可响应 `AbortController.abort()`。

### 6.2 后端：`ChatService` 管理中断生命周期

文件：`AI-Chat-Be/src/chat/chat.service.ts`

新增核心成员：

1. `chatAbortControllers: Map<string, AbortController>`

新增核心方法：

1. `initAbortController(chatId)`
2. `clearAbortController(chatId)`
3. `stopGeneration(chatId, notifyClient = true)`
4. `isAbortError(error)`

关键行为：

1. 每次新生成前，先 stop 旧 controller（防重入）。
2. abort/正常完成都在 `finally` 清理映射，避免泄漏。
3. abort 命中时直接 `return`，不抛 `HttpException`。

### 6.3 后端：新增 stop 控制器接口

文件：`AI-Chat-Be/src/chat/chat.controller.ts`

新增：

1. `@Post('stop/:id')` -> `chatService.stopGeneration(id)`

### 6.4 前端：新增停止接口调用

文件：`AI-Chat/packages/ai-chat-pc/src/apis/chat.ts`

新增：

1. `stopChatGeneration(chatId)` -> `POST chat/stop/:id`

### 6.5 前端：输入组件交互增强

文件：`AI-Chat/packages/ai-chat-pc/src/components/AIRichInput/index.tsx`

新增/调整：

1. `inputLoading` 时显示 `停止生成` 按钮。
2. 点击后：
   - 调后端 stop API（异步）
   - 本地停止流（立即关闭 SSE + 关闭 loading）
3. `complete/error/stopped` 分支统一清理连接和 loading。
4. 组件卸载时清理 SSE，防止悬挂连接。

### 6.6 前端：可测试流控工具

文件：`AI-Chat/packages/ai-chat-pc/src/components/AIRichInput/streamControl.ts`

抽象：

1. `closeActiveEventSource(...)`
2. `stopGeneration(...)`

对应单测：

文件：`AI-Chat/packages/ai-chat-pc/src/components/AIRichInput/streamControl.test.ts`

覆盖 4 条路径：

1. 有活动流时关闭并清理。
2. 无活动流时返回 false。
3. stop 时 loading 收敛 + 通知触发。
4. 已关闭流时依然保证 loading 收敛。

---

## 7. TDD 与验证

### 7.1 前端验证

命令：

```bash
cd AI-Chat/packages/ai-chat-pc
npm run test:run -- src/components/AIRichInput/streamControl.test.ts
```

结果：测试通过（4/4）。

### 7.2 后端验证

命令：

```bash
cd AI-Chat-Be
npm run build
```

结果：编译通过。

说明：后端本地依赖安装过程中存在 Nest 11 与 Swagger 8 的 peer 冲突，需要使用 `npm install --legacy-peer-deps` 才能在当前环境完成安装。

---

## 8. 运行依赖与环境记录

为保证联调成功，补充了本地运行条件：

1. 启动 MySQL / Redis（`docker compose up -d`）。
2. 提供后端环境变量文件（`src/.env`）。
3. 后端默认端口为 `3000`，与前端 `BASE_URL` 默认值一致。

若后端未启动，会在前端看到：

1. `net::ERR_CONNECTION_REFUSED`
2. `AxiosError`（`/chat/userChat`、`/chat/createChat`）

服务正常时应返回业务响应（例如未登录返回 401，而不是连接失败）。

---

## 9. 风险与边界

1. 当前中断是“按 chatId 粒度”，同 chatId 同时多请求会互斥。
2. 前端 stop 请求是异步 fire-and-forget；网络失败时本地仍会先停流。
3. 若未来引入多模型/多任务并发，需要把 controller key 从 `chatId` 升级为 `requestId`。
4. 后端 `AiService` 当前仍含硬编码 API key，需尽快迁移到环境变量。

---

## 10. 后续优化建议

1. **请求级中断**：引入 `messageId/requestId`，支持会话内多并发任务精确停止。
2. **可观测性**：埋点 stop 成功率、平均中断生效时间、节省 token 估算。
3. **一致性策略**：中断后是否保存 partial 回复，可配置化。
4. **UI 反馈增强**：区分“本地停止成功”与“后端确认中断成功”。

---

## 11. 面试可复述亮点

1. 从“前端假停”升级到“后端真停”，把交互能力落到资源治理能力。
2. 使用 `AbortController + signal` 贯穿控制层到 SDK 层，链路完整。
3. 把 abort 识别为正常业务分支，避免错误日志污染与 500 噪音。
4. 前端通过可测试的流控抽象确保中断行为稳定可回归。

