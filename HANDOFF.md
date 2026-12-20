# 新雅團契舞台排練項目 — 空白模板交接摘要

本資料夾為**空白舞台劇本模板**，供新團契從零開始填寫劇本並透過 Google Docs 同步產出全套排練與演出資源：

## 核心路徑與連結
- **本地目錄**：`/Users/yuechengzhang/Projects/creativity/fellowship-stage-template`
- **空白劇本模板**：`/Users/yuechengzhang/Projects/creativity/fellowship-stage-template/劇本模板.md`
- **Google Docs 主模板連結**：https://docs.google.com/document/d/1gL48zwcRMpiwnn4CgjZJkuJ8AtxOSYbZg58dGiPR3xU/edit
  - `doc_id`: `1gL48zwcRMpiwnn4CgjZJkuJ8AtxOSYbZg58dGiPR3xU`

## 相關全局技能
- `gdrive-stage-publisher`（`/Users/yuechengzhang/.gemini/config/skills/gdrive-stage-publisher/SKILL.md`）
- `stage-rehearsal-builder`（`/Users/yuechengzhang/.gemini/config/skills/stage-rehearsal-builder/SKILL.md`）

## 下一步工作流程
1. 請新雅團契同工在 Google Doc 主模板中填寫劇名、角色、舞台／話筒限制與各場台詞。
2. 填寫完成後，於本對話告知「已填好劇本，請開始製作」，或於 Google Doc 留下批註 `#更新`，即可自動拉取劇本並生成配音、2D 走位預覽影片、互動排練網頁、Word/PDF/PPTX 與 GitHub Pages 線上連結。
3. **單一入口設計**：生成 `play_manifest.json` 與 GitHub Pages（`index.html`）時，務必在 `downloads` 陣列中加入主 Google Doc 連結卡片（`https://docs.google.com/document/d/1gL48zwcRMpiwnn4CgjZJkuJ8AtxOSYbZg58dGiPR3xU/edit`），讓有權限的同工可直接透過同一個 `github.io` 網址進入排練、下載檔案並跳轉編輯主文檔（無編輯權限的訪客點擊時亦會受 Google Drive 原生權限控管保護）。
