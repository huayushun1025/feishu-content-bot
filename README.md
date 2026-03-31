# 飞书内容生成与记录 - 统一入口 v6

利用 n8n + Dify 实现飞书机器人自动生成笔记内容，支持图片处理、多维表格记录、即时通知。

## 架构

```
用户发送消息 → 飞书事件订阅 → n8n Webhook → Dify 生成内容
                                                    ↓
                                        n8n 数据清洗 + 图片处理
                                                    ↓
                              飞书多维表格写入 ← → 飞书群通知
```

## 目录结构

```
feishu-content-generator/
├── README.md
├── DEPLOY.md
├── .env.example
├── .gitignore
├── docker-compose.yml
├── n8n/
│   └── workflow.json              # n8n 工作流（导入使用）
└── dify/
    └── content-pipeline.yml       # Dify 应用模板（导入使用）
```

## 快速开始

### 环境要求

- [n8n](https://n8n.io/) (self-hosted，推荐 v1.0+)
- [Dify](https://dify.ai/) (self-hosted 或使用 SaaS)
- 飞书企业账号 + 开发者权限
- 公网可访问的 Webhook 地址（ngrok / 反向代理）

### 部署步骤

详细部署教程请参考 [DEPLOY.md](./DEPLOY.md)。

简要流程：

1. 部署 Dify，导入 `dify/content-pipeline.yml`
2. 部署 n8n，导入 `n8n/workflow.json`
3. 创建飞书应用，配置事件订阅
4. 修改工作流中的 IP、密钥等配置
5. 启动 ngrok，完成飞书校验

## 功能特性

- ✅ 支持三种输入格式（自然语言 / key=value / 英文）
- ✅ 自动生成标题、正文、标签
- ✅ 图片下载并上传到飞书
- ✅ 写入飞书多维表格（附件 + 图片链接 + 成本 + 耗时）
- ✅ 成功/失败飞书群通知
- ✅ event_id 幂等去重（12小时窗口）
- ✅ 即时"正在生成中"回执
- ✅ Challenge 飞书事件订阅校验

## 使用方式

在飞书给机器人发送：

```
生成笔记 话题=自媒体运营 平台=xiaohongshu 语气=专业
```

支持的参数：

| 参数 | 说明 | 示例 |
|------|------|------|
| 话题 / topic / hot_topic | 内容主题 | 自媒体运营 |
| 平台 / platform | 目标平台 | xiaohongshu / 抖音 / 微信公众号 |
| 语气 / tone | 文案语气 | 专业 / 活泼 / 接地气 |

## 多维表格字段

写入以下字段：

- 时间、话题、标题、标签、图片数量
- 图片（附件）、图片链接、状态
- 耗时（秒）、成本（元）、内容、错误信息

## 相关文档

- [部署教程](./DEPLOY.md)
- [开发文档](./docs/开发文档.md)（n8n 节点详解）
- [运维文档](./docs/运维文档.md)（日常巡检指南）

## License

MIT
