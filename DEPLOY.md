# 飞书内容生成与记录 - 部署教程

本文档详细介绍如何在你的环境中部署本项目。

---

## 目录

1. [架构概览](#1-架构概览)
2. [准备工作](#2-准备工作)
3. [部署 Dify](#3-部署-dify)
4. [部署 n8n](#4-部署-n8n)
5. [创建飞书应用](#5-创建飞书应用)
6. [导入工作流](#6-导入工作流)
7. [配置工作流参数](#7-配置工作流参数)
8. [配置 ngrok](#8-配置-ngrok)
9. [飞书事件订阅配置](#9-飞书事件订阅配置)
10. [测试与验收](#10-测试与验收)
11. [常见问题](#11-常见问题)

---

## 1. 架构概览

```
飞书用户  →  飞书服务器  →  ngrok 公网  →  n8n Webhook
                                              ↓
                                         Dify API
                                              ↓
                                    n8n 清洗 + 写表 + 通知
```

依赖的服务：

| 服务 | 版本要求 | 用途 |
|------|---------|------|
| n8n | v1.0+ | 工作流编排 |
| Dify | v0.3.8+ | AI 内容生成 |
| ngrok | 免费版即可 | 公网 Webhook |
| 飞书 | 企业版 | 事件订阅 + 机器人 |

---

## 2. 准备工作

### 2.1 安装 Docker（推荐）

```bash
# macOS
brew install docker

# Windows
# 下载 Docker Desktop: https://www.docker.com/products/docker-desktop

# Linux (Ubuntu)
curl -fsSL https://get.docker.com | sh
```

### 2.2 安装 Docker Compose

```bash
# 检查是否已安装
docker-compose --version

# 如果没有，参考官方文档安装
```

### 2.3 注册 ngrok

1. 访问 https://ngrok.com
2. 注册账号
3. 获取 Authtoken（后续配置需要）

### 2.4 准备公网服务器（可选）

如果有大厂服务器，可跳过 ngrok，直接配置反向代理（nginx/caddy）将域名指向 n8n。

---

## 3. 部署 Dify

### 方式一：Docker Compose 一键部署（推荐）

```bash
# 克隆 Dify
git clone https://github.com/langgenius/dify.git
cd dify/docker
cp .env.example .env

# 启动 Dify
docker-compose up -d

# 等待服务启动（约 2-3 分钟）
docker-compose ps
```

访问 `http://你的服务器IP:80`，完成初始化。

### 方式二：使用已有 Dify 服务

如果你已有 Dify 服务，跳过此步，直接使用现有地址。

### 3.1 导入 Dify 应用模板

1. 登录 Dify
2. 进入 **应用** → **从模板创建**
3. 选择 **导入 YAML**
4. 上传文件：`dify/content-pipeline.yml`
5. 点击 **发布**

### 3.2 获取 Dify API Key

1. 进入已导入应用
2. 点击 **API Key**
3. 复制 API Key，格式类似：`app-xxxxxxxxxxxxxxxx`

### 3.3 获取 Dify API 地址

- 私有部署：`http://你的服务器IP/v1/chat-messages`
- 示例：`http://172.21.203.229/v1/chat-messages`

---

## 4. 部署 n8n

### 4.1 Docker Compose 部署（推荐）

创建 `docker-compose.yml`：

```yaml
version: '3'
services:
  n8n:
    image: n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=你的密码
      - WEBHOOK_URL=https://你的ngrok域名/
      - N8N_PROTOCOL=https
      - NODE_ENV=production
    volumes:
      - ./n8n/data:/home/node/.n8n
```

```bash
# 启动 n8n
docker-compose up -d

# 访问 n8n（首次需设置管理员账号）
http://localhost:5678
```

### 4.2 其他部署方式

- **二进制安装**：参考 https://docs.n8n.io/hosting/installation/
- **npm 安装**：`npm install -g n8n`

---

## 5. 创建飞书应用

### 5.1 创建应用

1. 访问 [飞书开放平台](https://open.feishu.cn/)
2. 点击 **创建企业自建应用**
3. 填写应用名称、描述
4. 获取 **App ID** 和 **App Secret**

### 5.2 配置应用权限

在 **权限管理** 中开通以下权限：

| 权限名称 | 权限标识 |
|---------|---------|
| 获取与上传应用资源 | drive:app:readonly |
| 上传媒体文件 | drive:media:upload_all |
| 获取 tenant_access_token | auth:tenant:access_token:internal |
| 发送消息到群 | im:message:send_as_bot |
| 获取用户信息 | contact:user.id:readonly |
| 多维表格写入权限 | bitable:app:write |

### 5.3 创建群机器人

1. 进入应用 → **添加应用能力** → **机器人**
2. 在目标群中添加 **群机器人**
3. 获取 **Webhook 地址**，格式：`https://open.feishu.cn/open-apis/bot/v2/hook/xxxxxxxxxxxxxxxx`

### 5.4 配置事件订阅

1. 进入 **事件订阅**
2. 请求地址填写：`https://你的ngrok域名/webhook/feishu-content-generate-v6`
3. 添加事件：`im.message.receive_v1`（接收消息）

---

## 6. 导入工作流

### 6.1 导入 n8n 工作流

1. 登录 n8n
2. 点击右上角 **Import from File**
3. 上传文件：`n8n/workflow.json`
4. 点击 **Save**

### 6.2 导入 Dify 应用模板

见本文档 **3.3 导入 Dify 应用模板**。

---

## 7. 配置工作流参数

在 n8n 中打开已导入的工作流，找到以下节点，修改硬编码值：

### 7.1 Dify 配置

节点：`从dify获取数据`

| 字段 | 修改为 |
|------|--------|
| URL | 你的 Dify API 地址，如 `http://172.21.203.229/v1/chat-messages` |
| Header - Authorization | `Bearer 你的Dify API Key` |

### 7.2 飞书 Token 配置

节点：`获取飞书tenant_token`

| 字段 | 修改为 |
|------|--------|
| App ID | 飞书应用的 App ID |
| App Secret | 飞书应用的 App Secret |

### 7.3 即时回复配置

节点：`获取飞书token(即时回复)`

使用相同的 App ID / App Secret。

### 7.4 飞书通知配置

节点：`成功飞书通知` / `失败飞书通知`

| 字段 | 修改为 |
|------|--------|
| Webhook 地址 | `https://open.feishu.cn/open-apis/bot/v2/hook/你的webhook_id` |

### 7.5 图片上传配置

节点：`上传图片到飞书`

| 字段 | 修改为 |
|------|--------|
| parent_node | 你的多维表格 app_token |

### 7.6 多维表格配置

节点：`写入飞书多维表格`

| 字段 | 修改为 |
|------|--------|
| app_token | 你的多维表格 app_token |
| table_id | 你的多维表格 table_id |

> **如何获取多维表格 app_token 和 table_id？**
> 打开飞书多维表格，URL 格式：`https://xxx.feishu.cn/base/xxxxxx?table=yyyyyy`
> - `xxxxxx` = app_token
> - `yyyyyy` = table_id

### 7.7 多维表格字段说明

在多维表格中创建以下字段：

| 字段名 | 类型 | 说明 |
|--------|------|------|
| 时间 | 日期时间 | 记录生成时间 |
| 话题 | 文本 | 用户输入的话题 |
| 标题 | 文本 | 生成的标题 |
| 标签 | 文本 | 生成的标签 |
| 图片数量 | 数字 | 本次生成图片数量 |
| 图片 | 附件 | 上传的附件 |
| 图片链接 | 文本（多行） | 图片原始链接 |
| 状态 | 文本 | 成功 / 失败 |
| 耗时（秒） | 数字 | 执行耗时 |
| 成本（元） | 数字 | Dify API 成本 |
| 内容 | 长文本 | 生成的正文 |
| 错误信息 | 文本 | 失败时的错误详情 |

---

## 8. 配置 ngrok

### 8.1 安装 ngrok

```bash
# macOS
brew install ngrok

# Windows (下载安装包)
# https://ngrok.com/download

# 或使用 npm
npm install -g ngrok
```

### 8.2 配置 Authtoken

```bash
ngrok config add-authtoken 你的authtoken
```

### 8.3 启动 ngrok

```bash
ngrok http 5678
```

### 8.4 获取公网地址

ngrok 启动后，会显示类似：

```
Forwarding  https://abc123.ngrok.io -> http://localhost:5678
```

复制 `https://abc123.ngrok.io`，这就是你的公网地址。

> ⚠️ 免费版 ngrok 重启后域名会变化，需要重新配置飞书事件订阅。

### 8.5 持久化配置（可选）

修改 `docker-compose.yml`，添加环境变量：

```yaml
environment:
  - WEBHOOK_URL=https://你的ngrok域名/
```

---

## 9. 飞书事件订阅配置

### 9.1 配置 Webhook 地址

在飞书开放平台 → 事件订阅：

```
请求地址 URL：https://你的ngrok域名/webhook/feishu-content-generate-v6
```

### 9.2 进行 Challenge 校验

1. 点击 **保存**
2. 飞书会自动发送 challenge 请求
3. 工作流中的 `返回Challenge` 节点会自动响应
4. 校验成功后状态变为 **已订阅**

### 9.3 添加订阅事件

添加事件：`im.message.receive_v1`

---

## 10. 测试与验收

### 10.1 发送测试消息

在飞书给机器人发送：

```
生成笔记 话题=自媒体运营 平台=xiaohongshu 语气=专业
```

### 10.2 预期结果

1. ✅ 收到"正在生成中"即时回复（如果配置了即时回复）
2. ✅ 约 10-30 秒后收到成功通知卡片
3. ✅ 飞书多维表格中有新增记录
4. ✅ 记录包含标题、内容、标签、图片链接

### 10.3 验收清单

- [ ] 飞书发一条消息只触发一次执行
- [ ] 表格"话题"与输入一致，不被模型标签覆盖
- [ ] 有图时"图片"附件可打开，无图时流程不报错
- [ ] 成功和失败都能收到通知卡片
- [ ] 通知卡片中有 trace_id / event_id，便于反查

---

## 11. 常见问题

### Q1: 提示 "Challenge 没有返回"

1. 确认 ngrok 已启动且公网可访问
2. 确认 Webhook 路径为 `/webhook/feishu-content-generate-v6`
3. 确认工作流已激活（Status = Active）
4. 测试：`curl https://你的ngrok域名/webhook/feishu-content-generate-v6` 应返回 `{"code":0,"msg":"ok"}`

### Q2: 提示 "access to env vars denied"

当前使用免环境变量版，不要在工作流节点中写 `$env.xxx` 表达式。

### Q3: Dify 返回 400 错误

1. 检查 Dify API 地址是否正确
2. 检查 conversation_id 是否为合法 UUID
3. 检查 Dify API Key 是否有效

### Q4: 图片上传失败

1. 确认 `parent_type` 为 `bitable_file`
2. 确认 `parent_node` 为多维表格 app_token
3. 确认 `size` 为文件真实字节数（不是文件大小字符串）

### Q5: 多维表格写入失败

1. 确认应用已开通多维表格写入权限
2. 确认 app_token 和 table_id 正确
3. 确认多维表格字段名称与工作流中完全一致

### Q6: 通知卡片内容为空

通知数据从 `组装成功通知数据` 节点读取，不要直接从 Dify 响应中取字段。

---

## 附录：快速命令汇总

```bash
# 启动 Dify
cd dify/docker && docker-compose up -d

# 启动 n8n
docker-compose up -d

# 启动 ngrok
ngrok http 5678

# 查看 n8n 日志
docker-compose logs -f n8n

# 重启 n8n
docker-compose restart n8n
```

---

如有问题，欢迎提交 Issue。
