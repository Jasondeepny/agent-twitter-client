# agent-twitter-client 项目介绍

## 项目概览

`agent-twitter-client` 是一个基于 TypeScript/Node.js 的非官方 Twitter 客户端库。项目源自 [@the-convocation/twitter-scraper](https://github.com/the-convocation/twitter-scraper)，在其基础上新增了发布推文、转推等写操作能力，并保持对浏览器与服务器环境的兼容。得益于直接调用 Twitter Web 接口的方式，本库在无需官方 Twitter API 的情况下，也能完成登录、时间线抓取、数据搜索及互动操作。

## 核心能力

- **身份验证与会话管理**：支持访客模式或账号密码登录，可读取/设置/清理 Cookies，方便复用登录态。
- **时间线与推文管理**：获取用户推文、推文与回复、喜欢的推文、指定推文详情以及首页时间线等。
- **推文写入能力**：可发送文本推文、带媒体推文、引用推文、投票推文，以及执行点赞、转推等互动操作。
- **社交关系与趋势数据**：获取粉丝与关注列表、列表时间线和热门趋势信息。
- **搜索功能**：提供推文与账号搜索接口，并支持分页抓取搜索结果。
- **Spaces 与实时能力**：继承原库对 Twitter Spaces 的支持，可用于空间的监听、录制等高级场景。
- **Grok 集成**：封装了与 Grok 聊天的能力，可通过 Twitter 接口调用 Grok，并获得实时 Twitter 数据增强的回复。
- **类型定义与工具支持**：提供完善的 TypeScript 类型，便于在脚手架或 Agent 相关场景中进行拓展。

## 架构要点

- **Scraper 核心类**：所有功能均围绕 `Scraper` 类展开，内部按照认证、HTTP 传输、推文管理、搜索、私信等模块进行解耦，便于维护与扩展。
- **平台抽象与安全机制**：通过可插拔的 `Platform` 抽象来处理用户代理、指纹和加密监听等细节，从而仿真真实客户端行为。
- **服务化设计**：身份认证、时间线、关系网络、Spaces 等均以服务的形式存在，相互独立又可协同工作。
- **可编配的运行环境**：既可作为独立的 Node.js 库使用，也可在浏览器或无服务器函数中运行，满足多种部署需求。

## 快速上手

```bash
npm install agent-twitter-client
```

配置所需的环境变量，用于账号登录和可选的 Twitter API v2 功能（例如投票）：

```env
TWITTER_USERNAME=
TWITTER_PASSWORD=
TWITTER_EMAIL=
PROXY_URL=
TWITTER_API_KEY=
TWITTER_API_SECRET_KEY=
TWITTER_ACCESS_TOKEN=
TWITTER_ACCESS_TOKEN_SECRET=
```

示例：登录并读取推文、发送带投票的推文。

```ts
import { Scraper, getScraper } from 'agent-twitter-client';

// 首次构建 Scraper 时，可以选择自动登录并缓存 Cookies
const scraper = await getScraper({ authMethod: 'password' });

// 获取用户推文
const tweets = await scraper.getTweets('elonmusk', 10);

// 发送投票推文（依赖 Twitter API v2 凭据）
await scraper.sendTweetV2('你最期待哪项功能？', undefined, {
  poll: {
    options: [
      { label: 'AI 能力' },
      { label: '媒体上传' },
      { label: '数据抓取' },
      { label: '全部都要' },
    ],
    durationMinutes: 60,
  },
});
```

更多 API 示例与高级用法请参阅英文版 README。

## 典型使用场景

- **舆情/趋势监测**：构建数据管道，实时抓取时间线、搜索结果或热门话题。
- **自动化运营或 Bot**：编排自动发推、回复、点赞的机器人流程。
- **数据分析与归档**：结合媒体上传与 Spaces 支持，实现媒体归档或语料收集。
- **智能体集成**：与 LLM 或 Agent 框架结合，利用 Grok 集成提供的实时 Twitter 数据增强对话体验。

## 注意事项

- 本库调用的是 Twitter 未公开的接口，请在遵守 Twitter 服务条款及所在地区法律法规的前提下使用。
- 频繁或异常的请求可能触发风控，请合理配置代理、请求节奏与身份验证策略。
- 发送推文及投票等写操作需要 Twitter API v2 凭据；若仅进行只读操作，可使用访客模式或 Cookies。
- 在生产环境中建议安全地存储并加密处理账号凭据与 Cookie 信息。
