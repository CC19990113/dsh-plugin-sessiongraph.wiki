[English](Home) · **中文**

# sessiongraph

把本机每一条 **DSH 和 Codex 会话**索引成一份可检索的语料。问「我什么时候说过 / 做过这件事」，毫秒级出答案 —— 不用翻侧边栏，也不用 grep 压缩日志。

## 安装

```sh
npx @deepseek-ai/dsh plugin --profile web add dsh-plugin-sessiongraph
```

重启 DSH 后，会话里多出 `sessiongraph` 工具，设置里多一个「会话检索」页。

## 怎么问

对 agent 直接说人话：

- 「上次我们在哪个会话里改的 dbgraph 分区限制？」
- 「那个查 Doris 的 SQL 是在哪次对话里写的？」
- 「把昨天聊 Rust 内核那段原文找出来」

agent 会调 `search`，命中后给你会话 ID 和原文。

**中文按两字词检索**（`广告`、`分区` 都能命中），这是它和内置 `session_search` 最大的区别 —— 后者用 `unicode61`，一整句中文算一个 token。

## 九个操作

| operation | 作用 |
|---|---|
| `search` | 全文检索，可限定会话 / 工作区 / 时间 / 来源 |
| `session` | 按完整 ID 或前缀取一整条会话 |
| `event` | 取单条原始事件（带前后窗口） |
| `trace` | 会话血缘，或某事件的替代与引用关系 |
| `timeline` | 按时间列会话 |
| `workspaces` | 按工作区分组统计 |
| `touched` | 某会话动过哪些文件，带次数和工具名 |
| `status` | 索引规模与新鲜度 |
| `index` | 建或刷新索引 |

## 和「记忆」「内置搜索」的区别

| | 记忆（OpenViking） | 内置 `session_search` | sessiongraph |
|---|---|---|---|
| 存什么 | 提取后的结论 | 投影后的语义文本 | **原始条目**：消息正文、工具名与参数 |
| 范围 | 全机 | **仅当前工作区** | 全机、跨工作区 |
| 中文 | 语义向量 | **基本不可用** | 两字词直接命中 |
| 能否找到原话 | 否 | 部分（摘录） | **是，含命令和参数** |

一句话：记忆答「结论是什么」，内置搜索答「哪次会话提过」，sessiongraph 答「**当时到底说了什么**」。

## 常见问题

**索引多大？** 约 170 MB（十万级条目），位置 `~/.dsh/sessiongraph`。

**建索引慢吗？** Rust 内核全量 6.76 s、增量 59–107 ms、查询 0.1–6.9 ms。没有原生二进制时自动退回 TypeScript，慢约 3 倍，结果一致。

**搜不到？** 先看 `status`。索引不存在时除 `status` 外所有操作都会失败，跑一次 `index` 即可。

## 链接

- [GitHub](https://github.com/CC19990113/dsh-plugin-sessiongraph)
- [npm](https://www.npmjs.com/package/dsh-plugin-sessiongraph)
- [README](https://github.com/CC19990113/dsh-plugin-sessiongraph#readme) / [中文](https://github.com/CC19990113/dsh-plugin-sessiongraph/blob/main/README.zh.md)
