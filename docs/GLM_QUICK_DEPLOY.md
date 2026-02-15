# OpenClaw + GLM API 部署实战指南

> **研究日期**: 2026-02-15  
> **项目地址**: https://github.com/konyellin-cyber/openclaw-ai-agent  
> **本地路径**: `/Users/konyel/Documents/openclaw-ai-agent/`

---

## 📋 目录

- [项目架构分析](#项目架构分析)
- [GLM 集成方案](#glm-集成方案)
- [快速部署方案](#快速部署方案)
- [生产环境部署](#生产环境部署)
- [配置详解](#配置详解)
- [常见问题](#常见问题)

---

## 项目架构分析

### 1. OpenClaw 项目概览

**OpenClaw** 是一个**强大的 AI 个人助理系统**，不是游戏引擎！核心特性：

```
OpenClaw AI Agent
├── 多平台接入: Telegram, WhatsApp, Slack, Discord, Signal
├── 浏览器自动化: Playwright/Puppeteer 集成
├── 系统命令执行: 可操作本地主机完成任务
├── 多模型支持: OpenAI, Anthropic, Gemini, GLM 等
├── 语音交互: Voice Wake, Talk Mode
└── 可扩展架构: MCP 工具、自定义 Skills
```

**技术栈**:
- **语言**: TypeScript
- **运行时**: Node.js ≥ 22
- **架构**: 事件驱动 + WebSocket
- **部署**: Docker / 本地 / 云服务

### 2. GLM 集成架构

OpenClaw 通过 **Z.AI Provider** 实现对 GLM 的原生支持：

```
┌─────────────────────────────────────────────────────────┐
│                  OpenClaw Core                          │
├─────────────────────────────────────────────────────────┤
│  Agent Router                                           │
│    ├── Model Selection                                  │
│    ├── Auth Profiles Management                         │
│    └── Fallback Strategy                                │
├─────────────────────────────────────────────────────────┤
│  Z.AI Provider Layer                                    │
│    ├── Endpoint Detection (自动选择最佳 API 地址)        │
│    ├── Model Registry (GLM-5, GLM-4.7, GLM-4.6v)       │
│    ├── Parameter Mapping (thinking mode, temperature)   │
│    └── Error Handling & Retry                           │
├─────────────────────────────────────────────────────────┤
│  HTTP Client (fetchWithTimeout)                         │
└─────────────────────────────────────────────────────────┘
              ↓ HTTPS
┌─────────────────────────────────────────────────────────┐
│           Z.AI / GLM API Endpoints                      │
│  ┌───────────────────┬───────────────────────────────┐  │
│  │ Global            │ China                         │  │
│  │ api.z.ai          │ open.bigmodel.cn              │  │
│  │ • glm-5 ✅        │ • glm-5 ✅                    │  │
│  │ • glm-4.7 ✅      │ • glm-4.7 ✅                  │  │
│  └───────────────────┴───────────────────────────────┘  │
│  ┌───────────────────┬───────────────────────────────┐  │
│  │ Coding Global     │ Coding CN                     │  │
│  │ api.z.ai/coding   │ open.bigmodel.cn/coding       │  │
│  │ • glm-4.7 ✅      │ • glm-4.7 ✅                  │  │
│  │ • glm-5 ❌        │ • glm-5 ❌                    │  │
│  └───────────────────┴───────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 3. 核心代码模块

| 模块 | 文件路径 | 功能 |
|------|----------|------|
| **Endpoint 检测** | `src/commands/zai-endpoint-detect.ts` | 自动探测最佳 API endpoint |
| **配置应用** | `src/commands/auth-choice.apply.api-providers.ts` | 应用 GLM 配置到系统 |
| **模型定义** | `src/commands/onboard-auth.models.ts` | GLM 模型元数据定义 |
| **Auth 管理** | `src/agents/model-auth.ts` | API Key 认证逻辑 |
| **图像理解** | `src/media-understanding/providers/zai/` | GLM-4.6v 视觉模型 |
| **Live 测试** | `src/agents/zai.live.test.ts` | GLM 集成测试 |

---

## GLM 集成方案

### 支持的 GLM 模型

| 模型 ID | 上下文 | 输出 | 特点 | 推荐场景 |
|---------|--------|------|------|---------|
| **glm-5** | 204K | 131K | 旗舰模型，推理能力最强 | 🥇 主模型（推荐） |
| **glm-4.7** | 204K | 131K | 稳定版本，适合编程 | 🥈 备用模型 |
| **glm-4.7-flash** | 204K | 131K | 快速版本 | ⚡ 实时交互 |
| **glm-4.7-flashx** | 204K | 131K | 极速版本 | 🚀 超快响应 |
| **glm-4.6v** | - | - | 图像理解 | 📷 视觉任务 |

### API Endpoint 选择策略

OpenClaw 内置的**自动检测算法**（`detectZaiEndpoint`）：

```typescript
// 检测逻辑（从 src/commands/zai-endpoint-detect.ts）
1. 优先尝试: Global endpoint + GLM-5
   → https://api.z.ai/api/paas/v4 + glm-5
   
2. 如果失败: CN endpoint + GLM-5
   → https://open.bigmodel.cn/api/paas/v4 + glm-5
   
3. 如果仍失败: Coding Global endpoint + GLM-4.7
   → https://api.z.ai/api/coding/paas/v4 + glm-4.7
   
4. 最后尝试: Coding CN endpoint + GLM-4.7
   → https://open.bigmodel.cn/api/coding/paas/v4 + glm-4.7
   
5. 全部失败: 返回 null，提示用户检查 API Key
```

**选择建议**:

| 用户位置 | 推荐 Endpoint | 模型 | 配置 |
|---------|--------------|------|------|
| 🌍 国际用户 | `https://api.z.ai/api/paas/v4` | `glm-5` | 自动检测即可 |
| 🇨🇳 中国大陆 | `https://open.bigmodel.cn/api/paas/v4` | `glm-5` | 自动检测即可 |
| 💻 编程优化 | `https://api.z.ai/api/coding/paas/v4` | `glm-4.7` | 手动指定 |

---

## 快速部署方案

### 方案 1: 自动配置脚本（⭐ 最推荐）

```bash
# 1. 进入项目目录
cd /Users/konyel/Documents/openclaw-ai-agent

# 2. 设置 API Key
export ZAI_API_KEY="your-glm-api-key-here"

# 3. 安装依赖（首次运行）
npm install
# 或使用 pnpm（推荐）
pnpm install

# 4. 运行自动配置脚本
chmod +x setup-glm.sh
./setup-glm.sh
```

**脚本会自动完成**:
- ✅ 检查 Node.js 版本（需要 ≥22）
- ✅ 测试所有 4 个 API endpoint
- ✅ 选择最快的 endpoint
- ✅ 生成 `~/.openclaw/openclaw.json` 配置文件
- ✅ 更新项目 `.env` 文件
- ✅ 验证配置格式

**成功输出示例**:
```
=========================================
        GLM API 配置完成！
=========================================

📋 配置摘要:

  🌐 API Endpoint: 全球端点
     https://api.z.ai/api/paas/v4

  🤖 主模型: zai/glm-5
  🔄 备用模型: zai/glm-4.7, zai/glm-4.7-flash
  📷 图像模型: zai/glm-4.6v

  📁 配置文件位置:
     - /Users/konyel/.openclaw/openclaw.json
     - /Users/konyel/Documents/openclaw-ai-agent/.env

=========================================
```

### 方案 2: CLI 交互式配置

```bash
# 运行 OpenClaw CLI 向导
npm run openclaw onboard --auth-choice zai-api-key

# 按提示操作：
# 1. 输入 GLM API Key
# 2. 选择 endpoint（或让系统自动检测）
# 3. 选择默认模型（推荐 glm-5）
```

### 方案 3: 手动配置

#### 步骤 1: 创建配置文件

```bash
# 创建配置目录
mkdir -p ~/.openclaw

# 复制示例配置
cp openclaw.glm.example.json ~/.openclaw/openclaw.json
```

#### 步骤 2: 编辑配置文件

```bash
vim ~/.openclaw/openclaw.json
```

**最小配置示例**:

```json
{
  "env": {
    "ZAI_API_KEY": "your-glm-api-key-here"
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "zai/glm-5",
        "fallbacks": ["zai/glm-4.7"]
      }
    }
  },
  "models": {
    "providers": {
      "zai": {
        "baseUrl": "https://api.z.ai/api/paas/v4"
      }
    }
  }
}
```

#### 步骤 3: 配置环境变量（可选）

```bash
# 创建 .env 文件
cp .env.example .env

# 编辑 .env
echo "ZAI_API_KEY=your-glm-api-key-here" >> .env
```

#### 步骤 4: 启动服务

```bash
# 启动 OpenClaw
npm start

# 或指定模型
npm start -- --model zai/glm-5
```

### 验证部署

```bash
# 1. 查看配置
cat ~/.openclaw/openclaw.json

# 2. 测试 API 连接
curl -X POST "https://api.z.ai/api/paas/v4/chat/completions" \
  -H "Authorization: Bearer $ZAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "glm-5",
    "messages": [{"role": "user", "content": "test"}],
    "stream": false,
    "max_tokens": 10
  }'

# 3. 运行单元测试
npm test src/agents/zai.live.test.ts

# 4. 运行 Live 测试（需要真实 API Key）
npm run test:live -- src/agents/zai.live.test.ts
```

---

## 生产环境部署

### Docker 部署

#### 方法 1: Docker Compose（推荐）

```bash
# 1. 创建 docker-compose.override.yml
cat > docker-compose.override.yml <<EOF
version: '3.8'
services:
  openclaw:
    environment:
      - ZAI_API_KEY=your-glm-api-key-here
    volumes:
      - ./openclaw-data:/root/.openclaw
EOF

# 2. 启动服务
docker-compose up -d

# 3. 查看日志
docker-compose logs -f openclaw
```

#### 方法 2: 单独 Docker 容器

```bash
# 构建镜像
docker build -t openclaw-glm .

# 运行容器
docker run -d \
  --name openclaw \
  -e ZAI_API_KEY="your-glm-api-key-here" \
  -v ~/.openclaw:/root/.openclaw \
  -p 3001:3001 \
  openclaw-glm
```

### 系统服务部署（macOS / Linux）

#### macOS: launchd

```bash
# 1. 创建 plist 文件
cat > ~/Library/LaunchAgents/com.openclaw.agent.plist <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.openclaw.agent</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/node</string>
        <string>/Users/konyel/Documents/openclaw-ai-agent/openclaw.mjs</string>
    </array>
    <key>EnvironmentVariables</key>
    <dict>
        <key>ZAI_API_KEY</key>
        <string>your-glm-api-key-here</string>
    </dict>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/Users/konyel/.openclaw/logs/openclaw.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/konyel/.openclaw/logs/openclaw.error.log</string>
</dict>
</plist>
EOF

# 2. 加载服务
launchctl load ~/Library/LaunchAgents/com.openclaw.agent.plist

# 3. 启动服务
launchctl start com.openclaw.agent
```

#### Linux: systemd

```bash
# 1. 创建 service 文件
sudo cat > /etc/systemd/system/openclaw.service <<EOF
[Unit]
Description=OpenClaw AI Agent with GLM
After=network.target

[Service]
Type=simple
User=$USER
WorkingDirectory=/home/$USER/openclaw-ai-agent
Environment="ZAI_API_KEY=your-glm-api-key-here"
ExecStart=/usr/bin/node openclaw.mjs
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

# 2. 重载配置
sudo systemctl daemon-reload

# 3. 启动服务
sudo systemctl start openclaw

# 4. 开机自启
sudo systemctl enable openclaw

# 5. 查看状态
sudo systemctl status openclaw
```

### 云服务部署

#### Fly.io

```bash
# 1. 安装 Fly CLI
curl -L https://fly.io/install.sh | sh

# 2. 登录
fly auth login

# 3. 设置密钥
fly secrets set ZAI_API_KEY="your-glm-api-key-here"

# 4. 部署
fly deploy
```

#### Render

```bash
# 1. 在 Render Dashboard 创建新 Web Service
# 2. 连接 GitHub 仓库
# 3. 设置环境变量:
#    ZAI_API_KEY=your-glm-api-key-here
# 4. 点击 Deploy
```

---

## 配置详解

### 完整配置示例

```json
{
  "env": {
    "ZAI_API_KEY": "your-glm-api-key-here"
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "zai/glm-5",
        "fallbacks": ["zai/glm-4.7", "zai/glm-4.7-flash"]
      },
      "media": {
        "understanding": {
          "model": {
            "primary": "zai/glm-4.6v"
          }
        }
      }
    },
    "telegram": {
      "model": {
        "primary": "zai/glm-4.7-flash"
      }
    }
  },
  "models": {
    "providers": {
      "zai": {
        "baseUrl": "https://api.z.ai/api/paas/v4"
      }
    },
    "zai/glm-5": {
      "alias": "GLM-5 旗舰模型",
      "params": {
        "thinking": true,
        "temperature": 0.7,
        "max_tokens": 8000,
        "top_p": 0.9
      }
    },
    "zai/glm-4.7": {
      "alias": "GLM-4.7 稳定版",
      "params": {
        "thinking": true,
        "temperature": 0.7
      }
    },
    "zai/glm-4.7-flash": {
      "alias": "GLM-4.7 快速版",
      "params": {
        "temperature": 0.9
      }
    },
    "zai/glm-4.6v": {
      "alias": "GLM 图像理解"
    }
  }
}
```

### 配置项说明

#### 1. 环境变量配置

```json
{
  "env": {
    "ZAI_API_KEY": "your-api-key"
  }
}
```

**优先级**（高 → 低）:
1. `process.env` 系统环境变量
2. `./.env` 项目根目录
3. `~/.openclaw/.env` 用户目录
4. `openclaw.json` 的 `env` 块

#### 2. 模型选择配置

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "zai/glm-5",           // 主模型
        "fallbacks": ["zai/glm-4.7"]      // 备用模型（主模型失败时使用）
      }
    }
  }
}
```

#### 3. 模型参数配置

```json
{
  "models": {
    "zai/glm-5": {
      "alias": "显示名称",
      "params": {
        "thinking": true,         // 推理模式（GLM-4.x 默认开启）
        "temperature": 0.7,       // 采样温度 (0.0-1.0)
        "max_tokens": 8000,       // 最大输出 token 数
        "top_p": 0.9,            // 核采样参数
        "presence_penalty": 0.0,  // 存在惩罚
        "frequency_penalty": 0.0  // 频率惩罚
      }
    }
  }
}
```

#### 4. 图像理解配置

```json
{
  "agents": {
    "defaults": {
      "media": {
        "understanding": {
          "model": {
            "primary": "zai/glm-4.6v"
          }
        }
      }
    }
  }
}
```

**工作原理**: 当用户发送包含图片的消息时，OpenClaw 会自动使用 `glm-4.6v` 处理图像理解任务。

#### 5. 按渠道配置不同模型

```json
{
  "agents": {
    "telegram": {
      "model": { "primary": "zai/glm-4.7-flash" }  // Telegram 使用快速版
    },
    "slack": {
      "model": { "primary": "zai/glm-5" }          // Slack 使用旗舰版
    }
  }
}
```

---

## 常见问题

### 1. API Key 相关

**Q: 如何获取 GLM API Key？**

A: 访问 [智谱 AI 开放平台](https://open.bigmodel.cn/)：
1. 注册/登录账号
2. 进入 API 管理页面
3. 创建新的 API Key
4. 复制 Key 并妥善保存

**Q: 支持哪些环境变量名？**

A: OpenClaw 支持两种（优先级从高到低）：
- `ZAI_API_KEY`（推荐）
- `Z_AI_API_KEY`（兼容旧版）

### 2. 模型选择

**Q: 应该用哪个模型？**

A: **推荐配置**：
```json
{
  "model": {
    "primary": "zai/glm-5",                          // 主模型（最强）
    "fallbacks": ["zai/glm-4.7", "zai/glm-4.7-flash"] // 备用（稳定+快速）
  }
}
```

**场景推荐**:
- 🎯 **复杂任务**: `glm-5`
- ⚡ **实时交互**: `glm-4.7-flash` 或 `glm-4.7-flashx`
- 💻 **编程任务**: `glm-4.7`（配合 coding endpoint）
- 📷 **图像理解**: `glm-4.6v`

**Q: GLM-5 和 GLM-4.7 有什么区别？**

| 对比项 | GLM-5 | GLM-4.7 |
|--------|-------|---------|
| 性能 | ⭐⭐⭐⭐⭐ 最强 | ⭐⭐⭐⭐ 很强 |
| 推理能力 | 更强的 thinking mode | 强 |
| 速度 | 较快 | 快 |
| API 支持 | global/cn endpoint | 所有 4 个 endpoint |
| 推荐度 | 🥇 主模型 | 🥈 备用模型 |

### 3. Endpoint 配置

**Q: 中国大陆用户应该用哪个 endpoint？**

A: 自动检测会选择最快的，通常是：
```json
{
  "models": {
    "providers": {
      "zai": {
        "baseUrl": "https://open.bigmodel.cn/api/paas/v4"
      }
    }
  }
}
```

**Q: Coding endpoint 和普通 endpoint 有什么区别？**

| Endpoint 类型 | 模型支持 | 优化方向 | 推荐场景 |
|--------------|---------|---------|---------|
| **通用端点** (`/api/paas/v4`) | glm-5, glm-4.7 | 通用任务 | 大多数场景 |
| **编程端点** (`/api/coding/paas/v4`) | 仅 glm-4.7 | 编程任务 | 代码生成/审查 |

**Q: 如何切换 endpoint？**

A: 修改配置文件中的 `baseUrl`：

```json
{
  "models": {
    "providers": {
      "zai": {
        "baseUrl": "https://open.bigmodel.cn/api/coding/paas/v4"  // 改为编程端点
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "zai/glm-4.7"  // 注意：编程端点不支持 glm-5
      }
    }
  }
}
```

### 4. 错误排查

**Q: 401 Unauthorized 错误**

A: 检查清单：
```bash
# 1. 确认 API Key 正确
echo $ZAI_API_KEY

# 2. 检查 API Key 是否激活（登录智谱 AI 控制台查看）

# 3. 去除前后空格
export ZAI_API_KEY=$(echo "$ZAI_API_KEY" | xargs)

# 4. 测试 API Key
curl -X POST "https://api.z.ai/api/paas/v4/chat/completions" \
  -H "Authorization: Bearer $ZAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"glm-5","messages":[{"role":"user","content":"test"}],"max_tokens":1}'
```

**Q: model glm-5 not found 错误**

A: 原因：使用了不支持 GLM-5 的 endpoint。

**解决方案**：
```json
{
  "models": {
    "providers": {
      "zai": {
        "baseUrl": "https://api.z.ai/api/paas/v4"  // 改为通用端点
      }
    }
  }
}
```

或者改用 glm-4.7：
```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "zai/glm-4.7"
      }
    }
  }
}
```

**Q: 连接超时**

A: 可能的原因和解决方案：

1. **网络问题**（中国大陆）:
   ```json
   {
     "models": {
       "providers": {
         "zai": {
           "baseUrl": "https://open.bigmodel.cn/api/paas/v4"  // 使用中国区 endpoint
         }
       }
     }
   }
   ```

2. **防火墙拦截**: 检查防火墙设置，允许访问 `api.z.ai` 和 `open.bigmodel.cn`

3. **代理配置**:
   ```bash
   # 如果使用代理
   export HTTP_PROXY=http://proxy.example.com:8080
   export HTTPS_PROXY=http://proxy.example.com:8080
   ```

**Q: 推理模式（thinking mode）不工作**

A: GLM-4.x 默认启用推理模式，如果未生效：

```json
{
  "models": {
    "zai/glm-5": {
      "params": {
        "thinking": true  // 显式启用
      }
    }
  }
}
```

要**关闭**推理模式：
```bash
# CLI 方式
npm start -- --thinking off

# 或配置方式
{
  "models": {
    "zai/glm-5": {
      "params": {
        "thinking": false
      }
    }
  }
}
```

### 5. 性能优化

**Q: 如何加快响应速度？**

A: 多种优化策略：

1. **使用快速模型**:
   ```json
   {
     "agents": {
       "defaults": {
         "model": {
           "primary": "zai/glm-4.7-flashx"  // 极速版
         }
       }
     }
   }
   ```

2. **降低 max_tokens**:
   ```json
   {
     "models": {
       "zai/glm-5": {
         "params": {
           "max_tokens": 2000  // 从 8000 降低到 2000
         }
       }
     }
   }
   ```

3. **提高 temperature**（牺牲一致性换速度）:
   ```json
   {
     "models": {
       "zai/glm-5": {
         "params": {
           "temperature": 0.9  // 提高到 0.9
         }
       }
     }
   }
   ```

4. **选择更近的 endpoint**:
   - 国际用户: `https://api.z.ai/api/paas/v4`
   - 中国用户: `https://open.bigmodel.cn/api/paas/v4`

**Q: 如何控制成本？**

A: GLM 目前**完全免费**！配置中的 cost 字段：

```json
{
  "models": {
    "zai/glm-5": {
      "cost": {
        "input": 0,
        "output": 0,
        "cacheRead": 0,
        "cacheWrite": 0
      }
    }
  }
}
```

但为了避免滥用，可以设置速率限制（需自行实现）。

---

## 调试技巧

### 1. 启用详细日志

```bash
# 设置日志级别
export DEBUG=openclaw:*

# 运行 OpenClaw
npm start
```

### 2. 查看配置加载

```bash
# 查看最终配置
cat ~/.openclaw/openclaw.json | jq .

# 检查环境变量
env | grep -i zai
```

### 3. 测试 API 连接

```bash
# 测试 GLM-5
curl -v -X POST "https://api.z.ai/api/paas/v4/chat/completions" \
  -H "Authorization: Bearer $ZAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "glm-5",
    "messages": [{"role": "user", "content": "ping"}],
    "stream": false,
    "max_tokens": 10
  }'

# 测试 GLM-4.7
curl -v -X POST "https://api.z.ai/api/paas/v4/chat/completions" \
  -H "Authorization: Bearer $ZAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "glm-4.7",
    "messages": [{"role": "user", "content": "ping"}],
    "stream": false,
    "max_tokens": 10
  }'
```

### 4. 运行测试套件

```bash
# 单元测试
npm test src/agents/zai.live.test.ts

# Endpoint 检测测试
npm test src/commands/zai-endpoint-detect.e2e.test.ts

# 图像工具测试
npm test src/agents/tools/image-tool.e2e.test.ts

# Live 测试（需要真实 API Key）
npm run test:live -- src/agents/zai.live.test.ts
```

---

## 最佳实践

### 1. 生产环境推荐配置

```json
{
  "env": {
    "ZAI_API_KEY": "your-api-key"
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "zai/glm-5",
        "fallbacks": ["zai/glm-4.7", "zai/glm-4.7-flash"]
      },
      "media": {
        "understanding": {
          "model": {
            "primary": "zai/glm-4.6v",
            "fallbacks": ["zai/glm-5"]
          }
        }
      }
    }
  },
  "models": {
    "providers": {
      "zai": {
        "baseUrl": "https://api.z.ai/api/paas/v4"
      }
    },
    "zai/glm-5": {
      "alias": "GLM-5",
      "params": {
        "thinking": true,
        "temperature": 0.7,
        "max_tokens": 8000
      }
    }
  }
}
```

### 2. 安全建议

- ✅ **不要**将 API Key 提交到 Git
- ✅ 使用环境变量或密钥管理工具
- ✅ 定期轮换 API Key
- ✅ 设置合理的速率限制
- ✅ 监控 API 使用情况

### 3. 性能优化

- ✅ 使用 fallback 机制提高可用性
- ✅ 根据场景选择合适的模型（速度 vs 质量）
- ✅ 选择地理位置更近的 endpoint
- ✅ 合理设置 `max_tokens` 避免不必要的长输出

### 4. 监控和维护

```bash
# 查看服务状态（systemd）
sudo systemctl status openclaw

# 查看日志
tail -f ~/.openclaw/logs/openclaw.log

# 重启服务
sudo systemctl restart openclaw

# 检查配置
cat ~/.openclaw/openclaw.json | jq .
```

---

## 总结

### 核心要点

1. **OpenClaw 是 AI 助理项目，不是游戏引擎**
2. **GLM 集成已内置**，通过 Z.AI Provider 实现
3. **自动配置脚本最省心**：`./setup-glm.sh`
4. **推荐配置**：GLM-5 作为主模型 + GLM-4.7 作为备用
5. **自动 Endpoint 检测**：无需手动选择最佳 API 地址

### 快速部署命令总结

```bash
# 🚀 最快部署方式（3 分钟）
cd /Users/konyel/Documents/openclaw-ai-agent
export ZAI_API_KEY="your-api-key"
npm install
./setup-glm.sh
npm start

# ✅ 验证部署
npm test src/agents/zai.live.test.ts
```

### 参考资料

- **项目文档**: [GLM_DEPLOYMENT_GUIDE.md](../GLM_DEPLOYMENT_GUIDE.md)
- **配置示例**: [openclaw.glm.example.json](../openclaw.glm.example.json)
- **智谱 AI 文档**: https://open.bigmodel.cn/dev/api
- **OpenClaw GitHub**: https://github.com/konyellin-cyber/openclaw-ai-agent

---

**研究人**: konyellin-cyber  
**研究日期**: 2026-02-15  
**项目状态**: ✅ 生产就绪