# 桌面端开发指南 - Chorus

## 概述

桌面端应用使用 **Go 后端 + Tauri UI** 构建，支持 Windows 和 Linux。

## 技术架构

```
┌─────────────────────────────────────────────────────────────┐
│                    桌面端 (Tauri)                            │
├─────────────────────────────────────────────────────────────┤
│  前端层 (React/Vue)                                        │
│  └── 组件库 / 状态管理 / 路由                               │
├─────────────────────────────────────────────────────────────┤
│  桥接层 (Tauri IPC)                                        │
│  └── Rust ⇔ JavaScript 通信                               │
├─────────────────────────────────────────────────────────────┤
│  后端层 (Go)                                                │
│  └── 基座服务 / 本地处理 / 文件系统                         │
└─────────────────────────────────────────────────────────────┘
```

## 项目结构

```
desktop/
├── cmd/                    # Go 后端入口
│   └── main.go
├── src/                    # 前端源码
│   ├── main.tsx
│   ├── App.tsx
│   ├── components/
│   ├── pages/
│   └── styles/
├── src-tauri/              # Tauri Rust 代码
│   ├── Cargo.toml
│   ├── src/
│   │   ├── main.rs
│   │   ├── commands.rs
│   │   └── lib.rs
│   └── tauri.conf.json
├── package.json
└── README.md
```

## 快速开始

### 1. 环境准备

```bash
# Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Node.js 18+
node --version

# Tauri CLI
npm install -g @tauri-apps/cli
```

### 2. 创建项目

```bash
# 克隆模板
git clone https://github.com/your-org/chorus-desktop.git
cd chorus-desktop

# 安装依赖
npm install

# 启动开发模式
npm run tauri dev
```

### 3. 配置连接

```typescript
// src/config.ts
export const config = {
  // 连接基座服务
  baseURL: 'http://localhost:8080',
};
```

## Go 后端

### 启动基座服务

```go
// cmd/main.go
package main

import (
    "github.com/chorus/desktop/internal/base"
    "github.com/chorus/desktop/internal/ipc"
)

func main() {
    // 启动基座服务
    baseServer := base.NewServer(&base.Config{
        Mode:     base.ModeChorus,
        HTTP:     ":8080",
        gRPC:     ":9090",
    })
    go baseServer.Start()
    
    // 启动 IPC 通信
    ipcServer := ipc.NewServer()
    ipcServer.Register("chat", handleChat)
    ipcServer.Register("memory", handleMemory)
    ipcServer.Register("team", handleTeam)
    ipcServer.Register("workflow", handleWorkflow)
    
    ipcServer.Serve()
}
```

### Tauri 命令

```rust
// src-tauri/src/commands.rs
use tauri::command;

#[command]
async fn chat(message: String) -> Result<String, String> {
    let response = base_client.chat(&message)
        .await
        .map_err(|e| e.to_string())?;
    Ok(response)
}

#[command]
async fn create_team_session(agents: Vec<String>) -> Result<Session, String> {
    let session = base_client.team().create_session(agents)
        .await
        .map_err(|e| e.to_string())?;
    Ok(session)
}

#[command]
async fn execute_workflow(name: String, input: Value) -> Result<WorkflowResult, String> {
    let result = base_client.workflow().execute(name, input)
        .await
        .map_err(|e| e.to_string())?;
    Ok(result)
}
```

### 前端调用

```typescript
// src/components/Chat.tsx
import { invoke } from '@tauri-apps/api/tauri';

async function sendMessage(message: string) {
  try {
    const response = await invoke<string>('chat', { message });
    console.log('响应:', response);
  } catch (error) {
    console.error('调用失败:', error);
  }
}

// 团队协作
async function startTeamSession() {
  const session = await invoke<Session>('create_team_session', {
    agents: ['pm', 'dev', 'qa']
  });
  return session;
}
```

## UI 组件

### 企业聊天界面

```tsx
// src/components/ChatWindow.tsx
export function ChatWindow() {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState('');
  const [mode, setMode] = useState<'solo' | 'team'>('solo');

  const send = async () => {
    if (mode === 'solo') {
      const response = await invoke<string>('chat', { message: input });
      setMessages([...messages, { role: 'user', content: input }, { role: 'assistant', content: response }]);
    } else {
      const response = await invoke<TeamResponse>('team_chat', { message: input });
      // 处理团队响应
    }
    setInput('');
  };

  return (
    <div className="chat-window">
      <div className="mode-toggle">
        <button onClick={() => setMode('solo')}>单Agent</button>
        <button onClick={() => setMode('team')}>团队协作</button>
      </div>
      <div className="messages">
        {messages.map((m) => (
          <div className={`message ${m.role}`}>{m.content}</div>
        ))}
      </div>
      <input value={input} onChange={(e) => setInput(e.target.value)} onSubmit={send} />
    </div>
  );
}
```

### 工作流可视化

```tsx
// src/components/WorkflowDesigner.tsx
export function WorkflowDesigner() {
  const [workflow, setWorkflow] = useState<Workflow>();

  const execute = async () => {
    const result = await invoke<WorkflowResult>('execute_workflow', {
      name: workflow.name,
      input: workflow.input,
    });
    // 显示执行结果
  };

  return (
    <div className="workflow-designer">
      <WorkflowCanvas workflow={workflow} />
      <div className="workflow-controls">
        <button onClick={execute}>执行工作流</button>
      </div>
    </div>
  );
}
```

## 构建发布

### Windows

```bash
npm run tauri build -- --target x86_64-pc-windows-msvc
# 输出: src-tauri/target/release/bundle/msi/chorus_x.x.x_x64_en-US.msi
```

### Linux

```bash
npm run tauri build -- --target x86_64-unknown-linux-gnu
# 输出: src-tauri/target/release/bundle/deb/chorus_x.x.x_amd64.deb
```

## 配置

### Tauri 配置

```json
// src-tauri/tauri.conf.json
{
  "productName": "Chorus",
  "version": "1.0.0",
  "identifier": "com.chorus.desktop",
  "build": {
    "devtools": true
  },
  "bundle": {
    "active": true,
    "targets": ["msi", "deb", "appimage"],
    "windows": {
      "wix": null
    }
  },
  "app": {
    "windows": [
      {
        "title": "同光 - 企业智能协同平台",
        "width": 1200,
        "height": 800,
        "minWidth": 800,
        "minHeight": 600
      }
    ]
  }
}
```

## 本地开发

```bash
# 1. 启动 Go 后端
cd cmd && go run main.go

# 2. 启动前端 (另一个终端)
npm run dev

# 3. 或使用 Tauri 开发模式 (同时启动前后端)
npm run tauri dev
```
