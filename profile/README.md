![TWilight Studio](https://raw.githubusercontent.com/TWilightStudio-AI/.github/main/profile/assets/twilight_studio_banner.svg)

# TWilight Studio

**Local-First AI Models, Autonomous Agents & Post-Production Tooling**<br>**本地優先 AI 模型、自主代理與影視後製開源工具鏈**

[![HuggingFace](https://img.shields.io/badge/HuggingFace-TWilight--Studio-d6a24a)](https://huggingface.co/TWilight-Studio) [![GitHub](https://img.shields.io/badge/GitHub-21%20open--source%20tools-100e0b)](https://github.com/orgs/TWilightStudio-AI/repositories)

We build tools that run on your own machine: models, agents, and the unglamorous steps of video work.<br>我們做的是在你自己電腦上跑的工具：模型、代理，以及影像工作裡那些瑣碎但省不掉的步驟。

## Cosmos Dual-Flagship Hubs ／ 雙旗艦中樞

| Flagship 旗艦 | What it does ／ 做什麼 |
|---|---|
| [**`Obsidian-Cosmos-HUB`**](https://github.com/TWilightStudio-AI/Obsidian-Cosmos-HUB) | An Obsidian knowledge base for your projects, machines and drives, plus instant search across every disk, even unplugged ones.<br>用 Obsidian 知識庫記住專案、電腦和硬碟，再加上全硬碟秒搜，拔下來的硬碟也查得到。 |
| [**`Google-Cosmos-HUB`**](https://github.com/TWilightStudio-AI/Google-Cosmos-HUB) | Put your browser, cloud GPUs and Mac to work: off-screen real Chrome, multi-account headless Colab MCP, macOS Gemini.app bridge.<br>讓瀏覽器、雲端 GPU 和 Mac 一起替代理工作：螢幕外正版 Chrome、多帳號無頭 Colab MCP、macOS Gemini 橋接。 |

## Models on HuggingFace ／ 開源大模型

![TWilight-Muse-1.5-30B-Uncensored-v1](https://raw.githubusercontent.com/TWilightStudio-AI/.github/main/profile/assets/twilight_hf_banner.png)

### [TWilight-Muse-1.5-30B-Uncensored-v1](https://huggingface.co/TWilight-Studio/TWilight-Muse-1.5-30B-Uncensored-v1-GGUF)

[Download on HuggingFace ／ 到 HuggingFace 下載](https://huggingface.co/TWilight-Studio/TWilight-Muse-1.5-30B-Uncensored-v1-GGUF)

- **Traditional-Chinese-first: chat, creative writing, coding and tool use**<br>以繁體中文為主：對話、創作、寫程式與工具呼叫
- **LoRA SFT on OpenUncensored/Muse-Glimmer-1.5-30B-Uncensored, merged in BF16**<br>以 OpenUncensored/Muse-Glimmer-1.5-30B-Uncensored 為底座做 LoRA 微調，BF16 合併
- **GGUF Q4_K_M with importance matrix, 15.77 GiB (lossy 4-bit), Apache-2.0**<br>imatrix 量化的 Q4_K_M GGUF，15.77 GiB（4-bit 有損），Apache-2.0
- **Text only; about 27.85B dense parameters; needs llama.cpp with muse-glimmer support**<br>僅文字；實際約 27.85B 參數（dense）；需支援 muse-glimmer 的 llama.cpp

> Uncensored model: you are responsible for how you use its output. Without real tools it may invent paths or contents, so require human approval before any delete or modify action. Meta's Muse Glimmer usage policy also applies.<br>
> 無審查模型，使用者自行承擔生成內容的責任。沒有掛載實際工具時可能編造路徑或內容，任何刪除、修改操作請先經人工確認；另須遵守 Meta 的 Muse Glimmer 使用政策。

## 21 Open-Source Tools on GitHub ／ 21 個開源工具

### AI Agents & Local LLM Infrastructure ／ AI 代理與本地大模型基礎建設

| Tool 工具 | What it does ／ 做什麼 |
|---|---|
| [`agent-workstation`](https://github.com/TWilightStudio-AI/agent-workstation) | Run a one-person AI workstation: one GPU, one shared memory, auditable agent teams.<br>一個人的 AI 工作站：一張顯卡、一份共用記憶、留得下紀錄的 agent 團隊。 |
| [`chrome-agent`](https://github.com/TWilightStudio-AI/chrome-agent) | Let your AI agent use the real Chrome without taking over your screen.<br>讓 AI agent 用正版 Chrome 做事，而且不搶你的畫面。 |
| [`antigravity-quota-zh-suite`](https://github.com/TWilightStudio-AI/antigravity-quota-zh-suite) | Every account's quota at a glance, and a Chinese UI that survives updates.<br>所有帳號額度一眼看完，中文介面更新後還在。 |
| [`ai-gate`](https://github.com/TWilightStudio-AI/ai-gate) | Find out why an AI assistant cannot read or quote your page.<br>查出 AI 助理為什麼讀不到、引用不到你的網頁。 |

### Video, VFX & DaVinci Resolve Post-Production ／ 影像、特效與 DaVinci Resolve 後製

| Tool 工具 | What it does ／ 做什麼 |
|---|---|
| [`jianying-to-resolve`](https://github.com/TWilightStudio-AI/jianying-to-resolve) | Get your Jianying / CapCut edit out, and know what will not survive before you rebuild.<br>把剪映／CapCut 的剪輯帶出來，動手前先知道什麼帶不走。 |
| [`davinci-scripts`](https://github.com/TWilightStudio-AI/davinci-scripts) | Stop clicking through the same Resolve steps on every edit.<br>DaVinci Resolve 裡每次都一樣的步驟，不用再手點。 |
| [`corridorkey-greenscreen`](https://github.com/TWilightStudio-AI/corridorkey-greenscreen) | Measure where chroma keying fails, then test a fix against it.<br>先量出綠幕去背在哪裡失敗，再驗證修法有沒有用。 |
| [`ae-template-library`](https://github.com/TWilightStudio-AI/ae-template-library) | Know what is inside every After Effects template without opening them one by one.<br>不用一個個打開，就知道每個 AE 模板裡有什麼。 |
| [`delivery-qc`](https://github.com/TWilightStudio-AI/delivery-qc) | Catch the broken export before your client does.<br>在客戶發現之前，先抓出壞掉的輸出檔。 |

### Local Voice, Subtitles & Media Pipeline ／ 本機語音、字幕與媒體流程

| Tool 工具 | What it does ／ 做什麼 |
|---|---|
| [`voice-dictation`](https://github.com/TWilightStudio-AI/voice-dictation) | Talk instead of typing, in any window, without uploading your voice.<br>任何視窗都能用講的打字，聲音不上傳。 |
| [`subtitle-factory`](https://github.com/TWilightStudio-AI/subtitle-factory) | From video plus transcript to checked, burned-in subtitles in one command.<br>影片加逐字稿，一行指令燒好字幕還附驗收圖。 |
| [`yt-pipeline`](https://github.com/TWilightStudio-AI/yt-pipeline) | Turn a long YouTube video into a transcript, a summary and highlight clips.<br>把一支長影片變成逐字稿、摘要和精華片段。 |
| [`dji-mic-check`](https://github.com/TWilightStudio-AI/dji-mic-check) | Know whether your wireless mic is really delivering audio before you record.<br>開錄之前，先確認無線麥真的有聲音進來。 |

### Editorial, Ops & Vertical Automation ／ 編輯、營運與垂直領域自動化

| Tool 工具 | What it does ／ 做什麼 |
|---|---|
| [`editorial-workbench`](https://github.com/TWilightStudio-AI/editorial-workbench) | An editorial desk where approval means something: change the text and it expires.<br>核准才算數的編輯台：稿子一改，核准就失效。 |
| [`bnb-ops-kit`](https://github.com/TWilightStudio-AI/bnb-ops-kit) | Let AI draft your guest replies, never let it send an unchecked promise.<br>讓 AI 幫你擬回覆，但絕不讓它亂答應客人。 |
| [`gov-tender-search`](https://github.com/TWilightStudio-AI/gov-tender-search) | Stop checking dozens of government sites for tenders and grants.<br>別再一個個翻政府網站找標案和補助。 |
| [`see-viewer`](https://github.com/TWilightStudio-AI/see-viewer) | One thumbnail wall for photos, RAWs, PSDs, PDFs and clips, with ratings.<br>照片、RAW、PSD、PDF、影片放同一面縮圖牆，邊看邊評分。 |

### Traditional Chinese for GitHub ／ GitHub 繁體中文化

| Tool 工具 | What it does ／ 做什麼 |
|---|---|
| [`github-desktop-zh-tw`](https://github.com/TWilightStudio-AI/github-desktop-zh-tw) | GitHub Desktop in Traditional Chinese, and it stays that way after auto-updates.<br>讓 GitHub Desktop 變成繁體中文，自動更新後也不會跑掉。 |
| [`github-web-zh-tw`](https://github.com/TWilightStudio-AI/github-web-zh-tw) | github.com in Traditional Chinese, with no network requests and no tracking.<br>把 github.com 換成台灣繁體中文，不連網、不追蹤。 |
