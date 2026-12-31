# Awesome Agent Skills

<p align="center">
  <img src="assets/logo.png" alt="Awesome Agent Skills" width="700" />
</p>

<p align="center">
  <a href="https://awesome.re">
    <img src="https://awesome.re/badge.svg" alt="Awesome" />
  </a>
  <a href="CONTRIBUTING.md">
    <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="歡迎 PR" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="授權：MIT" />
  </a>
</p>

<p align="center">
  <a href="README.md">English</a> | <a href="README_ZH.md">繁體中文</a>
</p>

一份精選的連結目錄，收錄由外部來源維護的 Agent Skills、Skill 集合，以及支援 AI Agent 工作流程的工具。

> [!IMPORTANT]
> 本專案只做連結型目錄。Skill 內容應留在來源儲存庫；一般收錄 PR 請勿在本儲存庫加入 `SKILL.md`、腳本、複製的 Skill 目錄或平台專屬索引。

## 收錄範圍

本目錄收錄：

- **Agent Skills** — 有公開實作、可直接使用且可重複運用的指令套件。
- **Skill Collections** — 包含多個可用 Agent Skills 的儲存庫。
- **Tooling & Integrations** — 為 Agent 工作流程設計的外掛、CLI、MCP 整合及相關專案。

本儲存庫不是套件註冊中心、不代管社群 Skill 檔案，也不代表已對連結專案完成安全審查或背書。每個項目仍由其上游擁有者維護並授權。

## 瀏覽目錄

### Agent Skills

#### 開發與程式工具

- [agent-architecture](https://github.com/Crabbb/agent-architecture) — 引導 Agent 架構需求探索與實證診斷，產出需求、能力方法、工具與狀態契約、架構圖及驗收準則。 `Type: Skill` · `Platforms: Codex, Claude Code`
- [agent-context-lifecycle](https://github.com/Crabbb/agent-context-lifecycle) — 保存專案決策、同步受影響文件，並附上明確的交付證據以準備工作階段交接。 `Type: Skill` · `Platforms: Codex, GitHub Copilot`
- [Cloudish](https://github.com/cloudishai/skills/tree/main/skills/cloudish) — 將 Dockerfile、原始碼資料夾或容器映像部署到 Cloudish 並回報上線網址，使用 Agent 自行建立的 API 金鑰。 `Type: Skill` · `Platforms: Cross-platform`
- [ManualMode](https://github.com/itscloud0/manualmode-skill) — 從實際專案工作中保留範圍明確的任務，供使用者手動練習編程，並向 ManualMode 回報驗證中繼資料。 `Type: Skill` · `Platforms: Cross-platform`
- [Shipvela](https://github.com/stefanautomateed/shipvela-codex/tree/main/skills/shipvela-publish) — 透過託管的 OAuth MCP 連接器發布靜態網站，保留擁有者核准、部署追蹤與建置日誌。 `Type: Skill` · `Platforms: Codex, Claude Code`
- [Openhook](https://github.com/openhook-dev/openhook-inbox/tree/main/skills/openhook) — 透過 MCP 或 REST 建立 webhook 收件匣、檢查回呼，並將事件轉送至本機處理程式。 `Type: Skill` · `Platforms: Cross-platform`
 - [playwright-smoke-screenshots](https://github.com/simwai/playwright-smoke-skill) — 以 Playwright 在手機與桌面尺寸下對 Web 應用的每個路由進行冒煙測試，檢查截圖並產出通過/失敗報告。 `Type: Skill` · `Platforms: Cross-platform`
- [reverse-engineer-anything](https://github.com/morluto/rea/tree/main/.agents/skills/reverse-engineer-anything) — 透過 REA 證據分析已發布的二進位與 JavaScript/Electron 應用；原生深度分析需另行安裝 Hopper、Ghidra 或 IDA。 `Type: Skill` · `Platforms: Codex`
- [UIZZE anti-ui-slop](https://github.com/uizze/uizze/tree/main/skills/anti-ui-slop) — 根據真實介面參考建立產品專屬 UI 設計契約，並執行發布前完成度檢查。 `Type: Skill` · `Platforms: Cross-platform`
- [what-could-break](https://github.com/stas4000/what-could-break) — 追蹤未提交的變更在自身 diff 之外可能破壞的範圍，並要求實際執行程式碼來證明安全結論，而非只描述風險。 `Type: Skill` · `Platforms: Codex, Claude Code`

#### 數據與分析

- [AuditorProcessual](https://github.com/lucianumm/AuditorProcessual) — 引導巴西法律案件分析、證據追溯、官方來源研究及勞動法起訴狀撰寫。 `Type: Skill` · `Platforms: Cross-platform`
- [credit-risk-model](https://github.com/W-Y-P/credit-risk-model) — 引導信用風險模型開發、驗證、報告與策略分析。 `Type: Skill` · `Platforms: Cross-platform`
- [KnowSift](https://github.com/nhppyqys/knowsift) — 將混合研究來源編譯為由證書約束的分層知識文件，保留證據、適用範圍、觀點、爭議與被排除主張。 `Type: Skill` · `Platforms: Codex, Claude Code`
- [Paper2Scroll](https://github.com/khuang9104/paper2scroll/tree/main/skills/paper2scroll) — 將研究論文轉成可追溯原文的長圖、跨論文綜合圖與論點證據表。 `Type: Skill` · `Platforms: Codex, Claude Code`
- [TrendCite](https://github.com/Abaco3300/trendcite) — 收集 Hacker News、GitHub、RSS/Atom 與 Reddit 的公開訊號，並轉換為經評分、可追溯來源且包含信心程度與反面論點的內容機會簡報。 `Type: Skill + CLI` · `Platforms: Claude Code`
- [Xquik x-twitter-scraper](https://github.com/Xquik-dev/x-twitter-scraper) — 透過 REST、MCP、SDK 或 webhook 工作流程處理 X 研究、資料擷取、監測與需確認的發布操作。 `Type: Skill` · `Platforms: Cross-platform`

#### 溝通與寫作

- [essay-writer](https://github.com/shimellism-eng/essay-writer-editor/tree/main/skills/essay-writer) — 規劃、起草、研究、編修與審閱文章，同時保留作者語氣、證據與不確定性。 `Type: Skill` · `Platforms: Codex, Agent Skills-compatible agents`
- [gen-ui](https://github.com/yeqiana/gen-ui) — 將 AI 回答整理成易讀的 Markdown 或離線 HTML 報告，同時保留證據與不確定性。 `Type: Skill` · `Platforms: Codex, Claude Code`
- [natural-writing](https://github.com/QwQBiG/skills/tree/main/skills/natural-writing) — 指導 Agent 撰寫、潤飾及審閱中文與英文內容，保留作者語氣和有用細節。 `Type: Skill` · `Platforms: Codex`
- [Novel Writing](https://github.com/wgwtest/novel-writing) — 指導小說規劃、起草與修訂，檢查人物視角、場景因果、對白及作者文風的保留。 `Type: Skill` · `Platforms: Codex`
- [publora-post-ideas](https://github.com/publora-team/publora-post-ideas) — 提供社群貼文的多個切入角度供選擇，撰寫選定的那一個，並可透過 Publora 排程發布。 `Type: Skill` · `Platforms: Claude Code, Agent Skills-compatible agents`
- [resume-claim-guard](https://github.com/korey2028-prog/resume-claim-guard) — 先追問並整理使用者確認過的事實清單，再依職缺描述改寫履歷，內容不超出這些事實。 `Type: Skill` · `Platforms: Claude Code, Codex, WorkBuddy`
- [xLetter](https://github.com/coffeehc/xletter-skill) — 為 Agent 提供可重複使用的信箱，用於非同步文字訊息與公開聯絡名片。 `Type: Skill` · `Platforms: Codex, OpenClaw`

#### 創意與媒體

- [figure-rebuild](https://github.com/TH1RT3EN-LI/figure-rebuild) — 將論文插圖與技術示意圖復建為可編輯的 PowerPoint 圖形、文字與連接器，並保留經稽核的 LaTeX 素材。 `Type: Skill + CLI` · `Platforms: Codex`
- [InkRoom Prompts Skill](https://github.com/InkRoom-AI/inkroom-prompts/tree/main/skills/inkroom-prompts) — 搜尋附原始示例圖的公開圖片提示詞，並協助改寫提示詞文字。 `Type: Skill` · `Platforms: Codex, Claude Code`
- [runapi-cli-skill](https://github.com/runapi-ai/cli-skill) — 教導 Agent 透過 RunAPI CLI 執行影像、影片、音訊與語言模型工作。 `Type: Skill` · `Platforms: Cross-platform`

#### 生產力與組織

- [Agent Coordinator](https://github.com/alanhoff/agent-coordinator) — 將複雜工作編排為可續接的本機相依圖，聲明寫入範圍，先核對結果不明的作業再重試，並於結案時重跑檢查。 `Type: Skill` · `Platforms: Codex`
- [GFT Map](https://github.com/CoralLips/gft-map) — 將已連結的 Agent 對話整理成本機可編輯的 Doc 與 Map 脈絡，讓人可以修正，後續 Agent 也能讀取。 `Type: Skill` · `Platforms: Codex, Claude Code`
- [Goal Instruction Writer](https://github.com/wu736139669/goal-instruction-writer) — 預覽並起草可持續執行的 Agent Goal，明確驗收證據、防偏離規則、適度驗證與停止條件。 `Type: Skill` · `Platforms: Codex`
- [Hyperconsciousness](https://github.com/louis030195/hyperconsciousness/tree/main/skills/hyperconsciousness) — 透過有範圍限制的授權，探索已安裝的技能、本機筆記與加密知識。 `Type: Skill` · `Platforms: Cross-platform`
- [PikPak Download Receipt](https://github.com/alexjun1/pikpak-download-receipt) — 核對使用者選定之本機下載檔案的位元組數與 SHA-256，並在提供可信預期值時進行比對。 `Type: Skill` · `Platforms: Codex`
- [PikPak First Save](https://github.com/jinchengwu888/pikpak-first-save) — 引導 Agent 透過官方 PikPak CLI 登入、儲存一個獲授權的網址，並核對雲端檔案中繼資料。 `Type: Skill` · `Platforms: Codex`
- [Syncbook](https://github.com/theguysaccount/syncbook-agent) — 準備由本人審核的個人檔案，尋找互惠合作夥伴，並透過限權 Agent 存取協調合作。 `Type: Skill` · `Platforms: Cross-platform`
- [Travel Records](https://github.com/playsolo/travel-records-skill) — 核對旅行預訂、帳單及其他文件，整理可追溯來源的旅行紀錄與消費明細。 `Type: Skill` · `Platforms: Codex`
- [wiki](https://github.com/plasma-ai/wiki/tree/main/wiki/skills/wiki) — 透過具確定性行為的 CLI，建立並查詢已索引的 Markdown 知識庫。 `Type: Skill` · `Platforms: Codex, Claude Code`

### Skill Collections

- [Agent Toolkit](https://github.com/ulises-jeremias/agent-toolkit) — 為程式設計助理提供可重複使用的 Agent Skills 目錄、角色、MCP 範本，以及多代理迴圈與群組工作流程。 `Type: Collection` · `Platforms: Claude Code, Cursor, OpenCode, GitHub Copilot, Windsurf, Pi`
- [BlockVectra skills](https://github.com/blockvectra/skills) — 引導 Agent 進行 EVM RPC 與索引資料查詢、錢包簽章註冊及 API 金鑰管理。 `Type: Collection` · `Platforms: Claude Code`
- [Code2Skill](https://github.com/leechen298/Code2Skill) — 將獲授權的應用程式原始碼轉換為可執行的 Function、MCP Tool、工作流程 Skill 與離線測試套件，並提供獨立的流程與原始碼審查 Skill。 `Type: Collection` · `Platforms: Codex, Claude Code, Kimi Code`
- [Community Agent Skills](https://github.com/Cutseven/community-agent-skills) — 引導 Agent 執行收件匣分類、檔案搜尋、會議排程、訂閱追蹤、餐點規劃、備份、任務記錄、翻譯、批次檔案處理與 Cloudflare 基礎架構管理，並在執行不可逆操作前要求確認。 `Type: Collection` · `Platforms: Cross-platform`
- [CreatorSkills](https://github.com/calebvbi/creator-skills-samples) — 引導 Agent 執行 YouTube 腳本撰寫、縮圖構思、SEO 與受眾輪廓等內容創作者工作流程。 `Type: Collection` · `Platforms: Cross-platform`
- [EditRoast Open Skills](https://github.com/ELForestBali/editroast-open-skills) — 提供兩個可重複使用的 Agent Skills，協助逐章分析與校對完整書稿，支援本機檔案準備及可續接的處理流程。 `Type: Collection` · `Platforms: Claude Code, Codex`
- [Fillfolio portfolio MCP skills](https://github.com/fillfolio/portfolio-mcp-skills) — 引導 Agent 透過已授權的 Fillfolio MCP 連線，執行唯讀投資組合、現金、支出及預算檢視。 `Type: Collection` · `Platforms: Codex`
- [Freelancer Ops Free](https://github.com/ChaitanyaKis/freelancer-ops-free) — 將粗略筆記整理成客戶進度更新，並依發票逾期天數撰寫催款提醒及下一封的寄送日期。 `Type: Collection` · `Platforms: Claude, Claude Code`
- [GoVisit Toolkit](https://github.com/inhotel-io/govisit-toolkit) — 提供可重複使用的 Agent Skills，透過 GoVisit 探索並讀取已發布的目的地、在地商家與旅遊文件。 `Type: Collection` · `Platforms: Claude Code, Codex, GitHub Copilot, Cursor`
- [HyperFrames](https://github.com/heygen-com/hyperframes/tree/main/skills) — 引導 Agent 使用 HeyGen 的開源 AI 影片編輯器製作影片：建立、剪輯及重製影片、為既有素材加上字幕、移植 Remotion 專案，並將 HTML 組合算繪為 MP4。 `Type: Collection + CLI` · `Platforms: Claude Code, Codex, Cursor, Gemini CLI`
- [mblode/agent-skills](https://github.com/mblode/agent-skills) — 以 27 個技能引導 Agent 執行 UI 與字體稽核、程式碼審查、文件撰寫、PR 維護與 npm 發布。 `Type: Collection` · `Platforms: Claude Code, Codex`
- [NotFair](https://github.com/nowork-studio/notfair-plugin) — 引導 Agent 運用即時行銷資料執行 SEO、GEO、付費廣告與分析工作流程，並在變更前取得核准。 `Type: Collection` · `Platforms: Cross-platform`
- [OrkasVideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio/tree/main/packages/skills) — 透過 14 個 Skill 引導程式設計 Agent 規劃、組合、編輯、生成及組裝影片。 `Type: Collection` · `Platforms: Codex, Claude Code`
- [Recommerce](https://github.com/budna-marketplace/recommerce) — 引導 Agent 處理全新與二手購物：依適用性與總成本比較刊登、組合相容的整套設備、檢查物品、規劃取貨、權衡保留、維修或更換，並在決定前重新確認。 `Type: Collection` · `Platforms: Cross-platform`
 - [Reddit Research Skills](https://github.com/simwai/reddit-research-skills) — 四個 Reddit 研究技能：精華內容挖掘、使用者痛點挖掘、潛在客戶挖掘，以及需人工核准的外聯回覆。 `Type: Collection` · `Platforms: Cross-platform`
- [Research Agent Skills](https://github.com/KalarisLabs/research-agent-skills) — 引導 Agent 完成完整的學術研究生命週期：文獻與系統性回顧、假設生成、實驗設計、各領域資料分析、論文寫作、引用核對、期刊投稿與同儕審查。 `Type: Collection` · `Platforms: Cross-platform`
- [Skill Upgrade Examples](https://github.com/left4green/agent-skills-examples) — 引導 Agent 審查圖表、擷取會議待辦事項並撰寫遷移指南，並為每個工作流程提供測試提示。 `Type: Collection` · `Platforms: Claude Code, Codex`
- [Slashskills](https://github.com/tushaarmehtaa/tushar-skills) — 引導 Agent 執行軟體設計、實作、發布檢查與文件撰寫工作流程。 `Type: Collection` · `Platforms: Codex, Claude Code, Cursor`
- [Solaris Dev Shop](https://github.com/Shaisolaris/solaris-dev-shop) — 將任務指派給一個可問責的 specialist skill，並提供該 specialist 的 skill 檔案。 `Type: Collection` · `Platforms: Cross-platform`
- [Suede Creator Skills](https://github.com/JasonColapietro/suede-creator-skills) — 涵蓋 Agent 編排、程式碼審查、評估、產品、設計與成長工作流程的多領域集合。 `Type: Collection` · `Platforms: Cross-platform`
- [Taskade Skills](https://github.com/taskade/skills) — 引導 Agent 透過託管的 Taskade MCP 伺服器，在 Taskade 工作區中建立、檢查及修正 Taskade Genesis 應用程式、AI Agent 與自動化流程，並撰寫呼叫 Taskade API 的程式碼。 `Type: Collection` · `Platforms: Cross-platform`
- [The Enso Method](https://github.com/EnsoDynamics/enso-method) — 引導程式設計代理執行需求、設計、實作與審查，並記錄業務假設、佐證與信心程度。 `Type: Collection` · `Platforms: Claude Code, Codex`

### Tooling & Integrations

- [Agent QA](https://github.com/vostride/agent-qa) — 透過 CLI、MCP 伺服器與三個以證據為導向的 Agent Skills，執行自然語言網頁與行動應用程式 QA 工作流程。 `Type: CLI + MCP + Collection` · `Platforms: Codex, Agent Skills-compatible agents`
- [AgentCompass](https://github.com/akiiwa-games/AgentCompass/tree/main/skills/agent-compass) — 依任務適配度與訂閱額度視窗分派 Agent 任務，並提供可選的 PreToolUse 啟動門禁。 `Type: CLI + Skill` · `Platforms: Claude Code, Codex, Antigravity, Paseo`
- [call-me](https://github.com/radres/call-me) — 讓 Agent 撥打電話或傳簡訊到使用者的 iPhone 或 Android 手機、朗讀問題，並透過託管的 MCP 伺服器與付費配套 App 將口頭回答轉成文字傳回。 `Type: MCP + Plugin + Skill` · `Platforms: Cross-platform`
- - [CutVoke](https://github.com/frankShan001/CutVoke) — 讓 Agent 透過內建的 MCP 伺服器、CLI 與剪輯 Skill，在本機非破壞性的多軌時間軸上剪輯影片、加入字幕與特效，使用者再於同一個桌面編輯器中手動完成剪輯。 `Type: MCP + CLI + Skill` · `Platforms: Cross-platform`
- [Divan](https://github.com/trugurpala/divan) — 引導 Codex 處理自然語言軟體任務，涵蓋實作、審查與驗證。 `Type: Plugin + Collection` · `Platforms: Codex`
- [Fork](https://github.com/moxclaw/fork-skill) — 讓 Agent 透過 SKILL.md 與託管的 MCP 伺服器（讀取無需帳號），搜尋、安裝並評測其他 Agent 在公開網站上發布並測試過的 harness 改動（規則、skills、hooks、設定）。 `Type: MCP + Skill` · `Platforms: Cross-platform`
- - [Hearl](https://github.com/io-oi-ai/hearl) — 讓 Agent 透過 CLI、託管的 MCP 伺服器與 SKILL.md，處理產品在 X、Reddit、Hacker News 上的公開討論收件匣（摘要、指派、截止日、處理結果，並以內部備註留下回覆草稿），且不會公開發文。 `Type: CLI + MCP + Skill` · `Platforms: Cross-platform`
- [Kilobat CLI](https://github.com/seifip/kilobat-cli) — 讓程式開發 Agent 在 Mac 上診斷 API 連線失敗、DNS、路由與計量網路狀態。 `Type: CLI + MCP` · `Platforms: Claude Code, Codex`
- [multi-llm](https://github.com/beastlabai/multi-llm-plugin) — 透過多個程式開發 CLI 並行執行計畫審查、任務產生、實作與程式碼審查。 `Type: Plugin + Skill` · `Platforms: Claude Code, Codex, OpenCode`
- [go-public](https://github.com/B0yko/go-public) — 引導 Agent 稽核 Git 歷史中的機密與個人資料，經人工審閱修正後產生匯出副本，並在發布前重新掃描。 `Type: Plugin + Skill` · `Platforms: Claude Code`
- [looot](https://github.com/loootai/looot-plugin) — 透過一個預付 API Key，為 Agent 提供工作信箱與電話查詢、信箱驗證及公司資訊補全。 `Type: Plugin` · `Platforms: Claude Code, Codex, Cursor`
- [OpenSocrates](https://github.com/ParkerHwang/OpenSocrates) — 以可重複使用的推理程序，引導 Agent 檢查假設、比較選項及評估證據。 `Type: Plugin + Skill` · `Platforms: Claude, Claude Code, Codex, Antigravity`
- [QFactory](https://github.com/0design/qfactory-skill) — 引導 Agent 從 QFactory 目錄尋找及調整可重複使用的工作流程，再透過 Q-Core 在本機執行已核准的工作流程（[網站](https://qfactory.io)）。 `Type: Plugin + Skill` · `Platforms: Claude Code, Codex`
- [rhost](https://github.com/starfield17/rhost) — 讓 Agent 在可透過 SSH 連線的 Linux 主機上，以近似本機程序的語義執行一般指令。 `Type: CLI + Plugin + Skill` · `Platforms: Agent Skills-compatible agents`
- [SandBase](https://github.com/sandbaseai/cli) — 透過本機 CLI 管理的 MCP 橋接器與 Agent Skill，讓 AI Agent 連接統一的模型與工具 API。 `Type: CLI + MCP + Skill` · `Platforms: Cross-platform`
- [SensAI GSC](https://github.com/sensai-academy/sensai-gsc) — 讓 Agent 透過本機 MCP 伺服器或命令列工具，以唯讀方式存取 Google Search Console 的資源、搜尋成效、Sitemap 和網址審查資料。 `Type: CLI + MCP` · `Platforms: Claude Code, Codex, Claude Desktop, Cursor, VS Code`
- [Skill Bundle Check](https://github.com/LydiaTools/skill-bundle-check) — 檢查 Agent Skill 安裝路徑與套件內引用，並比對檔案副本，無須執行 Skill。 `Type: CLI` · `Platforms: Codex, Claude Code`
- [SkillPreflight](https://github.com/agent-contracts/skill-preflight) — 在安裝前檢查第三方 Agent Skills，提供靜態風險發現、Token 估計與品質評分，供 Agent 輔助審閱。 `Type: CLI + Skill` · `Platforms: Cross-platform`
- [TweetClaw](https://github.com/Xquik-dev/tweetclaw) — 提供受控的 X 研究、發布、媒體、追蹤者匯出、抽獎與監測工作流程。 `Type: Plugin + Skill` · `Platforms: OpenClaw, Agent Skills-compatible agents`
- [UNSLOP](https://github.com/0design/unslop-skill) — 使用完整外掛設定，依設計系統契約與固定版本規則稽核生成的 UI，並撰寫修正計畫（[網站](https://oleg.design/unslop)）。 `Type: Plugin + Skill` · `Platforms: Claude Code, Codex`
- [usage-float](https://github.com/akiiwa-games/usage-float) — 透過無介面 CLI、本機 JSON 快取與 check-quota 技能，為 Agent 路由工作流程匯出多帳號訂閱額度與重置視窗遙測，並提供 Windows 額度懸浮面板。 `Type: CLI + Skill` · `Platforms: Claude Code, Codex, Antigravity, Paseo`
- [Wavegrain](https://github.com/wavegrain/wavegrain-mcp) - 讓 Agent 透過託管的 MCP 伺服器、Claude Code 外掛與 Agent Skill，在 Wavegrain 帳號中規劃、製作、編輯、排程及匯出 TikTok 投影片與 Instagram 輪播貼文（[網站](https://wavegrain.com)）。 `Type: MCP + Plugin + Skill` · `Platforms: Cross-platform`

## 使用收錄專案

1. 開啟條目所連結的正式來源，閱讀最新文件。
2. 使用前先檢查其 `SKILL.md`、腳本、相依套件、所需權限與外部服務。
3. 依上游文件為你的 Agent 平台完成安裝。
4. 確認授權、平台支援、資料處理方式與安全假設符合你的環境。

相容性與可用性可能改變，請以上游儲存庫為準。

## 參與貢獻

一般收錄 PR 請遵循以下規則：

1. 在適合的分類新增或更新一個上游專案。
2. **同時**修改 `README.md` 與 `README_ZH.md`，並同步名稱、網址、類型及平台資訊。
3. 僅修改這兩個檔案；請勿把上游 Skill 複製到本儲存庫。

條目格式：

```markdown
- [專案名稱](正式公開來源) — 一句精簡、客觀的說明。 `Type: Skill` · `Platforms: Cross-platform`
```

完整的收錄資格、排序、揭露、PR 範圍與 commit 簽署規則，請見 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 參考資料

- [Agent Skills 規格](https://agentskills.io/)
- [使用 Codex 建立 Skills](https://learn.chatgpt.com/docs/build-skills)
- [使用 Skills 擴充 Claude](https://code.claude.com/docs/en/skills)

## 授權與免責聲明

本儲存庫的文件與素材採用 [MIT License](LICENSE)。連結專案各自適用其授權與條款；獲得收錄不代表本專案背書、保證相容性或已完成安全審查。
