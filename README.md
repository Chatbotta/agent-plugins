# Chatbotta 外掛（已停止維護）

這個外掛已不再需要，此儲存庫僅保留供參考。請直接在 AI 助手中加入 Chatbotta MCP：

```
https://api.chatbotta.com/mcp
```

- **Claude**：Customize → Connectors → Add custom connector，貼上上方網址。
- **Claude Code**：`claude mcp add --transport http chatbotta https://api.chatbotta.com/mcp`
- **Codex**：`codex mcp add chatbotta --url https://api.chatbotta.com/mcp`，再執行 `codex mcp login chatbotta`。
- **ChatGPT**：開啟 Developer mode，新增 app 並填入上方網址，驗證方式選 OAuth。

串接 LINE 官方帳號的步驟已改由 MCP 工具 `get_line_setup_guide` 提供，所有 AI 助手都能使用。

已安裝這個外掛的話，可以移除外掛，改用上方的連接方式。

完整說明：<https://chatbotta.com/docs/ai-assistants/>

---

**This plugin is no longer maintained.** Add the Chatbotta MCP server directly instead: `https://api.chatbotta.com/mcp`. Setup for Claude, Claude Code, Codex and ChatGPT: <https://chatbotta.com/en/docs/ai-assistants/>.
