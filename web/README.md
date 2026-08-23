# JavaScript SDK - Chorus Web 端

## 概述

JavaScript/TypeScript SDK 用于开发 Chorus Web 端应用，支持 React、Vue、Svelte 等框架。

## 安装

```bash
npm install @chorus/sdk
# 或
yarn add @chorus/sdk
```

## 初始化

```typescript
import { ChorusSDK } from '@chorus/sdk';

const sdk = new ChorusSDK({
  // 云端服务地址
  baseURL: 'https://api.chorus.example.com',
  
  // API Key 认证
  apiKey: 'your-api-key',
  
  // 或 OAuth 认证
  oauth: {
    provider: 'google',
    clientId: 'xxx',
  },
});
```

## 核心功能

### 1. 聊天对话

```typescript
// 发送消息
const response = await sdk.chat({
  message: '帮我分析一下竞品',
  sessionId: 'user-session-123',
});

console.log(response.content);
console.log('Token 消耗:', response.usage.totalTokens);
```

### 2. 流式对话

```typescript
// 流式响应
const stream = sdk.chatStream({
  message: '帮我写代码',
  sessionId: 'user-session-123',
});

for await (const chunk of stream) {
  console.log(chunk.content);
}
```

### 3. 多 Agent 协作

```typescript
// 创建团队会话
const teamSession = await sdk.team.createSession({
  agents: ['pm', 'dev', 'qa'],
  workflow: 'code-review',
});

// 发送任务
const result = await teamSession.run({
  task: '实现用户登录功能',
});
```

### 4. 工作流执行

```typescript
// 触发工作流
const workflow = await sdk.orchestrator.execute({
  name: 'pr-review',
  input: {
    pr_url: 'https://github.com/org/repo/pull/123',
  },
  onProgress: (step) => {
    console.log(`步骤 ${step.index}: ${step.name}`);
  },
});

console.log('结果:', workflow.result);
```

### 5. 记忆管理

```typescript
// 存储组织知识
await sdk.memory.store({
  content: '产品需求文档模板',
  type: 'document',
  tags: ['product', 'template'],
  visibility: 'team',
});

// 搜索知识
const results = await sdk.memory.search({
  query: '需求文档',
  filters: { type: 'document' },
});
```

### 6. 评估与监控

```typescript
// 获取指标
const metrics = await sdk.eval.getMetrics({
  timeRange: '7d',
  groupBy: 'agent',
});

console.log('成功率:', metrics.successRate);
console.log('平均延迟:', metrics.avgLatency);
```

## React 集成

```tsx
import { ChorusProvider, useChat } from '@chorus/sdk/react';

function App() {
  return (
    <ChorusProvider config={{ baseURL: '...', apiKey: '...' }}>
      <ChatInterface />
    </ChorusProvider>
  );
}

function ChatInterface() {
  const { messages, send, isLoading } = useChat();

  return (
    <div>
      {messages.map((m) => (
        <div key={m.id}>{m.content}</div>
      ))}
      <input onSubmit={send} disabled={isLoading} />
    </div>
  );
}
```

## Vue 集成

```vue
<template>
  <div>
    <div v-for="m in messages" :key="m.id">{{ m.content }}</div>
    <input v-model="input" @keyup.enter="send" />
  </div>
</template>

<script setup>
import { useChorus } from '@chorus/sdk/vue';

const { messages, send, isLoading } = useChorus();
const input = ref('');
const send = () => send(input.value);
</script>
```

## 认证

### API Key

```typescript
const sdk = new ChorusSDK({
  baseURL: 'https://api.chorus.example.com',
  apiKey: 'your-api-key',
});
```

### OAuth 2.0

```typescript
const sdk = new ChorusSDK({
  baseURL: 'https://api.chorus.example.com',
  oauth: {
    provider: 'google',
    clientId: 'xxx',
    redirectUri: 'https://app.example.com/callback',
  },
});

// 跳转登录
sdk.auth.login();

// 处理回调
sdk.auth.handleCallback();
```

### JWT Token

```typescript
// 手动设置 Token
sdk.setToken('jwt-token');

// 刷新 Token
await sdk.auth.refresh();

// 监听 Token 过期
sdk.auth.onTokenExpired(() => {
  // 重新登录
});
```

## 错误处理

```typescript
try {
  const response = await sdk.chat({ message: 'hello' });
} catch (error) {
  if (error.code === 'UNAUTHORIZED') {
    // 重新登录
    await sdk.auth.login();
  } else if (error.code === 'RATE_LIMITED') {
    // 限流，等待后重试
    await delay(1000);
  } else {
    throw error;
  }
}
```

## WebSocket 实时通信

```typescript
// 建立 WebSocket 连接
const ws = sdk.createWebSocket();

// 监听事件
ws.on('message', (msg) => {
  console.log('收到消息:', msg);
});

ws.on('agent_progress', (progress) => {
  console.log('Agent 进度:', progress);
});

// 发送消息
ws.send({ type: 'chat', content: 'hello' });
```

## API 参考

### ChorusSDK

| 方法 | 说明 |
|------|------|
| `chat(params)` | 发送消息 |
| `chatStream(params)` | 流式对话 |
| `team` | 团队协作 |
| `orchestrator` | 工作流编排 |
| `memory` | 记忆管理 |
| `eval` | 评估监控 |
| `auth` | 认证管理 |

### Types

```typescript
interface ChatRequest {
  message: string;
  sessionId?: string;
  metadata?: Record<string, unknown>;
}

interface ChatResponse {
  content: string;
  sessionId: string;
  usage: {
    promptTokens: number;
    completionTokens: number;
    totalTokens: number;
  };
  metadata?: Record<string, unknown>;
}
```
