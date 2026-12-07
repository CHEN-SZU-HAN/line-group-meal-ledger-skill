# line-group-meal-ledger-skill

一份給 AI agent（例如 Grok Bot）使用的 skill 範本：依常見公司訂餐流程，在 LINE 群組做午餐／飲料收單統計，並把餐費與儲值記進 Google 試算表的公積金（餐費預付金）帳本；也可私訊 owner 餘額，以及在週五做對帳。

本 repo 只放流程說明與格式範本，不含可執行的中繼站程式碼。

## 適用對象

- 要在公司 LINE 群組自動收單、記帳的人
- 要依這套流程重建、或維護既有 agent 的開發者與 agent

## 檔案說明

- [`skills/line-group-meal-ledger/SKILL.md`](skills/line-group-meal-ledger/SKILL.md)：主文件，說明架構、身分判斷、收單與入帳規則、輸出格式、對帳、token 處理與安全規則。
- [`skills/line-group-meal-ledger/references/`](skills/line-group-meal-ledger/references/)：範本與資料結構。
  - [`config.example.json`](skills/line-group-meal-ledger/references/config.example.json)：設定檔欄位範例（皆為 `<placeholder>` 或虛構名單）。
  - [`relay-payload.example.json`](skills/line-group-meal-ledger/references/relay-payload.example.json)：中繼站轉送給 agent 的 payload 範例。
  - [`orders.example.json`](skills/line-group-meal-ledger/references/orders.example.json)：當日點餐結果檔範例。
  - [`sheet-schema.md`](skills/line-group-meal-ledger/references/sheet-schema.md)：Google 試算表「名單／流水帳／餘額」分頁結構與公式。
  - [`lunch-template.md`](skills/line-group-meal-ledger/references/lunch-template.md)：午餐收單統計群組訊息範本。
  - [`drink-template.md`](skills/line-group-meal-ledger/references/drink-template.md)：飲料單群組訊息範本。
  - [`balance-dm-template.md`](skills/line-group-meal-ledger/references/balance-dm-template.md)：餘額私訊範本（只發給 owner）。
  - [`friday-reconciliation-template.md`](skills/line-group-meal-ledger/references/friday-reconciliation-template.md)：週五對帳私訊範本。

根目錄另有 [`LICENSE`](LICENSE)（MIT）。

## 如何套用

1. 把 `skills/line-group-meal-ledger/` 放到 agent 的 skills 目錄。
2. 依 `config.example.json` 建立本機的 `config.json`，把所有 `<placeholder>` 換成實際的 owner、群組、試算表與名單；不要把填好的 `config.json` 提交進本 repo。
3. 依 `SKILL.md` 第 17 節「重建清單」部署中繼站、Webhook、Google 試算表與 agent routine。
4. 在 agent 的 secret／環境變數中設定 `LINE_CHANNEL_ACCESS_TOKEN`（本 skill 只提到這一個環境變數名稱；值不可寫進檔案或本 repo，也不可印出）。

## 安全說明

本 repo 不含任何真實 token、群組／使用者 ID、試算表 ID、網址、真實姓名或餘額。所有設定值都是 `<placeholder>`，範例資料皆為虛構。

## 授權

本專案以 [MIT License](LICENSE) 授權。

## English summary

This is a documentation-only skill template for an AI agent (such as Grok Bot). It describes how to tally lunch and drink orders in a company LINE group and keep a shared meal-fund ledger in Google Sheets, including owner-only balance messages and a Friday reconciliation report. Copy the skill, fill in the placeholders in a local `config.json`, and set the `LINE_CHANNEL_ACCESS_TOKEN` secret; do not commit real tokens, IDs, or names. Example data in this repository is fictional. Licensed under MIT.
