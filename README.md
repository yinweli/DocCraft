# DocCraft

**DocCraft** 是可供 Claude Code 與 Codex 使用的精簡技術文件撰寫 Skill，強調讓讀者（人或 AI 代理）讀得懂、照著做，並讓文件容易維護。

## 核心能力

- 將複雜規則拆成易讀的段落、條列、步驟與必要的表格。
- 撰寫或改善 README、技術說明、操作手冊、設計文件、研究文件，以及 `CLAUDE.md`、`AGENTS.md` 等給 AI 代理讀的規則文件。
- 依讀者分開撰寫，例如業主與開發者、會員與實作者。
- 每項規則只由一份文件負責；README、畫面文件與索引只寫自己補充的內容，並連回負責文件。
- 現行文件只寫現況，不留進度與變更紀錄；報告等快照文件不回頭修改。
- 文件描述的指令、設定與程式行為，到定義它的檔案或程式確認。
- 改名、搬移或刪除文件、章節、術語與路徑時，更新所有引用。
- 保留原有需求與規格意義；規格之間的矛盾提出來，不自行定案。

專案規範優先於 DocCraft 的預設。DocCraft 不強制使用 `Design/`、Obsidian 或特定 lint 工具；這類細節依專案既有規範。

## Repository 結構

```text
DocCraft/
├── README.md
├── CHANGELOG.md
└── skills/
    └── doc-craft/
        ├── SKILL.md                 主要規則
        ├── agents/
        │   └── openai.yaml          Codex 介面的顯示名稱、簡短說明與預設提示
        └── references/
            ├── agent-facing.md      給 AI 代理讀的文件，需要時才載入
            └── research.md          研究與參考資料，需要時才載入
```

## 安裝

將 `skills/doc-craft/` **整個資料夾**複製到對應工具的 Skill 目錄：

| 工具 | 個人 Skill 目錄 | 專案 Skill 目錄 |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.agents/skills/` | `.agents/skills/` |

安裝後的檔案路徑例如 `~/.claude/skills/doc-craft/SKILL.md`。工具版本可能影響重新載入方式，請以實際環境為準。

## 使用範例

- 「幫我把 README 改成新開發者容易上手的版本。」
- 「整理這份 API 操作說明，保留所有必要條件，但讓段落更容易理解。」
- 「把這段複雜流程改寫成清楚的操作步驟。」
- 「整理這份審查者說明，讓背景執行的 AI 照著做不會出錯。」

## 與其他 Skill 的分工

- **GameCraft：** 提供遊戲設計原則，用來提出與審查玩法、系統設計。
- **SpecKeeper：** 建立與維護設計規格，管理定案狀態、權威來源與待決事項。
- **DocCraft：** 撰寫與改寫給人或 AI 代理讀的文件。
- **CodeCraft：** 依確認的規格實作程式，並執行相關驗證。
- **GameVerify：** 以情境試算與對照測試驗證遊戲規則與實作，回報反例與規則缺口。
- **RepoFlow：** 負責 Git 工作樹、Commit、分支、PR 與合併程序。

每個 Skill 都可以獨立安裝，不強制依賴其他 Skill。專案有更明確的規範時，以專案規範為準。

## 維護

- 版本紀錄見 [CHANGELOG.md](CHANGELOG.md)。
- 每個 PR 直接在 CHANGELOG 寫入新版號，不使用 Unreleased。

- 以精簡的 `SKILL.md` 為核心；只在特定文件類型才用得到的規則放在 `references/`，由 `SKILL.md` 指示何時讀取。
- 不預設任何特定程式語言、Markdown lint 指令或專案目錄。
- 先在 Claude Code 與 Codex 中測試觸發、文字改寫、格式與引用更新，再考慮發布穩定版本。
- 初版未包含 `LICENSE`；公開授權方式由 Repository 擁有人決定。
