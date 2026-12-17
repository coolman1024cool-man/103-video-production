# ANTIGRAVITY.md — 103影音製作

## 專案基本資訊
- **專案名稱**：103影音製作
- **專案用途**：影音剪輯素材與腳本管理、自動化製作工具
- **本機資料夾**：`d:\01邱正彥1130801-\103影音製作`
- **GitHub 儲存庫**：公開 (Public)
- **部署狀態**：暫時僅於本機使用

## 專案工作規範
1. **語言與文件**：所有文件、腳本註解與專案筆記統一使用**繁體中文（臺灣習慣用語）**。
2. **版本控制安全（Public Repo 嚴格守則）**：
   - 嚴禁將 API Key、Token、帳密、個人隱私或學生/人員真實個資提交至 Git。
   - 嚴禁將大型原始影音素材檔（如 `.mp4`、`.mov`、`.wav`、`.psd`、`.prproj` 等）納入 Git 版控，應透過 `.gitignore` 排除並於本機或雲端硬碟獨立管理。
   - 提交前務必檢查 `git status` 與 `git diff`，只 `stage` 本次相關檔案，不使用 `git add .`。
3. **開工與收工流程**：
   - **開工**：讀取 `ANTIGRAVITY.md`、`NOTES.md`，檢查 `git status` 與近期 commit，確認目前進度。
   - **收工**：檢查敏感資料 → 更新 `NOTES.md` → 檢查 `git status` / `git diff` → 選擇性 stage → commit 並 push 至 GitHub。
