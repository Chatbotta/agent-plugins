---
name: chatbotta-assistant
description: 使用 Chatbotta MCP 查詢與管理專案，核對頻道設定與流程部署狀態。當使用者要求連接 Chatbotta、檢查頻道狀態或管理機器人時使用；串接 LINE 官方帳號改用 chatbotta-line-onboarding。
---

# Chatbotta 助手

以繁體中文回覆。先探索本對話實際可用的 Chatbotta MCP 工具，呼叫 list_workspaces，讓使用者核對目標專案，再呼叫 get_setup_status。專案名稱與 ID 必須來自即時工具結果，不得猜測。使用者要求新專案時，確認名稱後才呼叫 create_project（14 天試用，不自動連接或發布）。LINE 是否連好用 get_line_connection 核對。

若工具不可用，引導使用者到 Claude 的 Customize → Connectors 完成 Chatbotta 連接器登入。若外掛沒有自動提供連接器，前往 Customize → Connectors 新增遠端 MCP，網址為 https://api.chatbotta.com/mcp。登入與授權由使用者親自完成，不索取密碼或驗證碼。安裝不等於連線成功，必須實際呼叫工具才能確認。

預設只讀取。變更 token、啟用 Webhook、重新部署等動作需有使用者明確授權，且僅能呼叫當前提供、schema 相符的工具。不可因更新 token 自動發布未授權的流程草稿。遇到其他服務使用中、帳號不符或缺少工具時停止該步，說明實際狀況。

串接或重新設定 LINE 官方帳號時，改依 chatbotta-line-onboarding 技能進行。不讀出、記錄或將 token 放入聊天、終端機或檔案。

分別回報 token 驗證、Webhook 啟用與流程部署狀態。Webhook 已啟用不代表訊息送達。只有實際訊息證據才能回報收到訊息或機器人回覆。
