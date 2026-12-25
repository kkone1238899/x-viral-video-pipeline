# 流水线 / 生产管线

> 一条视频做一下午？这个库收集一句话到成片的自动化生产管线，每条都写清楚能帮你解决什么、怎么用它搞钱。
>
> A curated collection of production pipelines prompts & skills for viral short videos, gathered from practitioners sharing on X.
> 
> Each entry answers two questions: what problem it solves (and who it's for), and how to make money with it.
> 
> Star counts verified via GitHub API on 2026-10-21. Continuously updated.

## 条目

### Huobao Drama（chatfire-AI/huobao-drama）

**核心提炼**
- 解决什么问题：一句话或一部小说进去，剧本→角色设计→分镜拆分→成片合成，整条短剧流水线在一个平台里走完；四个内置 Agent 分别负责小说改剧本、抽取角色/场景/道具、分镜拆分、生成生图/生视频提示词。
- 核心用法（4 步）：1) 下载桌面版（macOS / Windows）或 Docker 部署；2) 在「设置」里填入模型 API Key（一键写三个常用配置）；3) 新建项目，输入一句话或小说，Agent 自动完成角色设计和分镜拆分；4) 逐集检查确认后，合成整集导出成片。
- 什么时候用 / 常见坑：适合想从 0 搭短剧生产工作室、批量出剧的人；协议为 CC BY-NC-SA 4.0（非商业），拿它接单前先看清授权；需要自备文本 / 图像 / 视频三类模型 API。

**适用场景**：短剧团队、内容工作室、想批量产出短剧的创业者。

**怎么用它搞钱**：短剧批量生产 / 小说推文。

**来源**：[chatfire-AI/huobao-drama](https://github.com/chatfire-AI/huobao-drama) · ⭐18370 · 更新于 2026-12-12

### AutoClip（zhouxiaoka/autoclip）

**核心提炼**
- 解决什么问题：把播客、访谈、课程等长视频自动剪成短视频，一并生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels、YouTube Shorts。
- 核心用法（4 步）：1) 下载桌面版（安装包自带 Python 和 FFmpeg，免配环境）；2) 在设置里选模型服务商、填 API Key 并测试连接；3) 贴一个长视频链接，选好平台版式；4) 预览自动成片，检查字幕和取景后下载发布包或直发。
- 什么时候用 / 常见坑：做课程切片、知识博主矩阵号时用；软件免费、云端模型按量计费，量产前先算清费用；Intel Mac / Linux 建议走 Docker 或 CLI 版。

**适用场景**：知识付费从业者、课程切片代运营、要做多平台分发的人。

**怎么用它搞钱**：知识付费 / 课程切片代运营。

**来源**：[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) · ⭐23847 · 更新于 2026-12-12

### Jellyfish（Forget-C/Jellyfish）

**核心提炼**
- 解决什么问题：AI 短剧的端到端生产工作台——脚本理解、分镜拆分、角色/场景/道具/服装一致性管理、镜头级生图生视频、异步任务跟踪都在一个界面里，专治"换镜头人物就变脸"。
- 核心用法（4 步）：1) 用 Docker Compose 起前后端服务；2) 导入剧本，AI 拆镜头并抽出角色、场景、道具、服装；3) 为每个镜头准备候选素材（人物图、关键帧），确认状态变为 ready；4) 生成镜头级视频并导出。
- 什么时候用 / 常见坑：短剧已经有一定产量、一致性问题开始拖慢交付时用；它本质是偏生产管理的自建工具，需要自己准备服务器和模型。

**适用场景**：短剧工作室、想把短剧流程工具化的制作团队。

**怎么用它搞钱**：短剧工作室降本接单。

**来源**：[Forget-C/Jellyfish](https://github.com/Forget-C/Jellyfish) · ⭐7641 · 更新于 2026-12-12

### Automate Faceless Content（cporter202/automate-faceless-content）

**核心提炼**
- 解决什么问题：一份"无真人出镜内容自动化"的完整课程指南（10 个模块，4–6 周课表），从入门、工具配置、选题脚本做到变现和规模化，按步带新手做出第一条无出镜视频。
- 核心用法（4 步）：1) 读 Getting Started 指南，了解无出镜内容的逻辑；2) 按 Account Setup 注册并配置生成工具；3) 跟着 Your First Video 做出第一条视频；4) 按 Monetization 章节逐个平台开通收益（YouTube 收益、联盟营销等）。
- 什么时候用 / 常见坑：适合零基础、想按课表学完的人；它深度绑定自家商业工具 ViralWave Studio（有免费试用），工具推荐偏向它家——介意绑定的话，只取课程框架和方法论。

**适用场景**：零基础想做 YouTube / TikTok 无出镜账号的人。

**怎么用它搞钱**：养生 / 故事号矩阵。

**来源**：[cporter202/automate-faceless-content](https://github.com/cporter202/automate-faceless-content) · ⭐3401 · 更新于 2026-12-11

### AI Faceless Video Generator（SamurAIGPT/AI-Faceless-Video-Generator）

**核心提炼**
- 解决什么问题：输入一个话题，自动生成脚本、配音，再用 SadTalker 让一张人脸图"说话"，一条流程跑完就是一条口播视频，全程不用真人出镜。
- 核心用法（4 步）：1) 在 Colab 里打开官方笔记本（官方推荐，省去本地配 GPU）；2) 填入 OpenAI API Key；3) 输入话题和一张人脸图（可用任意头像）；4) 跑完全部 cell，下载成片。
- 什么时候用 / 常见坑：想快速验证口播选题时用；需要 OpenAI API Key，SadTalker 对 GPU 有要求（走 Colab 可绕过）；配音走 gTTS，中文号先跑一条试听再决定。

**适用场景**：想快速测试口播选题的个人创作者、口播号代做。

**怎么用它搞钱**：口播号代做。

**来源**：[SamurAIGPT/AI-Faceless-Video-Generator](https://github.com/SamurAIGPT/AI-Faceless-Video-Generator) · ⭐554 · 更新于 2026-12-11

### Lingjian Video / 灵剪（dososo/blcaptain-lingjian-video）

**核心提炼**
- 解决什么问题：一句话生成发布级中文短视频（脚本、配音、画面、配乐、字幕、音效全自动），但和黑箱出片相反——脚本、配音、画面三关都停下来给你审，逐关确认才继续。
- 核心用法（4 步）：1) 本地运行，配好 LLM、语音和画面模型 Key（`doctor` 会告诉你缺什么、怎么补）；2) 一句话说清目标（平台、主题、比例、内容依据）；3) 逐关确认：脚本关挑版本 → 配音关试听选音色 → 画面关看分镜确认单，每关点头才进下一关；4) FFmpeg 渲染，QA 全绿后导出多平台分发包。
- 什么时候用 / 常见坑：接客户商单、对成片质量有要求、怕黑箱返工时用；它是 CLI / agent 驱动的工程工具，需要一定技术动手力；审批用签名绑定产物内容，内容一改批准自动失效（防偷工减料，也是改一句就要重审整关的代价）。

**适用场景**：接商单的视频创作者、本地商家探店代运营、有技术动手力的个人。

**怎么用它搞钱**：本地商家探店代运营。

**来源**：[dososo/blcaptain-lingjian-video](https://github.com/dososo/blcaptain-lingjian-video) · ⭐258 · 更新于 2026-12-12

### AutoVio（Auto-Vio/autovio）

**核心提炼**
- 解决什么问题：大多数 AI 工具只管视频制作的一个环节，AutoVio 把整条链路跑完——一句话进去，LLM 写分镜脚本、逐场景生图、生图转视频片段、时间线编辑器组装、导出 MP4，全程自托管。
- 核心用法（4 步）：1) 自托管部署（TypeScript/React/Express/MongoDB 全栈）；2) 在 Init 里设定主题、受众、分辨率和可选参考素材；3) 可选上传参考视频，视觉 AI 提取风格、节奏、配色（Analyze）；4) 走完 Scenario→Generate→Editor 五步流程（文档齐全），导出成片。
- 什么时候用 / 常见坑：适合 SaaS 产品演示、功能官宣、营销视频的团队和开发者；生图/生视频的模型 Key 自备（Gemini/DALL-E 生图、Veo/Runway 生视频）；协议为 PolyForm Noncommercial（非商业），商用前先看清授权；MCP-ready，可被 agent 直接调用。

**适用场景**：SaaS 团队、开发者、要批量做产品演示 / 营销视频的人。

**怎么用它搞钱**：产品演示视频代做 / SaaS 营销视频接单。

**来源**：[Auto-Vio/autovio](https://github.com/Auto-Vio/autovio) · ⭐42 · 更新于 2026-12-08

### Video Generation Workflow Skill（NickQi688/video-generation-workflow）

**核心提炼**
- 解决什么问题：中文 skill，把"一句话视频需求 / 一篇实操文章 / 一个产品介绍"变成可执行的视频生产流程——核心不是写一个视频 prompt，而是像视频制作项目经理一样工作：边问边定方向（目标、风格、画幅），边拆边执行（脚本、分镜、口播稿、字幕稿、视觉预演图 prompt）。
- 核心用法（4 步）：1) clone 到 Codex skills 目录（`~/.codex/skills/video-generation-workflow`）；2) 在 Codex 里调用，skill 先问清目标和风格，并让用户选画幅（16:9 横版 / 9:16 竖版 / 1:1 方版）；3) 产出分镜表、口播稿、字幕稿、视觉预演 prompt；4) 指导 Codex 用 HyperFrames / Remotion / HTML / React 代码驱动生成可渲染场景并导出视频。
- 什么时候用 / 常见坑：适合把实操文章改教程视频、产品介绍改演示视频、工具教程改小红书 / 抖音 / YouTube 视频；给客户先出视频方案、再按反馈逐镜头微调时好用；是 skill 形态，需要配 Codex / Claude Code 类 agent 环境；暂无 LICENSE，商用前注意授权风险。

**适用场景**：知识博主、产品 / 工具创作者、接视频方案商单的人。

**怎么用它搞钱**：知识教程视频代做 / 产品演示视频商单。

**来源**：[NickQi688/video-generation-workflow](https://github.com/NickQi688/video-generation-workflow) · ⭐60 · 更新于 2026-11-29

### Remotion Idea to Video（coleam00/archon-video-generation-workflow）

**核心提炼**
- 解决什么问题：一条 Archon 工作流，把任意 URL 或一句话变成带配音的短视频——自动抓取 Hacker News 今日热帖或指定文章 / 产品页，生成讲解 / 营销视频，用 Remotion 渲染成 mp4 并按日期归档进仓库，Studio 里可回看全部历史成片。
- 核心用法（4 步）：1) 按 README 让 coding agent（Claude Code 优先，也支持 Codex / Pi）把仓库跑到可运行；2) 选 TTS 服务商（Cartesia 或 ElevenLabs）并填 Key；3) 传 mode 调用：`hn`（今日 HN 热帖自动成片）、`article <url>`（文章转讲解视频）、`marketing <url>`（产品页转 pitch 视频）、`idea <prompt>`（一句话主题）；4) 每次运行在 `src/<CompId>/` 落新 composition，mp4 进 `./videos/<date>-<slug>/`。
- 什么时候用 / 常见坑：适合做"热点速报 / 文章转视频"的日更号；README 是写给 agent 看的单一事实源，按步骤走即可；需要 coding agent 环境 + TTS Key；暂无 LICENSE；21★ 刚过收录线，社区验证尚浅，先跑一条验证再量产。

**适用场景**：热点资讯号、文章转视频的内容创作者、技术博主。

**怎么用它搞钱**：热点速报号日更 / 文章转视频代运营。

**来源**：[coleam00/archon-video-generation-workflow](https://github.com/coleam00/archon-video-generation-workflow) · ⭐23 · 更新于 2026-12-02

### Stickman Video Director（kaomei/stickman-video-director）

**核心提炼**
- 解决什么问题：一句话/一段提示词进去，直接出一条完整火柴人动画视频；17 种风格可选，不用自己画分镜、不用逐帧拼。
- 核心用法（4 步）：1) 一句话描述想讲的内容；2) 选风格（17 种）；3) A 模式走模型引擎经 Google Flow 出片，B 模式走代码引擎本地渲染；4) 先出 360p 试片，满意再升清。
- 什么时候用 / 常见坑：讲道理、科普、教程类长解释优先 B 模式（人物稳、不用烧视频模型积分）；A 模式画面更生动但要花 Flow 积分；X 帖称"8800 多 Star"，实测已 8916★。

**适用场景**：知识博主、教程号、想做火柴人动画的个人创作者。

**怎么用它搞钱**：知识教程视频代做 / 火柴人科普号矩阵。

**来源**：[kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director) · ⭐11283 · MIT · 更新于 2026-12-12

### Gemini API CLI（google-gemini/gemini-api-cli）

**核心提炼**
- 解决什么问题：官方实验性命令行工具，让 Codex、Claude Code、Antigravity、OpenClaw、Hermes 等已有 agent 直接用 Gemini API——不用再手写 API 调用代码，agent 自己选模型、生成素材、分析文件、拉起托管 agent 干活。
- 核心用法（4 步）：1) 配好 API Key，把 `gemini-api` 放进 PATH；2) agent 通过标准 shell 命令调用（如 `gemini-api image "…" --out ./assets/`）；3) 同一个二进制可返回分析、配音、文字稿或后台托管任务 ID；4) 嵌进自己的生产脚本做批量。
- 什么时候用 / 常见坑：要把 Gemini 能力（出图、配音、分析）编进 agent 工作流与自动化管线时用；官方实验性项目，接口可能变；X 帖称 2600★，实测已 4358★。

**适用场景**：开发者、要把视频/图像生成接进自有管线的团队。

**怎么用它搞钱**：视频自动化管线开发接单 / agent 视频工作流代搭。

**来源**：[google-gemini/gemini-api-cli](https://github.com/google-gemini/gemini-api-cli) · ⭐5116 · Apache-2.0 · 更新于 2026-12-12

### gflow-cli（ffroliva/gflow-cli）

**核心提炼**
- 解决什么问题：把 Google Flow 的视频生成搬进命令行与 MCP——不用开网页点来点去，脚本批量跑 Flow 出片，还能让 agent 直接调。
- 核心用法（4 步）：1) `uv tool install gflow-cli`；2) `gflow mcp run --no-spend` 接 MCP；3) 命令行批量提交生成任务；4) 配合同类攻略的省积分打法（360p 试片 + 免费升清）。
- MCP 批量用法（2026-11-29 增补）：在 Claude Code、Codex、Cursor 或终端里直接文生视频、首尾帧控制，连带 MCP 自动化全能在本地命令行跑通；批量测试脚本、换首尾帧、跑几十条素材很方便，素材生产才算真正进了流水线（@liangzhu_AI）；作者自述 5 个账号对应 5000 积分。
- 生态接力（2026-11-29 增补）：中文圈 4 天把 gflow-cli 从 452 星推破 1000 星、长出 17 个衍生项目，海外作者发中文致谢；接力链：破冰接 Agent 工作台（@xueyu1125 最早接 Antigravity 跑通）→端到端验证（锁角色、生视频、配音拼接成片，@0xlangeai 小猫教乘法口诀成片）→卷成本配 Colab 榨干积分（@leaf_sanren 低分出片再免费超分）；风控：自动化调用有频率限制，高并发狂刷可能触发风控，单任务串行用（@0xlangeai/@AYi_AInotes 复盘）。
- 省积分增补（2026-12-12）：Nano Banana 3 在 Google Flow 里生图消耗 0 积分（@star_flow_ai 12-10 实测帖）；挂 MCP 后 Claude Code/Codex 可直接调 Nano Banana 3、Veo 3.1、Omni，批量素材、参考图生视频、多镜头续接交给 Agent，走自己 Flow 额度、无需另购 API。
- 什么时候用 / 常见坑：批量跑 Flow、agent 编排视频任务时用；第三方工具、非 Google 官方，Flow 改版可能失效；实测参考：Windows 11 最快 1 分钟、108 积分出 6 条 720p + 剪映草稿。

**适用场景**：批量出片的短视频团队、agent 视频管线开发者。

**怎么用它搞钱**：Flow 批量出片代运营 / agent 视频管线开发。

**来源**：[ffroliva/gflow-cli](https://github.com/ffroliva/gflow-cli) · ⭐2110 · MIT · 更新于 2026-12-12

### AI Video Factory（ersinkoc/AI-Video-Factory）

**核心提炼**
- 解决什么问题：一个话题进去，出一支带旁白的动画 YouTube 视频——Claude agents 写故事与脚本、排分镜、设计矢量美术并审片，媒体方供配音/图片/片段，Remotion 渲染成片；同一工厂还能把自有素材或 YouTube 视频切成竖版 Shorts，或按简报做动态图形短片。
- 核心用法（4 步）：1) 网页 Studio 里输入主题；2) 四种视觉模式任选（绑定矢量动画、动态静帧、静帧 + AI 片段混搭、全 AI 生成片段），64 个风格包定调；3) 多语言旁白、同步字幕、口型、音乐与音效自动配好，Studio 里逐关审批；4) 导出成片 + 字幕文件 + 标题文案发布包。
- 什么时候用 / 常见坑：做叙事类 YouTube 长视频、想一次成片少返工时用；762★、11 月 29 日仍在更新；另有实验性 3D 场景模式（three.js），稳定性待验。

**适用场景**：YouTube 叙事号、科普/故事频道、想批量做动画讲解视频的团队。

**怎么用它搞钱**：动画讲解视频代做 / YouTube 频道代运营。

**来源**：[ersinkoc/AI-Video-Factory](https://github.com/ersinkoc/AI-Video-Factory) · ⭐860 · MIT · 更新于 2026-12-12

### ComfyUI-piFlow（Lakonik/ComfyUI-piFlow）

**核心提炼**
- 解决什么问题：把 MiniMax H3（pi-H3）接进 ComfyUI——节点化跑 H3 的图生视频/音视频一体生成，2–4 步出片，本地可控。
- 核心用法（4 步）：1) ComfyUI 里装 piFlow 节点；2) 载入 pi-H3 权重（注意：GitHub 上的 Lakonik/pi-H3 已 404，权重在 HuggingFace）；3) 选 2 步（快）或 4 步（稳）；4) 可接 DWD 解码器提速。
- 什么时候用 / 常见坑：本地有卡、想用 H3 做有声视频时用；实测数据（RTX PRO 6000 96GB，1344×768、124 帧带音频）：2 步热启动 23.53 秒、峰值显存约 43.86GB，4 步 41.80 秒；2 步音频质量明显差（-31.0 dB vs 4 步 -18.9 dB）且有牙齿/雨伞类伪影；8–12GB 卡先看 FreeVideo，16GB 用 pi-H3 INT8 + DWD offload（864×480），24GB 用 pi-H3 2–4 步 + DWD。

**适用场景**：本地有高显存卡的创作者、ComfyUI 用户。

**怎么用它搞钱**：本地 H3 有声视频代做 / ComfyUI 工作流定制。

**来源**：[Lakonik/ComfyUI-piFlow](https://github.com/Lakonik/ComfyUI-piFlow) · ⭐579 · Apache-2.0 · 更新于 2026-12-12

### Muse Video Skill（LuoJiangYong/muse-video-skill）

**核心提炼**
- 解决什么问题：给 Muse 配一个 6 人虚拟摄制组（导演/编剧/摄影指导/美术指导/特效/音效），一句话需求变成可执行的创意包，附 38 个参考案例。
- 核心用法（4 步）：1) 把 skill 装进 Muse；2) 说清主题与风格；3) 六角色分工出创意包（分镜、提示词、配乐、音效方案）；4) 按包执行出片。
- 什么时候用 / 常见坑：拍短片、广告、剧情类需要"导演思维"时用；它是方法论 skill，出片仍要接视频模型；配套还有 muse-video-prompt-skill（电影级提示词）与 muse-animated-short-film（动画短片全流程），三件套可串联。

**适用场景**：短片创作者、广告视频接单者、想系统化做视频的个人。

**怎么用它搞钱**：短片/广告视频代做 / 视频创意方案商单。

**来源**：[LuoJiangYong/muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill) · ⭐441 · MIT · 更新于 2026-12-11

### Muse Animated Short Film（sonlovinbot-team/muse-animated-short-film）

**核心提炼**
- 解决什么问题：Muse 里的动画短片全流程 skill——角色表→故事圣经→关键帧→超级提示词→视频→配音→FFmpeg 合成，8 步跑完一条动画短片。
- 核心用法（4 步）：1) 装进 Muse；2) 定角色与故事，锁长宽比；3) 逐段出关键帧与视频；4) 配音后 FFmpeg 合成，match cut 转场。
- 什么时候用 / 常见坑：做动画短片、故事类视频时用；演示片《The Last Lantern》已核验；长宽比锁定、转场用 match cut，改一镜不用整段重跑。

**适用场景**：动画短片创作者、故事号、想做系列短片的个人。

**怎么用它搞钱**：动画短片代做 / 故事号矩阵。

**来源**：[sonlovinbot-team/muse-animated-short-film](https://github.com/sonlovinbot-team/muse-animated-short-film) · ⭐298 · MIT · 更新于 2026-12-12

### ReelForge（gongnyang/reelforge）

**核心提炼**
- 解决什么问题：一行简报变成电影感动态图形视频——ReelForge 是"无 key"AI 视频生成系统，v7"画廊优先"核心环：概念→弧线（强度 0–100 曲线 + 预设）→按画廊决策表给每场分派编舞（禁止空白画布创作）→文案→方向 lint 门禁（RF-DIR-001~008）→场景群→峰值场景单渲门禁→确定性渲染 + 1fps 全量机检与人工审片（只重做失败场景）→过关编舞收入画廊（飞轮）。
- 核心用法（4 步）：1) 写一行简报；2) 系统按画廊决策表定每场编舞；3) 过方向 lint 与峰值场景门禁后批量渲染；4) 1fps 全量质检，只返工失败场景。
- 什么时候用 / 常见坑：做动态图形、数据可视化、产品演示类短视频时用；仓库以韩文为主（另有英文/日文 README），中文用户先读英文版再上手；幻灯片语法（卡片/面板/项目符号）在系统层被禁，习惯做 PPT 式视频的人先改思路；官方展示 GIF 本身就是 v7 流水线产物（22.9 秒）。

**适用场景**：动态图形创作者、数据可视化号、产品演示视频团队。

**怎么用它搞钱**：动态图形视频代做 / 产品演示视频接单。

**来源**：[gongnyang/reelforge](https://github.com/gongnyang/reelforge) · ⭐180 · Apache-2.0 · 更新于 2026-12-11

### ComfyUI MiniMax H3 pi-H3 Workflow（pixelaigc/ComfyUI-MiniMax-H3-pi-H3-Workflow）

**核心提炼**
- 解决什么问题：开箱即用的 MiniMax H3 pi-H3 ComfyUI 工作流——首尾帧（FL2VA）+ 2/4 步适配器，12GB 显卡就能跑有声视频。
- 核心用法（4 步）：1) ComfyUI 导入工作流；2) 给首尾帧；3) 选 2 步或 4 步；4) 出片，支持最长 30 秒对话视频。
- 什么时候用 / 常见坑：3060/4060/4070 这类 8–16GB 卡想跑 H3 时用；作者实测 Windows + RTX 3060 12GB；暂无 LICENSE，商用前注意授权；作者回复补充：pi-H3 吃显存，虚拟内存要调大；30 秒对话到结尾容易乱，分段出更稳。2026-11-29 @Airbagsooo 补充：同一工作流可做首尾帧出片 + 同步音频（给两张图、生成中间视频和同步音频），RTX 3060 12GB 实测。

**适用场景**：中端显卡用户、ComfyUI 玩家、想低成本试 H3 的人。

**怎么用它搞钱**：低成本 H3 视频代做 / ComfyUI 工作流教学。

**来源**：[pixelaigc/ComfyUI-MiniMax-H3-pi-H3-Workflow](https://github.com/pixelaigc/ComfyUI-MiniMax-H3-pi-H3-Workflow) · ⭐190 · 暂无 LICENSE · 更新于 2026-12-12

### AI Video Factory（summitsingh/ai-video-factory）

**核心提炼**
- 解决什么问题：一个主题变成 20–30 分钟纪录片风格长视频——研究考证过的脚本、故事板、画面、配音、音乐、卡拉 OK 字幕、质检、缩略图与 YouTube 元数据全套自动出，跑在自己机器上。
- 核心用法（4 步）：1) 输入主题；2) 自动研究并逐条验证引用链接（HTTP 200 才算数）；3) 按场景选画面（Pexels/Pixabay/NASA 实拍优先，本地 LTX-2 只补"拍不到"的镜头），本地 TTS 配音、卡拉 OK 字幕、FFmpeg 淡入淡出合成（-16 LUFS）；4) 质检门禁（黑帧、静音段、低音量、错分辨率、时长漂移任一不过即失败）通过后出缩略图与 YouTube 元数据包。
- 什么时候用 / 常见坑：做纪录片式长视频、想本地跑全流程时用；28★ 刚过收录线，社区验证尚浅，先跑一条验证再量产；与 ersinkoc 的同名项目是不同仓库，别混淆。

**适用场景**：纪录片式长视频创作者、想本地跑长片的个人。

**怎么用它搞钱**：纪录片式长视频代做（先验证再接单）。

**来源**：[summitsingh/ai-video-factory](https://github.com/summitsingh/ai-video-factory) · ⭐29 · MIT · 更新于 2026-12-04

### AI Video Factory Veo3 Automation Pipeline（dineshbarri/AI-Video-Factory-Veo3-Automation-Pipeline）

**核心提炼**
- 解决什么问题：基于 Veo 3 的自动化视频生产管线（n8n 工作流）——脚本到 Veo 3 出片再到多平台发布，一条链跑完。
- 核心用法（5 步）：1) n8n 里导入工作流；2) Veo 3（Google Vertex AI）按提示词出片；3) Gemini 自动写标题、标签与话题标签；4) 成片自动传 Google Drive、元数据记 Google Sheets；5) 自动发 YouTube，Gmail 邮件通知完成。
- 什么时候用 / 常见坑：手里有 Veo 3 额度、想批量跑 Veo 3 时用；26★ 刚过收录线，社区验证尚浅，先跑一条验证；Veo 3 按量计费，量产前先算账。

**适用场景**：有 Veo 3 额度的创作者、营销视频团队。

**怎么用它搞钱**：Veo 3 批量出片代做 / 营销视频接单。

**来源**：[dineshbarri/AI-Video-Factory-Veo3-Automation-Pipeline](https://github.com/dineshbarri/AI-Video-Factory-Veo3-Automation-Pipeline) · ⭐26 · MIT · 更新于 2026-11-15

### video-shotcraft（Vincentwei1021/video-shotcraft）

**核心提炼**
- 解决什么问题：商业产品片最怕返工——AI 视频抽卡出一镜好画面容易，改两个字、换个 Logo、结尾多停半秒就得推倒重抽；这个 2.3 万星 Skill 把"资产锁定、审美质检、交付改稿"全变成工程约束，每一帧都由代码基于你自己的截图和文案绘制，改文案不重抽。
- 核心用法（3 段）：1) 先定资产再写镜头：Web/App/桌面软件宣传片先起本地服务、用无头浏览器截全页 2x 高清纹理 + 元素级抠图 + layout.json 坐标表，再从源码/样式表提取真实设计 tokens（字体、字重、字号层级、圆角、主辅色、材质）写进设计 spec；走模板或镜头卡路线时只继承运动语法、节奏与已调参数，字体配色必须按目标产品重新蒙皮；2) 彻底消灭随机性：124 张镜头配方卡 / 150 个可预览镜头（2026 年 10 月从 216 个 Demo 择优精简），三条整片路线：模板替换（Ink Press）、自主自由创作、分阶段确认的共同创作；底层铁律：禁用 Date.now() 与 Math.random()，伪随机抖动与粒子效果用固定种子（mulberry32）从索引派生——改完一句标语重渲染，除那两个字外每一帧轨迹纹丝不动；ClipCard 组件把外部 MP4 素材包成主角卡片、交给 124 套镜头卡运镜骨架驱动，内置 OffthreadVideo 交叉淡化循环，素材比镜头短也能无缝续播——生成式模型拍活画面（角色表演、情绪氛围、物理光影），代码框架控运镜、字卡与卡拍，双轨混剪；3) 改稿最后一公里：Motion Workbench（`node workbench/scripts/open.mjs <工程目录>`，localhost:5198 弹出类剪映浏览器多轨编辑器，镜头/转场/字幕/音效拆开排，文案字号配色变速可视化微调再导出）+ 直接导出剪映工程草稿（jianying-export/，基于 pyJianYingDraft，底片按镜头切段、字幕重建为剪映原生文本轨、SFX 与 BGM 分离为独立音轨）。
- 质检铁律（5 条，来自 aesthetic-rules.md，机器可验）：1) 节奏偏好单向：品牌字标落定后静止 hold ≥ 1 秒，批量动效收尾留 0.5 秒静止，开场主体动作给足 3 秒；2) 文字只有"纹理"和"要读"两态：1080p 成片叙事字幕有效字高 ≥ 56px（占帧高 ≥ 5.2%，推荐 60px 档），副标题/统计数字/URL 等辅助文字 ≥ 32px（≥ 3%），不想让人读的背景小字干脆虚化压暗当纹理；3) 机位服务可读性：含文字的卡片特写用侧向水平机位，信息密集画面保持正视，只有纯情绪或物件特写才给风格化机位；4) 卡拍靠算法回测：开工前用 librosa 做节奏分析（真实 BPM/相位 + kick/snare/hihat 三分类鼓点定位），时间线用拍号 beatF(n) 写、重音钉真实瞬态，渲染后反向抽音轨回测、切点误差 ≤ 3 帧，整片画面级大冲击（slam）≤ 3 处，终渲固定产两版——带 BGM 完整版 + 无 BGM 纯 SFX 音效版；5) 干净上下文独立终检：制作阶段每镜头 `npx remotion still` 出静帧自检，整片渲完 ffmpeg 抽帧回看；交付前派一个没参与制作的独立 Subagent，拿产品简报、分镜、审美规则与关键帧逐条验收，输出带帧号证据的检查报告——"制作者对自己的产出有确认偏差，首检永远不能交给用户"。
- 什么时候用 / 常见坑：做商业产品片、软件 UI 演示、需要反复改稿交付的片子时用；3 个边界：不是纯实拍替代品（服装上身、美妆肤质、食品特写这类强物理质感还得先用视频模型锁资产拍核心镜头，再用 ClipCard/字卡/剪映分轨包装质检）；Windows 剪映导出需先自跑冒烟测试（mac_draft.py 在 Mac 剪映 11.2 已实测验收，windows_draft.py 标注"按上游支持路径实现，未真机验证"，开工前先跑 smoke_test.py 确认版本兼容）；商用授权：仓库本身 Apache-2.0 免费商用，但底层 Remotion 有独立许可（个人与小团队免费，公司规模门槛需自行核对付费授权），音效走 Freesound 按需检索下载、脚本自动记录许可与署名文件，但下载的是 MP3 预览音频（不能标为无损母带），商用前核验单条素材是 CC0 还是需署名的 CC BY。

**适用场景**：商业产品宣传片、软件 UI 演示、需要反复改稿的 AI 短片。

**怎么用它搞钱**：产品宣传片代做（按"改稿不重抽"接单）/ 把这套确定性工作流打包成团队交付标准。

**来源**：[@Hugh96Mh](https://x.com/Hugh96Mh/status/2126881726672855197) · 文章 · 项目：[Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft)（⭐26538 · Apache-2.0 · 更新于 2026-12-12）· 2026-11-29

### 漫剧老李（lixiaoxiao9888-create/manju-laoli-skill）

**核心提炼**
- 解决什么问题：用 AI 做漫剧、短剧，总在分镜和画风上翻车——这个 Skill 把短剧全流程固定下来：1 个总控加 10 个子技能，覆盖剧本、资产、分镜、投喂、提示词、质检。
- 核心用法（4 步）：1) 把 11 个目录整体部署，入口是 short-drama-director（短剧导演）；2) 再跑包里的自检和质检脚本；3) 装载到 OpenClaw、WorkBuddy、豆包智能体 / 扣子或 Dify 上用；4) 视频模型按仓库说明是 Seedance 2.5 或 2.0，需要先选定一个；仓库版本 V8.2.0-SLIM，规则库 53 份，含场景五宫格、站位方案、三打戏引擎。
- 什么时候用 / 常见坑：已经有 Seedance、想把漫剧/短剧流程固定下来的人用；作者自声明自己没跑过，一切以仓库说明为准，本条未独立实测。

**适用场景**：漫剧/短剧创作者、已有 Seedance 想固定流程的人。

**怎么用它搞钱**：漫剧/短剧批量生产接单 / 按这套 Skill 给客户搭短剧工作流。

**来源**：[@JackyPengcnm](https://x.com/JackyPengcnm/status/2126855668300693576) · 项目：[lixiaoxiao9888-create/manju-laoli-skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill)（⭐3808 · MIT · 更新于 2026-12-12）· 2026-11-29

### Seedance 2.0 Skill OS（Emily2040/seedance-2.0）

**核心提炼**
- 解决什么问题：用 Seedance 做视频总在绞尽脑汁研究提示词——这个项目把电影导演的制作方法打包成 28 个 AI Skill，相当于给 AI 装一套专业导演工作手册；手里只有一个灵感、三行剧情大纲、一张图片或一段参考视频，都能交给 AI 进一步完善。
- 核心用法（7 大功能）：1) 剧情分镜：拆解故事，规划镜头和叙事节奏；2) 电影运镜：推拉摇移、跟拍、特写、景别切换；3) 人物表演：规划角色动作、表情、对白和站位；4) 视觉设计：控制画面构图、光影、色调和氛围；5) 声音设计：人物对白、环境音、背景音乐和音效；6) 长视频制作：拆分多个片段，尽量保持人物、场景和剧情连贯；7) 废片诊断：分析生成效果不理想的原因，针对性修改提示词。
- 上手：打开 Codex 或 Claude Code，直接发指令安装 Emily2040/seedance-2.0、按官方文档配置，装好后按小说、剧本、商品或参考视频生成制作方案，再交给即梦等视频生成平台出片；仓库提供大量提示词案例、制作指南与专业工作流。
- 什么时候用 / 常见坑：做 AI 短剧、漫剧、视频带货、电商广告、品牌宣传片时用；作者示例：15 秒霸总反转短剧，从"富豪假装穷人被店员嘲笑、最后身份曝光"一句话，扩展到人物站位、镜头顺序、表情变化、对白、光线、最后一个镜头停留位置。2026-11-29 @Huahuazo 转推补充：v6.7.8，七个场景、七个提示，5 分钟快速上手；帖内一处写"五种语言"但列出英/中/日/韩/西/俄六种，存在出入。

**适用场景**：AI 短剧/漫剧创作者、视频带货与电商广告制作者。

**怎么用它搞钱**：短剧/带货视频批量生产接单 / 按这套导演工作流给客户做视频方案。

**来源**：[@RachidSettas](https://x.com/RachidSettas/status/2126935609046335681) · 项目：[Emily2040/seedance-2.0](https://github.com/Emily2040/seedance-2.0)（⭐8605 · MIT · 更新于 2026-12-12）· 2026-11-29

### X 实战帖 · 核心提炼

> 以下条目均已提炼：不点链接也能拿走 80% 干货，原帖链接只做署名出处。

### @techniqco：企业级 YouTube Shorts 生产管线——n8n 编排，单条成本约 $0.48

**核心提炼**
- 解决什么问题：想跑 YouTube Shorts 频道但每条都手工做太慢——这条英文线程给了一条"企业级"全自动管线：n8n 编排，GPT-4o-mini 写脚本，ElevenLabs 配音，Creatomate 渲染，YouTube API 自动发布；50 秒短视频单条成本 $0.37–$0.59。
- 核心用法（4 步）：1) 按线程里的 n8n starter 模板导入工作流（可直接下载）；2) 接入 GPT-4o-mini（脚本）、ElevenLabs（配音）、Creatomate（渲染）三家的 Key；3) 设定选题和发布节奏，管线自动跑完脚本→配音→渲染→发布；4) 用 YouTube API 把发布也收进管线，定时自动上线。
- 什么时候用 / 常见坑：适合做英文 Shorts 矩阵、想把"做号"变成无人值守流水线的人；成本大头在配音和渲染两家 API，先用模板跑一条测真实账单；n8n 模板是英文生态，中文号要换配音和脚本链路。

**适用场景**：YouTube Shorts 矩阵号、想做无人值守英文短视频频道的人。

**怎么用它搞钱**：英文 Shorts 矩阵跑广告分成 / 把这套管线打包成代运营服务。

**来源**：[@techniqco](https://x.com/techniqco/status/2110304510426124602) · 2026-10-14

### @Chenfacai0（陈发财）：Toonflow——「AI 短剧流水线」，剧本输入即出成片

**核心提炼**
- 解决什么问题：短剧制作环节多、人工串起来慢——Toonflow 是开源 AI 短剧/漫剧创作平台：剧本输进去，分镜、角色、视频三层 Agent 并行干活，直接出成片；无限画布 + AI Agent + 可视化工作流，本地部署、自选模型。
- 核心用法（4 步）：1) 本地部署（支持跨平台客户端，MCP 与插件可扩展）；2) 输入剧本，平台做智能分镜、角色与场景资产管理；3) 三层 Agent 并行：分镜层排镜头、角色层锁一致性、视频层生画面；4) 图像生成→视频生成→成片导出。
- 什么时候用 / 常见坑：适合想自己搭短剧生产工作室、数据要私有化的人；评论区实测成本参考：本地跑约 50 元/分钟，成本大头在视频模型调用——同一剧本换模型账单能差数倍，量产前先拿一集测各家模型；项目 18670★、MIT 协议，当日仍在更新。

**适用场景**：短剧/漫剧工作室、想私有化部署 AI 视频管线的人。

**怎么用它搞钱**：短剧批量生产接单 / 漫剧推文号矩阵。

**来源**：[@Chenfacai0](https://x.com/Chenfacai0/status/2112687305920033024) · 项目：[HBAI-Ltd/Toonflow-app](https://github.com/HBAI-Ltd/Toonflow-app)（⭐23180 · MIT · 更新于 2026-11-29）

### @xoyif63862452（北衡）：Agent 做视频——7 套现成 Skills 的选型地图

**核心提炼**
- 解决什么问题：Agent 做视频的 Skills 太多不知道怎么选——这篇把方法论和选型一次讲透：Claude Code/Codex 类 Agent 接 Skill，把视频制作拆成可执行流水线（分析参考片、生成分镜、剪素材、做动画、批量改文案、自动渲染）；起步建议从最烦的环节切入（转写、粗剪、字幕、模板动画）。
- 核心用法（7 套盘点 + 选型建议）：OpenMontage（12 条流水线/100+ 工具/700+ Skill 文件，偏全流程）；HyperFrames（HTML+data 属性→Puppeteer 截图→FFmpeg 合成，`npx skills add heygen-com/hyperframes`，偏代码驱动）；Hypit（爆款视频拆成可编辑工作流，一条内容批量生成一百个变体，擅长拆爆款）；video-use（转写+关键帧截图→模型判断剪辑点→EDL 时间线，适合播客切片/Vlog 整理）；Claude Code Video Toolkit（配音/生图/配乐/数字人/Remotion 合成，走 Modal/RunPod 云 GPU）；MoneyPrinterTurbo（主题自动生成文案/字幕/配音合成视频，适合批量短视频；原 ddean2009/MoneyPrinterTurbo 已迁移至 harry0703/MoneyPrinterTurbo，146426★ MIT，2026-11-29 实测，原地址已 404；2026-11-29 @Leo_zhang2018 长文补充：v1.3.11（11 月 23 日更新）新增 Agent Skill，具备终端操作能力的 Agent 可接管安装、配置、生成与交付；三画幅 9:16/16:9/1:1；模型覆盖 ChatGPT/Claude/Gemini/DeepSeek/Grok/Kimi/通义千问/OpenRouter/Ollama，配音 Edge TTS/ElevenLabs/Gemini TTS/MiniMax/Azure/Fish Audio；部署三路：桌面客户端、pip install mpt（注意 PyPI 包名是 mpt 不是 MoneyPrinterTurbo）、Docker（WebUI 8501、API 8080）；零成本组合：Ollama 本地大模型 + 免费素材 + Edge TTS + 本地 Whisper + 本地渲染）；Remotion Skills（React 写视频，偏代码驱动）。
- 什么时候用 / 常见坑：先装一套跑通再叠加，别一次全装；OpenMontage 已在编剧/脚本库收录，不重复计入。

**适用场景**：想用 Agent 搭视频生产管线、但不知从哪个 Skill 下手的人。

**怎么用它搞钱**：按这张选型地图给客户搭管线做代建服务 / 批量短视频代运营。

**来源**：[@xoyif63862452](https://x.com/xoyif63862452/status/2112704313256477111) · 文章：[Agent 做视频：7 套现成 Skills 直接抄作业](https://x.com/i/article/2112703334167859200) · 2026-10-21

### @qinghaiwu9527（盈盈）：WorkBuddy + 漫剧智能体团队——3700 字小说自动跑完分镜

**核心提炼**
- 解决什么问题：漫剧制作六道工序（大纲→角色→美术→剧本→分镜→出图）人工接力慢——这套在 WorkBuddy 里搭"六名执行角色 + 一名总调度"的智能体团队，3700 字小说从大纲一路推到分镜，全套资产设计自己跑完。
- 核心用法（4 步）：1) 装开源技能包 eternityspring/shuohao-skills（6685★、Apache-2.0，Node 18+、无 npm 依赖）；2) 上传小说，六个技能按工序自动接力：novel-outline（短剧大纲五件套，14 道质量门）→ novel-characters（角色形象+音色提示词）→ novel-art（场景道具美术设定，10 道门）→ novel-script（场次节拍流+时长折算，10 道门）→ novel-storyboard（分镜图，直出 H3 和 Seedance 投产包，18 道门）→ character-refs（出图，支持 Qwen/codex/GPT Image）；3) 质量门自动把关，不合格打回；4) 用 Seedance 生成视频（1080P 2 秒/积分、720P 3 秒/积分，3700 字小说全部视频约 150 积分）。
- 什么时候用 / 常见坑：适合做漫剧/短剧、想把"资产设计"环节自动化的团队；想 0 积分跑通也有三条路：ComfyUI+ControlNet、开源视频模型本地部署、Kling 每日免费额度；直出 H3/Seedance 投产包是亮点，MiniMax H3 用户优先。

**适用场景**：漫剧/短剧团队、小说推文号、想自动化资产设计环节的人。

**怎么用它搞钱**：漫剧批量生产 / 小说推文号矩阵。

**来源**：[@qinghaiwu9527](https://x.com/qinghaiwu9527/status/2112460724043964697) · 文章：[0积分!我用 WorkBuddy + HY3 搭了个AI漫剧智能体团队2.0](https://x.com/i/article/2112367747854454784) · 2026-10-20

### @justloveabit（loveabit）：写 HTML 出视频——HyperFrames 爆款短视频流水线实操

**核心提炼**
- 解决什么问题：AI 生视频贵且不可控——HyperFrames 是"Write HTML, Render Video"的开源框架（92386★、Apache-2.0），让 Agent 写 HTML 生成视频：标题淡入、背景缩放、数据柱状图、口播字幕全是代码，改一行字就是改一版视频。
- 核心用法（4 步）：1) 装 skill：`npx skills add heygen-com/hyperframes`；2) 给 Agent 一句话需求（如"10 秒产品介绍视频"），它写出带标题淡入、背景缩放、数据柱状图、口播字幕的 HTML；3) 三类场景有现成 Prompt 模板：产品类（15 秒竖版：标题淡入、背景动态模糊、价格按钮动画）、数据类（CSV 柱状图竞赛动画 30 秒，配解说字幕）、口播类（竖版动态字幕，60 秒内）；4) 本地渲染出片，15 分钟出第一条成片。
- 另一路直连用法（@linus11227，2026-11-16）：`npx hyperframes init my-video` → 让 Agent 改 index.html 的文字和时长 → `npx hyperframes render` 出片；适合反复改的产品介绍、数据播报；需 Node 22+、FFmpeg。
- 深挖补充（@xiaoanlab，2026-11-29 Article，全文经 fxtwitter API 直读核验；浏览器版"四步命令 npm install -g / --format mp4 / export --format html"与原文不符，已按原文重写；"近 4 万 Fork、800 多位贡献者"原文未见，不采用）：三种用法——Studio 应用（不想碰代码的人，免费版就能用，Pro 每月 25 美元加 25,000 credits，解锁 HeyGen Video 1、Seedance 2.5、Lyria 3 Pro）、编码 Agent（Claude Code、Codex、Cursor、Gemini CLI、Copilot，`npx skills add heygen-com/hyperframes`）、AI 对话里直接做（Beta，Claude/ChatGPT/Grok 连连接器，ChatGPT 要 Business/Enterprise 或 Edu 工作区）；四步 CLI：`npx hyperframes init my-video` → `cd my-video` → `npx hyperframes preview` → `npx hyperframes render`，前置 Node.js 22 以上和 FFmpeg；9 个 Skill：核心集 /hyperframes（渲染契约与整条生产循环，先规划再写 HTML）、/hyperframes-cli、/hyperframes-registry（约 450 个现成块和组件）、/media-use、/reverse-any-video（任意视频反向拆成可编辑工程）、/style-sampling（五种验证过的系列风格），按需 /figma、/slideshow、/remotion-to-hyperframes；frame.md 是品牌翻译层（同一套品牌 token 改写成 Agent 能直接拿去组装宣传片的版本）；每个工作区有 5 个免费项目；4 个 11 月真实翻车：#9033 Windows 渲染 abort（11 月 28 日，僵尸进程占了被复用的父进程 PID）、#8840 Studio 在 Windows 上启动就崩溃（11 月 25 日，未合上）、#8640 多片段组合预览卡在 Buffering（11 月 24 日，0.9.66–0.9.87）、#8892 桌面端 MCP 里 36 个工具掉了 35 个（11 月 26 日，工具名带点号、Antigravity 不认）；已修 #9032 着色器转场在 Chrome 157+ 上失效（11 月 28 日当天修好，渲染用的 Chrome 版本直接影响功能）。
- 什么时候用 / 常见坑：适合产品介绍、数据可视化、口播类短视频；省钱链路：本地渲染 + 本地 TTS（如 Kokoro）+ 本地图片生成，整条链路几乎零成本；它是代码驱动路线，画面靠排版和动画，拍不了真人实拍质感。

**适用场景**：产品/工具创作者、数据博主、想低成本批量出短视频的人。

**怎么用它搞钱**：产品介绍视频代做 / 数据可视化短视频接单。

**来源**：[@justloveabit](https://x.com/justloveabit/status/2111682519796166979) · 项目：[heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)（⭐92386 · Apache-2.0 · 更新于 2026-11-29）

### @zhu185178（Feicai）：Opus 5.5 当导演——开源工作流「广告分镜师」完整实战

**核心提炼**
- 解决什么问题：AI 广告片"导演"环节缺方法论——这套开源工作流 feicaiclub/ad-storyboarder（MIT）装在 Claude Code 里，Opus 5.5 当导演兼制片，接 Higgsfield（主力 Seedance 2.5）生成画面和声音；附带完整实战：给特斯拉 Roadster 做 41 秒概念广告，从开工到交第二版不到 6 小时。
- 核心用法（4 步）：1) 把工作流装进 Claude Code，六个 Skill（拷问需求、脚本、参考、生成、剪辑、自审）可单独调用；2) 主控只写 6 件事：需求问透、脚本定稿、参考齐全、每段过审、成片过门禁、交付——只在超预算/删文件/对外发布/动账号时停下来问人；3) 脚本拆段（本例 14 段、每段 1–5 镜头），美术资产全由 Agent 自备，先 480p 试拍开场再铺开；4) 只读审片员逐条抽帧查连戏（本例第一版挑出 6 处必须改），Studio 插件（/ad-studio）按时间码标记问题帧，第二版左右并排对照。
- 什么时候用 / 常见坑：七个实战技巧——不再手写提示词（沟通内容即项目上下文）；没有万能模型（人像用 Seedream/Nano Banana Pro/Midjourney，视频用 Seedance 2.5）；先 480p 试拍（5 秒镜头 1080p 80 积分 vs 480p 15 积分）；参考图要干净纯色背景；一定要有另一个 AI 当审片员；少用关键帧；运镜对了就别改提示词——剪辑是最便宜的修法。成本账：本例开工 1753 积分，两版交完剩 1.82；项目仅 7★ 刚开源，先跑通再量产。

**适用场景**：接广告/宣传片商单、想用 Agent 跑完整制作流程的创作者。

**怎么用它搞钱**：广告概念片代做 / 汽车/产品品牌方商单。

**来源**：[@zhu185178](https://x.com/zhu185178/status/2112127321905762500) · 文章：[我用 Opus 5.5 做了一条广告，这是完整教程](https://x.com/i/article/2112124221845598208) · 2026-10-19

### @Steel_web（Sophie_404）："agents make the thing that makes the video"——Claude Code 代码驱动动效管线

**核心提炼**
- 解决什么问题：传统动效制作困在时间线+关键帧里，改一版就要重新调渲染——这套"代码驱动"管线把视频制作变成写代码：Claude Code 当导演兼动画师，视频引擎+动画库+Blender 当渲染农场，"睡觉时也在渲染"。
- 核心用法（4 步）：1) 准备一个文件夹：spec.md（场景规格）+ assets/（素材）+ render.py（渲染入口）；2) 把文件夹交给 Claude Code，配好视频引擎、动画库、Blender；3) Claude 写场景（scene），引擎逐帧渲染，ffmpeg 合成音频；4) 要改版？直接改代码——"the edit is a git diff"，没有时间线、没有关键帧。
- 什么时候用 / 常见坑：适合动态图形/信息可视化/产品演示类视频，拍不了真人实拍质感；这是方法论分享帖（附 25 秒实拍演示视频），没有开源仓库——照着搭需要自己备齐引擎和 Blender；英文原帖，核心概念已提炼。

**适用场景**：动态设计师、想把"改稿"变成"改代码"的视频创作者、有代码动手力的人。

**怎么用它搞钱**：动态图形/数据可视化视频代做 / 把"agent 渲染农场"打包成工作室服务。

**来源**：[@Steel_web](https://x.com/Steel_web/status/2112802429821678034)（线程共 3 帖：25 秒演示视频 + 方法论 + 技术栈）· 2026-10-21

### @drahcir_rahl：Hermes Agent 端到端视频工具链——非视频专业者的开箱方案

**核心提炼**
- 解决什么问题：不是视频专业出身的人，面对一堆 AI 视频工具不知道怎么串成完整流程——这套 toolchain 把"常用的 agentic 工具"编排成一套端到端方案，让非专业的人也能跑完"采集→制作→后期"全流程。
- 核心用法（3 段架构，按仓库描述）：1) OpenScreen capture（录屏/采集）；2) HyperFrames authoring（HTML 代码驱动出片，库内已有 HyperFrames 条目可对照）；3) headless post-processing（无头后期处理）；三段"wired into one skill"——装成一个 skill，Agent 直接调用。
- 什么时候用 / 常见坑：适合想给自家 Agent 配"一键出视频"能力的开发者；仓库刚开源（1★、2026-10-20 更新），社区验证尚浅，先跑通再量产；仓库暂无明确 LICENSE，商用前注意授权；Shell 脚本形态，需要一定动手力。

**适用场景**：想给 Agent 加视频生产能力的开发者、非视频专业的 AI 创作者。

**怎么用它搞钱**：Agent 视频能力代建 / 非专业客户的"一键出片"服务。

**来源**：[@drahcir_rahl](https://x.com/drahcir_rahl/status/2112786295386693787)（线程 1/，附 150 秒演示视频）· 项目：[rahlquist/hermes-video-toolchain](https://github.com/rahlquist/hermes-video-toolchain)（⭐19 · 更新于 2026-11-11）· 2026-10-21

### @yuanliuwei（袁六伟｜一人AI公司）：暗黑数据科普视频 Skill——6 步流水线，B站百万播放款可复刻

**核心提炼**
- 解决什么问题：深黑底+橙红光晕+数字滚动的"暗黑数据可视化"科普片（B站动辄百万播放），过去要手绘+剪辑——这套 Skill 让 WorkBuddy/Codex/Claude 直接跑完：选题准入→找数据→脚本分章→场景部件→渲染配乐→质检，6 步全写在 Skill 里。
- 核心用法（6 步）：1) 选题三准入：有认知反差（"你以为 A，其实 B"）、有可查权威数据、无合规风险；2) 每章配真实数字，标机构/年份/样本量；3) 先写分镜时间表再写代码，铁律"每章时长=动画走完时间+0.8 秒"，样片因此只有 27 秒；4) 10 种场景部件按数据类型选（占比用圆环、对比用柱状图、趋势用曲线）；5) 先渲静帧检查→按 CPU 核数切 8 段并行渲染→ffmpeg 拼接（813 帧/8 核 Linux 不到 1 分钟）；6) music_gen_v2.py 生成原创氛围音（中频适配手机外放）→preflight.py 一次质检分辨率/码率/峰值/首帧封面。
- 什么时候用 / 常见坑：适合保险/健康/理财/教育等"有普遍误解+有权威数据"的行业；只依赖 ffmpeg/Pillow/numpy，不用商业视频软件；Linux 中文字体坑：font_finder.py 自动探测 Noto Sans CJK，ttc 简体中文在 index 2；保险理财强监管：只做科普不承诺收益；仓库今日刚开源（0★），先跑通再量产。

**适用场景**：保险/健康/理财从业者、知识科普号、想批量做数据可视化短视频的人。

**怎么用它搞钱**：保险/理财知识科普获客 / 数据可视化短视频代做。

**来源**：[@yuanliuwei](https://x.com/yuanliuwei/status/2112795034235834677) · 文章：[爆火的暗黑数据科普视频，Workbuddy/codex 轻松复刻](https://x.com/i/article/2112793728196694016) · 项目：[sixwei2025/dark-infographic-video-skill](https://github.com/sixwei2025/dark-infographic-video-skill)（⭐2 · MIT · 更新于 2026-11-15）· 2026-10-21

### @yuanliuwei：全网爆火的 Vibe 知识大赏，保姆级复刻教程

**核心提炼**
- 解决什么问题：上线 12 天 6 亿播放的"Vibe 知识大赏"（代码一帧帧画出来的知识动画）——这篇把复刻拆成可执行的保姆级 7 步：装进 Agent（WorkBuddy/Codex/Claude Code）→别急着写代码（先读 SKILL.md，题目到成片 9 步）→写分镜表→先拼图再渲染（--sheet 截帧拼图、--motion 抽 12 帧看转场，"至少改两轮再给用户看"）→渲染和配声音（--det 确定性自检、--jobs 4 四路并行；42 秒片子 3 分钟出完；audio.py 自动合成音效；输出 1920×1080/30 帧/带声 MP4）。
- 最值钱的一句："配图不是讲解"——翻车案例：第一版《折叠》讲蛋白质全片是星点折线，换任何文案都成立=配图；重做后镜头钻进红细胞找到一串珠子=讲解。字幕要被"演"出来（说"砍掉一半"屏上真盖住一半）；每个概念找一个认得的形象（一串珠子/红细胞/尺子/纸）。
- 什么时候用 / 常见坑：适合知识博主/一人公司/老师做 1–3 分钟横屏知识片；三次踩坑：python→python3、PEP 668→建 venv；依赖 playwright/numpy/scipy/Pillow/本机 Chrome/ffmpeg/SIL OFL 字体；仓库 484★（2026-10-13 更新），暂无明确 LICENSE，商用前注意授权；样片《折纸到月亮》42 秒，地月 384,400km（NASA）。

**适用场景**：知识博主、一人公司（产品原理介绍片）、老师（课前 30 秒概念片）。

**怎么用它搞钱**：知识动画视频代做 / 企业产品介绍片商单。

**来源**：[@yuanliuwei](https://x.com/yuanliuwei/status/2112799690911515041) · 文章：[全网爆火的 Vibe 知识大赏，保姆级教程](https://x.com/i/article/2112791105926279168) · 项目：[HeyChengC/vibe-knowledge-film](https://github.com/HeyChengC/vibe-knowledge-film)（⭐1345 · 更新于 2026-11-16）· 2026-10-21

### @yuanliuwei：用 Grok Bot 打造了一个短视频工作室，0 成员

**核心提炼**
- 解决什么问题：一个人如何撑起可控的短视频分发产能——7 条专线 Bot 矩阵：实验室探路 + 操盘手 1–6（心理/文哲/短剧/3D 地图/口播/宣传片）量产；人只回"是/否"验收成片，"人睡觉机器出片"。
- 四条硬产线（只写可核对的）：心理线——15–30 秒无人声纯字幕新风格，JSON 驱动 Remotion 产线；2026-10-20 一次排 10 条进抖音创作者中心定时发布，自动填标题/话题/挂配乐/勾 AI 生成声明；选题库 CSV 313 行。口播线——选题→口播稿→分镜→Voicebox 克隆声→逐字字幕→Mac 渲染→首帧封面→质检→桌面交付；upload_draft.py 连视频号助手自动发表。3D 地图线——MapLibre 三维地形+无头 Chrome 逐帧+ffmpeg；桌面 8 条 mp4，视频号"山河来电"已核实发出 4 条。宣传片线——武汉"一天时间线"电影航拍：18 关键帧→18 段动态镜头→约 80 剪辑点→Voicebox 克隆声，全程无人手剪。
- 组织方法：实验室先测形式、测通沉淀给操盘手量产；各操盘手维护"当前状态.md"；作者诚实边界：只写可核对的成片数/发出数，不编播放量涨粉曲线。
- 什么时候用 / 常见坑：适合想搭"0 员工短视频工作室"的一人公司/小团队；4 个 Skill 仓库均为今日开源（0★、MIT）：psych-kepu / 3d-map / dark-infographic / talking-head（均为 sixwei2025），先跑通再量产。

**适用场景**：一人公司、小团队、想自建分发产能的企业。

**怎么用它搞钱**：企业短视频代运营（城市宣传片/skill 交付/客户内容产能）/ Bot 矩阵方法论咨询。

**来源**：[@yuanliuwei](https://x.com/yuanliuwei/status/2112794126693396647) · 文章：[用Grok Bot打造了一个短视频工作室，0 成员](https://x.com/i/article/2112792268432199680) · 2026-10-21

### @yuanliuwei：爆火的心理科普视频，Workbuddy/codex 轻松复刻

**核心提炼**
- 解决什么问题：心理科普是长期流量（喵的心理课《泪失禁》449.9 万赞/109.6 万分享）+离成交近（壹心理 5300 万+用户）——这套 Skill 把 15–30 秒心理科普片做成 5 步流水线，WorkBuddy/Codex 可跑。
- 核心用法（5 步）：1) 选题：从人性母题出发（好奇与窥探/焦虑与安全感/控制感），挑多个账号反复做爆过的题，只留能用"一个机制"讲清的；2) 脚本分镜：只讲一件事、一种情绪，不给解决方法；钩子/现象/核心机制/互动题四段；结尾"你是 1 还是 2"选择题拉互动；3) 动画渲染：Remotion 代码化，第 0.01 秒插 3:4 竖屏大字封面，导出 1920×1080 静音成片；4) 抽帧自检：每秒抽一帧对清单查时长/封面/字幕/配色；5) 定时发布：挂 BGM、勾 AI 生成声明。人只做两件事：定选题、最后看一眼成片。
- 什么时候用 / 常见坑：适合心理/情感/成长赛道；"代码能复用=能批量"，需求大+能承接+可批量才值得做；仓库今日开源（0★、MIT）；作者声明：数据为 2026-10 公开页面所见，不承诺播放结果。

**适用场景**：心理/情感博主、心理服务机构、想批量做科普动画的人。

**怎么用它搞钱**：心理科普号矩阵 / 心理机构内容代运营（短视频是服务平台入口）。

**来源**：[@yuanliuwei](https://x.com/yuanliuwei/status/2112793414618038389) · 文章：[爆火的心理科普视频，Workbuddy/codex 轻松复刻](https://x.com/i/article/2112790294038994944) · 项目：[sixwei2025/psych-kepu-video-skill](https://github.com/sixwei2025/psych-kepu-video-skill)（⭐1 · MIT · 更新于 2026-11-15）· 2026-10-21

### @justloveabit（loveabit）：一句话让 Coding Agent 给你做 30 秒商业级产品宣传片

**核心提炼**
- 解决什么问题：给新产品做 30 秒宣传片，外包动辄几千上万、自己啃 AE 改个字要重导——huashu-motion Skill 装进 Coding Agent（Claude Code/Codex），丢一句"帮我给这个项目做个 30s 发布片"，全自动完成剧本→动效→配乐。
- 最绝的"指着画面改"：浏览器里所见即所得——标题字号小直接拖拽缩放、换主题色吸管一点全局更新、节奏不对时间轴拖关键帧；改完即时导出 4K/60fps 无损 MP4。
- 什么时候用 / 常见坑：适合独立开发者/一人公司的产品发布片；仓库 1194★、MIT（2026-10-19 更新），社区验证充分；环境要求 Node 22+、本机 Chrome 和 FFmpeg，作者称目前只在 macOS 实测；Codex 沙箱会拦本地预览和浏览器（评论区 @DotsonZion 实测）。

**适用场景**：独立开发者、一人公司、要频繁出产品宣传片的人。

**怎么用它搞钱**：产品发布片代做 / 独立开发者宣发服务。

**来源**：[@justloveabit](https://x.com/justloveabit/status/2112743359827902807)（附 GIF 演示）· 项目：[alchaincyf/huashu-motion](https://github.com/alchaincyf/huashu-motion)（⭐2743 · MIT · 更新于 2026-11-16）· 2026-10-21

### @xiaohu（小互）：XiaoHu AI 日报的视频版 Demo——Claude Code 全流程自动跑

**核心提炼**
- 解决什么问题：@小互（12.6 万粉）把自家 AI 日报做成视频版 Demo：内容抓取→动画效果→视频制作→剪辑，全由 Claude Code 自己完成；固定模板后可自动化，甚至每小时跑一次。
- 什么时候用 / 常见坑：适合资讯/日报类账号的视频化；动态模板与指导来自 @lemomo_ai；下一步是解决声音拟真（更像真人）；这是 Demo 验证可行性——模板+定时=无人值守资讯视频号。

**适用场景**：资讯博主、日报/周报类账号、想做自动化视频资讯的人。

**怎么用它搞钱**：资讯视频号矩阵 / 企业资讯视频代运营。

**来源**：[@xiaohu](https://x.com/xiaohu/status/2112748049609158836)（附 3 分钟演示视频）· 2026-10-21

### @lisenhai9999（AI搞钱小海）：我用 AI 做 YouTube Shorts，一个月赚了 1200 美金

**核心提炼**
- 解决什么问题：一条可复制的英文 Shorts 批量管线+真实收益账：GPT 生成冷知识文案（一天 10 条）→ElevenLabs 英文配音→Pika 生成画面→上传 YouTube 挂广告；标题用 AI 优化，点击率翻倍；首月 $200→第三个月稳定 $1500 左右。
- 什么时候用 / 常见坑：适合做英文科普/冷知识 Shorts 矩阵；赛道选择逻辑：冷知识"永远有流量"；该账号今日多条同模板 AI 生成内容，此篇因步骤/工具/产能/收益数据完整而收录——收益数字为作者自述，入库时自行权衡；Pika/ElevenLabs 均为付费 API，量产前先算账。

**适用场景**：想做英文 Shorts 矩阵赚广告分成的人。

**怎么用它搞钱**：英文 Shorts 矩阵跑广告分成 / 把这套管线做成代运营服务。

**来源**：[@lisenhai9999](https://x.com/lisenhai9999/status/2112796777346638262) · 2026-10-21

### @aisongman（AiSongMan｜AI Workflow Lab）：完全自動 MV 作成ワークフロー——Claude Code 当导演

**核心提炼**
- 解决什么问题：Claude Code 当"导演"，1 分钟男女对唱 MV（2K、带唇形同步）全自动跑完——人只做看片+指出修改点，一次没自己写过 prompt。
- 核心用法（6 步）：⓪ 人给曲+方向（"日系MV×K-POP感、男女2人、无舞蹈、1 分钟副歌结束淡出"）；① Claude 解析曲子（BPM/节拍/副歌位置；UVR 分离人声→Whisper 取歌词时间轴）；② Higgsfield 生成角色设定+分镜关键帧；③ MiniMax H3 参考视频生成（关键帧+角色图+人声参考做唇形同步；试作本机 ComfyUI 720p，正式 Higgsfield 2K；全片 18 镜/232 credits）；④ Claude 全片质检重做（运镜数值化、唇形按音程自动补正、NG 镜重拍）；⑤ Remotion 剪辑（卡 beat 剪辑、歌词 motion、副歌闪卡）；⑥ 人验收。
- 三个实战学：歌词转写先分离人声精度更高；运镜必须明写（orbit/crane/dolly），否则=静止画 zoom；参考图写"场所/光的参考"别写"按图来"，否则构图被锁死（同人双胞胎/相机不动）。
- 什么时候用 / 常见坑：适合音乐人/翻唱区/想批量做 MV 的人；Higgsfield 按 credits 计费，量产前先拿试作版（ComfyUI 本地 720p）验流程；日文原帖，核心已提炼。

**适用场景**：音乐人、翻唱/混剪区 UP 主、想接 MV 商单的人。

**怎么用它搞钱**：AI MV 代做 / 音乐人宣传片商单。

**来源**：[@aisongman](https://x.com/aisongman/status/2112789402053484904)（附 1 分钟成片）· 2026-10-21

### @ai_goge（Daniel.S）：Claude 被封后，我开始用 Cursor 做视频——Opus 5.5 + Remotion 12 官方 Skill 全流程

**核心提炼**
- 解决什么问题：Claude 账号被封后，用 Cursor 跑 Opus 5.5 + Remotion 做动画——从第一条提示词到导出 MP4 的完整实操记录，10 分钟跑通第一条。
- 开工前三条铁律：默认只预览不渲染（不明确说"渲染/导出/给我 MP4"，Opus 只开 Studio 预览）；配音默认走 ElevenLabs（要 API Key）；字幕用本机 GPU 跑 Whisper（免费，Mac 第一次要实测）。分工一句话：你出判断、Opus 写代码、Studio 预览、Remotion 出片。
- 10 分钟跑通：Cursor Agent 模式（不是 Ask）打开 ~/remotion-videos→读 remotion-best-practices 总路由→remotion-create→npx remotion studio 浏览器预览→src/ 写组件→Root.tsx 注册→说"渲染成 MP4"导出（也可点 Studio 右上角 Render 按钮）。
- 12 官方 Skill 地图：总路由 best-practices；create（新建，npx create-video --blank）；markup（80+ 特效，动画只能 useCurrentFrame()+interpolate() 驱动）；interactivity（Studio 直接拖改自动写回代码，省 token）；captions（本机 Whisper 逐词高亮）；maps / multimedia / docs / studio / render / saas（批量：Player/Lambda/自建渲染）/ upgrade。
- 路线规划：15 秒竖版金句卡跑通→沉淀成模板→加声音→批量（一份 JSON/表格放 10 条观点，脚本批量渲染 10 条视频）。
- 什么时候用 / 常见坑：适合想用 Cursor/Claude Code + Remotion 做代码化视频的人；技能装在 ~/.agents/skills/（Cursor）与 ~/.claude/skills/，版本 4.0.536 需与项目一致；小改 Studio 里拖、大改再找 Opus（省 token）；Agent 必须在正确文件夹里开，否则它会去别处建项目。

**适用场景**：想搭 Remotion 代码视频管线、不熟悉 React 的创作者。

**怎么用它搞钱**：金句卡/知识动画批量代做 / Remotion 管线搭建服务。

**来源**：[@ai_goge](https://x.com/ai_goge/status/2112731798811894180) · 文章：[Claude 被封后，我开始用 Cursor 做视频](https://x.com/i/article/2112717418980392960) · 2026-10-21

### @Decoded08：4 个 Prompt 把品牌 brief 变成 30 秒动态排印广告

**核心提炼**
- 解决什么问题：传统动效=时间线+模板库+一下午关键帧——4 个 prompt 把虚构品牌 POPSY 从文字 brief 做到 30 秒 kinetic-typography promo：浏览器里播放、可换字给任何客户、可录成视频文件。
- 核心用法（4 步）：1) Claude 写一页 brief（品牌/受众/6 个定时场景+每场景确切文案+每词动效+配色+字体），存 brief.md 当 single source of truth（每节拍 1–4 个词，文案多了再好的代码也救不了）；2) Claude Code 读 brief.md 写 index.html/style.css/script.js，打开即播（central timeline+固定场景时间，scrub/loop/record 才可靠）；3) 加控制与录制：播放/暂停/scrubber、16:9/9:16/1:1 切换、live text editor 换字、Record 导出 .webm（每种画幅都测一遍，竖屏会挤）；4) premium polish：overshoot easing、motion blur、film grain、beat-locked timing（polish 最后加，先盖 bug 只会更显眼）。
- 三个坑：屏上词太多、散乱 setTimeout（用 central timeline）、录制前不查画幅。
- 什么时候用 / 常见坑：适合小品牌 launch promo、Gumroad 卖可换字模板、月度剪辑包、YouTube 片头；工具只有 Claude（免费版够写 brief）+Claude Code+浏览器+空文件夹，无视频编辑器无模板无插件；英文原帖，附 YouTube 完整教程。

**适用场景**：接小品牌广告/宣传片的人、想卖可复用视频模板的人。

**怎么用它搞钱**：小品牌 launch promo 代做 / Gumroad 卖可换字模板 / 月度剪辑包订阅。

**来源**：[@Decoded08](https://x.com/Decoded08/status/2112781923500302726)（附 YouTube 完整教程）· 2026-10-21

### @GoSailGlobal（Jason Zhu）：16 个做视频 Skill 同题实测——只推 3 个

**核心提炼**
- 解决什么问题：16 个做视频的 skill 做同一条 15 秒宣传片，全部过关——但差别巨大：什么都不装的 Claude Code 也过关（4.4 分钟），说明 skill 的价值不在"能不能做"，而在时间/声音/长相。
- 实测数据（同题 15 秒片用时）：explainroo 2.0 分钟（最快）、不装 skill 4.4、Remotion 官方 4.5、onetake 8.5、motion-video-kit 21.8、hyperframes 23.5（最慢）；16 个里 9 个自己做了声音，6 个和不装的长得很像；只推 3 个。
- 什么时候用 / 常见坑：选型参考——先看这份实测再决定装哪个 skill，别盲目全装；16 条成片在 agentskillshub.top 可直接播放对比；GitHub 合集 zhuyansen/awesome-claude-video-skills（772★，2026-10-20 更新）；附 YouTube 高清版《Claude Code 做视频要装哪个 Skill？》；注：此 Jason Zhu 与 @zhu185178（Feicai）不是同一人。

**适用场景**：要在众多视频 skill 里选型的人、想评估 skill 真实水平的人。

**怎么用它搞钱**：按这份实测给客户搭管线做代建 / skill 选型咨询。

**来源**：[@GoSailGlobal](https://x.com/GoSailGlobal/status/2112801857144029440)（附 3:06 演示视频）· 合集：[zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills)（⭐2156 · 更新于 2026-11-16）· 2026-10-21

### @S1MP23503787（Visionary）：本地模型 AI 模特生成全流程——12GB 显存跑通图+视频

**核心提炼**
- 解决什么问题：RTX 5070（12GB 显存）本地跑通"想法→提示词→照片→换头/换发型/换姿势/换机位→360°环绕和舞蹈视频"全流程——新手向的 ComfyUI 本地化生产工作流，Codex 当搭建助手。
- 模型配置（INT8 量化+分阶段加载，12GB 显存的关键）：生图/编辑 Qwen-Image 2.1（INT8 ConvRot）+文本编码 Qwen3-VL 8B；换头 BFS Head V1.1；换姿势 Fisher Pose+VNCCS PoseStudio；换机位 QMA Camera Angles LoRA；视频 MiniMax H3 FL2VA Pruned（INT8）+360 Orbit LoRA；脸部修复 Director FaceRefine；Codex 查配置/读写工作流/排错。
- 完整流程：普通生图（先立住人物画面）→换头（BFS，跨服装场景保连续性）→换发型（文字直改免蒙版）→换姿势（骨架预设）→换机位（QMA LoRA 出多镜头）→360°环绕（H3+Orbit LoRA：首尾同一张图、768×768、73 帧、28 步）/跳舞（H3 图生视频：4 秒、448×448、24fps、8 步加速）→FaceRefine 自动检测跟踪重绘人脸→导出。
- 安装验证顺序：普通生图→单项编辑→H3 短视频→环绕→舞蹈→FaceRefine，每过一关保存可用版本；权重 huggingface.co/Comfy-Org/Qwen-Image-2.1、Comfy-Org/MiniMax-H3。
- 什么时候用 / 常见坑：适合想本地化部署 AI 写真/短视频产能的人（数据私有、不烧云 credits）；12GB 能跑≠全模型常驻，靠量化+分阶段加载+内存卸载；环绕视频属生成式结果，产品级几何展示仍需逐帧检查；脸部修复保留前后双版本对比挑。

**适用场景**：AI 写真/电商模特从业者、想本地化视频产能的工作室。

**怎么用它搞钱**：AI 模特写真代做 / 电商服装换模特服务 / 本地化部署咨询。

**来源**：[@S1MP23503787](https://x.com/S1MP23503787/status/2112798918094516435) · 文章：[利用本地模型，最大程度开发AI模特生成功能（新手分享版）](https://x.com/i/article/2112798521133068289) · 2026-10-21

### @awe0_io：Y2A-Auto——YouTube 扒片→AI 翻译→B 站/AcFun 一键发布的无人搬运流水线

**核心提炼**
- 解决什么问题：搬运号的人工链路（下载→翻译→压字幕→上传）太费人；这条无人流水线从 YouTube 扒视频、AI 翻译加字幕、内容审核、智能监控，到一键发布 B 站和 AcFun，全程不用动手。
- 核心用法（4 步）：1) 部署开源项目 fqscfqj/Y2A-Auto（GPL-3.0，3936★，2026-10-20 仍在更新）；2) 配好源站与目标站账号；3) 设定抓取规则、翻译与字幕参数；4) 开启智能监控，流水线自动跑。
- 什么时候用 / 常见坑：做搬运矩阵、跨平台分发时用；搬运有版权与平台合规风险，先确认内容授权再放大；监控告警要配好，别让违规内容自动发出。

**适用场景**：搬运号矩阵、跨平台内容分发、想零人工跑账号的人。

**怎么用它搞钱**：搬运矩阵号 / 跨平台分发代运营。

**来源**：[@awe0_io](https://x.com/awe0_io/status/2112872752059420714) · 项目：[fqscfqj/Y2A-Auto](https://github.com/fqscfqj/Y2A-Auto)（⭐5011 · GPL-3.0 · 更新于 2026-11-16）· 2026-10-21

### @linda6248130564（财经老王）：17 岁少年的 AI 短视频矩阵流水线

**核心提炼**
- 解决什么问题：一个人怎么做 12 个 YouTube Shorts 频道——整套 AI 流水线：Claude 产出选题 → ElevenLabs 生成配音 → CapCut 自动成片 → Python 脚本定时发布；不用拍摄、不露脸、不用手动剪辑。
- 核心用法（4 步）：1) 每条赛道独立运营、频道分开；2) Claude 批量产选题脚本；3) ElevenLabs 配音 + CapCut 模板化成片；4) Python 定时发布，全流程大部分自动。
- 什么时候用 / 常见坑：自述日工作 3 小时、日产 24 条、单频道月入 8k–1.5W 美元、月入 10W+ 美元——为发帖人自述收益，未经第三方核实，按经验打折看；矩阵号起量期适用，单账号精耕不适用。

**适用场景**：想做 Shorts/短视频矩阵、批量起号的人。

**怎么用它搞钱**：Shorts 矩阵号 / 批量起号代运营。

**来源**：[@linda6248130564](https://x.com/linda6248130564/status/2112819290416329041) · 2026-10-21

### @zdt0403（PigcW）：Remotion 批量做视频实测——把片子做成模板才是值钱用法

**核心提炼**
- 解决什么问题：代码做视频（Remotion）怎么从"做一条"变成"出一条产线"——核心判断：值钱的用法是把片子做成模板，从第二条起每条成本只剩一份 data.json 加几秒渲染；翻车基本出在数据（数字太长、没来源、标题太长），很少出在动画本身。
- 核心用法（7 步）：1) 建项目；2) Agent 先做一条满意样片（先写 story.md：一个观点、一个主数字、三拍）；3) 冻结成模板（文字数字全从 props 读、时长/延迟/缓动集中到 timing.ts、画幅由 props.format 决定）；4) 定数据规范（每个数字必须带 source，数字/标签/单位分开写）；5) 批量脚本（bundle 一次，循环：预检→选 composition→渲关键帧→渲成片）；6) 验收脚本（静帧扫安全区、ffprobe + blackdetect + freezedetect 查黑段冻帧，不过的进 failed 文件夹）；7) cron 定时跑，人只看拼图抽检。
- 什么时候用 / 常见坑：实测数据——JSON 进→12.5 秒竖版、Node API 渲染 6.9 秒、冷打包 10.1 秒/有缓存 1.4–2.4 秒；每周一期×52 期×3 画幅=156 个文件，全年渲染约 25 分钟；许可——个人/非营利/≤3 人营利公司免费（含商用），超 3 人公司须买授权；发布不建议全自动，数据类视频错一个数比晚发一天麻烦；成本账（转述未核实）：3 分钟科普片全代码成本不到 0.5 美元。与 @ai_goge 的 Claude+Cursor+Remotion 帖为不同作者、不同角度（实测+验收脚本+成本账），属增量干货。

**适用场景**：资讯号、数据号、知识号的周更栏目；会 React 的小团队。

**怎么用它搞钱**：卖"每周能自己出片的模板"（作者原话：别卖"帮你做一条 AI 视频"）/ 数据栏目代运营。

**来源**：[@zdt0403](https://x.com/zdt0403/status/2112889851934892120) · 文章：[Remotion 批量做视频实测长文](https://x.com/i/article/2112889829860188160) · 2026-10-21

### @SPCXBTC（米奇 Mickey）：《AI 短剧交战手册》——成本、工具、团队、分账公式一篇拆完

**核心提炼**
- 解决什么问题：AI 短剧到底赚不赚钱、怎么干——一篇整合多家媒体报道与从业者案例的合成长文，拆了成本、工具、团队配置、流量换收入公式和死法。
- 核心用法（7 要点）：1) 成本账：AI 漫剧约 800–1200 元/分钟，AI 仿真人剧整部约 6–10 万元，同体量真人剧 50 万元以上（约为真人 1/5 到 1/10）；2) 工具链：视频生成即梦 Seedance 2.0/2.5、Vidu、可灵 3.0，全流程 Agent/平台（小云雀短剧 Agent、巨日禄、昆仑天工、可梦 AI），Suno 配乐、豆包/ChatGPT 写分镜提示词；3) 团队：真人剧组约 40 人→AI 剧组 10 人以内甚至两三人；4) 收入公式：利润 ≈（有效时长 × 单价 × 系数）−（算力 × 抽卡倍数 ＋ 人力 ＋ IP ＋ 投流），分账按时长不按播放量；5) 实操：选现成 IP 改编→先做 3–5 集样片测数据→单集 1.5–3 分钟→钩子前置→锁角色一致性→先备案→做系列不做单部；6) 风险：下架（未备案/题材合规）、单价下滑、卖课晒收益陷阱；7) 结论：这是低成本试错公式不是暴富公式，真正赚钱的是能连载、合规、做得快的 1%。
- 什么时候用 / 常见坑：合成长文非一手实测，部分数字为单一来源或作者推算（如单价、ROI），看趋势不看精确值；2026 年 4 月 1 日起 AIGC 微短剧先备案后上线，仿真人还需人物授权和三视图。

**适用场景**：想入场 AI 短剧/漫剧的团队和个人、做选题判断的人。

**怎么用它搞钱**：AI 短剧/漫剧制作接单 / 剧本改编代运营。

**来源**：[@SPCXBTC](https://x.com/SPCXBTC/status/2112886505446236346) · 2026-10-21

### @Justin_lords：AI 电商广告素材自动化管线——竞品拆解到自动拼接

**核心提炼**
- 解决什么问题：电商广告素材要高频产出、人工剪辑跟不上——四步管线：①找 TikTok/Meta 竞品爆款广告，喂给 Gemini 拆解 hook、叙事结构和逐场景视觉提示词；②用 Seedance、Kling 或 OmniFlash 生成视频片段；③UGC 口播钩子用 ElevenLabs 变声做得更真实；④用自定义 FFmpeg 或 Claude MCP Premiere Pro 连接自动拼接，省掉手动剪辑。
- 核心用法（4 步）：按上面四步走，素材生产从"一条条剪"变成"喂竞品→出成片"。
- 什么时候用 / 常见坑：成本账（作者自述）：$500/条 UGC vs 几美分到几美元/条 30 秒 AI 素材，$2–5/天产出多条；帖子结尾带关注引流，方法部分实质成立、营销话术自行过滤；Gemini 拆解质量决定下限，先拿跑通的爆款喂。

**适用场景**：电商卖家、广告投手、代运营团队的素材部门。

**怎么用它搞钱**：电商广告素材代制 / 测品素材包。

**来源**：[@Justin_lords](https://x.com/Justin_lords/status/2112883550697779545) · 2026-10-21

### @zhu185178（Feicai）：Codex Agent 全流程做视频——人只负责选题和脚本

**核心提炼**
- 解决什么问题：Agent 做视频能不能端到端——管线五阶段：找素材→旁白声音克隆→剪辑→视频包装→统一调色，人只负责选题/脚本，其余全部由 Codex 完成；视觉包装已提炼为可重复使用的通用设计。
- 核心用法：模型配置 GPT-6 Astra、推理开 max；同一套视觉包装换主题稳定输出。
- 什么时候用 / 常见坑：成片帖，完整教程作者预告后续更新；与本账号早档"Opus 5.5 广告分镜师"是不同工具链（Codex vs Opus 5.5），互为对照。

**适用场景**：想用 Codex 跑完整视频制作流程的创作者。

**怎么用它搞钱**：知识/科普视频代制 / 栏目化内容代运营。

**来源**：[@zhu185178](https://x.com/zhu185178/status/2112886367566873005) · 2026-10-21

### @zhu185178（Feicai）：Opus 5.5 vs Codex 做视频效率对比——差 3 倍

**核心提炼**
- 解决什么问题：两个 Agent 做视频到底差多少——效率对比数据：Opus 5.5 约 1–2 小时 vs Codex 6 小时+，效率差 3 倍；方法论：主题/脚本→视频 + 通用包装视觉组件，换主题稳定输出。
- 核心用法：科普/知识类选题优先用 Opus 5.5 跑，平台（抖音/小红书/B 站）正在推知识大赏系列，门槛下降是流量窗口。
- 什么时候用 / 常见坑：为 Codex 全流程帖的前传，两帖各有增量；效率数据为作者单次实测，换选题可能浮动。

**适用场景**：Agent 视频选型、知识区账号起号。

**怎么用它搞钱**：知识大赏系列账号 / 测评类内容。

**来源**：[@zhu185178](https://x.com/zhu185178/status/2112867047889924220) · 2026-10-21

### @Steel_web（Sophie_404）：motion designer agent studio——spec.md+assets/+render.py，edit 就是 git diff

**核心提炼**
- 解决什么问题：把 Claude Code 从聊天机器人变成"睡觉时也在渲染的工作室"——技术栈极简：一个文件夹 = spec.md + assets/ + render.py，Claude 写场景、引擎逐帧渲染、ffmpeg 合成音频；没有时间线、没有关键帧，edit 就是 git diff。
- 核心用法（3 要点）：1) 迭代免费："把运镜放慢"不是给外包提需求，而是改一个参数，一夜跑 200 个同镜头变体，成本只是 token；2) 实验量是新的能力天花板；3) 管线不是"AI 做视频"，而是"agent 做那个做视频的东西"。
- 什么时候用 / 常见坑：主帖与"agents make the thing that makes the video"线程（午档已收录）同源，本条为作者自回复链补充的架构与迭代成本论，增量入库；三条 elaboration 下各有 1 条嵌套回复未深挖，现有实质已足。

**适用场景**：动效设计师、想搭个人渲染工作室的创作者。

**怎么用它搞钱**：动效模板/片头代制 / 个人工作室接单。

**来源**：[@Steel_web](https://x.com/Steel_web/status/2112802427330040259)（作者自回复链：技术栈/迭代成本/端到端 dossier）· 2026-10-21

### @XunDavid80270：租 4090 跑开源 MiniMax H3——15 秒片 8 分钱，但 94 倍口径偏大

**核心提炼**
- 解决什么问题：API 按条计费贵、批量跑片烧钱——这篇长文把"租卡跑开源模型"这笔账按官方价重算了一遍：15 秒片用 Seedance 2.0 mini（720P）约 7.5 元，租一张 4090 跑开源 MiniMax H3 只要 8 分钱；但 94 倍的口径偏大，同档对比应是 43–53 倍。
- 核心用法（7 步）：1) AutoDL 选 RTX 4090 24GB，系统内存 64GB（32GB 是底线），数据盘留 100GB；2) ComfyUI v0.30 以上，H3 走核心节点；3) 从 Hugging Face 拉剪枝版权重（两个扩散模型各约 21GB、32B 文本编码器约 15.7GB，加两个 VAE）；4) 启动时加参数防内存被文本编码器吃光；5) 先跑 1 条 5 秒测自己真实耗时，别拿博主的 125 秒/15 秒自述去算账；6) 把工作流存成 API 格式 JSON，交给 Claude Code 批量改提示词、排队提交；7) 早上先删废片再关机——AutoDL 开机即计费。
- 什么时候用 / 常见坑：三笔隐形账——搭环境的时间也计费（约 63GB 权重下载调参都在烧钱）；废片率决定真实单价（作者估 1/3 可用→0.24 元/条）；本地 15 秒基本只能开 832×480，1344×768 会爆显存，720P 以上商单仍要回 API；变现先过 5 问（主角情节结局是否真不一样、有无固定角色栏目、一天发几条、合成内容披露、许可覆盖地区），结论是"一天筛出 3 条最好的发"，而不是 600 条全发。

**适用场景**：想低成本批量跑片、算清本地 vs API 账的人。

**怎么用它搞钱**：本地批量跑片筛精品发矩阵号 / 批量出片代运营。

**来源**：[@XunDavid80270](https://x.com/XunDavid80270/status/2117242182352437642) · 文章：[8分钱 vs 7.5元：一张4090一天跑600条AI视频](https://x.com/i/article/2117240551829360642) · 2026-11-02

### @PixelAigc：muse 一键出 300 秒长视频——提示词、旁白、封面、发布文案一次给齐

**核心提炼**
- 解决什么问题：长视频要分段做、旁白封面文案分开搞——这条做法是一段提示词交给 muse，约 50 分钟出 300 秒视频，同时完成旁白文案提取（方便二次配音）、3 款封面、6 个平台的发布文案和一份总结说明。
- 核心用法（3 步）：1) 输入一段长视频提示词，让 muse 一次跑完生成；2) 拿到成片后直接取它提取的旁白文案做二次配音；3) 封面和多平台文案现成可用，接上发布功能即可实现全自动更新。
- 什么时候用 / 常见坑：适合知识、讲解类长视频一稿多发；提示词全文在原帖截图中，本档未逐字转录，只按图片说明提炼流程，照抄前先看原帖截图核对提示词结构。

**适用场景**：做长视频、想一稿发多平台的创作者。

**怎么用它搞钱**：长视频批量生产 + 多平台分发接单。

**来源**：[@PixelAigc](https://x.com/PixelAigc/status/2117246105679441970)（转发原帖：https://x.com/PixelAigc/status/2117171724936777914）· 2026-11-02

### @superfang119（方知微）：H3 提示词环节工具——LightX2V 的 H3 Prompt Rewriter（Ref2VA）

**核心提炼**
- 解决什么问题：H3 参考素材越加越多，提示词越写越乱——LightX2V 这个基于 Qwen3.8-27B 微调的模型专门改写 H3 音视频提示词，不直接生成视频，帮你理清"谁是谁、怎么拍"。
- 核心用法（3 步）：1) 看着参考素材写：结合参考图片、视频抽帧和你的要求，补充人物、场景、动作与声音描述，不只是把短句拉长；2) 把参考关系写清楚：谁的外观来自哪张图、动作参考哪段视频、哪些保留哪些修改，用明确的主体和素材编号组织；3) 把需求展开成分镜：按镜头安排动作、运镜、对白、环境音和配乐，描述按英文规范输出，台词、歌词和画面文字保留原语言。
- 什么时候用 / 常见坑：适合用 H3 Ref2VA 做多角色短片、参考素材生成和视频编辑、想把提示词编写流程标准化的人；两个上手提醒——它不是 ComfyUI 即插即用节点，官方示例需单独部署 vLLM 服务；示例脚本每条视频默认只抽 8 帧，音频只提供标签、不读取声音内容，不能当完整音视频理解工具。

**适用场景**：H3 多参考短片创作者、提示词环节想标准化的人。

**怎么用它搞钱**：H3 多角色短片代做 / 提示词标准化服务。

**来源**：[@superfang119](https://x.com/superfang119/status/2117257434754679028) · 模型：[lightx2v/MiniMax-H3-Prompt-Rewriter-Qwen3.8-27B-Ref2VA](https://huggingface.co/lightx2v/MiniMax-H3-Prompt-Rewriter-Qwen3.8-27B-Ref2VA) · 2026-11-02

### @Manorgw：AID Studio——短剧生产串成一个平台，剧本到成片预览一站跑完

**核心提炼**
- 解决什么问题：短剧环节散在多个工具里、人工接力慢——开源项目 AID Studio 把短剧生产串成一个平台：剧本创作→角色/场景→智能分镜→图片生成→视频生成→AI 配音→成片预览，一个工作台基本从头跑到尾。
- 核心用法（3 步）：1) 部署后在工作台里从剧本创作起步；2) 角色/场景资产、智能分镜、图片与视频生成、AI 配音按链路往下走；3) 文本、图片、视频、语音各类模型可接不同的模型，成片预览后导出。
- 什么时候用 / 常见坑：适合搞 AI 漫剧、AI 短剧的创作者；项目 1275★、MIT 协议，2026-11-03 仍在更新，部署前先看仓库说明确认模型接入方式。

**适用场景**：AI 漫剧、AI 短剧创作者和小型工作室。

**怎么用它搞钱**：漫剧/短剧批量代做 / 短剧生产工作台代建。

**来源**：[@Manorgw](https://x.com/Manorgw/status/2117374692587717044) · 项目：[shijue-aid/aid-studio](https://github.com/shijue-aid/aid-studio)（⭐1434 · MIT · 更新于 2026-11-15）· 2026-11-03

### @XunDavid80270：Flow 免费档 50 积分——先做对 6 张关键帧，2 天额度出 1 条 50 秒短片

**核心提炼**
- 解决什么问题：免费额度抽卡抽光、手里只剩对不上的碎片——这篇按 Google Flow 官方价目拆了一条 50 秒 AI 神话短片的 7 步做法：每天 50 积分不结转，Veo 3.1 Lite 10 积分/条（4/6/8 秒同价），一天最多 5 条 8 秒镜头，骨架来自 @Decoded08 的 71 秒希腊神话短片教程。
- 核心用法（7 步）：1) 选题选神话、寓言、历史冷知识这类自带故事的题材；2) 让 Claude 或 Gemini 一次写出故事 + 6 镜分镜表，角色用 5 个固定关键词描述、每镜原样复用；3) Gemini 生图先出角色设定图，再逐镜出 6 张关键帧，并排验脸型、发型、披风颜色、盾牌花纹，对不上就重出单张；4) Flow 里用首帧/素材生成视频逐镜出片，输出数量调成 1、选 Lite、时长 8 秒，动作拿不准的先用 Gemini Omni Flash 360p（8 秒 6 积分）试动作；5) Google AI Studio 里用 Gemini TTS 配旁白；6) ffmpeg 统一 720×1280、24 帧拼接，旁白与压低到 15% 的配乐混音、烧录字幕；7) 发布前自查：免费档无 1080p 超分、AI 披露规则、忌模板化重复内容、音乐版权、只用原创或神话人物。
- 什么时候用 / 常见坑：积分计划按每镜平均 1.5 次算：6 镜×1.5×10 + 2 次 360p 测试×6 ≈ 102 积分，约 2 天额度，第 3 天留作重抽缓冲；结论是"每 2 天出 1 条精品"，不适合日更量产；三个坑——一次请求出 2 条视频扣双份；免费账号在北京时间 22:00–次日 01:00 高峰期可能无法生成，生成放白天；官方两页对订阅门槛说法不一致，以登录后积分提示框为准。

**适用场景**：零成本起步做 AI 短片、想用免费档打样的人。

**怎么用它搞钱**：免费档打样接单 / 神话历史系列号起号。

**来源**：[@XunDavid80270](https://x.com/XunDavid80270/status/2117406096973316268) · 文章：[50积分/天：7步用Flow免费做一条AI神话短片](https://x.com/i/article/2117404290918584320) · 2026-11-03

### @Rk1ngggg（R&K）：做 AI 视频先选路线——判据不是效果，是要不要跨镜头一致

**核心提炼**
- 解决什么问题：分工精修还是模板批量，选错路线返工全花在修补上——这篇给了一个选型判据：不看效果好不好，只看成片需不需要跨镜头一致。角色贯穿的 MV、连续剧情的短片走分工；一次性的口播、知识切片，套模板批量够用；中间地带最难受，想一致又只用模板。
- 核心用法（3 步）：1) 分工线按"这一步能不能用代码写死"切：灯光强度、特效触发点、切镜时间挂在同一份参数和同一条时间轴上，改一处整条时间轴跟着变，能写死的写代码，剩下不确定的再交模型；2) 批量线先定验收标准再选模型：方案设计交给 Claude 和 ChatGPT，批量执行丢给 flash 模型，最后按清单一条条过；3) 批量活真正耗时间的在筛——先想清楚什么算能发，再谈一天出多少条。
- 什么时候用 / 常见坑：适合搭管线前做选型、避免"又要一致又要模板"的返工坑；作者自声明视频这条线没亲自跑过、是按工作流路子推的，分工细节当选型参考、不当实测结论。

**适用场景**：搭视频管线前选型、接批量单前定路线的人。

**怎么用它搞钱**：按选型给客户搭管线 / 批量短视频代运营。

**来源**：[@Rk1ngggg](https://x.com/Rk1ngggg/status/2117210010241372670) · 2026-11-02

### @Manorgw：短视频工厂——桌面端批量生产，文案到字幕一条线跑完

**核心提炼**
- 解决什么问题：在线生成一次只给几秒预览、批量出片慢——开源项目"短视频工厂"走桌面端批量生产的路子：把提示词和分镜素材喂给它，文案、TTS 配音、自动混剪、字幕生成串成一条线，多个任务连着处理。
- 核心用法（3 步）：1) 准备提示词和分镜素材；2) 让它一把跑完口播文案→配音→混剪→字幕；3) 批量任务连着处理，适合持续出内容的创作者。
- 什么时候用 / 常见坑：适合产品种草、治愈语录、泛知识这类内容，跨平台运行（Windows、macOS、Linux）；它更像一条自动化生产线，重点是把现成素材高效加工成片，创意策划那摊事不全包；项目 6031★、AGPL-3.0 协议，2026-11-03 仍在更新。

**适用场景**：手头有素材库、想把视频产能拉起来的持续出内容者。

**怎么用它搞钱**：批量短视频代运营 / 矩阵号产能服务。

**来源**：[@Manorgw](https://x.com/Manorgw/status/2117112968143921433) · 项目：[YILS-LIN/short-video-factory](https://github.com/YILS-LIN/short-video-factory)（⭐6451 · AGPL-3.0 · 更新于 2026-12-11）· 2026-11-02

### @zdt0403（PigcW）：faster-whisper 自动字幕实测——先加词表再换模型，附一条命令出 SRT 和成片

**核心提炼**
- 解决什么问题：本地给口播视频自动加字幕，工具名总认不对、行太长断在奇怪处——作者在自家机器上把 faster-whisper 来回跑了一百多遍，结论是：真正决定字幕能不能直接用的，是两处设置和一张词表，模型大小排在后面。
- 核心用法（4 步）：1) 加词表：把频道常说的工具名写进 terms.txt（作者 24 个词），用 hotwords 参数传进去——small 模型 100 处专有名词认对从 65 升到 89，收益大于升一档模型；large-v3-turbo 不加词表在干净音频上反输 small + 词表、耗时还翻倍；2) 线程别开满：int8 开 8 线程在作者 Xeon 机上吐空/乱码且不报错，默认 4 线程正常，换机器先拿 30 秒音频做 float32 vs int8 对账；3) 重切规则：逐词时间戳 + jieba 分词，一行最多 20 个汉字宽、最长 4.5 秒、只在词间断，标点或 0.25 秒以上停顿优先断；4) 兜底检查：VAD 找"有人声却无字覆盖 ≥2 秒"的漏段区间报警，再接一道替换表（fix.tsv）管"每次都错成同一个样子"的词。
- 什么时候用 / 常见坑：一条命令出 SRT 和烧录成片，51.8 秒视频 12.7 秒跑完、不要显卡；局限作者先摆明：音频是合成的、没有真人口音吞字和语速变化，真人口播错字率只会更高；词表救不回的词（如 ffmpeg 在作者测试里 52 次无一次认对）靠替换表；作者不建议输出不看就直接发。

**适用场景**：口播、矩阵号批量出视频的字幕环节。

**怎么用它搞钱**：口播剪辑单的字幕环节提效 / 按分钟算钱的字幕服务加价项。

**来源**：[@zdt0403](https://x.com/zdt0403/status/2117144059630297406) · 文章：[faster-whisper 自动字幕实测：加张热词表，名词认对 65→89](https://x.com/i/article/2117144021931876352) · 2026-11-02

### @PixelAigc：超长视频不是生成出来的，是生产出来的——拆段、锁人、逐段生成、全片质检、组装、整段配音

**核心提炼**
- 解决什么问题：一句超长提示词直出长视频不现实——作者的结论是超长视频靠一条流水线：拆段→锁人→逐段生成→全片质检→组装→整段配音，核心是"锁人"，即人物特征先固定。
- 核心用法（3 步）：1) 先拆到每一段，人物卡固定；2) 逐段生成、全片质检；3) 组装成片、整段配音。
- 什么时候用 / 常见坑：作者用这套方法跑的例证：1300 秒《故乡》、640 秒《五猖会》、500 秒《从百草园到三味书屋》、1010 秒《阿长与山海经》；作者自称 muse 已跑 30 多部、每部超 60 秒、累计 110 多分钟，内容覆盖唐诗、宋词、古文、小说、散文、情景剧，"全网最多"为作者自称，不当事实引用；后续跟帖承诺展开完整工作流，本条只收主帖结论。

**适用场景**：做长视频、经典改编系列的创作者。

**怎么用它搞钱**：长视频系列代做 / 经典 IP 改编内容。

**来源**：[@PixelAigc](https://x.com/PixelAigc/status/2116511077202833801) · 2026-10-31

### @guanmo_ai（观默）：工业级混合工作流——Midjourney 定调、H3 生成动态、DaVinci 做 HDR 收尾

**核心提炼**
- 解决什么问题：只靠提示词抽卡，画面通透感上不去——这篇拆解了一支奇幻海岸视频背后的工业级混合工作流：Midjourney 定调→MiniMax H3（接入 ComfyUI）生成动态→DaVinci Resolve 后期调色与 HDR 处理，通透感的核心在最后一步。
- 核心用法（3 步）：1) 跳出纯抽卡思维，补齐后期最后 10%：主流直出多为 SDR、动态范围有限，不如用达芬奇接管色彩管理与高光细节；2) 善用 HDR 的硬件表现力：HDR 调色后配 10-bit 编码与正确的色彩空间规格导出，在兼容的平台与屏幕上看才有物理亮度优势；3) 暗部托底与空间比例尺：拉高高光的同时，用高明度的群青与紫调稳住暗部层次、避免死黑，再在宏大海岸与巨墙前放一个骑单车的微小人物做视觉锚点，撑开史诗感。
- 什么时候用 / 常见坑：适合追求电影质感的独立创作；结论是"AI 决定素材生成效率，传统影视工业的调色管线与审美积淀决定质感上限"——后期环节不能省。

**适用场景**：追求电影质感、想靠画质拉开差距的创作者。

**怎么用它搞钱**：高质感广告/宣传片溢价接单。

**来源**：[@guanmo_ai](https://x.com/guanmo_ai/status/2116465563434385576) · 2026-10-31

### @Manorgw：Hypit——参考视频驱动的 Agent 管线，改文字就能换人换画面换文案

**核心提炼**
- 解决什么问题：拆解参考视频、批量改编全靠手工——Hypit 是开源视频 Agent 系统，能接上不同的 AI Agent 把视频制作串起来，玩法是参考视频驱动的复刻式管线。
- 核心用法（4 步）：1) 丢一个参考视频进去，交给 Agent 分析；2) 视频的结构和内容被自动拆解；3) 人物、画面或文案想换，文字改一改就行；4) 整条流程继续让 Agent 自动往下跑。
- 什么时候用 / 常见坑：适合琢磨短视频结构、快速产出不同主题内容版本的人；2026-10-21 的 7 套 Skills 选型地图中已有 Hypit 一句话提及（擅长拆爆款、一条内容批量生成变体），本条补 4 步玩法，增量入库；项目 27564★、LICENSE 未识别，2026-11-03 仍在更新，商用前先确认授权。

**适用场景**：做爆款拆解、多版本改编的创作者和团队。

**怎么用它搞钱**：爆款结构拆解服务 / 多版本批量改编代运营。

**来源**：[@Manorgw](https://x.com/Manorgw/status/2115835551018623252) · 项目：[hypit-ai/hypit](https://github.com/hypit-ai/hypit)（⭐30013 · LICENSE 未识别 · 更新于 2026-11-16）· 2026-10-29

### @XunDavid80270：Higgsfield 包周卡算账——129 美元 Ultra，7 天跑满 14 条 20 秒成片才回本

**核心提炼**
- 解决什么问题："7 天无限 Seedance 2.5"听着像免费，实际是包周卡——这篇把官方活动说明、价格博客和 fal 价格页翻了一遍，结论是：能不能回本不看价格，看你排队排多久。
- 核心用法（7 步）：1) 开卡前先备料：写好 14 条以上的 20 秒镜头表，每条一段提示词存成文档；2) 先出首帧：用现有生图工具把每条首帧图做好，别等开卡后再想画面；3) 选对套餐：月付要 720P 最低选 Ultra（月付 Pro/Plus 没有视频、Max 仅 480P，年付 Ultra 到 1080P），先在价格页确认卡片写明 Seedance 2.5 无限与分辨率；4) 生成前打开 Unlimited 开关、分辨率选在套餐覆盖范围内，否则照样扣积分；5) 只在网页上用：MCP、CLI、Canvas 等都不算无限；6) 排队接力：一次只能跑一条，快出完时排好下一条，睡前留一条最长的；7) 记到期日：第 6 天把剩余镜头排完。
- 什么时候用 / 常见坑：回本线按 fal 价算：20 秒 720P 约 9.24 美元，129 ÷ 9.24 ≈ 14 条；盈亏线按每天守 4 小时×7 天算，平均每条超 2 小时就亏（有用户自述首条等 4 小时，未核实）；Ultra 另含每月 3000 积分，不只 7 天无限；无限模式走标准队列、速度无保证，且禁自动化、共享账号与转卖；活动措辞面向新用户，老用户先看价格页卡片再下单。

**适用场景**：手头有确定单子、能保证 7 天守时间的人。

**怎么用它搞钱**：7 天窗口集中赶单 / 批量素材交付。

**来源**：[@XunDavid80270](https://x.com/XunDavid80270/status/2116878141641597240) · 文章：[129美元 vs 14条回本：无限Seedance值不值](https://x.com/i/article/2116876891189661696) · 2026-11-01

### @cug_denghy（邓红宇）：给孩子做小学语文讲解视频——1 分 54 秒、15 镜的绘本式图片视频全流程

**核心提炼**
- 解决什么问题：给二年级孩子讲课文，画面要动、内容不能错、后面每一课还能复用同一套流程——作者的第一集选统编版二年级上册《我是什么》，成片 1 分 54 秒、15 个镜头，作者自己先说明：这不是真动画，是"插画 + 配音 + 轻微推拉镜头 + 字幕"拼出来的图片视频。
- 核心用法（5 步）：1) 先核课文再动笔：电子课本抓取失败后换三个来源交叉核对原文，改写只缩短句子、不改事实，超纲拓展要标出来请老师判断；动手前先写一份内容禁忌清单（不做危险动作、不画恐怖画面、无品牌广告、不说焦虑话术、洪水只出现在台词里不画出来、全程标 AI 辅助生成），写进人物配置和审核清单；2) 人物先锁定再出图：全部角色设定收进一个配置文件，改人物只改这里；先出白底三视图加表情的设定图，作者确认后每个镜头都把设定图当参考图喂进去，锁定外形；只改外形就重生设定图和相关镜头、只改音色就只重配台词，没受影响的全部复用；3) 脚本和分镜分开审：每句台词不超过 15 个字、整集只围绕"‘我’到底是谁"一个核心问题，屏幕大字只用简单字、难字加拼音；结构是谜语开头、中间停 3 秒倒数让孩子自己想、结尾留问题；分镜表按镜头写清编号、时长、画面、出场角色、台词和屏幕字，台词脚本由分镜自动导出，审脚本只看这一份；4) 出图、配音、合成各有省钱的死规矩：镜头提示词 = 画面描述 + 出场角色长相描述 + 统一画风 + "不要文字"（AI 画字常错，字一律后期加字幕），本集 21 次生图（3 张设定图 + 15 张镜头 + 3 张重做）约 10 分钟；配音用免费语音合成，按"文字 + 音色 + 语速 + 音调"缓存，改哪句只重配哪句，首尾静音切掉、句间统一留 0.35 秒，成片从 2 分 39 秒压到 1 分 54 秒；合成一条命令跑完：首末镜模糊图做片头片尾卡、奇偶镜头交替推近拉远（缩放 1.0↔1.12）、说话人分颜色字幕、屏幕大字顶部居中黄边、右上角常驻 AI 标识，合成约 1 分钟、本集零费用；5) 三道人工关 + 混合升级路线：脚本对照课本核字词拼音、设定图确认后锁定、成片按清单逐项打勾等老师签字；下一步按需分档——大多数镜头走轻量动（推拉、视差分层、眨眼张嘴小动作，便宜且角色绝不变形），只有 3–5 个"变化"和"揭晓"类关键镜头用图生视频（首尾帧控制），数学则改用代码画动画。
- 什么时候用 / 常见坑：适合课文讲解、绘本式科普这类"讲清楚比动起来重要"的内容；作者老实列出的毛病要先知道：小水滴在两个镜头里长出小脚、个别颜色偏绿、没有背景音乐、"冰雹"读音需人工听一遍、2025 新版课本未核纸书；长段旁白配一张不动的图会拖、揭晓时刻没音效会平，这些是 v2 要修的点。

**适用场景**：小学课文讲解、绘本式科普、系列化教学视频。

**怎么用它搞钱**：课文讲解系列号 / 教辅视频代做。

**来源**：[@cug_denghy](https://x.com/cug_denghy/status/2117509625247592558) · 文章：[用 AI 给孩子做了一集小学语文讲解视频（全流程公开）](https://x.com/i/article/2117460161367580672) · 2026-11-03（注：浏览器报告所称的另一套工具链未出现在文章正文中，本条以文章原文为准；文章图片中的流程图细节未逐字转录）

### @egguy7（EGGUY）：小说改短剧的工业化转译——动作解耦 + 国内外双模式

**核心提炼**
- 解决什么问题：原著小说很精彩，丢给 AI 改剧本却全是假大空的心理独白和油腻旁白；视频生成时一句话堆几个动作，人物直接融化变形、多手多脚——作者把自用的转译引擎开源，盯的就是这两个痛点。
- 核心用法（4 步）：1) 模式先分流：国内短剧走抖音/快手节奏——黄金 3 秒强冲突、第 30 秒递进施压、第 60 秒强爽点、片尾卡断章钩子；出海微短剧走英文角色名 + 中文场景动作 + 地道美语对白（附中文潜台词注释），国内导演和配音能秒懂、海外观众看着不违和；2) 动作强制解耦：杜绝"一边翻滚一边拔剑顺便后空翻"这类复杂长句，拆成原子级视觉节拍——一个微镜头只承载单一主动作，动作必须闭环（开启→执行→闭合），并显式标记视线轴与角色相对站位；3) 四步流水线去 AI 味：切除纯心理独白→转化为外化肢体和道具动作→提炼每场戏的戏剧动机（目标–阻碍–代价）→标准电影级排版输出；4) 按 Agent 平台与视频模型适配：项目自述适配各大 Agent 平台，动作解耦就是为了让视频模型"照着卡片拍"。
- 什么时候用 / 常见坑：适合网文改编短剧、尤其出海微短剧（ReelShort / DramaBox 方向）；项目 8★、MIT 协议，2026-10-31 仍在更新，星数低、按方法价值收录——上马前先跑一集看解耦后的节拍是否真贴合自家模型，帖内配图的细节本档未逐字核验。

**适用场景**：网文改编短剧、出海微短剧创作者和小型改编团队。

**怎么用它搞钱**：网文改编短剧代做 / 出海微短剧剧本转译服务。

**来源**：[@egguy7](https://x.com/egguy7/status/2117503526389882982) · 项目：[egguy886/write-screenplay-skill](https://github.com/egguy886/write-screenplay-skill)（⭐12 · MIT · 更新于 2026-11-14）· 2026-11-03

### @XunDavid80270：散装 AI 素材拼片——先问 5 个问题，再按真实时长写旁白、排剪辑表、出字幕和拼接命令

**核心提炼**
- 解决什么问题：AI 素材抽完了，手里还是几段对不上的碎片——这段可直接贴给任意 AI（能跑命令的 Agent 也行）的后期剪辑助理提示词，不先猜时长、不先动素材，流程是：量真实时长→旁白按秒配字→生成字幕→给拼接命令→抽帧验片。
- 核心用法（5 步）：1) 先问清再开工：一次只问一个问题，按顺序问清讲什么和发哪个平台、素材几段和文件名、画幅与目标时长、旁白语言与配音方式及配乐来源、花钱与发帖由谁执行、电脑是否装好拼接工具，复述确认后才开始；2) 时长只认实测：先给一条测素材命令，让用户把每段素材的时长、分辨率、帧率、有无音轨贴回来，之后所有时长只用贴回的真实数字；剪辑顺序表按镜头写清编号、文件名、内容、入点、出点和保留秒数，开头 3 秒放最抓人的画面，崩坏处（手指、脸、多余文字）直接剪掉并标出剪掉的秒数；3) 旁白按保留时长配字：中文语速按每秒约 3–4 字估算，每镜一到两句、最后一句留悬念或给结论，写完报总字数和估算总时长；配音真实时长贴回来后，旁白比画面长就删字（不硬加速超 1.1 倍），比画面短就在镜头间留空；4) 字幕和拼接命令成套出：字幕按旁白真实时长切分，每条不超过 2 行、每行中文不超过 16 字，避开画面下方 15% 的平台按钮区；拼接命令按顺序编号、每条附一句说明——统一分辨率和帧率、按入点出点裁剪、按顺序拼接、旁白与压低到约 15% 的配乐混音、烧录字幕，所有输出写新文件名，绝不覆盖或删除原始素材；5) 成片检查只改不合格那一步：给命令核对成片时长、分辨率和音轨，再抽 6 张截图检查字幕挡脸和错字，用户贴回结果后逐项判合格、不合格或待确认；发布前再过配乐商用、AI 生成内容标注（以平台官方帮助页为准、不凭记忆下结论）、同系列每条要有新内容这三项。
- 什么时候用 / 常见坑：适合手头已有 4–8 段、每段 5–10 秒的散装素材，想拼成一条能发的竖屏短片的人；硬性红线要照抄：不编造时长、播放量和收入等数字，没贴回的一律写"待确认"并告诉怎么查；不承诺能爆能涨粉；任何花钱、扣积分、上传素材、发帖、私信的动作都先问用户、明确同意才算数；本条为主帖加评论区完整提示词的提炼，提示词原文见原帖评论区。

**适用场景**：已有散装 AI 素材、想快速拼成片的短视频创作者。

**怎么用它搞钱**：散装素材拼片代剪 / 短片后期流程模板服务。

**来源**：[@XunDavid80270](https://x.com/XunDavid80270/status/2117447195959918657) · 评论区完整提示词：[https://x.com/XunDavid80270/status/2117447517281354086](https://x.com/XunDavid80270/status/2117447517281354086) · 2026-11-03（主帖 10:42、评论 10:43 北京；主帖引用的 Flow 免费额度文章为早档已收条目，不重复计）

### @sunbaolong_2001（有趣的80后程序员）：Pika H3 Flex 上 ComfyUI——4090 上 5 秒片 29 秒出，附 6 条在线工作流

**核心提炼**
- 解决什么问题：本地跑 H3 既要快又不能脸漂移——Pika 刚发布的 H3 Flex for ComfyUI 走两阶段渐进采样管线，作者在 RTX 4090 上实测：5 秒视频 29 秒、10 秒视频 61 秒出片，跨场景切换时没有"通用 AI 脸"漂移，面部细节丰富，能做拳击连招、跳跃旋转、特技空翻这类复杂连续动作。
- 核心用法（3 步）：1) 选工作流：评论区给出 6 条在线工作流——首帧转视频、参考转视频两条主线，各带注意力优化版和两阶段采样版，另有一条参考转视频的两阶段隐空间放大版，按"有没有参考图、要不要放大"挑；2) 本地跑：按作者实测口径，5 秒约 29 秒、10 秒约 61 秒（RTX 4090，作者自述速度、未独立复测）；3) 取工作流文件：评论区另附工作流与提示词工程下载（作者个人仓库的工作流目录），在线工作流走 RunningHub 页面（原帖评论含推广邀请参数，本库只记原帖链接、不附带邀请参数）。
- 什么时候用 / 常见坑：适合已有 4090、想在本地快速出 H3 成片的人；注意这条以速度展示和工作流清单为主，正文没有分步操作细节，上手前先看工作流文件里的节点说明；与早档已收的"4090 租卡跑开源 MiniMax H3 成本账"不是同一条内容。

**适用场景**：本地 ComfyUI 用户、H3 短片批量出片的人。

**怎么用它搞钱**：本地快速出片代做 / H3 工作流搭建服务。

**来源**：[@sunbaolong_2001](https://x.com/sunbaolong_2001/status/2117454228033785896) · 评论区工作流清单：[https://x.com/sunbaolong_2001/status/2117455090797928692](https://x.com/sunbaolong_2001/status/2117455090797928692) · 2026-11-03（主帖 11:10、评论 11:13 北京；浏览器报告漏列第 6 条工作流、主帖时间约 11:00 已按时间戳纠正）

### @Alinsees（Alin A）：AI 视频小白指路（一）——3 条变现路 × 3 条画面路线 × 6 层工具架构的全局选型地图

**核心提炼**
- 解决什么问题：新手卡在起点——不知道钱从哪来、不知道工具对应哪个环节、装上报错就放弃；作者把 GitHub 上 30 多个开源项目按"3 条路线、6 个层级"理成一张全局地图，先立认知框架再动手。
- 核心用法（5 步）：1) 变现三条路先定：平台分成（按播放量给钱、靠条数和完播率）、带货（画面里挂车、按成交拿佣金，商品视频不需要真人出镜）、接单（现金流最快，一条几十到上千，OPC 平台按分钟交付成片，AI 短剧是接单那条线的上游）；2) 画面路线先分清：AI 直接生成（质感上限最高，但只能反复生成挑能用的、业内叫"抽卡"，成本按秒算）、素材库拼贴（几乎零成本，但文案对不准、风格难统一，适合批量泛资讯和口播）、代码画画面（完全可控、模板建好后批量一百条的渲染成本约等于一条，适合科普教学），三条可混用、但主画面不能选错；3) 六层架构对号入座：剪辑合成（底座是 FFmpeg）→素材生成→渲染引擎→成品中台→技能包→Agent 编排，前四层是生产环节、后两层是横跨整条链的组织方式；4) 选型看维护不看星：作者筛掉 21 个仓（6 个停更超一年、4 个半停滞、2 个无 LICENSE 等），收录线是三个月内有推送，每个项目卡片补"坑"一栏（来自 README 原文、许可证正文、已知 Issue）；5) 成本账先算：云端 API 的 1080p 约每秒 0.08–0.15 元、2 分钟成片约 100–130 元（Toonflow 官方口径：2 分钟约 130 元，其中视频 120 元）；自己跑则要好显卡，6GB 显存只是能勉强开工的地板。
- 什么时候用 / 常见坑：适合还没选路的新手、想从接单或带货起步的人；作者点破的两个误区要先知道：星数只反映关注度、跟能不能用和能用多久是两件事；一键生成看着牛、但客户要的是稳定交付，拿它自己做账号还得另学选题与运营；AI 短剧正从拼产量转向拼质量，个体的机会在产业链里找一个有真实需求、能持续收费、又不容易被自动化直接替代的位置。

**适用场景**：AI 视频新手、想从接单或带货起步的个人创作者。

**怎么用它搞钱**：OPC 平台接单按分钟交付 / 带货商品视频 / 平台分成养号。

**来源**：[@Alinsees](https://x.com/Alinsees/status/2117531259261813107) · 文章：[AI 视频小白指路（一）：钱怎么赚、路怎么走、工具怎么选？](https://x.com/i/article/2117524873777922048) · 2026-11-03（文章全文经 fxtwitter API 直读核验；成本与星数为作者整理口径）

### @PixelAigc（PixelAIGC）：最稳的 H3 工作流——低配电脑跑 MiniMax H3 的 ComfyUI 工作流包

**核心提炼**
- 解决什么问题：低配电脑跑 H3 怕跑不动；作者称绝大部分自己的 MiniMax H3 视频都通过这套工作流完成，8G 的 4080 和 12G 的 3060 均没问题。
- 核心用法（3 步）：1) 仓库含首尾帧视频生成、文生视频、图生视频、Turbo LoRA 等工作流，另有分辨率总控面板；2) 按"有没有参考图、要不要放大"挑工作流；3) 照工作流里的节点说明改参数出片。
- 什么时候用 / 常见坑：适合本地 ComfyUI 用户、低配显卡想跑 H3 的人；仓库 130★、暂无 LICENSE，商用前先确认授权；评论区另有 3060/4070 实测参数（浏览器侧读取、未经 API 逐条核验，仅作参考）。

**适用场景**：本地 ComfyUI 用户、低配显卡想跑 H3 的人。

**怎么用它搞钱**：本地低成本出片代做 / H3 工作流搭建服务。

**来源**：[@PixelAigc](https://x.com/PixelAigc/status/2117537769912414535) · 项目：[pixelaigc/ComfyUI-MiniMax-H3-Workflow](https://github.com/pixelaigc/ComfyUI-MiniMax-H3-Workflow)（⭐474 · 暂无 LICENSE · 更新于 2026-11-16）· 2026-11-03

### @superfang119（方知微）：Infinite Creation——小说一键转长视频的本地 Agent 自动化流水线

**核心提炼**
- 解决什么问题：长篇小说变几十分钟视频，要逐镜头写提示词、生成素材、剪辑，人工环节太多；这个项目把小说、剧本到长视频的整个生产流程交给本地 Agent 自动完成，不限时长。
- 核心用法（4 步）：1) 输入小说或剧本，Agent 自动完成故事拆解、人物设定、场景素材、分镜脚本，再调用 ComfyUI + MiniMax H3 逐镜生成视频；2) 一致性靠三件套：人物圣经、风格指南、场景站位表，管理人物、服装、道具、语音等素材，减少不同镜头之间的人物和空间位置漂移；3) 多 Agent 接管流水线：支持 Codex CLI、Claude Code、Gemini CLI、Qwen Code、Cursor Agent、Grok Build 等，通过 MCP 接管创作流程，内置 35 个 Skill，新增 ComfyUI 工作流可自动生成对应技能；4) 附赠代码电影工作台「无限·秩影」：内置 66 种视觉风格模板，上传图片、视频、音频等素材，让 Agent 用 Three.js 和 FFmpeg 编写渲染代码、直接制作风格化视频，不需要 ComfyUI。
- 什么时候用 / 常见坑：适合想把小说做成漫剧、连续剧情、故事解说、AI 纪录片，以及希望搭建本地自动化视频生产流水线的创作者；本地门槛要先算清：作者给出的参考配置是 12GB+ 显存、32GB+ 内存、150GB 硬盘空间，还需要 Node.js 22+、pnpm 9+、Bun、FFmpeg，并提前安装 ComfyUI、模型和配套工作流；视频按镜头串行生成，整片耗时取决于镜头数量；作者建议先从短篇小说练起、用低配置 GPU 先跑单集测试，再扩展到长视频。

**适用场景**：小说推文、漫剧、连续剧情、故事解说、AI 纪录片创作者，想搭本地自动化生产线的人。

**怎么用它搞钱**：小说推文 / 漫剧批量代做 / 本地自动化产线搭建服务。

**来源**：[@superfang119](https://x.com/superfang119/status/2117543981446058211) · 项目：[SwotAtmk/infinite-creation](https://github.com/SwotAtmk/infinite-creation)（⭐347 · MIT · 更新于 2026-11-16）· 2026-11-03

### @superfang119（方知微）：知微学导演 12——长视频镜头连续性：故事状态表 + Motion Context OFF/ON 对照选片

**核心提炼**
- 解决什么问题：单镜头都好看、拼起来故事断裂；上一轮《新生》复盘发现脸清楚了、人物仍可能不像同一个人，这次转查两处接缝：故事连续性（人物与地点接续）而非单镜头质量。
- 核心用法（5 步）：1) 先写故事状态表：把 64 段整理成每段承担什么功能、进入和离开时是什么状态、人物或观众已经知道什么、还有哪些关系不能确认，改编选择另记；2) 返工范围出片前固定：051 替换局部 [0,72) 共 72 帧、063 替换局部 [114,180) 共 66 帧，合计 138 帧，范围不含右端点，不把生成余量顺手塞入正片；3) Motion Context 对照：技术入口来自 ComfyUI-H3-Motion-Context 项目，只把解码后的前镜画面接入 context_frames；两处各一个固定种子、各做 OFF/ON 首样，不按结果更换种子；4) 选片看整窗不看首帧：手机窗 ON 在新窗口约 2.58 秒处从暖卧室硬切成工业地面，落在必须使用的前 72 帧内故淘汰、选 OFF；反应窗 ON 入口更贴前镜的半笑、但后半段张口过大，仍选 ON、后半段偏差保留；5) 两处选片都记"局部接受、保留偏差"，不改成整体通过，也不由清晰的人脸认证全片身份一致性。
- 什么时候用 / 常见坑：适合做长视频、连续剧情、被跨镜跳戏拖慢交付的创作者；OFF 的完整输出也有问题（余尾切出了工业靴子画面），接受的是前 72 帧、不能把余尾问题藏掉后宣称整段成功；上下文只去掉已知的上下各 4 像素制作补边、恢复 1664×928 画幅，没有缩放、也没有输入音轨；重叠上下文不能再算成新生成内容。

**适用场景**：长视频、连续剧情创作者，被跨镜跳戏拖慢交付的人。

**怎么用它搞钱**：长视频连续性品控服务 / 漫剧精修代做。

**来源**：[@superfang119](https://x.com/superfang119/status/2117586539161264280) · 文章：[知微学导演12｜镜头都拍完了，故事为什么接不上？](https://x.com/i/article/2117554606825971713) · 工具：[NikoDemon80/ComfyUI-H3-Motion-Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context)（⭐1370 · GPL-3.0 · 更新于 2026-11-14）· 2026-11-03（注：浏览器报告所称"ON 更优"与原文不符，实际两窗一 OFF 一 ON 且均保留偏差，本条以文章原文为准）

### @jarvis11x（Jarvis｜AI 商业实验室）：Muse 生成视频工具实测——一句话脚本拆 N 个 10 秒镜头、批量抽卡 + 自动选片拼长片

**核心提炼**
- 解决什么问题：Muse 单次生成只有 10 秒左右、角色一致性难保证；作者实测的这套 GitHub 开源工具把一句话故事脚本拆成 N 个匹配 Muse 10 秒镜头，批量抽卡生成候选分镜，再自动选片、终审、二次剪辑，最后拼成长镜头出片，作者称其核心价值在批量候选 + 自动选片环节、而非单次生成。
- 核心用法（4 步）：1) 一句话故事脚本拆成 N 个 10 秒镜头；2) 批量抽卡生成候选分镜；3) 自动选片 + 终审；4) 二次剪辑后拼成长片出片。
- 什么时候用 / 常见坑：适合用 Muse 做短剧、故事短片，被 10 秒长度与选片耗时卡住的人；帖内未给仓库链接、仓库名无法独立核验，本条只收方法流程；作者称"很好地解决了角色一致性问题"为实测自述、未独立复测。

**适用场景**：用 Muse 做短剧、故事短片的创作者。

**怎么用它搞钱**：Muse 长片代做 / 批量选片流程服务。

**来源**：[@jarvis11x](https://x.com/jarvis11x/status/2117594949436743934) · 2026-11-03（帖内无仓库链接，方法以帖文原文为准）

### @evals_ag（Evals）：一个 AI 导演 × 4 个视频模型——30 秒真人短片的多模型分工全流程

**核心提炼**
- 解决什么问题：单模型从头到尾拍 30 秒成片处处受限（拒拍、口型、一致性）；这篇实测用 1 个导演（Claude Opus 5.5）+ 4 台"摄影机"（Kling 4.0、Seedance 2.5、Veo 3.1、MiniMax H3 Max）各拍一条 30 秒成片、零人工剪辑，对照出可复用的分工管线。
- 核心用法（5 步）：1) 写任务书不写分镜：任务书只给使命（30 秒好莱坞真人版开场、3 秒钩子、结尾留悬念）、标准（要像真电影不像 cosplay）、交付物（30 秒 16:9 带声 MP4），其余 moment、分镜、音乐、对白全由导演定；2) 先定演员再开拍：用 Nano Banana Pro 生成一位原创无名演员的定妆照，每镜首帧都从这张定妆照起、再图生视频，MiniMax 导演还把演员写成选角表（年龄、发型、眼睛、颊痕、服装、头带）逐字复用；3) 8 段式骨架可直接套：0–4.5 秒极远景钩子 → 恶作剧 → 村民反应 → 权威呵斥 → 表情转折特写 → 悬崖日出背影 → 眼睛变红悬念 → 片名卡；4) 模型滤镜先测再排期：Seedance 拒拍 4 个带清晰面孔的镜头（2 个判"真人肖像"、1 个版权、1 个通用报错），导演当场换机——只有定场镜和眼睛镜用 Seedance，其余 4 镜改 Kling 3.0 Pro 补拍，结论是"有脸的片子先测滤镜、备好第二台摄影机"；5) 对白分工：Veo 3.1 原生出声 + 口型 + 环境音、只另加一层轻配乐，Kling/Seedance 故意躲口型（闭口特写配旁白、大喊拍背影），其余配音配乐走 ElevenLabs（同一角色全程同一 v3 音色、反派单独低沉音色）。
- 什么时候用 / 常见坑：适合想跑通"导演 + 多模型分工"拍 30 秒成片的创作者与小团队；导演自述缺陷：4 位导演都没真正"听过"自己的混音、只查了静帧与电平，MiniMax 版逐帧看仍像三个人；这是单片实测拆解、非批量生产管线，IP 题材的版权风险自担。

**适用场景**：想跑通"导演 + 多模型分工"拍 30 秒成片的创作者与小团队。

**怎么用它搞钱**：多模型分工成片代做 / AI 导演流程咨询。

**来源**：[@evals_ag](https://x.com/evals_ag/status/2117595155314430267) · 文章：[Seedance refused to film Naruto. Here's how an AI director made it anyway](https://x.com/i/article/2117593829784358912) · 2026-11-03（注：浏览器报告所称"改写提示词绕过拒绝"与原文不符，实际是换机补拍，本条以文章原文为准）

### @TanLuAI（探路AI）：ComfyUI 保姆级实操教程——节点 / 连线 / 工作流入门 + H3 官方模板拆解

**核心提炼**
- 解决什么问题：ComfyUI 部署只是第一步，打开满屏方块和英文参数令人头疼；这篇从节点和界面讲起、结合 H3 官方模板讲清每个参数是干什么的、怎么改，最后归纳常改、偶尔改、不用改三档。
- 核心用法（5 步）：1) 准备：ComfyUI 2.30.0 以上能跑 H3 的版本 + 主模型、文本编码器、视频与音频 VAE、快速模式 LoRA，界面先切中文；2) 核心流程只有五步：加载模型 → 写要求 → 定规格 → 采样 → 解码保存，采样是最核心的一步（模型从一团随机噪声开始、一步步去掉噪声得到画面）；3) 批次与缓存：批次数量 = 点一次运行排几次任务，随机种设"随机值"时批次填 3 能出 3 条不一样的结果、适合挑片，设"固定值"则 3 次输入完全一样；只有输入变了的节点才会重新运行（作者实测只改拼接位置：第一次 297 秒、第二次只要 14.7 秒）；4) H3 官方模板拆解：主体 21 个节点分 6 组（Models、Conditioning、Switch、Sampling、Decoding and create video），Switch 组就是快速模式开关——关着选原模型 20 步、开着选带 LoRA 的模型 8 步，K 采样器在 H3 模板里被拆到好几个节点上；5) 提示词规则：H3 模板没有反向提示词、也不用调 cfg，想要什么就写什么（别写"不要什么"，否则反而把禁止项带进画面），多镜头按时间点写（如 [Shot 2] At 00:03.500, the camera cuts to...），台词用 [Chinese] 包起来。
- 什么时候用 / 常见坑：适合 ComfyUI 新手、想从官方模板改起跑 H3 的人；资产面板删视频可能只是从列表移除、文件仍在 output 文件夹，硬盘满了要去服务器 output 文件夹确认；控件变灰说明已经连了线、数值由上游传入、手动改不了；什么都没改时点运行没反应，是因为固定种子下结果不会变化。

**适用场景**：ComfyUI 新手、想从官方模板改起跑 H3 的人。

**怎么用它搞钱**：ComfyUI 上手教学 / H3 本地部署搭建服务。

**来源**：[@TanLuAI](https://x.com/TanLuAI/status/2117599832495772034) · 文章：[分享一份 comfyui 的保姆级实操教程（附 minimax H3 官方模板拆解）](https://x.com/i/article/2117584638327889920) · 2026-11-03（注：浏览器报告所称"批量排队一次 10–20 条、加配音字幕 BGM 导出 1080p"未出现在文章正文中，本条以文章原文为准）

### @AGUI72678775（AGUI）：Google Flow + Veo 3.1 实战复盘——A6 暖金暗影风西安旅游 31.67 秒全流程

**核心提炼**
- 解决什么问题：AI 视频多镜头就变脸、场景崩塌、音画对不齐；作者用一套"人机协同"闭环跑通一条 31.67 秒电影级短片：人类定审美、Flow 渲染画面、Gemini TTS 出旁白、本地工程做装配校验。
- 核心用法（5 步）：1) 人机分工：人类负责四幕起承转合、视觉美学定调、防崩脸英文提示词与镜头规划；Flow（Veo 3.1）用 Characters 角色库与首帧垫图渲染 4 幕无声动作切片；Gemini 2.5 TTS 独立生成 48kHz 醇厚男声旁白；本地工程负责语速卡点对齐、侧链闪避混音、双行安全区字幕烧录；2) 四幕分镜：永宁门黄昏序幕 / 回民街人间烟火 / 大雁塔沉淀留白 / 城墙夜骑治愈升华，每幕 7.9 秒；3) 提示词避坑：动作运镜分离 + 强制静音演员（Silent non-speaking actor, closed mouth，作者称面部稳定性提升 90%），严禁在提示词里塞台词（否则 AI 强行生成口型、面部严重扭曲）；4) 稳定出片三定律：显式状态约束 + 上一幕角色图作 Reference 垫图锁基因 + 光影参数强化电影感（如 warm amber lantern, deep plum shadows）；5) 声音与字幕工程：台词略长于分镜时用无损算法微调（如 atempo=1.07）对齐切换点；人声期间 BGM 自动压到 -24 dB、停顿或转场时 300ms 内平滑浮升回 -16 dB、整片响度 -19 dBFS；字幕单行汉字 8–14 字、左右留 150–230px 安全余量、底部基线留 140px 避开平台按钮区、每行配深李色圆角底托加细黑描边。
- 什么时候用 / 常见坑：适合城市文旅短片、电影感竖屏短片创作者；作者结论：Flow + Veo 3.1 适合做电影感短片，但长片仍需分段生成再拼；下一期（成都夜游、重庆山城、敦煌莫高窟）只需替换台词分镜与 Flow 画面、即可高保真复用。

**适用场景**：城市文旅短片、电影感竖屏短片创作者。

**怎么用它搞钱**：文旅短片代做 / 城市系列号矩阵。

**来源**：[@AGUI72678775](https://x.com/AGUI72678775/status/2117601896911495482) · 文章：[Google Flow (Veo 3.1) 短视频实战复盘：A6 暖金暗影风西安旅游全流程](https://x.com/i/article/2117594193136918528) · 2026-11-03

### @zdt0403（PigcW）：成片之后分发才是流水线最容易被忽略的一环——social-auto-upload 本机实测

**核心提炼**
- 解决什么问题：成片剪完，分发还要逐个平台开后台填标题封面；作者判断：成片已在命令行/Agent 里时，分发该接 CLI + Skill，不是再装一个浏览器扩展。
- 核心用法（5 步）：1) 环境锁 Python 3.10–3.12（3.13 会被拒绝），uv 装包约 1.3 秒、再装 Chromium；2) 每个主力平台跑一次 login 扫码，cookie 落到 cookies/平台_账号别名.json，当密钥管、不提交、不群传；3) 发布前必跑 check，无 cookie 时 0.3 秒级失败拦住，不会开一堆浏览器窗再报错；4) 按平台分子命令 upload（图文/文章另有入口），标题简介放 YAML/JSON 让 Agent 读配置拼参数；5) 先 2–3 个有粉丝的号低频测，手动成功三次再写定时任务。
- 什么时候用 / 常见坑：适合成片已在本地脚本或 Agent 里产出、想把分发接进流水线的人；只做人手发布、一周三条的人继续用浏览器扩展更省事；18 个 Skill 文件在仓库里，是否进官方市场文档称还在推进，自己拷进 skill 路径更稳；README 能力表约 17 个平台方向，TikTok 无 sau 子命令、YouTube 定时开发中、知乎定时实验性，别把推文里的"一条命令发全网"写进 SOP；自动化上传可能触发风控，别拿它当违规矩阵加速器。

**适用场景**：日更/周更口播、知识博主，想把"剪完→分发"接成一条线的人。

**怎么用它搞钱**：矩阵号分发代运营 / 内容生产流水线搭建服务。

**来源**：[@zdt0403](https://x.com/zdt0403/status/2118230607943602535) · 文章：[social-auto-upload 本机实测：装包约 1.3 秒，没 cookie 0.3 秒拦住上传（附 Skill）](https://x.com/i/article/2118230544584421376) · 项目：[dreammis/social-auto-upload](https://github.com/dreammis/social-auto-upload)（⭐16568 · MIT · 更新于 2026-11-15）· 2026-11-16（文章全文经 fxtwitter API 直读核验；浏览器报告所称"50MB 上抖音约 40 秒、7/8 成功、先发 B 站"未在文章正文内出现，不采用）

### @somi_ai：讲解视频流水线最值得偷的一点——渲染完用 OCR 把自己的视频读回来核对事实

**核心提炼**
- 解决什么问题：代码画出来的讲解视频，屏上文字可能写错事实、标题卡停留不够观众读完，人工逐帧审片慢；这个 Claude Code skill 把自检写进流水线。
- 核心用法（3 步）：1) 一个选题进去，出带旁白的讲解视频，44 种艺术风格、全部用代码绘制；2) 渲染后用 OCR 把自己的视频读回来，逐一核对屏上文字与先调研好的事实表；3) 评论区补充（浏览器侧读取、未经 API 核验）：还会按评分标准给自己的产出打分、检查每张标题卡的阅读时间是否够观众读完。
- 什么时候用 / 常见坑：适合知识科普、产品原理解释类视频；自检只能发现问题，修还得回关键帧重来；库内已有同格式另一实现 vibe-knowledge-film（HeyChengC，1345★），本条是另一仓库 andyhuo520/vibe-knowledge，OCR 自检闭环为新增方法。

**适用场景**：知识博主、做代码绘制讲解视频的人。

**怎么用它搞钱**：知识动画代做 / 科普视频批量生产。

**来源**：[@somi_ai](https://x.com/somi_ai/status/2118237576624853090) · 项目：[andyhuo520/vibe-knowledge](https://github.com/andyhuo520/vibe-knowledge)（⭐673 · MIT · 更新于 2026-11-16）· 2026-11-16

### @Manorgw：AI 短剧开局先收好三个 GitHub 项目——魔因漫创 Moyin Creator + oowaoo（火宝短剧已在库内）

**核心提炼**
- 解决什么问题：AI 短剧想赶早下场，缺一个从剧本到成片能批量跑的工具；作者点名三个开源项目按场景分。
- 核心用法（3 项）：1) 魔因漫创 Moyin Creator：桌面软件，跟 Seedance 2.0 配合紧，剧本→角色→场景→导演→S 版、从剧本到成片一条龙批量出活，多镜头、要角色连贯的盯这个，4855★ AGPL-3.0 v0.2.9；2) oowaoo AI 影视 Studio：偏工业流水线，网文小说直接转视频，角色、场景、剧情、分镜、配音自己拆出来，搞小说改编、铺短剧矩阵的瞄这个，15015★，LICENSE 未识别；3) huobao-drama：扔一句话一个主题攒出整部短剧，改写、出图、配音、合成、字幕全兜住，库内已有条目（18088★），不重复计入。
- 什么时候用 / 常见坑：适合想批量出短剧、铺矩阵的人；Moyin 与 oowaoo 均为 AGPL/未识别授权，商用前先看清授权；oowaoo 仓库名实为 waooAI/waoowaoo，帖内简称 oowaoo。

**适用场景**：短剧团队、小说推文/漫剧矩阵号。

**怎么用它搞钱**：短剧批量生产 / 小说改编矩阵代运营。

**来源**：[@Manorgw](https://x.com/Manorgw/status/2118647831732924622) · 项目：[MemeCalculate/moyin-creator](https://github.com/MemeCalculate/moyin-creator)（⭐4855 · AGPL-3.0 · 更新于 2026-11-15）、[waooAI/waoowaoo](https://github.com/waooAI/waoowaoo)（⭐15015 · LICENSE 未识别 · 更新于 2026-11-29）· 2026-11-16（浏览器报告所称"Sume Director Studio"与原文不符，原文第三项为已在库内的 huobao-drama，本条以 API 原文为准）

### @KOF97AI：MiniMax H3 导演级工作流搬进 ComfyUI——文生/图生/首尾帧/参考视频/视频转视频一张画布跑通

**核心提炼**
- 解决什么问题：网页端反复倒腾参数、镜头多了管不过来；节点把文生视频、图生视频、首尾帧过渡、角色视频换人等核心控制能力封装起来，不同镜头生成与控制逻辑串在同一个画布里自动化跑通。
- 核心用法（3 步）：1) 拉取节点挂进自己的生片管线；2) 5 份工作流按需挑：T2V 文生、FL2V 首尾帧（只放首帧即作 I2V）、I2V 图生、R2V 参考素材生视频、V2V 按源视频时间轴逐段编辑/RV2V 源视频加参考图或音频（适合换人测试）；3) 批量出片、镜头连贯、多人多场景项目直接用。
- 什么时候用 / 常见坑：适合 ComfyUI 用户、批量出片与多镜头项目；帖内链接实为 huangserva/ComfyUI_MiniMaxH3_Director（1543★ Apache-2.0，自述为上游 AIMixer/ComfyUI_MiniMaxH3_Director 2817★ 的副本），浏览器报告所写"ComfyUI-MiniMax-H3-Workflow"仓库不存在（404），本条以 API 原文链接为准；需 ComfyUI 0.30+、MiniMaxH3Director 节点。

**适用场景**：ComfyUI 用户、短剧/多镜头批量出片。

**怎么用它搞钱**：H3 工作流搭建服务 / 批量出片代做。

**来源**：[@KOF97AI](https://x.com/KOF97AI/status/2118664112120991754) · 项目：[huangserva/ComfyUI_MiniMaxH3_Director](https://github.com/huangserva/ComfyUI_MiniMaxH3_Director)（⭐1543 · Apache-2.0 · 更新于 2026-11-16）· 2026-11-16

### @snakeace：AI 视频流水线最贵的一步不是生成，是错误传到了下一层

**核心提炼**
- 解决什么问题：前面环节的小错一路带到生成、越往后改越贵；作者给了一条免费全流程 SOP 的三条铁律（同类付费课据转述卖到近 20 万量级）。
- 核心用法（3 条）：1) 文字阶段能发现的错，别留到出图；2) 图上能发现的错，别留到出视频；3) 故事定稿后另开一个 agent 做盲审，别让同一个会话既写又批；花钱的步骤开跑之前，先把检查清单跑完一遍。
- 什么时候用 / 常见坑：适合任何多环节流水线，尤其外包/批量出片前；盲审必须另开会话，同一会话既写又批等于没审。

**适用场景**：所有多环节 AI 视频流水线，短剧/长视频/批量出片。

**怎么用它搞钱**：流水线品控方法论咨询 / 代运营质检环节。

**来源**：[@snakeace](https://x.com/snakeace/status/2118996840033001657) · 2026-11-16（正文经 fxtwitter API 直读核验；浏览器报告所写 Seedance/Fable 一句未在原文内出现，不采用）

### @l1483705（开坦克的贝塔）：从零设计 AI 短剧流水线，先分成四层

**核心提炼**
- 解决什么问题：从零搭短剧流水线不知从哪下手、流程越跑越乱；作者先把整条线分成四层，再谈自动化。
- 核心用法（4 层 + 2 条纪律）：1) 内容层：剧本、人物、分镜、对白；2) 生成层：图片、视频、语音、字幕；3) 管理层：文件命名、任务状态、错误记录；4) 交付层：质量检查、剪辑、导出；n8n 或 Coze 负责其中适合自动化的数据传递与任务编排；不要把所有任务塞进一个巨大的工作流；模块越清楚，出错时越容易找到原因。
- 什么时候用 / 常见坑：适合从零搭短剧流水线、已有流程越跑越乱的人；先分层再自动化，别一上来就写巨型工作流。

**适用场景**：短剧团队、一人公司搭生产管线。

**怎么用它搞钱**：短剧流水线搭建咨询 / 自动化代运营。

**来源**：[@l1483705](https://x.com/l1483705/status/2120342498077778168) · 2026-11-16

### @PixelAigc（PixelAIGC）：单人 AI 流水线做双语抒情 MV——豆包写词｜Suno 作曲｜H3 成片｜Image 2.5 封面｜剪映剪辑

**核心提炼**
- 解决什么问题：单人做音乐 MV 全流程怎么跑通、双语分发数据差在哪；作者以《无借口的错》中英文双版 MV 复盘整条链路。
- 核心用法（5 步）：1) 词曲：豆包按热点舆论蓝本、当事人视角写词、定华语抒情流行曲风，Suno 生成旋律与人声；2) 视频：按歌词断句裁成 10 秒以内 mp3，角色图 + 音频交本地 Minimax H3 参考生视频，按歌曲节奏情绪规划镜头运镜、实现真人对口型与情感表达；3) 封面：Image 2.5 生成，色调构图贴合歌曲内核；4) 后期：剪映做字幕对齐、音频调校、转场与节奏微调；5) 分发：先发中文版多平台，8 小时后起量再做英文版（豆包翻译改写歌词 + Suno Remix 同曲调英文歌）。
- 数据反差（作者自述）：视频号英文版 43 万多、中文版 12 万多；X 中文版 40 万、英文版 2 万；中文版 10 万播放后被限流、93 条疑似搬运被限流；全网自发搬运超 100 个；结论：语种、平台生态、受众习惯会直接改写传播结果，别一套素材直接多平台分发。
- 什么时候用 / 常见坑：适合音乐 MV、热点改编、双语分发；风险：视频用了真人照片作参考图，涉肖像权授权问题，平台限流已有先例；泛流量作品可能影响专业账号定位；浏览器报告所称"H3 参数分辨率 0.6/步数 6/Turbo LoRA、90% H3 + 10% Seedance"未在文章正文内出现，不采用。

**适用场景**：音乐 MV、热点歌曲改编、双语账号。

**怎么用它搞钱**：音乐 MV 代做 / 热点改编批量生产。

**来源**：[@PixelAigc](https://x.com/PixelAigc/status/2120389249338146886) · 2026-11-16（文章全文经 fxtwitter API 直读核验）

### @swordBluesy（剑的 AI 实验室）：n8n 视频工作流烧钱不在生成，在报价/重试/等待三处——三道防线

**核心提炼**
- 解决什么问题：示范跑一次没问题、量产就翻车：事后才知道价格、重试重复扣费、视频要等几分钟、单一请求等不到；解法是全程只用内置节点搭三道防线。
- 核心用法（4 步）：1) 先报价：花钱前先问价，报价免费、什么都没创建也不扣费，超预算就停；同一流程只换模型，5 秒竖版一个模型报 1 美元出头、另一个只要 0.35 美元，价格会变、每次改参数都重报价；2) 重试不重扣：创建请求带防重扣钥匙和写死的最高价，同一份内容重试只回原任务、不重复扣费，超最高价就失败；千万别开自动重试，创建超时、对方其实已接单，重试又生一支、扣两次钱；3) 慢慢等：视频要等一到几分钟，别一个请求从头等到尾，每 20 秒查一次状态、成功才下载，循环设 20 分钟上限防死循环；失败的任务不收费，下载链接会过期、拿到就存；4) 等视频两路：本地开发走轮询（简单、不用公开网址），量大走回呼（省运行次数，但要公开网址、收到后自己再查一次状态）；先拿免费模型零元把整条流程跑通，再换付费模型。
- 什么时候用 / 常见坑：适合 n8n 批量生视频、量产前控成本的人；收藏清单：密钥凭证集中管、花钱前先报价、创建带防重扣钥匙与上限、先免费跑通再换付费。

**适用场景**：n8n 批量视频、API 视频生成量产。

**怎么用它搞钱**：n8n 视频工作流搭建 / 批量出片成本优化服务。

**来源**：[@swordBluesy](https://x.com/swordBluesy/status/2120479507433882049) · 2026-11-16（主帖正文经 fxtwitter API 直读核验；自回复中的四节点实测成本表为浏览器侧读取、未逐条核验，仅供参考——主帖已印证"改一个分辨率就多付 2.5 倍"）

### @awe0_io：用过最值的 8 个视频 AI——按环节分工的选型清单

**核心提炼**
- 解决什么问题：视频 AI 太多、不知道按环节怎么选；作者按自己用过最值的 8 个排了一张选型清单。
- 核心用法（8 项）：1) 可灵：赛博剧组，文字丢进去、分镜运镜全配好；2) 即梦：短视频流水线，字节生态一键打通；3) Google Veo：音画一体，对白音效一起生成、后期配音全省；4) Runway：赛博后期，抠像擦除补帧；5) HeyGen：数字人代打，175 种语言带唇形同步、不想露脸全交它；6) 剪映：素材救火队长，配音字幕自动卡点；7) 海螺：量产担当，成本最低、提示词还原度高；8) Mareel：40 多个模型一个工作台、一套积分通刷，同一创意换模型对比抽卡、谁好留谁（作者称还在摸索）。
- 什么时候用 / 常见坑：适合搭自己的视频 AI 工具栈、按环节选模型的人；清单为作者个人使用口径，未独立核验；浏览器报告所列 Fable 5.2/Sora 2/Runway Aleph/Seedance 1.0 与原文不符，本条以 API 原文为准。

**适用场景**：想搭视频 AI 工具栈的个人创作者、小团队。

**怎么用它搞钱**：工具选型咨询 / 按环节接单（数字人/后期/量产）。

**来源**：[@awe0_io](https://x.com/awe0_io/status/2120723820495654962) · 2026-11-16

### @macdog：每天一条一分钟灵修短视频，全自动 2.5 小时出 30 条——README-first 是整条流水线的钥匙

**核心提炼**
- 解决什么问题：母亲留下的灵修文字，每天一条一分钟视频，123 条从 2026-10-01 到 2027-01-31 全部上传或排期；人只负责审片，机器跑全流程。
- 核心用法（5 步）：1) 文案：Claude Code 把当日文稿转成配置文件（日期、经文出处、屏上文字、旁白句、结尾反思问题），疑似错字列成表请人确认、绝不擅自改原文；2) 配音：母亲旧录音作参考（2–3 段各约 15 秒就够），本机 Qwen3-TTS 克隆声音，每句生成 3 遍、Whisper（Groq 免费档，不够切本机 mlx-whisper）逐词核对读音、取最好的一遍拼接；3) 画面：VideoExpress.ai 生成背景（终身约 150 美元、生成不限量；弱于 Seedance/Kling 但够用），每月开场植物按圣经意象轮换；4) 合成：AI 驱动开源编辑器 Concat 排开场、背景、经文卡、旁白、音乐，卡片跟旁白时间走、直接导出；5) 发布：YouTube API 上传、每天 6 点定时、进当月播放列表，音频另混后上 Spotify/Apple Podcasts。
- 最值钱的一点：README-first——节目文件夹里一份 README 写清长什么样、每天哪几步、每步留下哪个文件；每天只对 Claude Code 说一句话"Follow the README and do all of December"，跑完一批把新问题与解法写回 README；15–20 分钟可开一个新节目（3–4 条/小时），前提是脚本已标清哪些读出来、哪些只上屏、经文出处。
- 什么时候用 / 常见坑：适合日更/周更固定栏目、模板化量产；成本：Claude Code 订阅 + VideoExpress 终身约 150 美元 + TalkingPhotos 终身约 80 美元（仅需要真人主持时）+ 其余免费；克隆声音务必先拿到授权，上传勾选"altered or synthetic content"；AI 能碰本机文件与已登录账号，给多少权限要自己掂量；浏览器报告所称"30 条低于 3 美元、27 条一次过、4:5 竖版海报、15 秒免费试用视频"均未在博客原文内出现，不采用。

**适用场景**：日更栏目、播客/灵修/知识号，想把固定栏目彻底自动化的人。

**怎么用它搞钱**：日更栏目代运营 / README-first 流水线搭建服务。

**来源**：[@macdog](https://x.com/macdog/status/2120827511231946995) · 博客：[How a daily one-minute devotional video gets made, automatically](https://jacobmei.com/blog/2026/1112-18kbgo/) · 2026-11-16（博客全文已读核验；含 VideoExpress/TalkingPhotos 推广链接，成本数字为作者自述）

### @DylanGrabowski：录一遍竖屏、说声"cut that"继续录，Agent 交回成片 Short——带递归学习的口播流水线

**核心提炼**
- 解决什么问题：口播创作者录制磕巴、剪辑耗时；作者自建的 AI 视频流水线把一次杂乱拍摄变成成品 Short。
- 核心用法（5 步）：1) 竖屏录一遍，录制中出错就说"cut that"继续录；2) 把 5–7 分钟原片交给 Agent；3) 拿回剪好的 9:16 成片、封面图、发帖文案建议；4) 渲染前先批剪辑方案；人名听错了就纠正、永久记住供以后剪辑用；5) 钩子标题来自一份 SKILL 文件（爬社交平台找表现最好的 Shorts 训练出来）；最值钱的是递归学习：每次改片要求都记下来，但只有作者批准后才变成规则；第一条测试片内部跑了 659 次才定稿。
- 什么时候用 / 常见坑：适合口播、访谈、知识类 Shorts；浏览器报告所称"自动切语气词/无声段、自动生成字幕和标题"未在原文内出现，不采用；下一步是接 YouTube Shorts 自动发布。

**适用场景**：口播博主、访谈/知识类 Shorts 创作者。

**怎么用它搞钱**：口播 Shorts 批量代做 / 剪辑流水线搭建服务。

**来源**：[@DylanGrabowski](https://x.com/DylanGrabowski/status/2121004611095994571) · 2026-11-16

### @HeLi8866（何笠同学）：20 个仓库组成一个动效工作室——给 Opus 5.2 用的 Agent 视频工具箱

**核心提炼**
- 解决什么问题：代码做视频缺趁手的动效件；作者把 20 个开源仓库按功能配成一套给 Opus 5.2 用的工具箱。
- 核心用法（分组）：指引类：Remotion Skills（给 Agent 做视频的指引）；时间线与编排：Anime.js（时间线与交错动画）、Motion（布局过渡）、AnimXYZ（CSS 编排）；物理与变形：React Spring（弹簧物理）、Matter.js（2D 刚体物理）、Flubber（平滑形状变形）、KUTE.js（SVG 补间）、mo.js（爆发与形状特效）、tsParticles（粒子动画）；讲解与数学：Motion Canvas（动画讲解）、Manim（把数学动起来）；播放与交互：Lottie Web（矢量动画播放）、Rive Runtime（可交互状态机）、Inochi2D（2D 木偶动画）；手绘与 3D：OpenToonz（手绘动画）、Synfig（矢量补间）、Blender（绑定与角色动画）、Three.js（会动的 3D 场景）、Godot（游戏动画系统）；流程：想法 → 关键帧 → 运动 → 打磨 → 渲染。
- 什么时候用 / 常见坑：适合代码驱动做动效视频、科普动画的人；清单为作者选型、未逐个核验仓库状态；浏览器报告所列 Remotion 字体/Lottie/Emoji/Captions/Shapes/Three/Tailwind/GIFs/Rive/Transitions/Lambda/Zoom/Media Parser/HyperFrames/ffmpeg/GSAP 清单与原文完全不符，本条以 API 原文 20 个仓库为准。

**适用场景**：代码动效、科普动画、数据可视化视频。

**怎么用它搞钱**：代码动效视频代做 / 科普动画批量生产。

**来源**：[@HeLi8866](https://x.com/HeLi8866/status/2121293225332011070) · 2026-11-16

### @Chenfacai0（陈发财）：14 个开源项目交给 Opus 5.5，代码做视频不用再雇剪辑/配音/3D 美术

**核心提炼**
- 解决什么问题：AI 生成的视频总带着"不上档次"的感觉；作者把 14 个开源项目交给 Opus 5.5，旁白配音、字幕生成、三维建模、渲染输出全靠写代码完成，绝大多数免费。
- 核心用法（分组）：指引与框架：Remotion Skills（官方给 AI Agent 的视频制作指导手册）、Remotion（React 搭视频再渲染，个人与小团队免费、公司大了需授权）、HyperFrames（写 HTML 就出视频、本身就是为 Agent 打造）、ComfyUI（图片与视频生成流水线）；声音：faster-whisper（按旁白音频直接出字幕）、Chatterbox（只给文字就生成旁白）；3D 与动效：Blender（三维建模、骨骼绑定、专业级渲染）、Blender MCP（让 Claude 直接操控 Blender 场景）、GSAP（时间轴掌控 UI 动效与文字动画）、Three.js（浏览器里 GPU 渲染 3D）；检查与素材：Chrome DevTools MCP（Agent 自己看渲染画面、导出前自行修正）、FFmpeg（编码、检查、导出 MP4）、Impeccable（设计收尾打磨、点评与检查）、yt-dlp（网上抓参考片段与音频）。
- 什么时候用 / 常见坑：适合想用代码做视频、一个 Agent 干掉多个岗位的人；清单为作者选型、未逐个核验；与 @HeLi8866 的 20 仓库清单有重叠（Remotion/Blender/GSAP/FFmpeg/Three.js/HyperFrames），两份清单可对照着装。

**适用场景**：代码做视频、想用 Agent 替代剪辑/配音/3D 岗位的个人与小团队。

**怎么用它搞钱**：代码视频代做 / Agent 视频工作室搭建。

**来源**：[@Chenfacai0](https://x.com/Chenfacai0/status/2121303329737204108) · 2026-11-16

### @KOF97AI：做 AI 短剧不用盲抽盲剪——MiniMaxDirector 把镜头时序和声音全搬上时间线

**核心提炼**
- 解决什么问题：短剧分镜容易崩脸、盲抽盲剪浪费调用；开源导演工具把镜头画面、运镜轨迹与声音拆成独立三轨道，像非编软件一样按镜头编排。
- 核心用法（4 步）：1) 三轨道编排：镜头画面、运镜轨迹、声音各自独立，按镜头排远景、特写切换与台词音效节点；2) 绑定角色参考图、音色与动作视频，跨镜头锁死同一套人物特征；3) 排好时间线后自动转译为 MiniMax H3 专属结构化提示词，内置规则校验杜绝无效调用；4) 自带开箱即用的 ComfyUI 工作流与中文视频教程；评论区补充（浏览器侧读取、未经 API 核验）：按台词改一处，只重新生成声音和对应镜头。
- 什么时候用 / 常见坑：适合 AI 短剧、连续剧情、多镜头项目；仓库 131★ MIT，2026-11-15 更新，偏新，需自己跑通验证。

**适用场景**：AI 短剧、连续剧情创作者。

**怎么用它搞钱**：短剧分镜导演工具搭建 / 短剧代制作。

**来源**：[@KOF97AI](https://x.com/KOF97AI/status/2121516738512843161) · 项目：[imbutus/ComfyUI-MiniMaxDirector](https://github.com/imbutus/ComfyUI-MiniMaxDirector)（⭐131 · MIT · 更新于 2026-11-15）· 2026-11-16

### @beebidao（Fufu日常局）：5 个开源项目串成 Muse 批量做视频的工具链

**核心提炼**
- 解决什么问题：用 Muse 批量做视频，提示词、自动化、口型、配音字幕、批量成片各缺一环；作者给了一套 5 件套工具链。
- 核心用法（5 件）：1) Prompt Optimizer（linshenkx/prompt-optimizer）：简单想法丢进去、优化成完整提示词，适合 Muse 生图、视频分镜与空间指令；2) n8n：文案、配音、字幕、素材整理串成一条流水线，适合 Muse 批量做视频、自媒体内容，部分环节需额外对接；3) MuseTalk：中文口型同步，换中文配音后人物口型跟上音频，AI 短剧必备；4) pyVideoTrans：视频翻译、语音合成、字幕处理一套搞定，还能做多语言版本运营海外平台；5) Remotion：代码自动加字幕、转场、片头片尾，批量做系列动画不用每条从头剪。
- 什么时候用 / 常见坑：适合 Muse 用户批量做视频、自媒体内容；大多免费，但不是 Muse 官方插件，有些要在电脑上部署或走 API/自动化配合；作者最推荐先研究 Prompt Optimizer 和 n8n，一个解决提示词、一个解决重复操作；浏览器报告所称"Claude 生图"与原文不符，原文是 Muse。

**适用场景**：Muse 用户、批量做视频的自媒体创作者。

**怎么用它搞钱**：Muse 批量视频代运营 / 多语言版本分发。

**来源**：[@beebidao](https://x.com/beebidao/status/2121576284656693697) · 项目：[linshenkx/prompt-optimizer](https://github.com/linshenkx/prompt-optimizer)、[n8n-io/n8n](https://github.com/n8n-io/n8n)、[TMElyralab/MuseTalk](https://github.com/TMElyralab/MuseTalk)、[wtrg/pyvideotrans](https://github.com/wtrg/pyvideotrans)、[remotion-dev/remotion](https://github.com/remotion-dev/remotion) · 2026-11-16

### @GeekCatX（知识猫）：AI 美女涨粉技术保姆级教程——反推爆款视频，七步复刻同款人物短视频

**核心提炼**
- 解决什么问题：想复刻"AI 美女"类涨粉账号（样本账号温柚柚 247.3 万粉、3617.1 万赞、157 条作品），不知道从哪下手；作者给了一条七步流程，用自己的 AI 角色练习同类视频的镜头和动作。
- 核心用法（7 步）：1) 反推视频：用 YouArt Desktop + Fable 5.2，先让 Agent 教你怎么问，拿到一份十项拆解指令（基本信息、内容概述、按时间码分镜、拍摄手法、灯光色彩、场景造型、剪辑、声音、亮点、复刻方案）；2) 复制拆解指令、连同参考视频一起发过去，重点看动作和镜头的关系（什么时候看镜头、抬头前后镜头何时停稳、偏头时肩膀动没动），再追问开头吸引点、动作变化与结尾状态，整理成可直接用的视频提示词；3) 要两份提示词：首帧图提示词（人物外观、服装、姿态、构图、背景、光线，9:16）与视频提示词（动作先后、表情变化、镜头运动、各阶段时长，约 6 秒），并说明参考画面是真正的开头还是镜头停稳后的画面；4) 做角色三视图：同一人物正面、侧面、背面一次定下来（16:9 横版），脸型、发型、身体比例、服装前后结构都能对照检查，角色描述尽量具体；5) 脸部替换：@Image1（已确认的人物场景图）定构图、姿势、视线、发型、服装、背景与光线，@Image2（新角色）只定面部五官与脸型，写清分工、别把白底站姿或另一套服装带进场景；6) 调用 /viral-video-clone Skill：参考视频负责"怎么动"、确认后的人物图负责"长什么样、穿什么、在哪里"，三份素材用途写完整再发送；7) 逐帧抽查：正常速度看一遍，再停在抬头、眨眼、偏头处检查脸型、五官、肩颈衔接、衣服与背景，发现问题用"时间点+现象"反馈，一次只改一个主要问题；最后用 Wink 超分到 1080P/4K。
- 什么时候用 / 常见坑：适合人物类短视频复刻、想固定角色做系列的人；作者自述：数据以截图为准，原账号制作方式未知，本文用自己的 AI 角色练习；变现上作者称短样片暂无可展示的发布收益记录，卖号不列入操作路线；同日有帖质疑此类宣传的数据水分，数字均为作者自述；浏览器报告所称"YouArt 每天免费 15 张图、Fable 5 秒 80 积分"未在文章正文内出现，不采用。

**适用场景**：人物类短视频、想固定角色做系列的创作者。

**怎么用它搞钱**：人物 IP 短视频代做 / 角色复刻教程服务。

**来源**：[@GeekCatX](https://x.com/GeekCatX/status/2121605011952246834) · 文章：[抖音200W粉丝博主AI美女涨粉技术保姆级教程](https://x.com/i/article/2121592183513890816) · 2026-11-16（文章全文经 fxtwitter API 直读核验）

### @vintcessun（恒星sun）：把 Higgsfield 式创作工具拆成可复用的 ComfyUI 工作流——Freefield 的清单驱动答案

**核心提炼**
- 解决什么问题：每个视频创作工具都要另写一套界面和执行逻辑；Freefield 的工程答案是把工作流换成清单。
- 核心用法（4 步）：1) 每个应用只需一份 app.json 清单 + API 工作流；2) 界面、模型下载、显存图与测试都从清单生成；3) 底层经 Comfy SDK 与 API v2 网关连 ComfyUI，可跑在 Modal、也能接自己的 GPU，换应用时释放显存；4) 120 个图像、视频、VFX 与音频应用共享这套描述驱动架构，扩展时不必为每个工具另写一套界面和执行逻辑。
- 什么时候用 / 常见坑：适合想把多个视频创作工具搭成积木、跑在任意 ComfyUI 上的人；代价是仍需自行准备模型、处理各自许可与显存需求；工具不再锁死在单个产品里。

**适用场景**：想自建视频创作工具箱的开发者、ComfyUI 重度用户。

**怎么用它搞钱**：视频创作工具定制开发 / ComfyUI 工作流打包服务。

**来源**：[@vintcessun](https://x.com/vintcessun/status/2121614450570805255) · 项目：[neuregex/freefield](https://github.com/neuregex/freefield)（⭐1443 · MIT · 更新于 2026-11-16）· 2026-11-16

### @AgentSparko：大家都在用 MiniMax H3，别忘了 LTX 有多强——选模型先看许可证

**核心提炼**
- 解决什么问题：做自动化视频流水线，模型选错、变现时许可证卡脖子；作者的 Agent 花了约一天，用 LTX 在 Imagination Studio 里搭起自动化视频流水线。
- 核心用法（3 步）：1) 本地栈（父帖 @SpaceTimeViking，API 已核验）：视频用本地 LTX 2.5、图片用本地 Flux、音乐用云端 Suno，Grok bot 协调 skills 与脚本、执行并交付；2) Agent 约一天搭起 LTX 自动化流水线，配合作者自己写的其他模块；3) 选 LTX 的原因：许可证更宽松，H3 的限制太多，万一以后变现内容更稳妥。
- 什么时候用 / 常见坑：适合打算变现、想把模型跑在本地的人；许可证判断为作者个人选择，商用前自己再核对两家最新条款；浏览器报告所称"导演式按时间戳修问题、音乐先行、视觉跟随"未在父帖原文内出现，不采用。

**适用场景**：想本地化、计划变现的视频创作者。

**怎么用它搞钱**：本地化视频流水线搭建 / 变现合规的选型咨询。

**来源**：[@AgentSparko](https://x.com/AgentSparko/status/2121674667937104270)（回复 @SpaceTimeViking）· 2026-11-16

### @xiaojiangtt（codecc）：别一次装四个 Skill——先管最容易翻车的人物一致性，再谈批量

**核心提炼**
- 解决什么问题：做视频流程想固定下来，一次装四个 Skill 不知从哪下手；作者对照几篇帖子与仓库说明，先管最容易翻车的地方。
- 核心用法（4 步）：1) 先管人物一致性：社区 Skill（masonmosen/muse-video-prompt-skill，提示词优化库已收录）专门管提示词怎么写，按约 10 秒一段拆开生成、再自动抽帧看哪一段漂了；作者自述 Muse 内置视频锁脸并不稳，别指望参考图一定长得一样，抽帧只能把问题找出来、要修还得回关键帧重来；2) 再补前期策划：剧本、分镜、美术方向写清楚后，用偏前期策划的虚拟剧组 Skill（仓库称还在开发中、通用非 Muse 专属）；3) 连续动画短片另有一条从角色设定、关键帧到旁白、最后导出成片的流程，等短片跑通了再看；4) 测试顺序：先在自己账号里试一次能不能生成，再跑通一条短的、确认人物别换脸，然后才考虑批量和自动化；内置视频在部分地区还不一定能用，别一上来就搭流水线。
- 什么时候用 / 常见坑：适合 Muse 用户、想把流程固定成 Skill 的人；合规提醒：用第三方接口批量出片、或把已登录的 Muse 接到 Claude Code/Codex 里直接调，都不是官方做法，第三方接口作者自己标明了不是 Meta 官方接口，账号风险自己掂量，作者不把它当第一站；浏览器报告所称"Claude Code 调第三方 API 做视频不合规"与原文不符，本条以 API 原文为准；评论区补充（浏览器侧读取）：Agent 做视频的瓶颈是审片，生成-审片-返工的固定流程才是核心，10 条里真正能用的只有 1–2 条。

**适用场景**：Muse 用户、想稳扎稳打搭视频流水线的新手。

**怎么用它搞钱**：Muse 视频流程咨询 / 人物一致性品控服务。

**来源**：[@xiaojiangtt](https://x.com/xiaojiangtt/status/2121767647024951385) · 项目：[masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill)（提示词优化库已收录）· 2026-11-16

### @GitTrend0x：mileson 的中文视频全流水线——一条命令从选题到成片，148 个 HTML/GSAP 特效按字幕时间戳排

**核心提炼**
- 解决什么问题：中文口播视频制作太麻烦；这个 Skill 一条命令搞定选题、调研、口播稿、分镜，再到转写清洗口水词和长停顿、按字幕时间戳排 148 个 HTML/GSAP 特效，最后出成片、字幕与发布文案。
- 核心用法（3 步）：1) 一条命令跑全流程：选题→调研→口播稿→分镜→转写清洗→特效→成片字幕→发布文案；2) 阶段门禁：每个阶段产出物都要经过确认才能进入下一阶段；3) 自动模式不替你对外发布。
- 什么时候用 / 常见坑：适合中文口播、知识讲解视频；帖内称 77★，GitHub API 当日实测 86★ MIT、2026-11-15 更新；同帖其余 4 个 Skill（立绘拆层、反平庸创意、形式化验证、2D 骨骼动画）非视频流水线，不收。

**适用场景**：中文口播、知识讲解视频创作者。

**怎么用它搞钱**：中文口播视频批量代做 / 口播 Skill 落地服务。

**来源**：[@GitTrend0x](https://x.com/GitTrend0x/status/2121928732235460756) · 项目：[mileson/chaojifeng-video-content-creator](https://github.com/mileson/chaojifeng-video-content-creator)（⭐86 · MIT · 更新于 2026-11-15）· 2026-11-16

### @daodao166888（刀刀）：不露脸动画讲极限生存/人类冷知识——先找"换成我该怎么办"的问题，再谈复刻

**核心提炼**
- 解决什么问题：AI 让视频好做了，拉开差距的还是选题和故事；作者拆了两个对照样本频道，给出一套可照做的复刻流程。
- 核心用法（3 步 + 1 条公式）：1) 找题：打开 YouTube 搜索，找近 30 天还在涨、标题一眼能看懂、普通人立刻能代入的问题（"如果雨一直下、整座城市被淹，我能活多久？""没有手机网络，古人到底靠什么找乐子？"）；2) 写对照样本笔记：频道名、条数、订阅、单条播放、被困场景（冷知识版再加选题、标题、封面、时长、播放量，爆款和普通作品放一起看差别）；3) 先测最短：用手头现成的流程先出一条最短能测的片，冷知识版先磨好封面和前 30 秒；公式：极限生存 + 心理悬疑 + 简洁动画，缺水、断粮、水位上涨推动故事，希望的灯光慢慢变成危险信号；同一角色、相似画风。
- 数据（作者自述）：极限生存频道 9 条视频涨粉 3100，"连续下雨一年"发布约一周播放破 55 万，同频道其他视频仅几千到几万播放；人类冷知识频道 36 条涨粉 1.21 万，"古代人类如何获得快乐"播放破 555 万，但该频道第二名仅约 3.7 万——值得拆的是爆款怎么跑出来，不能默认照着画风做每条都能火；全套提示词模板在配图中，可直接复制到 ChatGPT、Claude 等工具中使用。
- 什么时候用 / 常见坑：适合不露脸动画、知识/生存题材频道；选题能不能让人立刻代入，差别很大；模板在图片里，正文未展开。

**适用场景**：不露脸动画频道、知识/生存题材创作者。

**怎么用它搞钱**：动画频道复刻代运营 / 选题拆解咨询。

**来源**：[@daodao166888](https://x.com/daodao166888/status/2121979107584131309) · 另见同作者人类冷知识拆解帖：[@daodao166888](https://x.com/daodao166888/status/2121828605206688173) · 2026-11-16

### @shengtang135754（麦麦提）：Antigravity + Colab G4 预装 MiniMax H3，Agent 当总控铺好管线就能批量出视频

**核心提炼**
- 解决什么问题：手绘公益视频一次成片零返工之后，怎么把它变成可重复的流水线；作者的答案不是更复杂的提示词，是先把制作流程搭起来。
- 核心用法（3 步）：1) Antigravity + Colab 作底座；2) Agent 作为总控制，调用 Colab 里的 G4 GPU；3) G4 里提前装好 MiniMax H3 视频生成模型，管线铺好后，后面就可以流水线出视频。
- 什么时候用 / 常见坑：适合已有一次成片验证、想把它固化成流水线的人；帖子本身是回复帖、只有流程骨架，没有各环节的具体参数，照做前需自己补齐；父帖的手绘视频细节未在本条核验。

**适用场景**：已有爆款/成片验证、想固化成流水线的人。

**怎么用它搞钱**：成片验证后的流水线固化服务。

**来源**：[@shengtang135754](https://x.com/shengtang135754/status/2122002140445233270)（回复 @petergyang）· 2026-11-16

### @Manorgw / @xoyif63862452：OpenMontage——把整条制片流水线塞进 coding agent，一句话出片不是口号是 12 条流水线

**核心提炼**
- 解决什么问题：做一条短视频要脚本、配音、画面、字幕、渲染各找一套工具、来回对接；OpenMontage 让 Claude Code、Cursor、Codex 按真实制片流程干活，选题、脚本、素材、剪辑、成片一条龙。
- 核心用法（5 步）：1) 装好仓库，用自然语言描述需求，它自己选 pipeline 往下跑；2) 12 条完整制片流水线（解说、预告、纪录片拼贴等），100+ 生产工具（生成、配音、混音、字幕、增强），700+ Agent Skill 与制片知识文件；3) 两套合成引擎 Remotion / HyperFrames；Backlot 看板实时看生产进度与花费；4) 零 API Key 也能用开源素材 + Piper TTS 出片，可接 Veo、Kling、ElevenLabs 等付费能力；5) 还能反向拆爆款：丢一条爆款视频进去，拆出脚本节奏、镜头关键帧与风格，转头给 2–3 个不同思路的方案。
- 案例与成本（作者口径）：60 秒皮克斯风动画短片（剧情、运镜、钢琴 BGM、动态字幕全 AI 生成）总花费 1.33 美元；脑机接口产品宣传片不到 1 美元；电影预告片配乐氛围拉满；0 成本能跑通整套流程，花一两刀挂高级模型画质再提一档。
- 什么时候用 / 常见坑：适合短视频、教程片、品牌预告；真正值钱的是"制片方法论"被写成了可执行的 skill，而不只是又一个文生视频按钮；AGPL-3.0，商用限制先看清（评论区提醒）；两帖链接的 calesthio/OpenMontage 实为 OpenMontageInc/OpenMontage（80726★，2026-11-16 实测），星数口径两帖分别为约 7.8 万与 6.5w+，以 API 实测为准；库内 10-21 的 7 套选型地图条目已有一次盘点提及，本条为独立成篇的实操与成本数据。

**适用场景**：短视频、教程片、品牌预告创作者与小团队。

**怎么用它搞钱**：品牌预告/教程片批量代做 / 制片流水线搭建服务。

**来源**：[@Manorgw](https://x.com/Manorgw/status/2122024078408400922) · [@xoyif63862452](https://x.com/xoyif63862452/status/2119012717516206216) · 项目：[OpenMontageInc/OpenMontage](https://github.com/OpenMontageInc/OpenMontage)（⭐84086 · AGPL-3.0 · 更新于 2026-11-29）· 2026-11-16

### @don_tech1（晨空）：ffmpeg-skill——42 款 FFmpeg 工具打包成 Coding Agent 专属本地视频编辑器

**核心提炼**
- 解决什么问题：传统 AI 写 FFmpeg 命令全靠猜：盲目瞎重编码、搞砸帧率与容器兼容，跑完还懒得打开文件检查结果；ffmpeg-skill 把 42 个工具按机器可读契约 + MCP 组织起来。
- 核心用法（4 步）：1) 一行命令安装：npx ffmpeg-skill，支持 Claude Code、Cursor、Codex 等所有支持 Agent Skill / MCP 的客户端；2) 一键环境检查：npx ffmpeg-skill doctor；3) 流水线闭环：探测（probe）→ 损失最小化剪辑 → 自动校验（check）→ 验视看版（look）；4) 一句话人话，Agent 自己挑最合适的工具组合（拼接、混音、画中画、水印、变速、裁剪、时间轴剪切、字幕叠加等），同一时间轴上可堆叠多个工具、一次全搞定。
- 什么时候用 / 常见坑：适合 Agent 剪辑、批量短视频后期；100% 本地运行、零云端、零 API Key、零多余 Python 依赖；评论区提醒（浏览器侧读取）：42 个工具全暴露给模型，工具描述本身吃上下文；横转竖时参数合规不代表人物没被裁掉，主体是否保留要单独列进验收。

**适用场景**：Agent 剪辑、批量短视频后期、本地化剪辑流程。

**怎么用它搞钱**：Agent 剪辑流水线搭建 / 批量剪辑代做。

**来源**：[@don_tech1](https://x.com/don_tech1/status/2122097311002374539) · 项目：[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)（⭐5977 · MIT · 更新于 2026-11-16）· 2026-11-16

### @aigcgu（土木ai提效大古）：别拿旗舰模型当"分类器"——判断交给小模型/Decisions API，旗舰只做最终裁决

**核心提炼**
- 解决什么问题：写 Agent 管线最浪费算力的场景，就是拿旗舰模型干判别式任务：入口判断意图路由调一次 LLM，高危终端命令前安全审查再调一次，批改文档或逐帧质检视频画面异常还得逐条让它吐字——用生成式模型做判别式任务，就像请博士生去流水线上按 Yes/No 按钮。
- 核心用法（3 步）：1) 分层：本周 Google 在 AI Studio 上线 Gemini Decisions API，单次并行评估多达 1000 个判断项、输出完全免费；算上 Jev（"不说话只给概率"路线）与 OpenAI 的跟进，三大玩家全部入局；2) 方向：让本地小模型（或 Gemini Decisions API）做第一层判断——意图、危险、异常；3) 升级：一旦本地模型无法判断，立刻回调旗舰模型做最终裁决；Agent 架构正在分层：不再用重型生成式大模型干"条件反射"的脏活。
- 什么时候用 / 常见坑：适合 Agent 管线里有大量 Yes/No 判断、质检、路由的场景；同串后续自回复中的 System1+System2 混合架构细节与 Remotion 帧溢出检测用例为浏览器侧读取、API 未逐条核验，仅供参考；Jev 8.7 亿美元融资说法为作者口径，未独立核验。

**适用场景**：Agent 视频管线、需要批量质检/路由/安审的自动化流程。

**怎么用它搞钱**：Agent 管线成本优化咨询 / 质检环节代建。

**来源**：[@aigcgu](https://x.com/aigcgu/status/2122123164830601614) · 另见同串 Gemini Decisions API 上线帖：[@aigcgu](https://x.com/aigcgu/status/2122123162838266077) · 2026-11-16

### OpenFilm（openfilm/openfilm）

**核心提炼**
- 解决什么问题：想让 coding agent 拍视频，又想随时改；OpenFilm 让 Agent 写 film.html（一个 HTML 文件就是一部片），本地 Studio 编辑器里能改任意元素。
- 核心用法（4 步）：1) 让 Codex、Claude Code 或任何 coding agent 拍片：它把片子写成网页；2) 一个 HTML 文件：film.html 把动画网页、素材、图片、声音剪到轨道上，用 CSS 定样式，Agent 本来就会写网页、不用学新东西；3) 一个函数：每个镜头是一个网页，用 frame(t) 画出任意时刻的画面，可用 three.js、WebGL、canvas、SVG、CSS、GSAP、视频，不用 Remotion/HyperFrames 这类框架；4) 一个真编辑器：Studio 在浏览器里本地跑，拖动、缩放、旋转页面内任意元素，改文字、颜色、样式，裁剪、摆片、剪时间线。
- 什么时候用 / 常见坑：适合会用 coding agent、想用代码拍片又要能手改的人；需 Node 22.2+ 与 ffmpeg，首次运行下载无头 Chromium；上线视频由 OpenFilm 从头到尾制作。

**适用场景**：代码拍片、想让 Agent 拍片又保留人工修改权的人。

**怎么用它搞钱**：代码视频代做 / Agent 拍片工作室搭建。

**来源**：[openfilm/openfilm](https://github.com/openfilm/openfilm) · ⭐7521 · MIT · 更新于 2026-11-16

### BaoCut（JimLiu/baocut）

**核心提炼**
- 解决什么问题：视频编辑还得人一帧帧动手；BaoCut 是"为 Agent 而生的视频编辑器"，一句话交给 Agent，转录、字幕、翻译、配音、剪口播、做科普片，完了在时间线上继续手改。
- 核心用法（4 步）：1) 下载桌面端（macOS/Windows），首次打开后 baocut 命令进终端，baocut status 列出本机能力与缺失项；2) 装 skill：baocut skill install，Agent 就知道何时、如何用它；3) 一句话下单：转录、字幕、翻译配音、剪口播录像、从零做讲解片，Agent 用命令剪、结果落在可继续编辑的时间线上；4) 看一遍、口头告诉 Agent 改哪，或自己拖时间线改。
- 什么时候用 / 常见坑：适合口播、访谈、科普片后期；LICENSE 未识别，商用前先确认授权；桌面端 + skill 的组合，Agent 与人各管一段。

**适用场景**：口播/访谈/科普片后期、想让 Agent 先剪一版的人。

**怎么用它搞钱**：口播剪辑代做 / Agent 剪辑工作室。

**来源**：[JimLiu/baocut](https://github.com/JimLiu/baocut) · ⭐1772 · LICENSE 未识别 · 更新于 2026-11-15

### Director（video-db/Director）

**核心提炼**
- 解决什么问题：想自己搭视频 Agent（搜索、剪辑、合辑、生成），缺一个框架；Director 是建视频 Agent 的框架，跑在 VideoDB "Video-as-Data" 基础设施上。
- 核心用法（3 步）：1) 按框架搭能推理复杂视频任务的 Agent：搜索、剪辑、合辑、生成等，结果即时流式返回；2) 一键部署到 Render/Railway，也有自托管版本可试；3) 看官方文档与演示视频选场景接入。
- 什么时候用 / 常见坑：适合想搭视频 Agent 产品、做视频搜索/剪辑/合辑服务的开发者；框架偏基础设施层，要自己接 VideoDB 与业务逻辑。

**适用场景**：视频 Agent 产品、视频搜索/剪辑服务开发者。

**怎么用它搞钱**：视频 Agent 产品开发 / 视频搜索剪辑服务。

**来源**：[video-db/Director](https://github.com/video-db/Director) · ⭐1587 · MIT · 更新于 2026-11-15

### Pilipili-AutoVideo（OpenDemon/Pilipili-AutoVideo）

**核心提炼**
- 解决什么问题：一句话到带字幕成片，中间环节太多；这是全本地部署的 AI 视频 Agent，一句话进去、成片出来，还附一份剪映草稿供人手精修。
- 核心用法（5 步）：1) 一句话描述视频；2) 系统自动跑脚本规划 → 关键帧生图 → TTS 配音 → 视频片段生成 → FFmpeg 合成 → 烧字幕；3) 最值钱的一点：先出配音、量准毫秒级时长，再拿它控视频时长，音画绝对同步；4) 关键帧锁定：Nano Banana 先出 4K 关键帧图，再图生视频出片；5) 成片附剪映草稿，最后人手精修。
- 什么时候用 / 常见坑：适合想本地跑、要字幕成片还想留一手精修的人；LICENSE 文件未识别（README 徽章自述 MIT），商用前先确认授权。

**适用场景**：本地化短视频、要字幕成片的个人创作者。

**怎么用它搞钱**：本地化短视频代做 / 一句话成片服务。

**来源**：[OpenDemon/Pilipili-AutoVideo](https://github.com/OpenDemon/Pilipili-AutoVideo) · ⭐210 · LICENSE 文件未识别（README 徽章自述 MIT）· 更新于 2026-11-16

### AI 视频制作智能体（xuanyuanzhifeng/ai-video-agent）

**核心提炼**
- 解决什么问题：从想法到可播放视频草稿，中间缺一个自动化的工作台；这是基于 Next.js 的 AI 视频创作工作台，输入一句主题或一段需求，自动走完意图识别、大纲、分镜、旁白配音、字幕同步与预览导出。
- 核心用法（4 步）：1) 两种模式：image（文生图分镜，适合知识讲解、口播轮播）与 html（AI 生成 HTML/CSS/JS 动画分镜，适合科技演示、动态可视化）；2) 对话式创作入口，自动判断是在生成大纲还是增删改某个分镜；3) 单个分镜可重生成，不必整条推倒重来；长任务中断后已完成内容保留；4) 浏览器内预览，支持 MP4 导出，图片、音频等产物本地保存。
- 什么时候用 / 常见坑：适合快速搭 AI 视频生成 Demo、视频工作流原型或内部创作工具；作者自述为实验性开源项目、可能仍有 Bug，暂无 LICENSE，商用前先确认授权。

**适用场景**：想快速验证视频工作流的产品、内部创作工具。

**怎么用它搞钱**：视频工作流原型开发 / 内部创作工具搭建。

**来源**：[xuanyuanzhifeng/ai-video-agent](https://github.com/xuanyuanzhifeng/ai-video-agent) · ⭐163 · 暂无 LICENSE · 更新于 2026-11-14

### Showvi（sjtuplayer/showvi）

**核心提炼**
- 解决什么问题：长视频最难的是前后不连贯——角色突然变脸、场景莫名跳转、叙事逻辑断裂；Showvi 是一套多智能体协作的端到端视频自动生产系统，核心是持续自我优化的生产闭环，不是一次调 API 出一段视频。
- 核心用法（4 步）：1) 输入一句话创意、一段小说或一个参考视频；2) 多个专职 Agent 接力：剧本、分镜、参考图生成，到视频生成、质量审核、智能改写、最终剪辑；3) 跨分段实体状态追踪（换装、受伤、变身等）+ 连续性导演 Agent 全局把控画面衔接与叙事逻辑；4) 基于 Seedance 2.0，质量审核不过就改写重生成、直到过关。
- 什么时候用 / 常见坑：适合长视频、连续剧情、小说改编；仓库 127★ MIT，2026-11-11 更新，偏新，需自己跑通验证。

**适用场景**：长视频、连续剧情、小说改编创作者。

**怎么用它搞钱**：长视频代做 / 多智能体生产系统搭建。

**来源**：[sjtuplayer/showvi](https://github.com/sjtuplayer/showvi) · ⭐127 · MIT · 更新于 2026-11-11

### @Chenfacai0（陈发财）：Infinite——开源本地 AI 短剧创作工具，一张无限画布走完剧本→分镜→图片→视频→成片

**核心提炼**
- 解决什么问题：做短剧要在多个工具之间来回倒腾剧情、角色、场景和生成素材；Infinite 把剧本、分镜、图片与视频生成整合到同一张无限画布，本地工作台，可接多种 AI 模型。
- 核心用法（4 步）：1) 批量规划短剧剧情：输入一个故事构想，AI 先产出故事梗概与主要角色，再分批生成各集剧情，默认按 100 集规划，支持前情提要与断点续写，不必一次性生成完整剧本；2) 无限画布与节点工作流：角色、场景、剧本、分镜、图片、视频等 10 类节点自由摆放连线，上游输出作为下游输入，如角色+场景节点接入剧本节点，生成时带入此前设定，每集分镜可整理成一面分镜墙；3) 图片、视频生成与合并：文本、图片、视频可分别配置不同模型 API，分镜生成后接着生成主视觉图，再由图片生成视频片段，项目提供基于 FFmpeg 的视频拼接与下载；4) 2D 导演台：输入镜头描述（人物位置、机位与光线），AI 拆解出场景、人物姿势及构图方案，分别生成背景与人物图层，在导演台内调整位置、大小、图层顺序与打光，最终导出图片。
- 什么时候用 / 常见坑：适合想从 0 搭本地短剧生产工作台、批量出剧的人；完整链路是想法→一键生成（可自定义集数）→逐集生成分镜（每集弹窗确认）→分镜产生图片→图片转视频→视频连在一起成片；支持 DeepSeek/智谱/OpenAI 等自带 API，多模型自由搭配，工程本地存为 project.json；仓库刚开源仅 19★、暂无 LICENSE，商用前先确认授权；与库内已收的 infinite-creation（小说一键转长视频）不同仓、不同工具。

**适用场景**：短剧工作室、想批量产出短剧的创业者、本地化短剧生产。

**怎么用它搞钱**：短剧批量生产代做 / 本地短剧工作台搭建。

**来源**：[@Chenfacai0](https://x.com/Chenfacai0/status/2122212067079803336) · 项目：[LZ1226-OSS/infinite](https://github.com/LZ1226-OSS/infinite)（⭐19 · 暂无 LICENSE · 更新于 2026-11-16）· 2026-11-16

### @CY160909（Shlcy）：AI Canvas Tauri——一个画布搞定 AI 短剧，剧本/分镜/视频/ComfyUI 全放在一起

**核心提炼**
- 解决什么问题：做短剧时角色设定、分镜、生成图片和视频经常要在不同工具之间整理；AI Canvas Tauri 把剧本、分镜、图片、视频和剪辑全部放进一张画布。
- 核心用法（4 步）：1) 剧本可拆成不同分集，每集都有自己的画布，整部剧共享角色库和素材；2) 分镜连接图片、视频生成节点，生成链路直接在画布上走通；3) 字幕和配音送进内置剪辑器，继续调整时间轴；4) 支持 ComfyUI 工作流，画布还能让 Agent 操作。
- 评论区补充流程（@WendyLabAI，2026-11-16，回复 @CY160909）：先在时间线上排远景、特写等镜头，把画面、运镜、声音分轨安排，台词和音效跟着镜头走；再给角色绑定参考照片、声音和动作视频，让不同镜头沿用同一套设定；排好后自动转成 H3 的结构化提示词，顺便检查模型规则，最后接上项目提供的 ComfyUI 工作流；改一个镜头不用整段重跑；提醒：参考素材绑上了也不代表成片一定连续，切镜头后的角色和声音一致性还是得逐段看。
- 什么时候用 / 常见坑：适合想把短剧全流程收进一个工作台、已有 ComfyUI 工作流想复用的人；与 @Chenfacai0 同日推荐的 Infinite 是不同的两个开源工具、不同仓库；暂无 LICENSE（GitHub 未识别），商用前先确认授权。

**适用场景**：短剧工作室、ComfyUI 用户、想一站式管短剧全流程的创作者。

**怎么用它搞钱**：短剧全流程代做 / ComfyUI 短剧工作流搭建。

**来源**：[@CY160909](https://x.com/CY160909/status/2122211393554243748) · 项目：[Tenney95/AI-Canvas-tauri](https://github.com/Tenney95/AI-Canvas-tauri)（⭐371 · 暂无 LICENSE · 更新于 2026-11-16）· 2026-11-16

### @sol0founder：最简剪辑自动化——Claude Code + ffmpeg，口头描述就能剪片

**核心提炼**
- 解决什么问题：剪一条片子还要学剪辑软件、记 ffmpeg 参数；最简方案是把剪辑交给 Claude Code，用嘴说需求，让它写命令、跑命令。
- 核心用法（3 步）：1) 把素材放进一个文件夹，在该文件夹里打开 Claude Code；2) 用语言描述剪辑需求（裁剪、去静音、变速、导出 9:16），它编写并运行 ffmpeg 命令；3) 需要字幕加 Whisper，需要动效图形再加 Remotion。
- 什么时候用 / 常见坑：适合口播、访谈、素材已拍好的粗剪与批量处理；这是评论区回复推荐的小方案（回复 @sahal_rajiv），干货强度弱于同档两条画布工具；与库内已收的 ffmpeg-skill（42 工具打包成 Agent 技能）互补——一个是"口头描述现剪"，一个是"工具契约化批量剪"。

**适用场景**：口播/访谈粗剪、已有素材的批量剪辑、想零学习成本上手自动化剪辑的人。

**怎么用它搞钱**：口播剪辑代做 / 轻量剪辑自动化搭建。

**来源**：[@sol0founder](https://x.com/sol0founder/status/2122219423469580503)（评论区回复 @sahal_rajiv）· 2026-11-16

### @chsengni（陈生）：muse 登录 hark，自动二创短剧推广实测

**核心提炼**
- 解决什么问题：hark 浏览器下载的视频只能存到虚拟机、无法回传到工作区，且 hark 拿不到推广视频的链接，自动二创短剧推广卡在"素材拿不到"这一步。
- 核心用法（4 步）：1) 用 muse 登录 hark，muse 能拿到视频素材；2) 把素材发给 hark 剪辑，剪掉闪白、空镜等；3) hark 自动发平台；4) 目前只注册了 2 个号。
- 什么时候用 / 常见坑：适合想跑短剧推广拉新的个人；作者实测：YouTube 审核老不过，昨天拉新 1 人、收益分成显示 $0——链路能跑通，但账号与收益都还在早期，别按成熟变现算账。

**适用场景**：短剧推广、拉新分佣、想低成本试水自动二创的人。

**怎么用它搞钱**：短剧推广拉新分佣 / 二创剪辑代运营。

**来源**：[@chsengni](https://x.com/chsengni/status/2122313387400892833) · 2026-11-16

### @Mikocrypto11（0x_Miko）：Fable 5.2 动画视频——20 个开源工具与 Skills 清单

**核心提炼**
- 解决什么问题：做动画视频要在 3D 建模、镜头运动、粒子特效、音效、字幕、导出之间来回切换软件；这份清单把一整套 Motion Design 工作流的开源工具按环节收齐，很多能直接交给 Claude Code / Codex 调用，不用从零开发动画引擎。
- 核心用法（4 组 20 个）：1) Motion Design Skills：motion-design-skill（LottieFiles，动画节奏、缓动曲线、迪士尼 12 条动画原则）、ai-kit（CSS 弹簧动画与动效审查）、Remotion Skills（官方 Coding Agents 视频制作 Skills）、hairline（文字/SVG 生成可交互线条图形）、anatomy（机器/系统转等距结构图）、anatomy-reveal（产品爆炸视图动画出 MP4）；2) 3D 场景与视觉特效：blender-agents（MCP 组织 AI 3D 团队）、Three.js、react-three-rapier（真实物理模拟）、react-postprocessing（Bloom 辉光、景深）、three.quarks（粒子轨迹）、Tweakpane（实时参数面板）；3) 动画编排与视频生成：GSAP（动画时间轴，核心功能已免费）、Remotion（React 写视频渲染成片）、Manim（数学/知识动画）、Lottie（轻量矢量动画）；4) 音效、字幕与导出：Openverse API（开放授权声音素材）、librosa（音频分析、节拍检测）、WhisperX（词级时间戳字幕对齐）、FFmpeg（编码/压缩/格式转换/导出）。
- 什么时候用 / 常见坑：适合做动态图表、AI 教程、科技解说、Motion Graphics 的人；起步组合：Remotion Skills + Remotion + GSAP + Manim + FFmpeg；要 3D 场景再加 Three.js，要更复杂视觉效果再加 Blender、粒子系统与后期工具；流水线：输入创意→生成场景→制作动画→添加音效→字幕对齐→渲染导出；清单为作者个人整理，未逐个核验星数与 LICENSE。

**适用场景**：科技解说、AI 教程、动态图表、Motion Graphics 创作者。

**怎么用它搞钱**：动画解说视频代做 / 科技教程批量生产。

**来源**：[@Mikocrypto11](https://x.com/Mikocrypto11/status/2122310315824296049) · 2026-11-16

### @369Serena（Serena 木瓜）：个人视频工作流七步法——稿子是最大瓶颈

**核心提炼**
- 解决什么问题：做一条视频最浪费时间的是稿子；这套七步法把写稿、审稿、设计规范、配音、配图、分镜渲染、预览导出串成固定流程。
- 核心用法（7 步）：1) 撰写初稿与调研：用 Serena Script Skill 写稿，口播输入资料让它调研（此前已在 Claude Code 任务里实操过主题，它可直接看记录或再调研），不确定的内容由作者补充；2) 稿件审核（Serena Review）：两个 Agent——第一个调 DB Skills 检查稿子通顺、排查内容风险，再调"黄白老师的过审 Skill"检查平台违规；第二个从观众视角审阅，缩写/术语读不懂就提示改成直观表述（如改写为明确的"设计规范文档"），修改建议回给 Serena Script 按规范改出终稿；3) 设计规范（design.md）：提前备好人物 IP 头像、动效、背景颜色、字体等预设；4) 语音生成：按定稿调豆包语音 API（TTS），速度约 5；5) 生成人物图片：让 Claude 调 ChatGPT 网页版生成人物图片，做后续 A-roll 动态；6) 视频制作与分镜调整（Serena AI Video）：先出分镜图人工检查设计是否合理/好看，调完再渲染——云端渲染几分钟的视频要一两个小时，改本地脚本渲染后时间缩短一半；7) 预览与最终导出：先导出半预览版检查，微调后输出最终版，统一渲染成 2K（作者测试：1080P 在小红书等平台的 AI 评分不算高，2K 评分很高、手机上看很清晰）。
- 什么时候用 / 常见坑：适合口播/知识类视频、想把写稿到成片固定成流程的个人创作者；作者自述最大问题仍是稿子最耗时；Serena Script / Review / AI Video 三个 Skill 为作者自用，未附开源地址；豆包 TTS 速度、2K 评分均为作者自述实测。

**适用场景**：口播/知识视频、个人 IP、想固定创作流程的创作者。

**怎么用它搞钱**：口播视频代做 / 知识 IP 内容代运营。

**来源**：[@369Serena](https://x.com/369Serena/status/2122305489199583267) · 2026-11-16

### @fhwofjow51260（娜美知识库）：「连镜」——无限画布 AI 视频创作工作台

**核心提炼**
- 解决什么问题：图片、视频、音频生成分散在不同工具，来回下载上传素材；连镜把三类生成全串到一张无限画布上，上一个节点的结果直接连给下一个节点当参考。
- 核心用法（4 步）：1) 导入小说或剧本，AI 整理故事大纲、分集剧本；2) 拆出角色、场景和道具；3) 按分镜生成视频，节点间直接传参考；4) 内置营销工作室：上传商品图和参考视频，拆解镜头、编写脚本，批量生成带货短视频；画布里的 AI Agent 能帮创建、修改和排列节点。
- 什么时候用 / 常见坑：适合小说推文/短剧、带货短视频批量生产；支持接入可灵、即梦、Veo、海螺等模型，也能 Docker 私有部署给团队共用；模型 API 需自行配置，调用费用另算。

**适用场景**：小说推文、短剧团队、带货短视频矩阵。

**怎么用它搞钱**：带货短视频批量代做 / 小说推文号矩阵。

**来源**：[@fhwofjow51260](https://x.com/fhwofjow51260/status/2122305316293349667) · 项目：[zaylora/video-canvas](https://github.com/zaylora/video-canvas)（⭐138 · MIT · 更新于 2026-11-16）· 2026-11-16

### @KOF97AI（Nathan AI Lab）：免费版 Gemini 全自动批量起号流——一次出 30 条无人出镜短视频分镜脚本

**核心提炼**
- 解决什么问题：新手起号卡在"一条条写脚本太慢、500 播放上不去"；不用写代码、不用买付费工具，免费版 Gemini 就能批量出分镜脚本。
- 核心用法（5 步）：1) 把脚本拆成选题挖掘、情绪钩子、3 秒视觉反差、完播率节奏与配音台词等 8 个结构化提示词，分步推进；2) 先让模型爬取对标赛道的完播痛点；3) 按 15–30 秒时长锁死单句字数，避开 AI 味过浓的废话；4) 生成的台词直接导进剪映或 Edge-TTS 批量合成语音；5) 配合免费 Pexels 素材流水线出片。
- 什么时候用 / 常见坑：适合无人出镜赛道批量起号的新手；帖内配图为实测提示词，本条未逐字核验图片内文字；"8 个结构化提示词"帖内只点名 5 项，其余 3 项未在正文列出；"破 500 播放卡死"为作者说法，未独立验证。

**适用场景**：无人出镜短视频、矩阵起号、批量内容生产。

**怎么用它搞钱**：矩阵号批量起号 / 无人出镜短视频代运营。

**来源**：[@KOF97AI](https://x.com/KOF97AI/status/2122291851990540537) · 2026-11-16

### @KOF97AI（Nathan AI Lab）：ComfyUI 工作流归档三步法——存的是"重做结果的能力"

**核心提炼**
- 解决什么问题：上个月同一套工作流好好的，这个月打开缺模型又缺节点——单独一份 JSON 是配方，不一定包含真正做出结果所需的全部原料；同名模型文件被新下载覆盖，旧工作流可能仍运行却给出不同结果。
- 核心用法（3 步）：1) 记录依赖与素材身份：保存模型版本、节点来源与输入素材标识，别只写一个容易重名的文件名；核对文件校验值或稳定版本，授权材料一起留存；2) 区分编辑与执行格式：按实际工具要求保存可继续编辑的版本与程序执行需要的版本，参考 ComfyUI 格式说明检查差异，先验证能运行再归档，不能只凭扩展名都叫 JSON 就互换；3) 用恢复验证归档完成：在干净目录或环境重跑代表性样例，核对输出是否满足原先交付标准；无法自动获取的资源列清单，记录已知差异。
- 什么时候用 / 常见坑：适合 ComfyUI 工作流越攒越多、要复用和交接的人；归档的目标是未来能接着改，不是今天看到文件都在；作者原话：保存的是重做结果的能力，不只是一份流程截图。

**适用场景**：ComfyUI 用户、工作流复用与团队交接、长期做视频的创作者。

**怎么用它搞钱**：ComfyUI 工作流打包出售 / 团队工作流搭建咨询。

**来源**：[@KOF97AI](https://x.com/KOF97AI/status/2122270633237356899) · 2026-11-16

### @wlzh（M.）：一个人搭一座 AI 内容工厂——Helena 10 个开源仓库的流水线拆解

**核心提炼**
- 解决什么问题：一个人做内容最累的不是写不出，是写完还要找图、配音、剪视频、想标题、再一个个平台去发；这篇长文把 Helena（@rosemoni18）列的 10 个开源仓库按流水线顺序拆开，讲清哪环交给工具、哪环必须人来。
- 核心用法（6 环）：1) 选题先行：Local Deep Research（LearningCircuit/local-deep-research，9591★ MIT，本地跑+联网搜索出带引用的研究报告，资料不外送）+ ScrapeCreators 社交媒体研究 skills（ScrapeCreators/social-media-research-skills，6561★ MIT，13 个 skill：找爆款、挖评论、拆竞品、从视频文稿里提钩子；但要接它自己的 API，key 要花钱，开源的是 skill、数据不是白给）；2) 后厨核心 OpenCreator（krillinai/OpenCreator，14378★ Apache-2.0，原名 KrillinAI）：给 Codex 一个创作者工作台，写脚本、生图、配音、翻译视频、剪内容都在里面走，省掉五个软件之间复制粘贴；但要 Codex 登录，模型调用不是免费的，本地跑不等于零成本；3) 声音与画面：Kokoro（hexgrad/kokoro，10152★ Apache-2.0，82M 参数开源 TTS，CPU 也能跑，声音不算顶级但够用）+ ACE-Step 1.5（ace-step/ACE-Step-1.5，14846★ MIT，一句提示词出整首带词带唱的歌、能单独改某一段；官方称 A100 上一首歌不到 2 秒、3090 上不到 10 秒，作者未实测）+ FLUX.2（black-forest-labs/flux2，2877★ Apache-2.0，生成和编辑在同一个小模型里，klein 4B 是 Apache-2.0，9B 和 dev 版不是这个协议，别拿错）；4) 成片与切片：Short Video Factory（YILS-LIN/short-video-factory，桌面端批量做短视频，给提示词加分镜素材，出文案、配音、剪辑、加字幕；已在库内有独立条目）+ AI YouTube Shorts Generator（Anil-matcha/AI-Youtube-Shorts-Generator，6140★ MIT，丢长视频链接，LLM 找高光点、Whisper 转写、自动裁成 9:16，对标按月收费的 Opus Clip 类工具）+ Podcastfy（souzatharsis/podcastfy，6817★ Apache-2.0，把文字、链接、文件变成两个人对谈的播客音频，同一份素材换个形式又是一条内容）；5) 分发：Social Media Agent（langchain-ai/social-media-agent，3025★ MIT，丢一个链接进去，起草 X 和 LinkedIn 的帖子，改完、确认完再定时发；最值钱的是中间人工确认的环节，机器先写一版、你点头了再发，顺序不能反）；6) 人工收口：选题自己定、终稿自己看、发布自己点，中间重复耗时的交给开源工具跑；作者原话：工具能把活干完，但不能替你决定做什么值得干。
- 什么时候用 / 常见坑：适合想一个人跑通选题→成片→分发全链路的创作者；评论区提醒（Steve Reinharz）：研究是最后才想自动化的环节——配音念平了一听就知道，研究报告做浅了反而很难被发现，选题和判断是最后的防线；先跑通一条线，再加第二条，不求快、求稳；10 个仓库星数与 LICENSE 均为 2026-11-16 GitHub API 实测。

**适用场景**：个人内容创业者、想搭 AI 内容工厂的独立创作者。

**怎么用它搞钱**：内容工厂代搭建 / 全链路内容代运营。

**来源**：[@wlzh](https://x.com/wlzh/status/2122250562582568992)（长文 Article，转述 @rosemoni18 原帖，UTC 11-15 发布）· 2026-11-16

### @FiniYang：YouArt 桌面端 + Fable 5.2「教程视频」流程——25 秒手游上手教程

**核心提炼**
- 解决什么问题：给不怎么玩游戏的人做上手教程，要把实机操作、配音、字幕、进度条逐帧对齐，人工对齐招式高亮很费事。
- 核心用法（4 步）：1) 把 4 段手机触控实机 + 锁死台词丢进 YouArt 桌面端，跑 Fable 5.2 的「教程视频」流程；2) 它直接按 01→04 把 4 段配音、25% 游戏底音压低、暗金招式高亮字幕和进度条全串好；3) 火盆点亮、龙胆清场、张角落雷几个节点踩得严丝合缝；4) 作者最后只顺手套了个手机横屏框。
- 什么时候用 / 常见坑：适合游戏/工具类产品要快速补移动端引导视频的人；出片后自带复盘：178 字塞进 25 秒，语速拉了 1.64 倍有点紧，作者问要不要放宽重出一版——字数/时长比先算好，别等出片再返工；案例为作者自家游戏《暗黑三国》手机版。

**适用场景**：游戏/APP 上手教程、产品引导视频、移动端新手指引。

**怎么用它搞钱**：游戏/APP 教程视频代做 / 产品引导视频接单。

**来源**：[@FiniYang](https://x.com/FiniYang/status/2122223921957417155) · 2026-11-16

### @superfang119（方知微）：176 篇实作文章地图——从你正在解决的问题开始找

**核心提炼**
- 解决什么问题：AI 视频实作文章攒了 176 篇，顺读效率低；这份文章地图按 12 个栏目整理，另附 10 个英文入口，先选一个问题，再沿目录找到原文、实际输入和当时的结果。
- 核心用法（3 步）：1) 先选 6 个入门问题：配音读错怎样只改一句（Speech Studio MCP 局部重配 14 句对白，识别通过仍不等于听起来合适）；短片变长画面怎样接起来（82.5 秒仙侠短片拆 15 段，看首帧、前景位置和场景色彩交接）；视频放大后什么真的变清楚（RelayVSR X4 放大两秒手势舞，发丝更清楚、运动中的手仍模糊）；提示词写了时间动作为什么仍晚（理袖写在 5.0–6.6 秒，抽样约 7–8 秒才看见触袖）；开始生成前怎样把故事写顺（Casting-Workflow 的人物、大纲与正文交接）；自动生成长片后还要检查什么（309.5 秒长片、27 镜仍要逐镜验收，出现空柜格多出纸张的问题）；2) 按三条阅读路线走：人物与作品（先看动作/对白/短片，再回制作过程）、动手制作（按当前卡住的环节选文章）、内容与积累（作品完成之后查说明、发布与长期积累）；3) 按 12 个栏目查目录：幕后手记 13 篇、知微学导演 25 篇、前沿志 5 篇、古诗词 AI 视频与国风 MV 18 篇、AI 视频制作剪辑与复刻 25 篇、代码动画 3D 场景与交互作品 20 篇、图像设计与声音实验 10 篇、Codex Skill 与自动化实作 27 篇、写作配图与内容生产 12 篇、X 运营推荐研究与创作者收款 11 篇、AI 副业与商业观察 6 篇、学习与个人成长 4 篇。
- 什么时候用 / 常见坑：适合卡在具体制作问题上、想找"做到哪一步、还差什么"的实作记录的人；与流水线最相关的栏目 05（25 篇）包括：改一句台词别整条重跑——拆开五工具 AI 视频流水线、小说变 309.5 秒长片（Infinite Creation 本地跑通后仍逐镜验收）、director 短剧工作流复刻（30 秒的戏，先在开拍前抓住四类错误）、AI 自动切片复刻（两条成片、三个坑）；早期文章记录当时的工具与条件，涉及模型、价格和平台规则时先留意原文日期；本条收录的是文章地图本身（176 篇目录），未逐篇验证全部历史链接。

**适用场景**：AI 视频实作者、卡在具体制作环节想找对照复盘的人。

**怎么用它搞钱**：按图索骥接 AI 视频制作单 / 复盘方法论做成教程。

**来源**：[@superfang119](https://x.com/superfang119/status/2120907733935513709) · 文章：[把 AI 做成作品：176 篇实作文章，从你的问题开始找](https://x.com/i/article/2120906603499294720) · 2026-11-12

### @flxrnc（Florence）：Fable 5.2 Motion Playbook——一个提示词出一部片，九课 + 十分钟第一循环

**核心提炼**
- 解决什么问题：Fable 5.2 一个提示词就能出片，但大多数片子一天就被遗忘——问题不在提示词多长，而在怎么导演；作者从 40 部完成片里拆出 9 条经验，每条都附提示词、设置与数字。
- 核心用法（9 课 + 6 步第一循环）：1) 九课：Effort 跑 High 别跑 Max（Max 贵约 3 倍、效果不一定更好）；数字优先——每个形容词换成数字，片子就更好；弹簧——一个阻尼比数字决定落地感觉；Motion QA——只看静帧的模型会放过冻住的片子，要让它量"动"；收尾——先写时间线，告诉 Fable 什么叫"完成"；提示词风格——Fable 太听话，规则要少而精；Blender——Fable 能用脚本驱动 Blender、给吉祥物做衣服；Agent 小组——评审没参与制作的小 Agent 能救大片；上限——Fable 烧用量很快，Medium 上迭代、High 上出片；2) 十分钟第一循环（6 步）：选模型与 Effort（Fable 5.2 需 Claude Code v2.1.321+；旧 effort 设置会被忽略，要用 /effort 存档；脚本会不经确认扣费，每个脚本都要 pin --model；计价：输入 $8/百万 tokens、输出 $40/百万 tokens，1M 上下文、128K 输出，思考常开）→学契约（每部片子暴露一个函数，Agent 能自己画任意帧、检查并修复）→粘贴 starter prompt（每行对应一条经验：数字、弹簧、QA、节拍网格与"完成"）→GPU 逐帧渲染（别录屏，会丢帧；render.py + python -m http.server，8–32 子帧平均出动态模糊；Encore 案例：32 子帧、0.45 快门，RTX 4060 上 2,351 帧约 19 分钟）→两项检查→导出；3) 开场片实测账：钢琴家 39.18 秒、60fps 共 2,351 帧、2,039 词提示词 + 24 次跟进、496 个音符逐个算跳跃/按键/剪辑、172→284 bpm 渐快、0 采样（钢琴与全部音效都由代码合成）；核心诀窍：乐谱就是时钟，一份音符清单驱动一切，画面和音乐不可能跑偏，时间从不用手调。
- 什么时候用 / 常见坑：适合想用代码驱动做动画短片、Motion Graphics 的人；文章内另有 6 个短循环示例，各附完整提示词；"40 部完成片"等数字均为作者自述。

**适用场景**：代码动画、Motion Graphics、想用 Fable 5.2 做短片的人。

**怎么用它搞钱**：代码动画短片代做 / Fable 5.2 实战教程。

**来源**：[@flxrnc](https://x.com/flxrnc/status/2120207374250049675) · 文章：[The Fable 5.2 Motion Playbook: One Prompt, One Film](https://x.com/i/article/2120190721084862464) · 2026-11-11

## 收录标准

- 来源：X 博主实战分享（原帖 / 评论区 / 引用链）及 GitHub 高星项目
- 每条格式：核心提炼（解决什么问题 / 核心用法 3–5 步 / 什么时候用与常见坑）+ 适用场景 + 「怎么用它搞钱」+ 来源（Star 数与最近更新时间）
- Star 数与更新时间为 2026-10-21 经 GitHub API 核验；持续收录中
- 去重：同一项目只收录一次，不堆 raw 链接

### @ccb117117：个人创作者 AI 视频流水线——选题雷达→四平台发布，人只做终审

**核心提炼**
- 解决什么问题：一个人做视频号最耗时间的是选题、写稿、做画面、剪辑、发布全链路——作者给了一条"AI 干活、人终审"的个人流水线：选题雷达找方向→下载爆款拆解→AI 写文案/出画面/配音剪辑→人工审核→四平台发布。
- 核心用法（5 步）：1) 选题雷达扫当日热点；2) 下载爆款视频做拆解，学结构不抄内容；3) AI 写文案、出画面、配音、剪辑；4) 人工逐条审核（人做最后拍板）；5) 一次发四平台。工具是作者自研的蓝鲸工具集（brucetools.com，免费）。
- 什么时候用 / 常见坑：一个人想日更、但每条都从零手搓时用；流水线省的是执行时间，不是判断——选题与终审必须人来，AI 直出的成片别直接发。

**适用场景**：个人创作者、想日更的短视频新手。

**怎么用它搞钱**：多平台日更跑流量 / 工具引流（作者自研工具免费开放）。

**来源**：[@ccb117117](https://x.com/ccb117117/status/2126812868280517048) · 2026-11-29（附 33.6 秒演示视频）

### @vanchYe：EasyColab Canvas V8——Colab 上跑的自主短剧流水线，3 部实测成片 + 7 条教训

**核心提炼**
- 解决什么问题：短剧从剧本到成片全自动、还要质量稳定——EasyColab Canvas V8 是一条跑在 Colab G4（96GB）上的自主短剧流水线：模型链 TriPrism-TurboFusion 33B → Sulphur-3 → MiniMax-H3 → Qwen3-TTS/Drama-3 → WeMM → ReCaVSR 4K，配三道质量门（分镜 16 帧 ≥7.0 分、视听 ≥7.5 分、每段 9/10 帧达标）；11 CU/小时。
- 核心用法（5 步）：1) 剧本进流水线，自动拆分镜；2) 模型链依次出画面、声音、配乐；3) 三道质量门逐段验收，不过就重跑；4) 4K 超分收尾；5) macOS 原生 SwiftUI 无限画布管理（26,161 行代码、30 个工作流预设、多账号 GPU 赛跑、drama_studio/ 34 个模块、67/67 单元测试通过）。
- 什么时候用 / 常见坑：想批量出有剧情的短剧、且接受按 CU 付费时用；实测 3 部成片：《Clockmaker Noir》53.70 秒、9.8 分、11 CU，《Cyber IP Reversal》73.10 秒、12 CU，《Funeral Tea V8》85.20 秒、25 CU；7 条教训见原文。注：fxtwitter 只返回了两篇文章的开头部分，成片数据与 7 条教训来自浏览器全文阅读，未经 API 直读。

**适用场景**：短剧工作室、想在 Colab 上跑短剧批量生产的人。

**怎么用它搞钱**：短剧批量生产接单 / 漫剧推文号矩阵。

**来源**：[@vanchYe](https://x.com/vanchYe/status/2126823157365608801) · 中文文章 + [@vanchYe](https://x.com/vanchYe/status/2126819205387571687) · 英文同题文章 · 2026-11-29

### @changyong007：生成视频 vs 制作视频——代码渲染才是批量出片的解法

**核心提炼**
- 解决什么问题：AI 视频"生成"（抽卡式、不可控）与"制作"（代码渲染、逐帧可控）是两条路线——作者主张批量出片走制作路线：AI 写代码→渲染器→逐帧→MP4，细节可控、局部可改、模板可复用。
- 核心用法（4 步）：1) 定内容结构（脚本/数据）；2) AI 写渲染代码（Blender 或 Remotion）；3) 渲染器逐帧出片；4) 合成 MP4 批量发。选型：Blender 适合精细产品广告/3D/VFX，Remotion 适合动态 PPT/科普/课件类。
- 什么时候用 / 常见坑：跨境电商、批量做同类视频时用；优势有四：细节可控、局部改不用整段重抽、模板复用、批量出片；生成路线适合单条创意片，别拿它做批量。

**适用场景**：跨境电商卖家、批量做产品/科普视频的团队。

**怎么用它搞钱**：跨境电商产品视频批量代做 / 模板化视频接单。

**来源**：[@changyong007](https://x.com/changyong007/status/2126840732774441225) · 2026-11-29

### @Rk1ngggg：代码渲染批量生产法——5 层架构 + 评审与执行分离

**核心提炼**
- 解决什么问题：批量做视频最怕"每条都像开盲盒"——作者给出 5 层架构：内容结构→视觉模板→渲染执行→合成分发→验收回滚；模型只做探索与候选镜头，代码做结构化模板视频；评审（高能力模型）与执行（便宜快速模型）分离。
- 核心用法（5 步）：1) 内容结构层定脚本与数据；2) 视觉模板层锁版式；3) 渲染执行层批量出片；4) 合成分发层自动发布；5) 验收回滚层按 6 项上线前检查逐条过，不过就回滚。
- 什么时候用 / 常见坑：日更、矩阵号、批量出同类视频时用；核心结论："能结构化的交给代码，不能结构化的交给模型"；评审与执行别用同一个模型，否则又贵又慢。

**适用场景**：日更号、矩阵号运营者、批量视频团队。

**怎么用它搞钱**：矩阵号批量出片 / 模板化视频代运营。

**来源**：[@Rk1ngggg](https://x.com/Rk1ngggg/status/2126836221494051241) · 文章 · 2026-11-29

### @CryY666666：Claude 写代码做视频——5 套技术栈选型表

**核心提炼**
- 解决什么问题：Claude Code 写代码做视频，选哪套栈？作者列了 5 套，各有适用场景，选错工具比 AI 能力不够更致命。
- 核心用法（5 套选型）：1) Python + Manim：数学动画、知识科普；2) Motion Canvas：动态信息图、技术教程；3) Remotion：React 组件化视频、批量生产；4) Three.js：3D 动画、粒子特效、沉浸式场景；5) Blender + Python：三维建模、电影级光影、产品宣传片。
- 什么时候用 / 常见坑：会用 Claude Code、想用代码驱动视频时用；先按视频类型选栈再动手，别反过来；作者原话："很多时候，不是 AI 的能力不够，而是一开始就选错了制作工具。"

**适用场景**：技术博主、科普号、代码动效创作者。

**怎么用它搞钱**：代码动效视频代做 / 科普动画接单。

**来源**：[@CryY666666](https://x.com/CryY666666/status/2126823704328131047) · 2026-11-29

### @CryY666666：Claude + Manim 做科普号——6 步出一条科学讲解视频

**核心提炼**
- 解决什么问题：科学讲解号想稳定出片——Manim 是基于 Python 的数学动画引擎，特别适合把抽象知识做成可视化视频；Claude + Manim 的 6 步流程跑通后不用真人出镜、不用一帧帧手剪。
- 核心用法（6 步）：1) Claude 生成科普文案；2) 将抽象知识拆解成动画分镜；3) Claude 编写 Manim 动画代码；4) 本地运行代码渲染视频；5) 添加 AI 配音和字幕；6) FFmpeg 自动合成。
- 什么时候用 / 常见坑：做数学/物理/经济学/计算机原理等讲解号时用；先跑通一条再谈量产，流程通了再搭矩阵。

**适用场景**：科普博主、教育号、科学讲解创作者。

**怎么用它搞钱**：科普视频代做 / 教育号矩阵。

**来源**：[@CryY666666](https://x.com/CryY666666/status/2126765319460909069) · 2026-11-29

### @CryY666666：Remotion JSON 模板批量渲染——标题/文案/图片/字幕/BGM 全是可换参数

**核心提炼**
- 解决什么问题：每天要出多条同类视频（财经、历史、读书、产品介绍）——Remotion JSON 模板把标题、文案、图片、字幕、BGM 都做成可替换参数，换数据就出一新条。
- 核心用法（4 步）：1) 搭一套 Remotion 模板；2) 把可变元素抽成 JSON 参数；3) 每天换数据批量渲染；4) 导出多平台分发。
- 什么时候用 / 常见坑：日更同类视频（财经快讯、历史小故事、读书分享、产品介绍）时用；模板先做扎实，参数化越彻底，批量成本越低。

**适用场景**：财经号、历史号、读书号、产品测评号。

**怎么用它搞钱**：日更号批量代运营 / 模板化视频接单。

**来源**：[@CryY666666](https://x.com/CryY666666/status/2126750471557906504) · 2026-11-29

### @leaf_sanren：Google Colab 保姆级——200 积分花在哪最值，附 4 次实测账单

**核心提炼**
- 解决什么问题：Google AI Pro 的 200 CU/月（约 L4 86 小时）怎么花才不浪费——作者实测 4 次、总计 22 CU，把每种玩法的单价与坑都算清了。
- 核心用法（要点）：1) 先看账：Pro 200 CU/月 ≈ L4 86 小时；2) 超分：360p 30 秒 Real-ESRGAN 0.52 CU（43 秒出片）、720p 96 积分 0.12 CU（98 秒）——但 360p 人脸超分会出"小丑妆"，Flow 自家视频直接用 Flow 免费内置超分；3) Blender + Gemini Omni 香港航拍 2.7 CU；4) ComfyUI + MiniMax H3：15 秒 768p 有声片 2.24 CU，两条 12 秒平均 1.6 CU；5) 关键帧桥接重制：Wan2.2-Animate 逐帧 74 分钟/2.88 CU 失败，改关键帧 + H3 只要 1.52 CU；6) 另三种玩法：LoRA 训练小模型约 5–6 CU、批量 Whisper 转写 100 小时音频约 11–12 CU、G4 跑 321B 开源大模型私人接口 102 tok/s（约 10 CU/小时）。
- 什么时候用 / 常见坑：有 Google AI Pro 订阅、想把 200 CU 花在刀刃上时用；抢卡攻略：503/412/无配额报错时 30 秒轮询 L4→A100→G4、同型号不能开两台、L4+T4 可同时跑、错峰用卡（北京时间 6:00–11:00 / 14:00–20:00）、闲置 0.5–1.5 小时会被回收、单会话最长约 12 小时、熔断脚本自动 `colab stop`；一键包：WanGP、camenduru、awesome-colab-notebooks。

**适用场景**：有 Pro 订阅的 AI 视频创作者、Colab 重度用户。

**怎么用它搞钱**：Colab 低成本出片接单 / 把省下的积分折成接单量。

**来源**：[@leaf_sanren](https://x.com/leaf_sanren/status/2126661354790785099) · 文章 · 2026-11-28

### @xaiwind：Google 视频大全——5 条路线全拆解 + 12 个坑

**核心提炼**
- 解决什么问题：Google 全家视频工具（Gemini App、Flow、Neon、Antigravity、Colab）到底怎么选、多少钱——作者一篇拆完 5 条路线、订阅价、API 价与 12 个坑。
- 核心用法（要点）：1) 5 条路线：Gemini App 随手出片、Flow 做短片/广告/连续剧情、Neon 写代码做片头与数据动画、Antigravity 一句话出动画、Colab 调 API 要 4K 与批量；2) 订阅价：Plus $4.99、Pro $19.99、Ultra $99.99+；3) Omni API：360p $0.023/秒、720p $0.07/秒、1080p $0.104/秒、4K $0.209/秒，10 秒 720p 约 $0.7；4) Flow 省积分打法：0 积分关键帧→360p 8 积分/8 秒试片→免费升 1080p；5) Colab 走官方笔记本（Generate and edit videos with Gemini Omni 1.2 Flash），Key 存 Secrets（名 GEMINIAPIKEY）并开"笔记本访问权限"，先 360p 试动作再升级。
- 什么时候用 / 常见坑：刚入 Google 视频生态、不知道从哪条路线起手时用；12 个坑精选：Neon 不能直接出视频（它只出代码）；免费账号没有 Videos 入口；未满 18 岁不开视频功能；Veo 3.1 Fast/Quality 与 Omni Flash 1.1 在 12 月 5 日下线，新项目一律用 Omni Flash 1.2；720p 每秒积分是 360p 三倍；首尾帧与延长只有 Flow 网页版有；订阅≠API 免费（Colab 与脚本走 API 单独绑卡扣钱）；Key 别写进代码；Antigravity 跑命令前先建空文件夹、逐条看清再允许。

**适用场景**：刚用 Google 视频工具的新手、想系统比价选路线的人。

**怎么用它搞钱**：按路线接单（Flow 短片 / Neon 片头动画 / Colab 批量）/ 帮客户选最省钱的出片方案。

**来源**：[@xaiwind](https://x.com/xaiwind/status/2126647943226937810) · 文章 · 2026-11-28

### @JM866866：Google Flow 攻略——积分表 + 存档点流水线

**核心提炼**
- 解决什么问题：Flow 的积分怎么花最值——作者给各档订阅的积分表与一条"存档点流水线"：0 积分关键帧→360p 8 积分/8 秒试片→免费升 1080p；1000 积分能出 125 条 8 秒草稿，同样积分直接出 720p 只能出 41 条。
- 核心用法（5 步）：1) 按档位看积分表；2) 先出 0 积分关键帧定画面；3) 360p 试片（8 积分/8 秒）验动作；4) 满意再免费升 1080p；5) 时间轴按 [0-3 秒][3-6 秒][6-10 秒]分段写提示词 + Camera 运镜。省钱组合：360p 出片 + Colab 超分（32 积分 + 0.42–0.52 CU）。
- 什么时候用 / 常见坑：Flow 积分紧张、想批量试片时用；第三方工具 gflow-cli（非官方）可命令行批量跑 Flow，实测 Windows 11 最快 1 分钟、108 积分出 6 条 720p + 剪映草稿，安装 `uv tool install gflow-cli`，接 MCP 用 `gflow mcp run --no-spend`；注：文章尾部隐藏 Pro 福利与结尾段仅浏览器读取，未经 API 直读核验。

**适用场景**：Flow 重度用户、积分预算有限的创作者。

**怎么用它搞钱**：Flow 低成本批量出片 / 把省下的积分折成接单量。

**来源**：[@JM866866](https://x.com/JM866866/status/2126612252635856919) · 文章 · 2026-11-28

### @JustLikeBit：Antigravity + Flow 硬搓 10 分钟长视频——5 步流水线，坏一镜只返工 8 秒

**核心提炼**
- 解决什么问题：想做 10 分钟长视频，单靠 Flow 一段段拼太碎——作者用 Antigravity + Flow 组合，5 步跑通长片流程，核心理念是把复杂链条拆成多个能独立掌控的环节，哪里出错不至于全部推倒重来。
- 核心用法（5 步）：1) Antigravity 把整条长片拆成 8–10 个独立章节，单独存一份角色外观加光影的固定描述，别一口气写完整片提示词；2) 每段 8–10 秒镜头，严格拿上一镜的尾帧当下一镜的首帧参考，跑脚本把关键帧一次性批量出完（Flow 用 Nano Banana 生图本来就 0 积分，多刷几张不心疼）；3) 按章节编号把关键帧和运镜词分批喂给 Flow 跑动态片段，哪一镜抽崩了只返工那 8 秒，不用整条重来；4) Antigravity 把每幕旁白统一整理成带时间戳的 .srt 字幕，配音节奏和每段画面时长提前卡死；5) 编好号的片段和音轨交回 Antigravity，调本地 FFmpeg 脚本一键无损拼接，10 分钟长片几秒就压出来。
- 什么时候用 / 常见坑：做 10 分钟以上长视频（纪录片、讲解、剧情）时用；分工要先定好——章节拆分与角色描述一次写死，中间别改设定，否则前后接不上。

**适用场景**：长视频创作者、纪录片/讲解号。

**怎么用它搞钱**：长视频代做 / 纪录片式内容接单。

**来源**：[@JustLikeBit](https://x.com/JustLikeBit/status/2126619110075236515) · 2026-11-28

### @octopusaia：15 个开源仓库拼一条 3D 短片流水线——选型地图，未端到端实测

**核心提炼**
- 解决什么问题：3D 短片从形象到成片要过十几道工序——作者把 15 个开源仓库拼成一条完整链路：FLUX 出形象 → TripoSG + Hunyuan3D 2.1 建 3D 模型 → UniRig + MoMask + 4D-Humans + SMPL-X + Audio2Face-3D 做绑定与动作 → Blender MCP + Blender 布景渲染 → MMAudio 配音效 → 调色 + RIFE 补帧 + Real-ESRGAN 超分 + Auto-Editor 粗剪；30 秒成片；作者称 15 仓合计星数超 15 万。
- 核心用法（5 步）：1) FLUX 定形象与风格；2) TripoSG/Hunyuan3D 2.1 转 3D 资产；3) UniRig 绑骨骼、MoMask/4D-Humans/SMPL-X 做动作、Audio2Face-3D 做口型；4) Blender MCP 排布景与镜头渲染；5) MMAudio 配音、调色、RIFE 补帧、Real-ESRGAN 超分、Auto-Editor 粗剪出片。
- 什么时候用 / 常见坑：想做 3D 动画短片、手里有算力时参考；作者自声明未端到端跑通整条链——当选型地图用，别当已验证流程。

**适用场景**：3D 动画创作者、想搭 3D 短片管线的人。

**怎么用它搞钱**：3D 动画短片代做 / 3D 资产 + 动画打包接单。

**来源**：[@octopusaia](https://x.com/octopusaia/status/2126607835026854039) · 2026-11-28

### @hodu382759：Muse 自动剪片流水线——语音→字幕→高光切片→标题封面文案打包

**核心提炼**
- 解决什么问题：长视频剪成短视频切片最费人工——作者给了一条 Muse 自动剪片流水线：faster-whisper + FFmpeg（CPU INT8）语音转带时间戳字幕→筛高光片段→剪 30–60 秒 9:16 竖版 + 中文字幕→自动配标题/封面/文案→打包成发布包。
- 核心用法（5 步）：1) faster-whisper（CPU INT8）转写出带时间戳字幕；2) 按字幕筛高光片段；3) FFmpeg 剪 30–60 秒 9:16 竖版、压中文字幕；4) 自动生成标题、封面、文案；5) 打包成发布包。
- 什么时候用 / 常见坑：长视频批量切片（播客、访谈、课程、直播回放）时用；作者自声明"Muse 联动方案尚需实测"——链路已通、联动待验，先跑一条验证。

**适用场景**：课程切片、播客切片、直播切片代运营。

**怎么用它搞钱**：长视频切片代运营 / 切片矩阵号。

**来源**：[@hodu382759](https://x.com/hodu382759/status/2126714375788691610) · 2026-11-29

### @MoyuAI：21 个仓库搭一个 Motion Studio——每段只留一个主力工具

**核心提炼**
- 解决什么问题：想搭一个代码驱动的动效工作室，不知道装什么——作者转述 @grok 2026-11-20 的清单：21 个仓库，每段只留一个主力工具：Remotion（视频编排）/ Anime.js（动效）/ Three.js（3D）/ Tone.js（音频）/ faster-whisper（字幕）/ FFmpeg（合成）。
- 核心用法（5 步）：1) 按段装主力工具；2) Remotion 做时间线与批量；3) Three.js 做 3D 场景；4) Tone.js 做音效；5) faster-whisper + FFmpeg 做字幕与合成。
- 什么时候用 / 常见坑：搭代码动效工作室时按清单取；注意 Remotion 商用授权（商业使用要看 license，别默认免费）。

**适用场景**：动效视频创作者、代码驱动视频团队。

**怎么用它搞钱**：动效视频代做 / Motion Studio 打包服务。

**来源**：[@MoyuAI](https://x.com/MoyuAI/status/2126690577043579269) · 引用 @grok 2026-11-20 原帖 · 2026-11-28

### @YULAN4569218142：10 个 Video Skills 选型——按痛点挑，别全装

**核心提炼**
- 解决什么问题：Claude Code 的视频 Skills 太多不知道装哪个——作者列了 10 个，按痛点挑：video-use、talking-head-editor、video-editing-pipeline、ffmpeg-usage、caption-clip、claude-shorts、video-wrapper、remotion-video、product-launch-video、claude-code-video-toolkit。
- 核心用法（链路）：素材→粗剪→字幕→包装→切片→发布→复盘，每段按痛点挑一个 skill；别 10 个全装，用哪个装哪个。
- 什么时候用 / 常见坑：用 Claude Code 做视频、想按需配 skill 时用；先定自己的痛点环节，再对照清单挑。

**适用场景**：Claude Code 视频用户、个人创作者。

**怎么用它搞钱**：Claude Code 视频工作流代搭 / 按环节接单。

**来源**：[@YULAN4569218142](https://x.com/YULAN4569218142/status/2126677496775028780) · 2026-11-28

### @MoyuAI：7 件套搭一个内容工作室 + 假仓库预警——装 skill 前先看 fork 数

**核心提炼**
- 解决什么问题：一个人搭内容工作室要哪些工具——作者转述 @Alexvx_nft 2026-11-16 原帖：7 件套 MiniMax-H3-Image（出图）、cinematic-skill（电影感）、tiny-voca（配音）、PeakCut（剪辑）、Phone Use（手机操作）、STE80 Humanizer（去 AI 味）、Hikaku（对比选片）。
- 核心用法（7 件套各管一段）：出图→电影感→配音→剪辑→手机操作→去 AI 味→对比选片。
- 什么时候用 / 常见坑：一个人搭内容工作室时参考；附一条预警：有人批量造假仓库蹭流量——30 个假 Gemini-Config-Checker 仓库，每个约 473 星、0 fork，装 skill 前先看 fork 数与提交记录，别只看星数。

**适用场景**：个人内容工作室、想一人成军的创作者。

**怎么用它搞钱**：内容工作室代运营 / 工具链打包教学。

**来源**：[@MoyuAI](https://x.com/MoyuAI/status/2126629172529229870) · 引用 @Alexvx_nft 2026-11-16 原帖 · 2026-11-28

### @loyu266934 + @AKhomssi：Muse 拍电影三件套——提示词 + 动画短片 + 虚拟摄制组

**核心提炼**
- 解决什么问题：Muse 拍电影缺一套成体系的方法——两条帖子合起来是三件套：muse-video-prompt-skill（电影级提示词）、muse-animated-short-film（动画短片全流程）、muse-video-skill（6 角色虚拟摄制组）。
- 核心用法（要点）：1) muse-video-prompt-skill：6 段式电影提示词，单镜头≤10 秒，尾帧接续，音频与口型留人工终审；2) muse-animated-short-film：角色表→故事圣经→关键帧→超级提示词→视频→配音→FFmpeg 合成，锁长宽比、match cut 转场，演示片《The Last Lantern》；3) muse-video-skill：导演/编剧/摄影指导/美术指导/特效/音效 6 角色 + 38 个参考案例，出创意包。
- 什么时候用 / 常见坑：用 Muse 拍短片、做系列视频时三件套串联用；提示词、短片流程、摄制组各管一段，别只装一个就指望全包；muse-video-prompt-skill 已在提示词优化库收录，跨库不重复计。

**适用场景**：Muse 用户、短片创作者、动画短片团队。

**怎么用它搞钱**：Muse 短片代做 / 三件套工作流代搭。

**来源**：[@loyu266934](https://x.com/loyu266934/status/2126830269001015337) · [@AKhomssi](https://x.com/AKhomssi/status/2126836958412382211) · 项目：[masonmosen/muse-video-prompt-skill](https://github.com/masonmosen/muse-video-prompt-skill)（提示词优化库已收录）、[sonlovinbot-team/muse-animated-short-film](https://github.com/sonlovinbot-team/muse-animated-short-film)（⭐193 · MIT · 更新于 2026-11-29）、[LuoJiangYong/muse-video-skill](https://github.com/LuoJiangYong/muse-video-skill)（⭐219 · MIT · 更新于 2026-11-28）· 2026-11-29

### @xaiwind：火柴人视频导演 A/B 两种模式——模型引擎 vs 代码引擎

**核心提炼**
- 解决什么问题：火柴人动画用模型抽还是用代码渲？作者对比 stickman-video-director 的两种模式：A 模型引擎走 Google Flow 出片，B 代码引擎本地渲染、不烧视频模型积分、人物更稳、更适合长讲解。
- 核心用法（4 步）：1) Codex/Claude/DeepSeek 写提示词；2) 选 A（Flow）或 B（代码本地渲染）；3) Flow 出片后剪映拼接；4) 先出 360p 试片，满意再升清。
- 什么时候用 / 常见坑：讲道理、科普、长讲解优先 B 模式；要画面生动、单条创意片可走 A；项目 8916★（帖称"8800 多 Star"）。

**适用场景**：知识博主、教程号、火柴人动画创作者。

**怎么用它搞钱**：火柴人科普视频代做 / 教程号矩阵。

**来源**：[@xaiwind](https://x.com/xaiwind/status/2126828737970708833) · 项目：[kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director)（⭐8916 · MIT · 更新于 2026-11-29）· 2026-11-29

### @iqtauhid：n8n 产品视频自动化——传张图就出成片、自动回写表格

**核心提炼**
- 解决什么问题：电商产品视频一张张手工做太慢——作者的 n8n 流程：表单传产品图 + 名称→自动建 Drive 文件夹→自动去背景→Kling 图生视频→视频与链接自动写回产品表→完成后发邮件通知。
- 核心用法（5 步）：1) 表单上传产品图与名称；2) 自动建 Drive 文件夹、去背景；3) Kling 图生视频；4) 视频与链接写回产品表；5) 完成后邮件通知。
- 什么时候用 / 常见坑：电商批量做产品视频时用；工作流文件本身需在评论区发"PRODUCT"并关注作者才给——先看流程思路，别急着要文件。

**适用场景**：电商卖家、产品视频批量团队。

**怎么用它搞钱**：电商产品视频批量代做 / n8n 自动化代搭。

**来源**：[@iqtauhid](https://x.com/iqtauhid/status/2126783268884271142) · 2026-11-29

### @mertnoodle：无真人动画号——5 件套链路，先跑通 30 秒再放大

**核心提炼**
- 解决什么问题：想做无真人动画号，不知道链路怎么串——作者给 5 件套：Claude 写脚本→ElevenLabs 配音→ChatGPT 出画面→Kling 做动画→CapCut 剪辑。
- 核心用法（5 步）：1) Claude 写脚本；2) ElevenLabs 配音；3) ChatGPT 出画面；4) Kling 做动画；5) CapCut 剪辑成片。
- 什么时候用 / 常见坑：做无真人动画号时用；先跑通一条 30 秒视频、把流程摸熟再放大，别一上来就批量。

**适用场景**：动画号、故事号、无真人出镜创作者。

**怎么用它搞钱**：无真人动画号代运营 / 动画短视频接单。

**来源**：[@mertnoodle](https://x.com/mertnoodle/status/2126677498502984158) · 2026-11-28

### @KOF97AI：AI 虚拟宠物号自动化——人设锁死 + 趣味对话 + 互动配音

**核心提炼**
- 解决什么问题：虚拟宠物号怎么做才不翻车——作者的自动化流：Claude 锁死宠物人设→写趣味对话与脚本→互动配音 + 数字宠物形象→分发到短视频平台；变现链路短，垂直小众胜过泛流量。
- 核心用法（4 步）：1) Claude 定死宠物人设；2) 写趣味对话与脚本；3) 互动配音 + 数字宠物形象出片；4) 分发短视频平台。
- 什么时候用 / 常见坑：做宠物/虚拟形象垂直号时用；人设要锁死、别每条换性格；垂直小众先跑通再扩，别贪大泛流量。

**适用场景**：宠物号、虚拟形象号、垂直小众创作者。

**怎么用它搞钱**：虚拟宠物号矩阵 / 宠物用品带货。

**来源**：[@KOF97AI](https://x.com/KOF97AI/status/2126825635255566488) · 2026-11-29

### @KOF97AI：Mac 本地高保真 TTS 配置 + 10 个开源 TTS 仓库一句话选型

**核心提炼**
- 解决什么问题：配音环节想本地跑、高保真、还能控情绪——作者给 Mac 本地配置：全精度 fp16 + 40 步 CFM 扩散 + 双长段微情绪 emo_alpha 0.25–0.30 + afftdn 降噪（IndexTTS-2-fp16 + mlx-indextts + SoulX-Podcast），另附 10 个开源 TTS 仓库一句话选型。
- 核心用法（要点）：1) 按配置跑 IndexTTS-2-fp16；2) emo_alpha 0.25–0.30 控微情绪；3) afftdn 降噪收尾。10 仓选型：Qwen3-TTS（3 秒零样本克隆）、CosyVoice（跨语言克隆）、Kokoro（82M 小模型、CPU 可跑）、Chatterbox（23+ 语言、75–100ms 延迟）、IndexTTS（情绪解耦 + 毫秒级时长控制）、Dia（[S1][S2] 多角色对话）、Fish Speech（80+ 语言）、F5-TTS、GPT-SoVITS、ChatTTS（注意非商用授权）。
- 什么时候用 / 常见坑：配音要高保真、想本地跑不依赖云端时用；ChatTTS 非商用授权，商用前看清；先按配置跑通一条再调参。

**适用场景**：配音环节重度用户、播客/有声书/短剧配音。

**怎么用它搞钱**：本地高保真配音代做 / TTS 配置代搭。

**来源**：[@KOF97AI](https://x.com/KOF97AI/status/2126834502131650907) · 2026-11-29

### @Aaron_Lallaa：成本与合规长文——订阅、API 价、许可证、YouTube 新规一次算清

**核心提炼**
- 解决什么问题：AI 视频的成本与合规边界总被忽略——作者一篇算清：订阅价、API 单价、租卡价、开源许可证限制、YouTube 变现新规与 16 个 AI 频道被封案例。
- 核心用法（要点）：1) 订阅：Dreamina 无限量只在 Ultra 年付 $2,999.50/年，且 30 天 Seedance 2.5 窗口（11 月 17–30 日）、仅网页、一次一个任务、480p/720p、不走 CLI/MCP；Gemini Ultra Colab 1000/月（$99.99）或 2000/月（$199.99），G4 约 8.7 CU/小时；Flow 免费每天 50 条，Veo 3.1 Lite 每条 10 积分；2) 每 8 秒 1080p API 价：Veo 3.1 Lite $0.64、Fast $0.96、Veo 3.1 $3.20、Omni 1.2 Flash $0.83、Kling 3.0 含音频 $1.34、Kling 4.0 $1.88、Seedance 2.0 $2.99、Seedance 2.5 $4.55、Wan 3.0 约 $0.92、Runway Gen-4.5 $0.96；3) 租卡：4090 约 $0.34/小时、5090 约 $0.69/小时；4) 许可证：Wan 3.0 不开源、Wan 2.2 Apache 2.0、LTX-2.5 年收入 1000 万美元以下可免费商用、MiniMax H3 排除美/欧/英/韩且商用产品须注明模型名、HunyuanVideo 1.5 排除欧/英/韩、Mochi 1 Apache 2.0；5) 平台规则：Dreamina/Kling/Higgsfield/Runway/Luma/Pika/Midjourney/Google 的 ToS 均禁端点自动化；YouTube 2025 年 7 月把"重复性内容"改称"非真实内容"，2026 年 7 月明确模板化批量 AI、惊吓内容、AI 人设讲财经/法律/健康不能变现；今年 1 月，16 个 AI 频道（约 3500 万订阅）一夜归零——11 个被封、5 个被清空。
- 什么时候用 / 常见坑：算成本、接商单、做矩阵号之前先读；作者建议：用已付费的订阅、抢一个黑五年度 deal、只调官方 API、租卡前读清许可证、走 YouTube API 上传、脚本坚持人工写。

**适用场景**：算成本的创作者、接商单的团队、矩阵号运营者。

**怎么用它搞钱**：先算清账再接单 / 合规出片本身就是接单卖点。

**来源**：[@Aaron_Lallaa](https://x.com/Aaron_Lallaa/status/2126788669843660845) · 文章 · 2026-11-29

### @modimorph：RTX 4090 跑 FastH3 Omni——30 秒单镜头 1080p 约 3 分钟出片

**核心提炼**
- 解决什么问题：4090 上跑 FastH3 Omni 有声视频，30 秒单镜头 1080p 怎么又快又稳——作者实测：432p 渲染约 163–167 秒 + SPAN x2 超分 9 秒，3 分钟出片；注意力占 GPU 内核时间 87.2%，省注意力比调内核更值。
- 核心用法（要点）：1) 核心提速：块稀疏注意力只留 10% 视频块——10 秒片 136 秒 vs 全注意力 463 秒（3.4 倍，计入缓存为 2.7 倍），字错率 13.6%→4.5%，脸部锐度降 19%；30 秒稀疏 637 秒 vs 全注意力预估 3265 秒（约 5 倍）；2) 720p 路线实测 12.7 分钟，脸部匹配 0.66，与早期最佳低分辨率片持平；原生 1080p 预估 55–60 分钟且 24GB 显存装不下；3) 超分选型：SPAN x2 18 秒、Real-ESRGAN x2plus 27 秒（皮肤蜡感）、SeedVR2 3B int8 361 秒（脸部细节最好、锐度 278 vs 直接缩放 15），但约 90 秒/秒视频太贵，生产用 SPAN；4) 30 秒提示词纪律：连续说话无静默节拍、每秒约 3 词共 6 行、4.1 秒干净人声参考、每行一个新手势、脸朝镜头、带时间码的运镜计划、8 步 Euler + guidance 1.0 + 身份 LoRA 0.8 + 真实感 LoRA 0.3；45–60 秒单镜头仍会编造台词（45 秒多出 66 词、60 秒多出 126 词），5×13 秒拼接最快 447 秒、字错率 6% 但接缝可见（色彩跳变、脸部匹配 0.59→0.50、接缝处 0.3–2 秒静音）；5) 两阶段质检：便宜检测器逐帧扫（CPU 约 3.5 分钟/30 秒片），VLM 只看被标记的秒数；6) LoRA 七轮：数据与音频动分最大（第 4 轮脸部匹配 0.34→0.48、声音匹配 0.59→0.70），第 7 轮未过 +0.03 测试线即停训。
- 什么时候用 / 常见坑：4090 本地跑 H3 有声 talking-head 时用；30 秒是单镜头上限，别贪 45 秒以上；Seed-VC 换声可提声音匹配 0.717→0.760 且不改动字错率，但要锁死音频长度否则口型崩；训练时 32 块权重走内存流式加载会让显卡空转，改流 16 块单步 2.29→1.64 秒。

**适用场景**：4090 本地创作者、talking-head 视频团队。

**怎么用它搞钱**：本地高性价比有声视频代做 / 4090 出片工作流代搭。

**来源**：[@modimorph](https://x.com/modimorph/status/2126750868368236894) · 文章 · 2026-11-29

### @superfang119：pi-H3 实测基准——2 步 vs 4 步，提速来自减步数不是解码器

**核心提炼**
- 解决什么问题：pi-H3 本地跑，2 步还是 4 步、DWD 解码器值不值——作者在 RTX PRO 6000 96GB 上实测 1344×768、124 帧（5.17 秒，带音频）：2 步 + DWD 热启动 23.53 秒、冷启动 36.34 秒、峰值 43.86GB；4 步 + DWD 41.80 秒/51.14 秒/43.91GB；4 步 + 原生 3D VAE 45.41 秒/53.12 秒/43.67GB；Turbo 8 步 + 3D VAE 78.85 秒/83.59 秒/42.61GB。
- 核心用法（要点）：1) DWD 只省 3.61 秒解码时间，提速主要来自 pi-Flow V2 砍步数（每步省约 8.5–9.1 秒）；2) 峰值都在约 43GB，因为 32B 文本编码器 + 31B 主权重常驻显存；3) 2 步音频质量明显差（-31.0 dB vs 4 步 -18.9 dB），且有牙齿/雨伞类伪影；4) 按显存选：8–12GB 用 FreeVideo，16GB 用 pi-H3 INT8 + DWD offload（864×480），24GB 用 pi-H3 2–4 步 + DWD，48–96GB 分层接力；5) 参数：max_raw_t 0.93（2 步）/0.96（4 步），final_step_size_scale 0.6，euler，CFG 1.0。
- 什么时候用 / 常见坑：本地跑 pi-H3、纠结步数与解码器时用；HyperFlow H3 Flash（31B→约 14B、GGUF、6 步无 CFG、Q4_K_M 9.1GB、4090 峰值约 23GB、5090 约 92 秒、4090 约 130 秒）与 FreeVideo（8GB 显存 + 16GB 内存、3060 Ti 上 5.2 秒约 35 分钟）为社区基准、非同卡实测，别直接对比；另注意 HyperFlow 许可证限制美/欧/英/韩；pixelaigc 的工作流（98★）是 3060/4060/4070 档的现成选择，作者回复称 pi-H3 吃显存、虚拟内存要调大，30 秒对话到结尾容易乱。

**适用场景**：本地有卡、跑 pi-H3 的创作者、ComfyUI 用户。

**怎么用它搞钱**：本地 pi-H3 出片代做 / 按显存档位帮客户选配置。

**来源**：[@superfang119](https://x.com/superfang119/status/2126537623691018627) · 文章 · 项目：[Lakonik/ComfyUI-piFlow](https://github.com/Lakonik/ComfyUI-piFlow)（⭐515 · Apache-2.0 · 更新于 2026-11-29）· 2026-11-28

### @JoeBuildsAI：Claude 剪视频——别只给一句"edit my video"，一次只派一个小任务

**核心提炼**
- 解决什么问题：拿 Claude 剪视频，一句"edit my video"丢过去结果往往很弱——问题不在模型，在任务粒度。
- 核心用法（3 点）：1) 一次只给一个小任务，别把整条剪辑需求一次甩过去；2) Claude 会调用 Whisper 把语音转成文字，再用 FFmpeg 按时间戳剪辑；3) 附 1 分 15 秒演示视频（视频内口播未转录）。
- 什么时候用 / 常见坑：已有成片、想用 Claude 做剪辑执行时用；这是英文短帖 + 演示视频，步骤细节在视频里，正文只有方法骨架。

**适用场景**：已有素材、想让 Claude 代劳剪辑执行的人。

**怎么用它搞钱**：剪辑代劳服务 / 把这套"小任务拆分"写成自己的剪辑 SOP 接单。

**来源**：[@JoeBuildsAI](https://x.com/JoeBuildsAI/status/2126843927282032755) · 2026-11-29（附 1 分 15 秒演示视频，视频内口播未转录）

### @KOF97AI：Antigravity + gflow-cli + Colab L4——一句指令把低分镜头拉满到 1080p

**核心提炼**
- 解决什么问题：Google 全家桶订阅权益（Flow 积分 + Colab 算力）各自吃灰、没串成一条自动出片线——这条工作流把 Antigravity 当调度中枢，gflow-cli 跑 Flow、google-colab-cli 调 Colab，本地脚本闭环跑通。
- 核心用法（4 步）：1) Antigravity 接指令后自动联网检索公版高清素材（示例为列宾油画《多自由啊！》），下载后本地裁切出 4 张连贯构图的关键首帧；2) gflow-cli 调度 Google Flow，刻意避开 720p、只用 360p 生成档（1 点/秒），4 段 8 秒自带环境音效的动态镜头合计只花 32 点积分，比直出 720p 的 96 点省三分之二；3) 本地 FFmpeg 交叉淡化转场，把 4 段缝成一条 30 秒基础样片；4) google-colab-cli 静默拉起 Pro 订阅赠送的 Colab 实例，挂载 22.5GB 显存 L4，用 Real-ESRGAN 43 秒把整条 30 秒超分到 1080p，成片自动回传本地、随即关停实例止费。
- 实测账单：单条 30 秒 Flow 32 点 + Colab 仅扣 0.52 CU（Pro 每月自带 200 CU，边际成本几乎为零）。
- 什么时候用 / 常见坑：手里有 Google AI Pro 订阅、想把 Flow 积分与 Colab 免费 GPU 联动时用；@lixf888 补充：gflow-cli 配成 MCP 接进 Antigravity，一句话就能调 Veo 3.1 跑首尾帧生视频，无损拼接突破 8 秒上限、拼接不扣积分；防封：单任务串行，别开高并发狂刷；作者结论：流程能自动化跑通，但提示词要非常明确、镜头描述要非常细致。

**适用场景**：有 Google AI Pro 订阅、想零边际成本批量出 1080p 成片的人。

**怎么用它搞钱**：用订阅赠送额度接低成本出片单 / 把这套四步工作流打包成代建服务。

**来源**：[@KOF97AI](https://x.com/KOF97AI/status/2126845818477166729) · 2026-11-29；另见 [@lixf888](https://x.com/lixf888/status/2126924137851695532)（gflow-cli 接 Antigravity 拼长片 + 防封提醒）

### @27huff：AI 视频 GitHub 仓库三类 watch 指南——先看变量，别整条照搬

**核心提炼**
- 解决什么问题：AI 视频相关的 GitHub 仓库太多，不知道先 watch 哪些——作者按用途分成三类，每类给用法，不给链接堆砌。
- 核心用法（3 类）：1) Seedance 与提示词仓库（dexhunter/seedance2-skill、ZeroLu/awesome-seedance、YouMind-OpenLab/awesome-seedance-2-prompts、ai-boost/awesome-image-video-prompts）：看别人把视频拆成哪些变量——镜头怎么动、人物怎么保持一致、光线和节奏怎么写；真要用先拿一个镜头试，别整条照搬；2) 短剧与分镜工作台（dramaclaw/dramaclaw、waooAI/waoowaoo、ArcReel/ArcReel、xuanyustudio/LocalMiniDrama、cth9191/animate）：看故事怎么拆成镜头、角色和场景怎么别跑偏；这类吃模型、吃素材、也吃后期，没到那个生产量先 watch 就行；3) 模型与生成底座（MiniMax-AI/MiniMax-H3、HITsz-TMG/VideoClaw）：看底层生成能力现在到哪了；但模型强不等于工作流通，剧本、分镜、素材管理、剪辑还得自己接。
- 什么时候用 / 常见坑：找工具、搭工作流之前先按这三类 watch 一遍；waoowaoo 库内已有独立条目，不重复计入；其余仓库星数与状态未在本档逐个核验，先 watch 再验证。

**适用场景**：刚搭 AI 视频工作流、不知道先看哪些仓库的人。

**怎么用它搞钱**：按这张地图给客户做工具选型咨询 / 短剧工作台代建。

**来源**：[@27huff](https://x.com/27huff/status/2126845850295189701) · 2026-11-29

### @KOF97AI：flow-studio——Mac 上 Flow 出图总被弹出的 Chrome 窗口打断，用后台独立 space 隔离

**核心提炼**
- 解决什么问题：Mac 开启台前调度时，用 Codex、Gemini 或 Claude 跑 Flow 生成任务，浏览器实例反复跳出来抢占焦点、打断前台工作流。
- 核心用法（3 点）：1) 方案叫 flow-studio，基于 gflow-cli 的思路重构；2) 平时调用轻量环境，自动在后台寻找独立 space 运行生成任务；3) 作者称生成速度和画面效果都很稳定，完全不打乱前台操作。
- 什么时候用 / 常见坑：Mac + 台前调度 + agent 跑 Flow 生成时用；帖内未给仓库链接，本档 GitHub 搜索"flow-studio"未定位到同名项目，仓库身份未核验，只收方法、不收仓库；作者未给实测数据，"速度与效果稳定"为作者自述。

**适用场景**：Mac 上用 agent 批量跑 Flow、不想被弹窗打断的人。

**怎么用它搞钱**：把这套后台隔离思路写进自己的 agent 视频工作流、接代建单。

**来源**：[@KOF97AI](https://x.com/KOF97AI/status/2126854422362018053) · 2026-11-29（帖内未给仓库链接，GitHub 搜索未定位同名项目）

### @KobinFlow：Colab 选卡实测——干错活 A100 比 L4 慢一倍、每帧贵 9.1 倍

**核心提炼**
- 解决什么问题：盲目抢 Colab 的 A100，以为贵的就是快的——作者拿 59 万顶点真实工程实测八轮，又翻了官方 google-colab-cli 源码，结论是选错卡反而多花钱。
- 核心用法（3 条铁律）：1) 选卡：A100 没有硬件光追核，3D 光追 / 常规微调 / 提深度图锁死 L4（200 CU 够跑 103 小时）；下权重先开 0 元 CPU；2) 防空烧：弃用 30 秒必断连的 colab exec，改挂 --timeout 0 即焚脚本头；3) 防丢片：底层 finally 跑完当场销毁整台云主机，成片必须直写 Google Drive。
- 什么时候用 / 常见坑：Colab 上跑 3D 光追、微调、提深度图这类活之前先对一下选卡表；标准脚本模板在帖内附图右下角，图片文字未逐字转录，照抄前先放大原图核对。

**适用场景**：Colab 上跑视频/3D 渲染、纠结抢哪张卡的人。

**怎么用它搞钱**：按这张选卡表帮客户省 Colab 算力费、接代跑单。

**来源**：[@KobinFlow](https://x.com/KobinFlow/status/2126892358340149408) · 2026-11-29（附图含标准脚本模板，图片文字未逐字转录；另：帖内引用的 @KobinFlow 五档派活帖实为 2026-11-28 18:18，不在本次窗口内）

### @superfang119：方知微 118 篇实作总索引——按 6 大卡点进，本地 H3/导演运镜/ComfyUI 全收录

**核心提炼**
- 解决什么问题：作者全号 201 篇长文里，本地 AI 视频实作散在各处、找一篇讲显存、一篇讲切镜要滑半天——这次减法只留 118 篇纯 AI 视频制作与音画工程实作（含近 48 小时刚跑完的 7 篇本地 MiniMax H3 硬核实测，10 篇中文作品附 English 双语直链）。
- 核心用法（6 大卡点直达）：1) 显卡显存吃紧：先读本地全栈开源神器合集定硬件档位；24GB 以上单卡想冲速度，对比 pi-H3 真机显存峰值与三大 H3 提速横评、HyperFlow H3 百万下载与 AA 六榜底层真相；作者站队：单卡 3090/4090 日常抽卡首选 pi-H3，视频编辑画质上限看 31B 8 步 LoRA，8GB 显卡先拿 FreeVideo 跑通；2) 一镜一抽卡拼起来太碎：看 MiniMax H3 单段多硬切深度实测（3 层切镜架构 + 6 大 ComfyUI 隐藏王炸，10–12 秒原生出 2–4 镜，切点误差仅 +1 帧/+42ms）；武侠打戏看同 Seed 盲测 4 支武侠 LoRA（动量涨 46%、耗时几乎为 0）；3) 画面平得像 PPT：把机位拆成「距离 + 高度 + 停留时长」，根治跨机位"三手怪"与广角后拉克隆路人，配 24 个镜头词对照着写分镜；4) 清晰度够高却一身 AI 塑料味：用像素遥测揪出过饱和和死黑陷阱（实测死黑占 19.99%、过饱和溢色 42.44%），对照 RelayVSR X2/X4 放大判断超分边界；5) 人物换镜头就变脸：一张图扩成 13 视角角色档案，出片糊脸或漂移按糊脸排查与一致性复测逐项收口；6) 声音发虚、30 秒以上长片总返工：对白控停顿和局部重配、YuE2 × H3 三次同步检查、五工具局部重跑流水线 + 309.5 秒小说长片逐镜验收。
- 栏目与最短路线：7 个专题栏目（硬件选型→导演控场→角色复盘→长片流水线→国风 MV→代码动效→声音与前期底图），01 栏 11 篇、02 栏 33 篇；另附 3 条最短路线跟帖（同线程）：刚入坑/8G–16G 显存先看 01 栏与《MiniMax H3 能本地跑了，但先别急着下载》；4090/5090 或 24G+ 显存、想把 H3 做成 2 分钟长片先看 02 栏与《H3 单段多硬切实测》；想做导演运镜/分镜/结构先看 04 栏。
- 什么时候用 / 常见坑：本地跑 H3、卡在某个具体环节时按卡点直达，不用从第一篇硬啃；索引本身是导航，单篇干货见各原帖；本条只读了索引正文前 111 行（共 298 行），后半栏目细节未逐条转录。

**适用场景**：本地跑 MiniMax H3、按环节找实测解法的人。

**怎么用它搞钱**：按这张索引给客户做本地 H3 落地咨询 / 代跑出片。

**来源**：[@superfang119](https://x.com/superfang119/status/2126902250799075629) · 文章 · 2026-11-29（索引正文前 111 行已读，共 298 行）

### @superfang119：H3 原生多硬切重拍 2.5K MV——36 镜压成 17 段，MotionContext 22 帧补偿公式

**核心提炼**
- 解决什么问题：36 个独立镜头单抽再拼接，拼贴感重——上一镜的风向和呼吸还没落稳，下一镜微表情又得从零起跳，环境底噪每刀剪辑点生硬断崖；作者用 MiniMax H3 单段原生多硬切，把 2 分 46 秒原创 MV《末班渡轮的磁带》v3 从 36 镜压成 17 段，实打实跑完一整支 166 秒完整片子。
- 核心用法（要点）：1) 三层架构：第一层 FL2VA 双帧跨空间正反打（冷青外甲板硬切 2700K 暖钨丝机舱，泪点 M12 上 20 步满血 native20，12.86 秒拍完"圆窗外女儿落泪→暖黄机舱内父亲挥手"）；第二层 FL2VA + MiniMaxH3AddGuide 三点潜空间硬钉（3 镜连续叙事大段，如 M06 琴房闪回首帧林汐停手、第 103 帧硬钉父亲机油手悬停琴键、尾帧林汐转头）；第三层 I2VA 单首帧 4 镜蒙太奇 + 闭口锁画外音（M10 只喂 1 张首帧，模型自己连切 4 个景别）；另有 MotionContext 22 帧潜空间三连终章（M15→M16→M17 共 28 秒，潜变量存盘续写，带速度矢量往前滑）；2) 实测账：17 段 768p 原生渲染 4427.7 秒（约 73.8 分钟），16 段一遍过；MAE 逐帧遥测：M06 两刀切点误差 +7ms/-87ms，M09 第一刀 -3ms，M10 第二刀 -34ms，M13/M14 切点误差 +13ms/-35ms；RelayVSR 2x 超分 1267.2 秒直出 2688×1536 真 2.5K，成片 851.61 MB，音画漂移 15.67 ms，死画面 0 个；3) MotionContext 22 帧补偿公式（同线程跟帖可直接抄）：渲染总帧数 =（目标秒数 + 22/24）× 24，再向上对齐 17k + 5 网格（上限 362 帧）；该段内所有正数 AddGuide frame_idx 全部 +22 偏移；解码后用 Trim 裁掉前导 22 帧画面 + 对应音频。
- 4 个大坑（API 原文为准）：1) PromptRelayEncodeTimeline 压根不认 H3——节点源码写死只支持 Wan 和 LTX，硬连会抛架构不支持报错，改用 H3 原生 Qwen3VL-32B 编码器分段语法 + AddGuide 多点潜空间硬钉兜底；2) MotionContext 续写会吃掉前导 22 帧，不补帧必欠帧（目标 14.15 秒只按 14.15 秒算帧，裁完直接少 0.92 秒），AddGuide 帧号不跟加 22 帧会提前近 1 秒砸进画面；3) M17 翻车实录：潜空间续写别硬拗大角度转身——M16 结尾父女面对面近景，M17 写"延续上一镜，两人一起转身并肩走向金色码头"，模型半秒内把面对面拧成远景双背影，画面中央搓出双人叠影残影；修复：前 1.5 秒延续面对面微笑，到 1.50 秒主动补一刀原生硬切进 35mm 远景金色码头双背影，重跑 453 秒零重影；4) 17 段合并后字幕差点退化：旧合成脚本按"一镜配一句歌词"，多镜并一段会两句挤同屏、逐字时间戳全对不上；修复：每个大段加独立子句时间窗数组，23 句原唱逐字呼吸字幕一字不差。
- 作者站队（3 句大实话）：MotionContext 最适合同景别、同方向、同色温的流畅推进，跨景别或大角度转身别硬拗过渡、主动给它一刀明确时间戳的原生硬切；多硬切长段宁可慢一点也绝不用 4 步蒸馏（本片主力 turbo8、强节奏三连切 pika6、核心泪点 native20，总渲染 73 分钟但 16/17 一遍过）；能用 H3 原生同炉同期声就别全套外挂补音效（48kHz 环境声 + 切镜声场反差，提示词严守无负向词红线、非叙事配乐置空）。
- 什么时候用 / 常见坑：本地 ComfyUI 跑 H3 多硬切、做 MV 或短剧长段时用；浏览器报告版"4 大坑"（段数>3 变脸/穿帮、时间轴只支持 2:1、第 4 段后无角色、超 20 秒自动切两段）与 Article 原文不符，本条以 API 原文 4 坑为准；同线程公式跟帖另有"多硬切时间轴公式"说法未在帖内出现，不采用。

**适用场景**：本地 ComfyUI + H3 做 MV、短剧长段的创作者。

**怎么用它搞钱**：H3 多硬切 MV 代做 / 把这套三层架构写成接单 SOP。

**来源**：[@superfang119](https://x.com/superfang119/status/2126908122807861429) · 文章 · 2026-11-29；公式跟帖：[@superfang119](https://x.com/superfang119/status/2126908277648929160)

### @GaoShanZkk：15 个 GitHub 仓库拼 Claude 动画工具链——分镜→动画→风格→画质→剪辑发布

**核心提炼**
- 解决什么问题：用 Claude 做动画，缺的不是模型、是一套专业制作工作流——这份清单把手绘、循环动画、立体纸艺、动态设计、超分修复、3D 建模一次配齐，15 仓合计约 91 万星（API 实测 910,008★）。
- 核心用法（15 仓一句话选型，星数与 LICENSE 均为 2026-11-29 GitHub API 实测）：分镜绘制：Excalidraw（136473★ MIT，手绘风格白板，画分镜/场景草图/故事流程图）；动画生成：papercraft（1495★ MIT，立体纸艺 Skill，纸张折叠/展开动画/交互场景/纸艺小游戏）、anidoodle（2187★ Apache-2.0，纯代码生成手绘插画/涂鸦/循环动画/创意短片）、mg-styles-15（4084★ MIT，15 种 Claude 代码实现的 MG 动画风格，每种有成片 + 完整提示词 + 源代码）、Lottie（32669★ MIT，AE 动画转轻量 JSON，网页与移动端流畅播放）、Three.js（119687★ MIT，网页端 3D，代码构建三维场景/粒子特效/交互动画）、MCP for Blender（36188★ MIT，Agent 直接操控 Blender，自然语言做建模/材质/灯光/场景）；风格设计：unslop（23244★ CC-BY-4.0，专治 Vibe Coding 廉价感与 AI 味，重调字体/配色/布局/视觉细节）、Hallmark（62635★ MIT，为 Claude Code/Codex/Cursor 打造的设计 Skill，摆脱模板化审美）、Open Design（110084★ Apache-2.0，本地优先开源 AI 设计工作室，动画/网页/应用原型/图片/视频/演示文稿）；画质修复：rembg（25753★ MIT，AI 抠图，自动去背景、本地运行批量处理）、Real-ESRGAN（37733★ BSD-3-Clause，超分修复，模糊低分辨率图片与视频变清晰、动漫画质增强）；剪辑发布：ComfyUI（149113★ GPL-3.0，节点自由搭建生图/生视频/素材处理工作流）、HyperFrames（92386★ Apache-2.0，HeyGen 开源，Claude/Codex 用 HTML 与代码创建视频、可参考已有视频重建可编辑工程）、Remotion（76429★，React 代码制作视频，动态字幕/镜头转场/数据可视化/程序化动画，渲染 MP4 成片）。
- 串法：分镜绘制 → 动画生成 → 风格设计 → 画质修复 → 剪辑发布；作者结论：拉开差距的不是换更贵的视频模型，而是搭一套更专业的制作工作流。
- 什么时候用 / 常见坑：用 Claude 做动画、想按环节配工具时对照这张地图；HyperFrames 与 Remotion 库内已有条目（HyperFrames 11-16 记 84757★，本次实测 92234★；Remotion 多条目已覆盖），本条只做选型地图、不重复立项；Remotion 仓库 LICENSE 字段为未识别，商用前先核对授权（库内已有提醒）。

**适用场景**：用 Claude/Codex 做动画、想一次配齐工具链的人。

**怎么用它搞钱**：按这张地图给客户搭动画工作流、接代建单 / 动画代做。

**来源**：[@GaoShanZkk](https://x.com/GaoShanZkk/status/2126922092130267264) · 2026-11-29（附 35 秒演示视频，视频内口播未转录；15 仓星数与 LICENSE 均为当日 GitHub API 实测）

### @tangxc9ke：播客切片代剪服务——8 个开源工具拼流水线，7 个客户每月 $4,200（收入未经证实）

**核心提炼**
- 解决什么问题：播客主想把长节目切成竖屏短片分发、又不想养剪辑师——这套全开源流水线一个人就能跑，作者按转述案例拆成可行性、报价与坑。
- 核心用法（8 工具链路）：yt-dlp 下载 → faster-whisper 转文字 → auto-editor 剪掉空白 → MoviePy 加竖屏版式和字幕 → FFmpeg 导出 → ComfyUI 做封面 → Piper 做 AI 配音片头 → n8n 串起审核和通知；AI 负责调度，人只看最后的成片。
- 变现账（转述案例 @dan1from）：每月 20 条带字幕 Shorts/TikTok 短片、每个客户 $600，7 个客户每月 $4,200（未扣成本）；获客：先挑 B2B/财经/健身中小播客主或直播回放商家，免费帮目标播客剪 3 条样片私信发过去、再附按月报价；交付：客户在共享表格贴链接，n8n 自动触发、人工审核、自动推送到客户网盘或 Slack；加价项："额外 10 条""当天交付"。
- 什么时候用 / 常见坑：收入数字是当事人自述、无截图或第三方核实，作者原文已注明，本条照录不背书；帖子末尾引导评论区领 PDF，有引流成分；坑：AI 挑的高光片段可能没头没尾，一定要保留人工审片、提示词要求每段必须有完整观点或笑点；只剪客户自己有版权的节目、合同写清授权；人名术语转写易错，每个客户建一份专有名词表、转写后自动替换；价格被同行压低时别只卖"剪片"，卖"每月固定上新 + 数据复盘"；长文其余案例（文字放置游戏、拳击计数 App、Chrome 扩展）与 AI 视频无关，未计入。

**适用场景**：想接播客切片代剪单、已有 Python/命令行基础的人。

**怎么用它搞钱**：播客切片代剪包月服务（20 条/$600/客户为转述定价参考）。

**来源**：[@tangxc9ke](https://x.com/tangxc9ke/status/2126923067960266888) · 2026-11-29（案例 1 播客切片代剪；收入未经证实，作者原文已注明）

### @dapeng667：6 个 AI 短剧自动化项目选型地图——一句话出整部短剧 vs 小说改编

**核心提炼**
- 解决什么问题：AI 短剧开源项目太多，不知道哪个管哪段——这篇按输入方式一次点齐 6 个，星数不低、都能把出片流程自动化。
- 核心用法（6 项一句话选型，星数与 LICENSE 均为 2026-11-29 GitHub API 实测）：火宝短剧（chatfire-AI/huobao-drama，18088★，库内已有独立条目）：输入一句话生成整部短剧，剧本到成片全自动；Toonflow（HBAI-Ltd/Toonflow-app，23180★，库内已有独立条目）：把小说一键改成短剧或漫剧；Pixelle-Video（AIDC-AI/Pixelle-Video，30595★ Apache-2.0）：自动生成短视频，写稿、配乐、出片包办，支持漫画风格，零基础可用；Jellyfish（Forget-C/Jellyfish，7443★，库内已有独立条目）：一站式短剧制作，剧本、分镜、角色一致性管理、后期剪辑；waoowaoo（waooAI/waoowaoo，15015★，库内已有独立条目）：工业级 AI 影视全自动生成平台，导入小说自动拆分镜、设定角色、生成视频配音；ViMax（HKUDS/ViMax，13059★ MIT）：内置 Novel2Video 模块，专用于把长篇小说改编成短剧。
- 什么时候用 / 常见坑：按输入选：只有一句话主题用火宝短剧，有小说原著用 Toonflow/waoowaoo/ViMax，想零基础快速出短视频用 Pixelle-Video；帖内 waoowaoo 链接写的是 saturndec/waoowaoo，API 实测与 waooAI/waoowaoo 同仓同星（15015★），库内按 waooAI/waoowaoo 计；Pixelle-Video 与 ViMax 为本条新带入，其余 4 个库内已有独立条目，不重复立项。实测警示（@gb9886，2026-11-29 评论区，回复本帖）：照流程跑过一次，2 天、约 1,750 灵感值，出来一集废片——全景里可灵的对口型只认出一个角色；全景多角色对口型是自动化短剧流水线先要过的关。

**适用场景**：想批量出短剧、按输入方式挑工具的人。

**怎么用它搞钱**：短剧批量生产接单 / 小说改编短剧矩阵。

**来源**：[@dapeng667](https://x.com/dapeng667/status/2126924158437306757) · 2026-11-29

### @JM866866：Google Flow 省三倍积分——别再用 Quality 模式，360p 试片 + 免费放大到 1080p

**核心提炼**
- 解决什么问题：黑五开完 Google AI Pro，每月 1000 个 Flow 视频积分 + 每天 50 点免费日额度放着过期——作者对照官方最新计费和模型退场日期，给了一套顺下来的省积分打法。
- 核心用法（5 步）：1) 别再沿用几个月前老帖子的 Quality 模式（一条就要 100 点），也别用将于 12 月 5 日下线的 Fast / Omni 1.1；2) 进门先调 Nano Banana（Pro 每天可生 100 张）把人物定型三视图和首尾帧锁死；3) 动起来全切 Omni Flash 1.2 的 360p 模式，每秒只要 1 点，一条 8 秒动作测试才花 8 分；4) 挑中满意镜头后在工具内点放大成 1080p（1–10 秒同样 0 积分升级）；5) 提示框默认出图数量从 x2/x4 改成 x1，免得手滑扣双倍；每天 50 日额度当晚清零，记得用完。
- 什么时候用 / 常见坑：手里有 Google AI Pro、Flow 积分按月清零时用；与早档 @JM866866 Google Flow 攻略条目互补（早档：1000 积分=125 条 8 秒草稿 vs 41 条直出 720p、分段 + Camera、360p+Colab 超分），本条是"先 360p 试片、工具内免费放大"的省积分路线；"省三倍"为作者说法，未独立核算。

**适用场景**：有 Google AI Pro、Flow 积分总用不完又怕浪费的人。

**怎么用它搞钱**：用赠送积分低成本批量出片、接代做单。

**来源**：[@JM866866](https://x.com/JM866866/status/2126928394181054797) · 2026-11-29

### @MoyuAI：Cashflow Radar Vol.003——AI 视频三线并进 + Agent 游戏工作室方法论

**核心提炼**
- 解决什么问题：每周开什么方向最赚钱，缺一张有实测数据的雷达——这期周报（调研窗口 2026-11-23～11-29）把 AI 视频三条线的星速、一个游戏工作室方法论和一个降价信号一次给齐。
- 核心用法（视频相关三点，Article 全文经 fxtwitter API 直读核验）：1) AI 视频三线并进：openmotion 本周 +2.6k 星（14,600→17,220，增速较上周 +4,000 放缓）、heygen-com/hyperframes 本周 +3.2k 星、zhouxiaoka/autoclip 本周 +4.1k 星（开源 OpusClip 替代）、jub0t/Concat 本周 +2.8k 星（开源 CapCut 替代）；VoiceStudio 115,970→119,388 星（+3,418，增速较上周 +5,732 放缓）；2) Agent 游戏工作室（本期卡片 2）：nexu-io/opengame，openmotion 同团队 2026-11-25 新开仓，4 天 2,959 星（11-25：5 → 11-26：1,504 → 11-27：987 → 11-28：465，增速逐日放缓；2026-11-29 GitHub API 实测 3237★ Apache-2.0），把 Claude Code / Codex / DeepSeek 等 20+ 本地编码 Agent 变成游戏工作室，25 个可玩 HTML5/Three.js 模板、12 个 MCP 工具，可发布到微信 / 抖音 / TikTok / Telegram / itch.io；打法是"玩法库 + Agent 换皮管线"：70+ 已验证玩法作模板，Agent 批量换皮、改数值、换题材、自动出包，7 天内用模板改 1 款微信小游戏提审，微信小游戏首发激励最高 5,000 万流水不分成、2,000 万激励金，代做服务 2,999–9,999 元/款；3) 降价信号：Wizstar R1 于 11 月 27 日登 Product Hunt 日榜第 1，主打 Seedance 2.0 级产品视频、0.06 美元/秒；文章判断：AI 视频正在降价，卖"生成"不如卖"工作流"。
- 什么时候用 / 常见坑：按周看方向、找下一个可复制的"工作室方法论"时用；opengame 开源免费、无官方商业版，代做报价与激励数字为文章口径，未独立核验；本周被过滤的信号（GTA VI 上 PC 族群、免费模型聚合、Windows 小工具刷屏簇等）文章已注明不采纳，本条不转述。

**适用场景**：每周定方向、想把视频工作室方法论复制到新赛道的人。

**怎么用它搞钱**：按雷达挑方向——游戏换皮代做 / 微信小游戏首发激励 / 视频工作流代建。

**来源**：[@MoyuAI](https://x.com/MoyuAI/status/2126949820434907246) · Article：[Cashflow Radar · 商业雷达调研报告 Vol.003](https://x.com/i/article/2126946364613332992) · 2026-11-29

### @pche2020：编码 Agent 做短剧——结构化工作流规则才是生产力

**核心提炼**
- 解决什么问题：都以为 Claude Code、Codex 这类编码 Agent 只能给程序员写代码——Orange AI 后台数据显示，最火的 Skill 竟是一套做 AI 短剧全流程的剧本和分镜工具。
- 核心用法（3 点）：1) 只要把"拆角色、排大纲、做设定、写剧本、切分镜"这些步骤写成清晰稳定的工作流规则，编码 Agent 照样是最听话的多步骤内容生产引擎，根本不局限在写代码；2) 一句话 prompt 是玩具，结构化多步骤工作流才是王道；3) 当非程序员也开始拿编码 Agent 当内容生产流水线跑的时候，最先被颠覆的可能是跟写代码毫无关系的内容行业。
- 什么时候用 / 常见坑：给 Agent 派多步骤内容生产任务时用——先写死工作流规则再开工，别只甩一句话；本条为对 Orange AI 后台数据的评论解读，"《AI 短剧制作全流程技能集合》"一名引自被引用的 11 月 28 日 Orange AI 原帖，未独立核验原文，Skill 本体未在帖内给仓库链接，不单独立项。

**适用场景**：想让编码 Agent 批量出短剧剧本/分镜、搭内容生产流水线的人。

**怎么用它搞钱**：把短剧生产步骤写成 Skill 卖/接单 / 用 Agent 批量出剧本分镜。

**来源**：[@pche2020](https://x.com/pche2020/status/2126952730291994962) · 2026-11-29

### @cheery9998：自媒体三件套自动化——卡片 + 带货视频 + Colab 跑视频

**核心提炼**
- 解决什么问题：做自媒体最耗时间的不是写字，是发完稿还要到处找图、做精美卡片、剪带货视频——这篇一次翻出 3 个刚更新的开源工具，全能接进 Antigravity 和 Google 生态。
- 核心用法（3 个工具，星数与 LICENSE 均为 2026-11-29 GitHub API 实测）：1) agy-vcp-cards（CXYY5688/agy-vcp-cards，1★，暂无 LICENSE）：今天刚更新的 Antigravity MCP 插件，内置 7 种实体卡片框、16 套高级美学配色，一行提示词给排版/字体/配色/字号方案 + HTML 代码，粘贴给 Antigravity/Gemini 就能渲染成可直接发 X 和小红书的质感卡片图；2) gemini-flow（syarief02/gemini-flow，10★，暂无 LICENSE）：丢 1 个商品链接自动出带货视频，基于 Gemini Pro + Google Flow 的开源自动化流水线，自动出 3 张关键帧再调 Flow 生成宣传短片，产品名读错时能自动纠正为正确发音；3) WanGP2Gcolab（arramuse-lab/WanGP2Gcolab，0★，暂无 LICENSE）：今天刚更新的轻量脚本，直接调免费 Google Colab GPU 跑 WanGP 生成视频，生成完自动用 FFmpeg 合成并压好字幕，跑完直接下载，电脑没独显也能玩。
- 什么时候用 / 常见坑：三仓均未过库内 20★ 收录线、且均暂无 LICENSE，按早期项目记在本条内，不单独立项，待长大再说；推荐搭配：高颜值配图卡片 → 1，电商/TikTok 商品宣传片 → 2，没显卡白嫖 Colab 跑视频加字幕 → 3。

**适用场景**：自媒体创作者、想把做图和出片两块磨人活先自动化掉的人。

**怎么用它搞钱**：卡片/带货视频批量代做 / 低成本矩阵号出片。

**来源**：[@cheery9998](https://x.com/cheery9998/status/2126983255899377908) · 2026-11-29

### @naodai87：ComfyUI 换人/舞蹈工作流优化——深度图和白模都是多余的

**核心提炼**
- 解决什么问题：跟着抖音教程搭 ComfyUI 换人/舞蹈工作流，步骤越堆越多——作者自己跑了一遍发现，深度图和白模两个步骤根本是多余的。
- 核心用法（3 点，23 秒四格对比演示视频，视频为画面演示、无口播）：1) 猜哪个步骤多余——答案是深度图和白模都是多余的，抖音教程真的会带你去荷兰；2) 不自己跑一遍是真的不知道，优化了整个工作流，这样的视频 6 分钟能出一个；3) 四格对比：原片 / 深度图 / 白模 / 换成我们的角色，一眼看清哪步在干活、哪步在走过场。
- 什么时候用 / 常见坑：跑 ComfyUI 换人/舞蹈工作流、怀疑教程步骤注水时用——先砍一步跑一遍再决定；原创：抖音 @火龙果吃太多，video ID 7651954338940356166，舞蹈：星奇摇，音乐：沦陷 DJ。

**适用场景**：ComfyUI 换人/舞蹈玩家、想压短单条出片时间的人。

**怎么用它搞钱**：舞蹈换人视频批量代做 / 工作流优化教学。

**来源**：[@naodai87](https://x.com/naodai87/status/2126996938763690283) · 2026-11-29

### @Dunduncoming：dunseek-colabflow——Google Pro 白嫖视频工作流，50 积分 + 0.17 CU 出两条片

**核心提炼**
- 解决什么问题：黑五上了 Google Pro，大部分人只用 Gemini——其实 Pro 自带的 Flow 积分和 Colab 算力单元就能串成一条完整视频工作流，一分钱不用多花。
- 核心用法（4 步，Article 全文经 fxtwitter API 直读核验；浏览器版"三幕式（Gemini 3 Pro）/ 22.59 秒无声单镜头（Veo 3.1 Fast）"与原文不符，已按原文重写）：1) 先出 1 张"定妆图"锁死主角不崩脸（0 积分）：gflow 里的 Nano Banana 2.1 出一张 1376×768 橘猫宇航员定妆图，定死三样标志物——胖橘猫圆脸、白色宇航服、胸口蓝色猫爪徽章，后续所有镜头全靠它锁造型；2) 一镜 i2v + 二镜 r2v（20 积分）：最省积分的 veo-lite 模型（每段约 7.93 秒、只扣 10 积分），镜头 1 图生视频让定妆图动起来，镜头 2 参考图生视频切到太空站穹顶窗，场景天翻地覆、胸口猫爪徽章和五官分毫不差，两段拼起来加 0.6 秒淡入淡出转场，刚好 15.26 秒；3) 踩坑后升级配音（0 积分）：第一条片在 Colab 用 edge-tts 配音有人声机械腔，改用 gflow 内置 Gemini TTS（Puck 音色，不扣 Flow 积分），12.27 秒中文旁白一口气合成，带呼吸感、带停顿，原速放进 15.26 秒画面严丝合缝；4) 把素材甩进 Colab"用完即焚"后期工厂（2 分 14 秒全自动）：google-colab-cli 拉临时云端机器，一口气干 5 件事——自动传素材、修音与响度统一到 -16 LUFS、跑 Whisper 反推字幕时间轴（15.79 秒跑完，两句台词一字不差）、混音压制（保留 18% 视频原生环境音垫底，叠自然人声、0.6 秒淡入淡出转场、Noto Sans SC 电影字幕，导出 720P MP4）、拉回本地立刻 colab stop 销毁机器，MacBook 风扇都没转。
- 实测账单（作者盯着终端前后查余额实测）：22.59 秒《深夜雨天橘猫咖啡馆》（3 镜）30 积分 + 约 0.10 CU；15.26 秒《橘猫宇航员出征望地球》（2 镜）20 积分 + 几乎 0 波动；两片连跑合计（含中途重制与烟雾测试）共 50 积分 + 仅扣 0.17 计算单元（448.87 → 448.70）；月免费额度每月 1000 个 Flow 积分 + 200 个 Colab 计算单元，够做约 50 条 15 秒同款短片或约 33 条 22 秒三镜短片，定妆图和自然配音实测根本不消耗积分。
- 3 个小坑：1) colab exec 默认 30 秒无屏幕输出就会自动断连，装依赖或压视频时记得让 AI 带上 --timeout 300；2) Colab 新环境跑 faster-whisper 的兼容坑：新版 Colab 自带的 PyAV 与 CUDA 运行库会导致 faster-whisper 直接读文件或调 GPU 报错——让 AI 先用 ffmpeg 把音频转成纯 PCM 数组喂给 Whisper，并直接走 CPU int8 模式，12 秒音频 15 秒稳稳跑完对齐；3) 装完 gflow 记得关统计：先跑一句 gflow telemetry off 关闭默认遥测，平时按个人创作节奏正常跑，别写死循环连夜狂刷，保护好自己的 Google 账号。
- 什么时候用 / 常见坑：有 Google AI Pro、想把每月白送的 1000 积分 + 200 CU 花在视频上时用；整套流程已打包成开源 Skill：dunseek-colabflow（Yinmu/dunseek-colabflow-skill，1★ MIT，2026-11-29 GitHub API 实测，刚开源），适配 Claude Code、Codex、Cursor、Antigravity，复刻 3 步：把 Skill 丢给 AI 助手让它装好 CLI 和配账号（浏览器弹 Google 登录页时自己点确认授权）→ 以后做片子只要说一句人话 → 收成片、看账单，云端机器交付前自动销毁；作者称流程完全合规（google-colab-cli 官方鼓励用法，不挖矿、不挂长期后台服务），轻薄本不想装 ffmpeg/Python/中文字体/几 GB 模型权重时尤其适合。

**适用场景**：有 Google AI Pro、轻薄本用户、想零成本批量出配音短片的人。

**怎么用它搞钱**：用赠送额度低成本批量出片接代做单 / 按这套 Skill 给客户搭白嫖工作流。

**来源**：[@Dunduncoming](https://x.com/Dunduncoming/status/2126998093833093242) · Article：[不花一分钱！Google Pro 自带一个视频生成工作流](https://x.com/i/article/2126700202929340416) · 项目：[Yinmu/dunseek-colabflow-skill](https://github.com/Yinmu/dunseek-colabflow-skill) · 2026-11-29

### @SolhawkGo：都用 Claude 做视频，五种工具链成品差十万八千里

**核心提炼**
- 解决什么问题：都用 Claude 做视频，成品却能差出十万八千里——同一个场景五种做法摆在一起看，差距一目了然。
- 核心用法（5 种工具链按场景选，浏览器报告误写"四种"，以 API 原文五种为准；附四路同屏对比视频，引用的 11 月 27 日帖子视频为 10 秒）：1) Python：最自由，手绘质感能做出来，艺术动画、数学演示、数据可视化都吃得下；2) Motion Canvas：干净顺滑，知识科普、技术教程；3) Remotion：React 那套，批量做模板化视频更顺手；4) Three.js：直接在网页里实时渲染，交互式 3D 场景和沉浸感是强项；5) Blender：完整的建模加渲染，电影级光影、运镜、产品展示都能拿下，代价是渲染最费时间。
- 什么时候用 / 常见坑：立项先定工具链再写提示词——Prompt 不是全部，选什么工具链直接决定成品档次；与早档 @CryY666666 五套技术栈条目互补（早档按技术栈分，本条是同一场景横向对比）。

**适用场景**：用 Claude 做视频、纠结选哪条技术路线的人。

**怎么用它搞钱**：按场景选对工具链再接单 / 工具链选型咨询。

**来源**：[@SolhawkGo](https://x.com/SolhawkGo/status/2126999575160357185) · 2026-11-29

### @GitTrend0x：claude-shorts-skills——家用电脑变竖屏短视频工作室

**核心提炼**
- 解决什么问题：一台家用电脑怎么做竖屏短视频工作室——4 个 Claude Code 技能，把脚本、配音、分镜、运镜、音效、审片 Agent 到最终渲染串成一条龙。
- 核心用法（4 个技能，仓库星数与 LICENSE 均为 2026-11-29 GitHub API 实测）：fahniazz/claude-shorts-skills（409★，暂无 LICENSE）：55~70 秒的 3D 卡通故事短片（脚本、配音、分镜、运镜、音效、审片 Agent 到最终渲染一条龙）、逐字同步的绿幕字幕、Minecraft 短视频脚本和代码驱动的 Minecraft 故事片；每一帧都是 three.js + Remotion 在家用电脑渲染，不用 AI 视频生成器，不用素材库；作者的几个频道已经在用它批量出片，"一台电脑，就是一家动画公司！"。
- 什么时候用 / 常见坑：想零生成器成本、在家用电脑上批量出竖屏动画短片时用；仓库暂无 LICENSE，商用前注意授权；帖内其余 4 项（前端设计、机器人、手机代操、顶会 Rebuttal）与视频无关，未收。

**适用场景**：想在家用电脑上批量出 3D 卡通/Minecraft 竖屏短片的人。

**怎么用它搞钱**：竖屏动画短片批量代运营 / 频道矩阵出片。

**来源**：[@GitTrend0x](https://x.com/GitTrend0x/status/2127002159921160197) · 项目：[fahniazz/claude-shorts-skills](https://github.com/fahniazz/claude-shorts-skills) · 2026-11-29

### @KOF97AI：固定拟人橘猫 IP + 周边带货闭环——单条 86 万赞，2 天 288 单

**核心提炼**
- 解决什么问题：AI 视频流量来了接不住变现——把一只橘猫做成固定拟人主角，批量出日常短视频，流量爆发后直接挂橱窗卖周边，闭环已经跑通。
- 核心用法（4 点）：1) 把橘猫做成拟人主角，批量生成上班打工人、洗澡、拆快递等生活向短视频，单条爆款能跑出约 86 万点赞；2) 流量爆发后直接带货承接，主推印有该固定猫咪 IP 的帆布袋、钥匙扣和马克杯等轻量周边；3) 实测：两天累计卖出 288 单，销售额突破 3.1 万元，拿到了近 5000 元带货佣金；4) 结论：只要视频形象和人设保持一致，日常情绪向内容就能低成本转成电商周边的长期复购资产。
- 什么时候用 / 常见坑：有固定角色 IP、想把短视频流量转成周边复购时用；销售额与佣金为作者自报，未独立核验；帖尾 @grok 提问（实际落地容易遇到哪些瓶颈）不属于方法，未采用。

**适用场景**：有固定角色 IP、做情绪向日常短视频、想接周边带货的人。

**怎么用它搞钱**：固定 IP 短视频 + 轻量周边带货 / 同款 IP 代运营。

**来源**：[@KOF97AI](https://x.com/KOF97AI/status/2127007521970036784) · 2026-11-29

### @kassadin_brad：5-Step AI Video Production Workflow——一句话创意到 25 秒竖屏视频

**核心提炼**
- 解决什么问题：从一句话创意到一条 25 秒竖屏视频，中间缺一张可照抄的流程表——这篇英文帖把五步一次拆清。
- 核心用法（5 步，英文原帖）：1) AI Storyboarding：先把创意拆成带时间戳的分镜表（S01–S10），含构图、动作、道具、声音与一致性规则，再生成视觉；2) Generate 4 Core Image Assets：角色三视图、空背景场景、产品图、构图参考，先锁死角色和产品一致性；3) Image-to-Video：把 4 张参考图一起喂给视频节点，逐镜头生成、多拍几条，先小样测试以省积分；4) Reverse-Engineer Audio Prompts：把粗剪或场景描述发给 AI，提取音乐关键词（风格、BPM、乐器、情绪、音效），在 Suno 生成定制 BGM 与人声；5) Post-Production：按节拍剪辑（硬切/跳切）、闪光转场、定格画面、ASMR 音效、黑场收尾。
- 什么时候用 / 常见坑：做产品类竖屏短视频、想先锁一致性再动视频时用；Suno 生成 BGM 与人声注意商用授权。

**适用场景**：产品宣传竖屏短视频、想按工业流程出片的人。

**怎么用它搞钱**：产品竖屏广告批量代做 / 按五步流程接单。

**来源**：[@kassadin_brad](https://x.com/kassadin_brad/status/2127009691230470471) · 2026-11-29

### @superfang119：H3 双架构同题盲测——四点潜空间硬钉 vs 六段式 Ref2VA + 真 2.5K 零残留复刻

**核心提炼**
- 解决什么问题：8 秒"先切世界·再燃换装"双段变装，怎么在 MiniMax H3 里一次拍出切点准、换装零穿帮、暗部不死黑、还能直出真 2.5K 的商业版——作者用同一女主、同一随机种子，把两套架构正面跑了一轮同题盲测。
- 核心用法（Article 全文经 fxtwitter API 直读核验；灵感来源 @the15frame《纸焰幻境 · 暗夜觉醒》重制版）：1) 帧级结构：8 秒竖屏、192 帧、24fps、17×11+5 原生帧网格，四拍递进——第 62 帧（2.58 秒）单帧硬切、第 110 帧（4.58 秒）换装、第 136 帧（5.67 秒）补全身锚点、第 146 帧后怼脸特写；特写切点原计划第 156 帧（6.500 秒），两架构同在第 146 帧（6.083 秒）完成硬切，提前 10 帧；2) 四个暗坑：下半身旧衣泄漏（模型全局自注意力舍不得丢首帧下半身强特征）、爆燃火焰死白截断（RGB 飙过 248 的纯白死斑）、暗殿阴影死黑（死黑像素 8.5%–28%，超 6.0% 电影母带门禁红线）、PromptRelayEncodeTimeline 节点误用（只给 Wan 和 LTX 写了交叉注意力掩码，不支持 MiniMax H3 的音视频联合 nested_tensor，还会丢 H3 的视觉参考槽位）；3) 同 Seed 对决：架构 A（FL2VA + 双重 MiniMaxH3AddGuide 四点物理硬钉，turbo8 八步）183.78 秒，架构 B（官方六段式 Ref2VA 四图全参考，10 步）173.46 秒，同画布 768×1344、同 192 帧、Kijai BF16 SolAttnPatch（关 INT8 QK/PV 防脸部麻点）；结果：切点误差都是 0 帧；B 第 110 帧出现"上半身黑金胸衣 + 下身白裙摆"半截混搭，特写脸型漂移一成多、虹膜染成发光火眼，A 稳；4) 遥测：A 平稳运镜区帧差中位数 0.0078，第 62 帧飙到 0.5070（中位数的 65.3 倍，邻帧锐度 58.6 倍），前后帧无半透明叠化鬼影；RelayVSR 2x 超分到 1536×2688 真 2.5K 仅 52.95 秒；5) 母带翻车实录：A 的 768p 原生底片暗部死黑率高达 28.69%，第一次套胶片曲线把黑脚抬到 0.056，mv_check 7.01% 判 FAIL——曲线后一层单色亮度细颗粒把贴着 0.056 边缘的大片黑丝绒像素又拽穿了 0.05 阈值；曲线首端点微调到 0.066（配平面 RGB 空间四分之一黑柔滤镜微晕，绝不在 yuv420p 下直接做 screen 混合，否则中性灰染洋红偏色），重压后暗部死黑率 0.31%，过饱和像素 20.4%→3.28%，48kHz 双声道音画时长差 0.00 毫秒，全项零警告一次过关。
- 三条源码级铁律：1) 挂再多 AddGuide，Prompt 里也只准写两个 Picture 槽位（MiniMaxH3ImageToVideo 只把 first_frame 和 last_frame 传进 clip.tokenize 生成 <Picture 1> 和 <Picture 2>，多手写 <Picture 3> 语义对齐当场错位）；2) 中途变装想彻底断根，必须在爆燃后补一颗全身锚点（只锁首帧白衣和尾帧怼脸特写不够，第 136 帧补一颗从头到脚换好暗黑战袍与黑长靴的全身锚点，再补"双螺旋火焰自下而上缠身熔解白丝绸"的过程描写，旧衣残留直接清零）；3) 768p 阶段禁加粗胶片颗粒词（颗粒和黑柔微晕一律留到 2.5K 超分后的 FFmpeg 母带阶段统一加，否则 RelayVSR 2x 会把低分辨率噪点放大成干裂纹）。
- 什么时候用 / 常见坑：站队很明确——前期快速试分镜、不想费劲对齐同位关键帧时用架构 B（六段式 Ref2VA），动作舒展自由；奔着商业成片去，老老实实上架构 A（四点潜空间硬钉），确定性碾压；与本库已收 @superfang119 118 篇总索引与 H3 多硬切条目同作者、前后呼应。

**适用场景**：H3 高定变装、奇幻觉醒、短剧转场、奔商业成片的人。

**怎么用它搞钱**：高定变装/转场视频代做 / 按双架构盲测方法论接商单。

**来源**：[@superfang119](https://x.com/superfang119/status/2127016797480382487) · Article：[扒透 8 秒"先切世界·再燃换装"](https://x.com/i/article/2127015770001694720) · 2026-11-29

### @lycpush：VoiceStudio——12 万星本地版 ElevenLabs，配音环节白嫖

**核心提炼**
- 解决什么问题：配音会员一年 1188 美元，字数额度跑得比流量还快——这个 12 万星的开源软件把 ElevenLabs 那一套整个搬到自己电脑上跑，不用账号、不按字收费。
- 核心用法（仓库星数与 LICENSE 均为 2026-11-29 GitHub API 实测）：debpalash/VoiceStudio（120097★ AGPL-3.0，1.3 万 Fork、63 个 Release、406 万次安装，2025 年 4 月建仓）：克隆声音、设计声音、视频配音、听写转文字、有声书批量朗读，README 写的是 646 种语言；用法：录一段干净音频克隆声音；文字描述 + 滑动条调音色设计声音；中文视频选目标语言自动翻译重新配音，对着原视频节奏把配音压到每句话前面；配音能按字幕时间窗压缩拉伸旁白，字幕在哪一秒出、声音就在哪一秒出；双语字幕：原文和译文两份 SRT 一起丢进去，逐行克隆，做双语视频；本地开了一个兼容 ElevenLabs 的接口，以前调 ElevenLabs 的脚本和自动化改个地址就切到本地，代码基本不用动；本地 API + MCP，AI Agent 直接调；声音可接 Twilio 电话；Narrate & batch 排队任务、监控文件夹稿子丢进去自己出音频；上手：Mac 要 Apple Silicon、macOS 13.3 以上，三行 brew 命令；Windows 10/11 去 Releases 下安装包，N 卡走 CUDA，没卡也能用 CPU 跑（慢）；Linux 有 deb、AppImage、Snap、AUR，Docker 也有。
- 什么时候用 / 常见坑：每天大量出音频、对隐私敏感、想把配音做成生意时用；两个硬限制先说清：1) 免费不等于随便商用——软件本身 AGPL-3.0 可以商用但要守条款，更关键的是默认 OmniVoice 模型权重是 CC-BY-NC、不能商用，接单赚钱前去模型管理器里一个个看清楚授权、换能商用的模型再上；2) 你的电脑就是上限，没有独显或老款 Intel Mac 体验打折（README 写明 Intel Mac 只能跑界面，得连另一台电脑上的后端）；3) 别克隆别人的声音（明星、主播、同事），没授权的克隆音拿去发视频或带货，平台封号是小事、侵权和诈骗嫌疑才是大事；4) 平台对 AI 配音越来越敏感，抖音、小红书、YouTube 都在推 AI 内容标注，该标就标；对比口径：ElevenLabs Creator 22 美元/月、Pro 99 美元/月（帖内口径），本地跑成本就是电费和一块显卡；另注意 Pro 版定价口径冲突（199 美元 Lifetime 对 299 美元 Lifetime，@MoyuAI Vol.003 回访称官方定价页当日价格未直接取到），不采信任一口径。

**适用场景**：口播号批量化、多语种配音、有声书/播客批量出、给小产品加语音的人。

**怎么用它搞钱**：口播号批量代运营 / 多语种配音接单 / 有声书批量制作。

**来源**：[@lycpush](https://x.com/lycpush/status/2127022100695105911) · 项目：[debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) · 2026-11-29

### @swordBluesy：无脸 YouTube 频道七步——ClickPop 教程编译

**核心提炼**
- 解决什么问题：不露脸、不开口，怎么用 AI 做一个能长期更新的 YouTube 频道——ClickPop 团队 2026 年 11 月 28 日发在 DEV Community 的英文教程，@swordBluesy 编译成七步中文版。
- 核心用法（7 步，视频约 58 秒，口播未转录；原文开头已声明作者自己做 ClickPop 工具，本条只编译和工具无关的步骤）：1) 选赛道：一句话承诺，YouTube 搜索 + Google Trends + VidIQ/TubeBuddy，避开热门竞争大的，选窄而可重复的赛道；2) 定格式：Shorts / 6–12 分钟讲解 / 15–30 分钟纪录片，Shorts 快、成本低但天花板低，长视频更能沉淀订阅与品牌；选定一种格式，坚持 90 天、每周一篇；3) 写脚本：前 30 秒留住人，一个视频只讲一个观点，AI 写 2–3 个版本、人来改写，结构：钩子—痛点—证据—行动，念出来检查；4) 做视频：固定一种 AI 视频工具、一种音色、一种字幕样式；单镜头 5–8 秒，视觉节奏、一致提示词；5) 剪辑 + 封面：CapCut，3 秒钩子、字幕、插入 B-roll，封面不超过四个词；6) 风格一致：片头音乐、字幕、语调、视觉风格固定下来；7) 发布与复盘：标题加数字、对比、疑问；每周固定时间发布，评论区看问题，播放量、观看时长、互动三个指标复盘。五步速通版：选赛道 → 选格式 → 写脚本 → 做视频 → 剪辑发布。
- 什么时候用 / 常见坑：想开无脸频道、从 0 起号时用；合规提醒（原文强调）：YouTube 合作伙伴计划要求内容原创、不重复、有真实价值，流量批量生产的重复视频才是风险，无脸本身不是问题；频道是生意、不是按钮，工具只省制作、不代替好想法；ClickPop 定价为原文末尾的产品介绍（试用 1 美元/3 天 300 积分，Starter 每月 19.99 美元 750 积分，Pop 每月 69.99 美元 2500 积分，Supernova 每月 129.99 美元 5000 积分，年付六折），非必选工具，步骤适用于任何工具；FAQ：8 分钟讲解视频用模板几小时能完成第一条。

**适用场景**：想开无脸 YouTube 频道、从 0 起号做长期更新的人。

**怎么用它搞钱**：无脸频道矩阵运营 / 按七步流程做起号代运营。

**来源**：[@swordBluesy](https://x.com/swordBluesy/status/2127024106935599563) · 原文：ClickPop 团队《怎么用 AI 视频一步步开一个无脸 YouTube 频道》（DEV Community，2026-11-28） · 2026-11-29

### @DL_ZeroOne：28 个免费开源视频仓库——七类选型地图，一人就是一支视频团队

**核心提炼**
- 解决什么问题：28 个免费开源视频仓库（作者称累计 110 万+ Stars），塞进 Claude/Codex，一个人就是一支完整视频团队——七类一次点齐。
- 核心用法（7 类，星数与 LICENSE 均为 2026-11-29 GitHub API 实测；9 个为本条新带入，其余库内已有）：1) 动效：GSAP（专业级时间轴与缓动动画）、Motion（React 弹簧与布局动效）、Motion Canvas（代码驱动视频动画）、Remotion（用 React 写视频，批量生成）、Manim（数学动画引擎）、anime.js（juliangarnier/anime，75247★ MIT，轻量高速动画引擎，新带入）、Theatre.js（theatre-js/theatre，13156★ Apache-2.0，浏览器可视化关键帧编辑器，新带入）；2) 3D 场景：Three.js（浏览器跑 3D 场景）、React Three Fiber（pmndrs/react-three-fiber，34020★ MIT，用 React 写 3D 场景，新带入）、Blender MCP（让 AI 直接在 Blender 里搭整套 3D 场景）、Babylon.js（BabylonJS/Babylon.js，26528★ Apache-2.0，网页端全功能 3D 引擎，新带入）；3) AI 视频：ComfyUI（节点式工作流）、Wan 2.1（Wan-Video/Wan2.1，17518★ Apache-2.0，开源文生视频模型，新带入）、HunyuanVideo（开源电影级视频生成模型）、LTX-Video（近实时高速视频生成）；4) 渲染＆输出：FFmpeg（音视频处理）、MoviePy（Zulko/moviepy，15233★ MIT，Python 剪辑库，新带入）、OpenCV（视觉处理）、Remotion / HyperFrames / Motion Canvas（见上）；5) 音频＆字幕：whisperX（语音识别 + 时间戳对齐）、Fish Speech（语音克隆）、pyvideotrans（视频翻译 + 配音）、VideoLingo（视频翻译工具）；6) 剪辑：auto-editor（自动剪掉静音片段，粗剪节省 80% 时间）、Shotcut（免费剪辑软件）、OpenShot（开源剪辑器）、Manim、chengfeng-videocut-skills（Agentchengfeng/chengfeng-videocut-skills，3287★ Apache-2.0，Claude Code 口播自动剪辑 Skill，新带入）；7) 端到端：MoneyPrinterTurbo（主题 → 文案 + 素材 + 配音 + 字幕）、OpenMontage（工业级 Agent 流水线，分镜 → 代码渲染）、NarratoAI（linyqh/NarratoAI，11966★ MIT，影视/短剧解说全自动生成与时间轴对齐，新带入）、sweety-handdraw-video（threerocks/sweety-handdraw-video，1318★ MIT，X 上爆火的手绘科普视频 Skill，一键出片，新带入）。
- 什么时候用 / 常见坑：按环节缺什么补什么时用，别 28 个全装；"累计 110 万+ Stars"为作者说法（28 仓星数相加口径），未独立加总核验；与 @Leo_zhang2018 19:41、@xiaoanlab 19:45 等帖有工具重叠，属同日多源交叉印证。

**适用场景**：想一次看清视频生产全链路开源选型、按环节挑工具的人。

**怎么用它搞钱**：按七类地图给客户搭视频团队 / 选型咨询与代建。

**来源**：[@DL_ZeroOne](https://x.com/DL_ZeroOne/status/2127024319457100040) · 2026-11-29

### @dmts_hu4195：MAGI-2 价格战——0.08 vs 0.57 美元/秒，工作流比押模型值钱

**核心提炼**
- 解决什么问题：AI 视频模型座次每月重排、价格垂直往下掉，押错模型等于白干——这篇把最新一刀的价格账算清了。
- 核心用法（4 点）：1) Sand AI 的 MAGI-2 图生视频排到榜单第一，跟字节的 Seedance 2.5 打成统计平局，价格是 0.08 美元一秒，Seedance 卖 0.57 美元，差了七倍；2) 4800 亿参数的 MoE 架构，1080p、25 帧、带音频，最长 30 秒，还能塞 20 个参考素材进去控制生成方向；3) 已上了 Higgsfield 和 VidMuse；4) 结论：模型层的座次每个月都在重排，价格曲线几乎垂直往下掉，这个阶段把宝押在任何单一模型上的团队，都是在替别人做嫁衣；工作流握在自己手里，比押注哪个模型都值钱。
- 什么时候用 / 常见坑：做模型选型、算生成成本时用；"榜单第一""统计平局"为作者说法，未注明榜单来源；同日掘金 @苍何实测文交叉印证：MAGI-2 登顶、1080P 约 0.5 元/秒（约 0.07 美元/秒，与 0.08 美元/秒大体一致），LibTV 独家首发、特惠价低至 0.05 美元/秒。

**适用场景**：做视频产品、算模型成本、定技术路线的人。

**怎么用它搞钱**：按价差选模型压成本 / 工作流产品化，不押单一模型。

**来源**：[@dmts_hu4195](https://x.com/dmts_hu4195/status/2127026734927355946) · 2026-11-29

### @RachidSettas（MX狗哥）：给 Codex 配 4 个 GitHub Skill——一人 AI 视频制作团队

**核心提炼**
- 解决什么问题：一个人做视频要在分镜、动效、剪辑、批量四种工具间来回切；这条把 4 个现成 Skill 装进 Codex，按任务调度，凑齐一条能跑的制作链。
- 核心用法（4 件套 + 组合顺序）：1) Seedance 2.0 Skill OS（Emily2040/seedance-2.0，内置 28 个子技能）做创意分镜、表演与运镜提示词；2) HyperFrames（HeyGen 官方开源，heygen-com/hyperframes，9.22 万★）用 HTML/CSS/JS 写动画、渲染 MP4；3) Video Use（browser-use/video-use，3.17 万★）分析素材、删废话停顿、上字幕音频、导出成片；4) Remotion（remotion-dev/skills，`npx skills add remotion-dev/skills`）用 React 模板批量替换商品图/价格/文案。组合顺序：Seedance 创意分镜 → HyperFrames 动效 → Video Use 剪辑 → Remotion 批量，Codex 按任务调度。
- 什么时候用 / 常见坑：适合一个人想用 agent 串起视频全流程的人；星数为帖子原文所写（Remotion 与 Seedance Skill OS 帖内未给星数）；Seedance 2.0 Skill OS 本库已有独立条目。

**适用场景**：一人视频团队、想用 Codex 编排分镜到批量成片的人。

**怎么用它搞钱**：接品牌短视频批量代做 / 给商家搭商品图批量换版的视频模板服务。

**来源**：[@RachidSettas](https://x.com/RachidSettas/status/2127359062962524418) · 2026-11-30

### @TraceJie（Traceward）：21 天 2400 万播放被油管拒付——审核逻辑、账本与可返工生产管线

**核心提炼**
- 解决什么问题：AI 短视频出海最怕播放量跑出来了、钱一分拿不到——案例里大学老师 21 天 3 个账号 30 条视频 2400 万播放，1:1 模仿的形式类账号（733 万播放）初级 YPP 审核失败、录屏申诉被驳；两个语言故事类账号 17 万订阅、1718 万播放进入审核。这篇把拒付逻辑和可返工管线拆开讲。
- 账本与审核（原文数字）：YPP 两档——初级 500 订阅 + 90 天内 3 条公开视频 + 300 万 Shorts 观看（或 3000 小时），无广告分成；完整档 1000 订阅 + 90 天内 1000 万 Shorts 观看（或 4000 小时），参与 Shorts 资金池 45% 分成，获批前历史播放收益为 0。RPM：无语言形式类仅 0.01–0.03 美元，英语语言故事类 0.08–0.18 美元以上。拒付原因是再利用他人内容/同质化重复——视觉语义编码看结构不看像素，剪辑切点序列会暴露克隆，录屏申诉反而成了照描的证据。
- 核心用法（可返工 6 步）：1) 选题与独立剧本：yt-dlp 采集对标、Gemini 只提取题材要素严禁反推分镜，写 Projects/Shots 表；2) 角色资产库：Characters 表管字段，NanoBanana Pro 约 0.2 元/张，造型可动态插拔；3) 首帧预备动作势能 + 人工质检 A：并发 2–4 张候选、约 8 秒、0.4–0.8 元；4) 多模型并行图生视频：海螺 2.3 / Veo 3.1 Fast（约 0.35 元/条）/ 即梦跨模型跑，ffmpeg 缝合画面轨与音频轨；5) 语言层与动态字幕：ElevenLabs / Gemini 2.5 Pro / Fish Audio，单镜台词 5–8 词，Whisper 词级时间戳，字幕安全区垂直 30%–65%；6) 逐镜返工 + 单镜成本账本：API_Logs 记录每次调用，示例单镜 ¥1.50、全片 6 镜废弃率 42%、总成本 ¥7.80、耗时 18 分钟，单镜超 3 元亮红灯改剧本。
- 什么时候用 / 常见坑：适合做 AI 短视频出海、想先算清分成账再投入的人；风控三条：指纹浏览器 + 静态住宅 IP 隔离、保留原创剧本与多轨工程备申诉、跨语种裂变 TTS 不到 0.3 元 3 分钟衍生；形式类无语言账号 RPM 极低且最容易被判同质化。

**适用场景**：AI 短视频出海、Shorts 矩阵、想把返工成本算到单镜的人。

**怎么用它搞钱**：英语语言故事类账号跑 YPP 分成 / 把 6 步管线做成出海短视频代运营 SOP。

**来源**：[@TraceJie](https://x.com/TraceJie/status/2127689582531489832) · 2026-12-01

### @kenngohbuilds（Kenn Goh）：tiktok-reframe——把 FFmpeg + Whisper 后期管线装进 SKILL.md

**核心提炼**
- 解决什么问题：横屏视频改竖屏、响度对齐这类后期活每条都要重做；作者把整套后期步骤写成一个 SKILL.md playbook（tiktok-reframe），Agent 照着严格脚本跑，同一条命令在任何视频上可重复执行。
- 核心用法：FFprobe 先查画幅 → 自动裁剪为 1080×1920 → 音频归一化到 -14 LUFS → 渲染前先跑 --dry-run 预览；给 Agent 的是严格脚本 + 安全标志，不让它自由发挥；管线里还挂了 Whisper（具体作用帖内未展开）。
- 什么时候用 / 常见坑：适合要把 16:9 素材批量改成 TikTok/Reels 竖屏的人；作者的判断是瓶颈不在生成随机片段、而在后期制作，把重复后期步骤变成可复用 Skill，Agent 才能稳定复现。

**适用场景**：横屏转竖屏批量处理、想把后期步骤交给 Agent 的人。

**怎么用它搞钱**：竖屏改版代加工 / 把后期 playbook 做成 Skill 模板出售。

**来源**：[@kenngohbuilds](https://x.com/kenngohbuilds/status/2128157449370963977) · 2026-12-03

### @Luke_Jazzlife（Huseyinozmen）：给 AI 视频流水线加自动截关键帧 QA——五类高风险时刻验收

**核心提炼**
- 解决什么问题：AI 批量出片最容易翻车在字幕出界、字幕盖图表、元素重叠，逐帧人工看又太慢；这篇给了一套抽帧验收法，只查最容易出事的时刻。
- 核心用法：1) 从镜头表挑五类高风险时刻采帧：片头首次上字、最长字幕中段、图表元素密集时、切镜边界、片尾；采样清单记录镜头 ID/帧号/时码/选择原因；2) 两层检查：先在 HTML/SVG 模板里查边界（最长文字边距），再在成片抽帧里复查——字体回退、编码缩放、背景反差只在成片才暴露；3) 失败报告固定格式「镜头｜时码｜两个元素｜预期与实际」，只重跑相关镜头，按同一采样表前后比对，再随机抽一个未覆盖点查采样偏差；输出五宫格 + 单帧 + 验收表。
- 什么时候用 / 常见坑：适合字幕/图表密集的讲解类、数据类视频批量验收；固定每十秒截一帧会绕开半秒转场，卷动字幕要多取入场/离场极值；可以用只出现在切镜前两帧的模拟碰撞、或故意把图例下移进字幕区，验证检查真能报出两个对象与具体帧。

**适用场景**：讲解/数据类视频批量生产、想把验收写进 SOP 的人。

**怎么用它搞钱**：给批量出片团队做 QA 验收服务 / 把抽帧验收表做成制作 SOP 模板。

**来源**：[@Luke_Jazzlife](https://x.com/Luke_Jazzlife/status/2129511473525485578) · 2026-12-06

### @locomeonn：Narrator AI CLI Skill——让 Agent 一条龙做影视解说视频

**核心提炼**
- 解决什么问题：影视解说视频要搜素材、选模板、配 BGM、配音、写文案、合成，步骤多且重复；这个 CLI Skill 让 Agent 按固定流程一条龙跑完并返回成片链接。
- 核心用法：搜电影素材 → 选解说模板 → 选背景音乐 → 选配音 → 生成解说文案 → 视频合成 → 返回成片链接；内置约 100 部电影素材、63 种配音音色（11 种语言）、146 首 BGM、90 多种模板；两条路线：原创解说或参考风格改编；可批量连续做多条，另支持独立语音克隆与 TTS。
- 什么时候用 / 常见坑：适合想批量做影视解说号的人；注意 Skill 本身 MIT，但整套生成服务不免费——要先装 narrator-ai-cli 再装 Skill 并配置 API Key，Key 需联系项目作者获取，帖内未给 GitHub 仓库链接，别以为开源即免费可用。

**适用场景**：影视解说号批量生产、想用 Agent 跑解说流水线的人。

**怎么用它搞钱**：影视解说号矩阵跑流量分成 / 解说视频代做。

**来源**：[@locomeonn](https://x.com/locomeonn/status/2130208231343395092) · 2026-12-08

### @AjdPe（Ajdin Perco）：Claude Code 做 Vox 风格讲解视频——半自动管线实测

**核心提炼**
- 解决什么问题：Vox 风格 YouTube 讲解视频要脚本、画面、素材、配音、上传全链路配合；作者用 Claude Code 编排一条半自动管线，新频道 9 条视频、8 天约 500 次观看，流程已文档化。
- 核心用法：Claude Code 负责编排；文本/图像/视频/音频模型经 fal.ai 或 OpenRouter 接入；Storyblocks 提供授权商用素材（每张图也要清版权）；渲染因 AWS Lambda 机器不够迁到 Vercel；Make.com 工作流自动上传 YouTube 并带标题/描述等资产；每条视频瞄一个 SEO 关键词；作者称有足够人工审核/改稿/发布带宽时可月产数百条。
- 什么时候用 / 常见坑：适合想做讲解类 YouTube 频道、接受半自动（人工审核）的人；作者列的 9 个挑战：故事要对、5–7 分钟品牌一致性、图表视觉质量、防版权索赔、选模型与连接、标题缩略图点击率（可 A/B 测）、渲染速度、内容时效性（数据过时无法像博客那样改）、免手动上传。

**适用场景**：讲解类 YouTube 频道、知识类视频批量生产。

**怎么用它搞钱**：讲解频道跑广告分成 / 给品牌做 Vox 风格讲解视频代做。

**来源**：[@AjdPe](https://x.com/AjdPe/status/2130351071323128084) · 2026-12-09

### @CalixAVelarde（Calix）：Agentic Video Editing 完整课程——9 课跑通品牌广告剪辑系统

**核心提炼**
- 解决什么问题：品牌有剪辑团队但出片慢、广告量不够；这篇 9 课长文给了一套"参考片定风格、brief 定故事、brain file 攒经验"的 agent 剪辑系统：给参考广告 + 脚本，几小时内还你同风格成品广告，不用写代码。
- 核心用法（9 课）：1) Brief：坏 brief（"给蛋白粉做个有趣广告、年轻受众、多露产品"）vs 好 brief（who：20 多岁举铁但讨厌蛋白粉味道的人；problem：每款都像粉笔灰；moment：喝一口以为最难喝结果像奶昔；proof：真实评价数与评分；offer：真实优惠；script：逐字稿）；拿脚本三招：抄已在卖的（自家广告库/竞品爆款转录约 30 条丢给 Claude 整理重写）、找重复出现的转场顺序（看 10 遍、每转场 5 词概括）、按功效清单测（一种补剂常有 10–12 个功效，别只测第 1 个）。2) Brain file：只收真实改稿得来的剪辑决策——节奏（镜头能 hold 多久、切点落在词/节拍/反应上、钩子-正文-offer 的 pace 变化）、屏上文字（哪些行上字、放哪不挡产品）、音频（人声要像在画面那个房间里、音乐压在人声下）、永不再犯清单（每条错只写 1 行）、品牌（当前包装与价格、不能做的宣称、禁用词）；粒度以"适用于任何一条广告的理由"为准（"字幕别盖产品"可进，"尿布广告宝宝放左边"不可进）；验证法：同一条广告有 brain file 与无 brain file 各做一次，有 file 的更接近才算有效。3) 先测 1 条参考再批量：1 条对了批量才对；错了先查参考本身：分辨率/水印、3 种风格拼成 1 条、只因名人或已过气热点才火、大多是文字没风格可抄。4) 首批 5 条：1 个参考出 5 条（够小能逐条审、够大能看出规律）；回来分三档：通过的上线、接近的在具体秒数上留 note 打回、差得远的回第 1/3 课找 brief 或参考的问题；每条必查 5 项：前 3 秒能留人吗、产品对吗（包装/价格/宣称）、人声像在画面房间里吗、手机上字幕可读吗、像真人做的吗；成片以小时计不是天。5) 反馈变规则：错了在精确时间戳上留 note；同一条 note 能用于下 10 条广告就进 brain file；能变规则的例子："0:04 的切口落在词中间"→切点落在词尾、"人声太干净"→按房间匹配音频、"字幕盖产品"→字幕永不压产品、"不像我们品牌"→把品牌色与字体写进品牌段；变不成规则的："做得更好点""感觉不对""多点能量"——不指明时刻就没法修。6) 每周循环：周一读上周结果、挑本周参考、写 brief；周二跑批量、逐条审；周三在时间戳上记 note、重跑修正、上线通过的；周四五读早期数据、把本周 note 变规则、找下周参考；增长最快的品牌测得比自己以为的多得多——1 个赢家 body 配大量 hooks，1 条赢家脚本一批能出 10–20 条广告；先定测试预算与 kill 规则再上线。7) 各格式要什么输入：VSL——大声读出来不拖沓的脚本 + 能展示的 proof、标好每段起点（3 分钟医生讲产品的朴素长片常最赚钱）；剧情广告——按顺序的情绪节拍 + 同类场景的参考（机场/家里/医院）；UGC——真人手机实拍的参考 + 像说话一样的脚本（带停顿与半句话，读着像广告词的拍出来就是广告味）；歌曲广告——同赛道没人用过的参考；访谈/辩论/播客——产品出现的那句台词放在格式已有的 payoff 处；皮克斯/动画——精确到想要的那一种参考（约 10 种皮克斯广告长得完全不同）+ 角色、欲望、必须落地的 1 句台词；全系 9:16 竖屏，要别的尺寸先在 brief 里定。8) 浪费一周的 8 个错：brief 含糊、没有 brain file、一次上 10 个参考、note 不带时间戳、只测一种格式、跳过终审（一个过期价格上线比花 10 分钟检查贵得多）、追每个新模型（作者接触的 API 方称品牌在平台上的花费约 95% 仍流向 Seedance 2.5，先守住能用的、边上测新的）、追真实感胜过剧本（广告 110% 像真的一样可能扑街，剧本才是转化原因）。9) 回来错了怎么办：不像参考——先查参考（分辨率/混风格/文字太多）再查 brief 是否要了另一种观感；看着像 AI——先查音频、再查灯光、再查镜头；节奏不对——在精确时刻上记 note、写进 brain file 的节奏行；每条都像——参考用重复了，换参考换观感；看着对但不卖——剧本问题，回第 1 课（顺序、功效清单、已在卖的脚本）。
- 上手顺序与月度视图：Day 1：写 1 条好 brief → 1 个参考做 1 条 → 对了做 5 条 → 所有偏差留时间戳 note → 重复的 note 进 brain file；第 1 周测 1 个参考、出首批 5 条、写首批 note；第 2 周 note 变规则、跑 2–3 个参考；第 3 周循环按周一 brief/周二批量/周三上线跑起来；第 4 周知道哪个参考出赢家、哪个不出，策略师的时间花在脚本上；作者称 1 名策略师带这套系统一天能出 10+ 条广告。
- 什么时候用 / 常见坑：适合有剪辑团队的电商品牌与天天跑系统的创意策略师；注意全文是作者 Infiniteugc 服务的引流长文（结尾留了 DM 与约 call 入口），方法本身不依赖他家服务；"95% 花费流向 Seedance 2.5"为作者转述 API 方说法，未独立核实；系统只做竖屏广告、需要脚本、不替你找赢家角度。

**适用场景**：电商品牌广告批量生产、想把剪辑经验沉淀成可复用系统的人。

**怎么用它搞钱**：给电商品牌做广告批量代运营 / 把这套"brief + brain file + 周循环"做成剪辑代运营 SOP 接单。

**来源**：[@CalixAVelarde](https://x.com/CalixAVelarde/status/2130519806465954178) · 2026-12-09

### @06pratyushp（Pratyush）：AI Video Studio——脚本进、成片出的本地开源视频生成器

**核心提炼**
- 解决什么问题：云端文生视频按秒烧钱、还要上传素材；这个 MIT 开源桌面应用把整条链路搬到自己 GPU 上：脚本进去，带旁白、字幕、音乐、调色的成品 MP4 出来，0 成本、0 API Key、素材不出本机。
- 核心用法（8 环，全本地）：Gemma（经 Ollama）把脚本改写成分镜提示词 → FLUX 画角色定妆照与每场景首帧（角色锚定）→ Wan2.2 TI2V-5B 经 ComfyUI 做图生视频（ComfyUI 只是其中一环，不是全部）→ RIFE 插帧到 48fps → Kokoro TTS 配旁白 → faster-whisper 逐词对齐字幕（当前词高亮）→ ACE-Step 配乐（-14 LUFS 混音）→ FFmpeg（NVENC）拼接成片；另有可选 Real-ESRGAN x2 超分。
- 实测账：示例故事 13 场景、72 秒旁白 → 77 秒 1080×1920 48fps 成片（-13.7 LUFS），在 RTX 4060 笔记本（8GB 显存）上全片约 2 小时 35 分（关键帧约 70 分钟、片段约 78 分钟是大头）；2 场景小项目 16 分钟；带渲染队列可批量排队；成本 0 美元。
- 什么时候用 / 常见坑：适合 YouTube 解说、TikTok/Reels、纪录片旁白、产品演示、教程、新闻复述；要 NVIDIA 8GB 显存起步（Windows 10/11、Ubuntu 22.04+、macOS 12+）；注意 FLUX.1 Kontext dev 权重为非商用许可、想商用选 schnell 模式；仓库刚开源仅 13★、未达独立项目收录线，本条按 X 方法帖收录，作者本人求其他 GPU 的测试者。

**适用场景**：想零成本批量做解说/知识类视频的人、有 8GB 独显的个人创作者。

**怎么用它搞钱**：0 成本跑解说/纪录片号赚广告分成 / 帮人批量做产品演示视频。

**来源**：[@06pratyushp](https://x.com/06pratyushp/status/2130714185407574378) · 2026-12-10；项目：[06pratyush/ai-video-pipeline](https://github.com/06pratyush/ai-video-pipeline)（13★ · MIT · 更新于 2026-12-11，v2.3.0）

### @Mulight（沐光）：反重力 + NanoBanana3 + Google Flow 全自动出片——光厂售卖实测

**核心提炼**
- 解决什么问题：一个人想靠 AI 素材赚钱，出片、超清、上传全靠手点太慢；作者用反重力（Antigravity）子代理调 NanoBanana3 生图、Google Flow 出视频，成品超清后直接上传光厂售卖。
- 核心用法与账：实例是 25 秒羊年折纸穿越视频：Omni 1.2 Flash 先出 15 秒 + 延续 10 秒，共 90 点数；Pro 账号 NanoBanana3 出 2K 首帧 0 点数。作者 4 个 Gemini Pro 账号月均收益千把块、好月份上万（被引旧帖数字）；4 号每月 4000 点 Flow 额度，按 60 点/条算月产 64–72 条 15 秒 1080p 商用成片，单条素材卖过几百次。
- 什么时候用 / 常见坑：两个真坑——1) 别多段首尾帧硬拼接（作者拼了 4 段，结尾镜头会"刹一下"、衔接处易跳），改 Omni 1.2 Flash 15 秒首帧直出 + 1 次 10 秒延续；2) Flow 超过 15 秒的延续视频最高只给下载 720p，网页端根本没有 1080p/4K 入口，下载原片后让反重力用 ffmpeg 超分到 4K 并统一音量。作者称控制 Flow 的插件与全自动指令放在评论区（未核验）。

**适用场景**：AI 素材售卖、想把 Flow 出片全自动的人。

**怎么用它搞钱**：光厂等素材平台卖 AI 视频素材 / 批量出商用短片接单。

**来源**：[@Mulight](https://x.com/Mulight/status/2130868382102859857) · 2026-12-10

### @zhngyunfng35866（GRANT）：60 秒 AI 视频模型真能交付预告片/MV 吗？——五段式混合管线

**核心提炼**
- 解决什么问题：单次 60 秒云端长镜头生成看似省事，实则一处翻车整段报废——手部交互变形、环境底噪毁混音、观众 2 秒内划走；这篇长文给出"云端只做氛围 B-roll、本地做节奏与组装"的五段式打法，附可直接复制的 FFmpeg 命令与四条复盘阈值。
- 核心用法（5 段）：1) 先拆节奏再生成：用两条 FFmpeg 命令拆爆款参考片——`fps=2` 截前 3 秒每 0.5 秒一帧验视觉反差、`scene` 检测打印硬切时间戳，平均切速控制在 0.6–1.5 秒；先写一句话承诺，次要卖点放落地页不塞进片子。2) "1 个母版 + 3 个开场钩子"：3 秒之后锁死一个母版（副歌高潮、真实软件录屏、干净人声同步只打磨一次），长镜头模型只供 3–4 个缓慢环境转场；三个可互换的 3 秒开场：A 瓶颈（5 秒 AI 片对不上歌的混乱屏）、B  payoff（最干净的 2 秒副歌卡点帧）、C 对比（高价 agency 报价 vs 零登录本地导出实时跑）；成片前静音过 4 点检查：1.5 秒内看懂前提、主体进场够早、切点踩在鼓点上、手指与背景字无畸变；只改坏掉的那一镜，不推倒整条时间线。3) 成本账：盲目全云端 vs 混合本地组装对照——云端复杂镜头常要 10+ 次重抽按秒计费，本地换一镜不影响母版时间线与音频；本地组装可用免费 MakePlum MV 浏览器工作室（零登录、WebAssembly 本地跑、导出无水印 1080p 横竖版 + CapCut 草稿包/FCPXML）；边界：多角度连贯口型虚拟歌手仍需云端一次性点数包（$9.90/$19.90/$49.90，不自动续费），只补人声特写。4) 0.2 秒留存杀手：多数 AI 片开头 0.15–0.25 秒近乎静止，观众以为卡顿直接划走；一条 FFmpeg 命令同时做三件事：`-ss 0.20` 切掉静止头、缩放到 9:16 竖屏、30fps、换干净人声轨（scale=1080:1920、fps=30、crf 20）；竖屏大字标题只放 3–5 词在上方安全区，右列与底部 20% 字幕区留空；英文旁白按 2.3–2.6 词/秒配速。5) 发布后只动弱段：四个硬阈值——3 秒留存低于 25% 只换开场钩子（A/B/C 轮换）、完播低于 12% 把最强副歌画面或软件实录提前到第 4 秒、点击率低于 0.8% 只改结尾 2.5 秒 CTA、工具激活低于 2% 且点击健康时修视频承诺与落地页首屏的对应。
- 什么时候用 / 常见坑：适合做预告片、MV、产品发布片，想用长镜头模型又怕烧积分返工的人；注意全文围绕作者自家免费工具 MakePlum MV 工作室展开（文首已声明与 PixVerse 无关联），方法本身通用、工具可替换；PixVerse V7 仍在预售预览，价格与点数档以官方为准。

**适用场景**：预告片/MV/产品片、想把云端生成成本砍半的个人创作者。

**怎么用它搞钱**：接预告片/MV 代做（本地组装压成本）/ 把"1 母版 + 3 钩子"测试法做成代运营的 A/B 测服务。

**来源**：[@zhngyunfng35866](https://x.com/zhngyunfng35866/status/2130989624181051761) · 2026-12-10

### @zaihexx（Hzaie）：n8n 零代码流水线批量生产海外竖屏短视频矩阵

**核心提炼**
- 解决什么问题：海外竖屏短视频矩阵要每天批量出片、定时发布，人工逐条做跟不上；这条用 n8n 把标题、改写、配音、渲染、发布串成零代码流水线。
- 核心用法（3 步）：1) 配置定时触发器，自动读取表格里的爆款标题库；2) 串联大模型节点批量改写前三秒钩子，同步拆分竖屏视觉提示词；3) 对接配音和视频渲染节点生成成片，自动送进多平台定时发布队列。
- 什么时候用 / 常见坑：适合做海外短视频矩阵、想零代码搭自动化的人；踩坑点：工作流刚跑通前三天，最好在自动发布前加一个人工审核通知节点，确认字幕没有同音错别字再放行；帖内未给具体节点名与模型参数。

**适用场景**：海外竖屏短视频矩阵、n8n 自动化出片。

**怎么用它搞钱**：短视频矩阵跑流量 / 给出海团队搭 n8n 出片流水线接单。

**来源**：[@zaihexx](https://x.com/zaihexx/status/2131199790721712273) · 2026-12-11

### @langbenai（狼贲）：MAGI-2 开放 API——批量任务每秒 0.3 元

**核心提炼**
- 解决什么问题：批量出视频时实时 API 按秒计费太贵；三呆科技 Sand.ai 开放 MAGI-2 官方 API 后，批量任务走闲时算力六折。
- 核心用法：实时 API 0.5 元/秒，Batch 批量 0.3 元/秒；提示词打包成 JSONL 文件提交，单批最多 5 万条，处理窗口 1–168 小时自选；按单条结算，跑崩或超时不扣费且全额原路退回。模型本身出 4–30 秒 1080P 带声音视频，最多 20 个图片/音频/视频参考一起喂。
- 什么时候用 / 常见坑：适合大批买量素材、短剧抽卡这类能等闲时窗口的批量场景；要即时出片的走实时价；价格与窗口以官方为准。

**适用场景**：广告素材批量生成、短剧抽卡、能接受异步窗口的批量出片。

**怎么用它搞钱**：批量广告素材代做压成本 / 短剧批量抽卡接单。

**来源**：[@langbenai](https://x.com/langbenai/status/2131209182242320866) · 2026-12-11

### @hx0000001（小安 Anleo）：爆款粘土科普短视频流水线——单条成本压到 1.5 美元以内

**核心提炼**
- 解决什么问题：粘土科普类短视频在海外跑出过单条数百万播放（帖内称官方自称 480–570 万），但逐条手做成本压不下来；海外开发者用免费 Claude Skill 把这类视频做成流水线。
- 核心用法：把模板丢进 Claude，即可批量生成分步教程脚本与制作流程；单条成本压到 1.5 美元以内；结尾可挂载独立 App 导流变现。原帖在 X 拿到 2,338 赞、4,794 收藏（本帖为转述，自身浏览不高）。
- 什么时候用 / 常见坑：适合想复刻粘土科普赛道的人；注意 Skill 名称与链接帖内未给，需在落地页粘贴原帖链接解锁；底层视频模型与出片稳定性作者明说需自己实测，别直接按宣称成本排产。

**适用场景**：粘土/科普类短视频赛道、想低成本批量试错的人。

**怎么用它搞钱**：科普短视频号跑流量 / 片尾挂 App 导流变现。

**来源**：[@hx0000001](https://x.com/hx0000001/status/2131217027964739689) · 2026-12-11

### @zaihexx（Hzaie）：不露脸自动化起号——四步流程与防限流

**核心提炼**
- 解决什么问题：不露脸账号想靠自动化起号，最容易死在选题乱、脚本散、洗稿搬运被限流；这篇长文给了一套可复用的四步流程。
- 核心用法（4 步）：1) 锁定垂直赛道与视觉锚点；2) 抓同赛道近期高赞爆款母题，挑完播率高、评论区有争议或实操需求强的；3) 拆分镜脚本与画面提示词：30–60 秒，前 3 秒钩子台词 + 逐句旁白 + 画面描述/景别；4) 批量生成配音、素材与自动字幕，先跑 5–10 条样片再放大。改写模板：45 秒内、6–8 个分镜、每句口播 ≤18 字，逐段给时间段/口播/画面/花字，结尾低门槛互动。
- 什么时候用 / 常见坑：适合新起不露脸账号的人；防限流三条：拒绝洗稿搬运、新号每天 1–2 条、多账号做设备/网络/登录隔离；警惕"一键暴富"式承诺。

**适用场景**：不露脸短视频账号冷启动、矩阵号起号。

**怎么用它搞钱**：不露脸账号跑流量分成 / 起号流程做成代运营服务。

**来源**：[@zaihexx](https://x.com/zaihexx/status/2131290465941242256) · 2026-12-11

### @KOF97AI（Nathan AI Lab）：Cloudflare Stream 字幕规则变更——每视频只给 1 条自动字幕

**核心提炼**
- 解决什么问题：批量视频托管在 Cloudflare Stream 上靠自动字幕出多语种的，规则刚变：每个视频自动生成字幕上限缩窄为 1 条，再请求其他语言直接返回 409 Conflict。
- 核心用法（变通法）：自动字幕只做转录、不做翻译；要换语言须先删除已有字幕再重新生成；做多语种应上传预先做好的外挂字幕文件；生成失败可直接重试，无需删除失败记录。帖内附官方 changelog 链接（2026-12-11）。
- 什么时候用 / 常见坑：适合用 Cloudflare Stream 托管批量视频、要出多语字幕的人；别再按"一条视频挂多条自动字幕"的旧假设写管线。

**适用场景**：视频托管与字幕管线、多语种分发。

**怎么用它搞钱**：多语字幕管线代搭建 / 出海视频本地化服务。

**来源**：[@KOF97AI](https://x.com/KOF97AI/status/2131312211255849442) · 2026-12-11

### @studiohe289（Harris）：无脸 YouTube 频道运营管线——4 个岗位 + 7 阶段看板

**核心提炼**
- 解决什么问题：无脸 YouTube 频道月入 2 万美元的框架里，运营者本人可以从没剪过视频——核心是把生产拆成 4 个可外包岗位加一条看板流水线（非 AI 工具链，是真人外包运营管线）。
- 核心用法：4 个岗位——脚本作者、配音员、视频剪辑师、缩略图设计师；招聘渠道 Upwork/Fiverr（配音另加 Voices）；薪资区间：脚本 20–50、真人配音 15–40、剪辑 30–80、缩略图 10–25 美元；每月 10 条视频示例总预算 1,150 美元（脚本 300/配音 200/剪辑 500/缩略图 150）；筛选法：脚本作者要 3 篇旧稿、配音同稿试 3 个声音、剪辑 2–3 人同题付费测试；用 Trello/Notion 建 7 阶段看板：IDEAS → SCRIPT → VOICE → EDITING → REVIEW → READY → PUBLISHED；AI 配音可用 ElevenLabs 替代真人。
- 什么时候用 / 常见坑：适合想运营无脸频道、但不想亲自剪辑的人；作者自注预算为示例、非保证收入，帖子结尾是 Blueprint 引流（回复关键词领取），数字按示例看待。

**适用场景**：无脸 YouTube 频道运营、内容外包团队搭建。

**怎么用它搞钱**：无脸频道跑广告分成 / 把 4 岗位 + 看板做成频道代运营服务。

**来源**：[@studiohe289](https://x.com/studiohe289/status/2131396532188373247) · 2026-12-11

### @fanju_ai（饭局）：ComfyUI 视频转视频——MiniMax H3 Ref2VA 只喂 2 张参考图

**核心提炼**
- 解决什么问题：高动态参考视频换人换装，传统做法要深度图、骨骼、遮罩一整套控制；这条实测直接把参考视频丢进 ComfyUI，只喂 2 张参考图就跑通。
- 核心用法：MiniMax H3 Ref2VA + Tela 引擎加速；图 1 锁五官、图 2 锁服装；零深度图、零 DWPose 骨骼、零遮罩；室内展厅硬切高速骑行跟拍、光线变化、发丝飘动、无头盔面部锁定均稳定，原视频音频保留。实测参数：RTX 5090，10 秒/243 帧，6 steps，0.5MP 单次草稿 105 秒（约每视频秒 10.4 秒）；完整提示词在原帖回复中。
- 什么时候用 / 常见坑：适合要做视频转视频换装/换人、又不想搭控制网的人；参数为作者单机实测，换显卡与分辨率耗时另算。

**适用场景**：视频转视频、换装换人、动作迁移。

**怎么用它搞钱**：换装/动作迁移视频代做 / 参考视频复刻接单。

**来源**：[@fanju_ai](https://x.com/fanju_ai/status/2131411185064980682) · 2026-12-11

### @LilianaRam53375（龙猫）：给 Claude 装 10 个 GitHub Skills 打通视频全流程

**核心提炼**
- 解决什么问题：一个人接宣传片外包，脚本、生成、剪辑、字幕、配音全要自己干；这条把 10 个 GitHub Skills 装进 Claude，串成一条从官网链接到成片的变现流。
- 核心用法（10 件套，原文顺序）：HyperFrames（一句话生成动效视频）、video-use（AI 自动剪辑：分析素材、裁片段、调色、上字幕）、Remotion Skills（代码驱动视频）、ffmpeg-skill（让 AI 直接调 FFmpeg）、agent-caption（本地免费生成字幕）、video-subtitle-translator（一条出多语言字幕）、video-dubbing（一条变五条多语言版）、app-demo-agent（一键生成产品演示）、browser-video-recording（浏览器录屏）、imagegen（AI 生图）。变现流：官网链接给 AI → 写脚本 → 生成视频 → 自动字幕 → 多语言配音 → 导出成片；先做 3 个 30 秒 Demo 当作品集，再去 X 与 Upwork 找客户；作者称宣传片外包几千块、AI 十分钟一条。
- 什么时候用 / 常见坑：适合想一个人接宣传片/产品演示单的人；10 件套里 HyperFrames、video-use 与库内已有条目重叠，其余为本条新带入；接单前先用 Demo 验证每个 Skill 在自己机器上真能跑通。

**适用场景**：宣传片/产品演示接单、一人视频工作室。

**怎么用它搞钱**：宣传片与产品演示外包 / 多语言版本打包加价。

**来源**：[@LilianaRam53375](https://x.com/LilianaRam53375/status/2131438463841136930) · 2026-12-12

### @zhngyunfng35866（GRANT）：别再用提示词让 Seedance 2.5 去音乐——免费本地自动静音 MV 工作流

**核心提炼**
- 解决什么问题：用负面提示词让原生音频模型"不要音乐"，结果仍漏底噪、还烧积分重试；正确做法是把生成片当 B-roll 素材，在本地自动静音、主唱轨独立锁定。
- 核心用法（4 步）：1) 先建歌曲骨架：本地节拍分析 + 导入 LRC 歌词；2) Director Precision Mode 按节拍切槽位；3) 绑定本地 MP4 自动静音；4) 本地 WASM 导出无水印 1080p（9:16/16:9）+ UTF-8 SRT，或导出剪映草稿 ZIP/FCPXML/CSV。工具是作者的 MakePlum MV 免费零登录浏览器工作台（文首声明与字节/Seedance/Seed Audio/剪映/可灵无关联）；可选一次性点数包 $9.90/$19.90/$49.90。
- FFmpeg 两条命令：整文件夹批量去音轨的 for 循环（`ffmpeg -i "$f" -an -c:v copy` 输出到 clean_clips/）；切掉开头 0.2 秒变形帧并去音（`ffmpeg -ss 0.2 -i input.mp4 -an -c:v libx264 -crf 18`）。导出前 4 道 QC：静音快扫查手部/脸漂移、节拍与歌词锁定、耳机查噪声底、9:16 裁切与落地页信息匹配。
- 什么时候用 / 常见坑：适合用 Seedance 等原生音频模型做 MV、被底噪和重试烧积分困扰的人；三条边界：静音不修画面畸变、本地 WASM 吃本机 CPU/内存（老笔记本慢）、外来 B-roll 不自动对口型；文中"一母版三钩子 + 漏斗阈值"与作者 12-10 文章重复，本篇新增价值在自动静音工作流、批量去音命令与 4 道 QC。

**适用场景**：AI MV 制作、原生音频模型素材后期处理。

**怎么用它搞钱**：MV 代做压重试成本 / 批量素材静音清洗服务。

**来源**：[@zhngyunfng35866](https://x.com/zhngyunfng35866/status/2131515158891831477) · 2026-12-12

### @OwnYourCompute：CodecOPSD 参考 token 剪枝——H3 Ref2VA 本地生成 58 分钟压到 20 分 26 秒

**核心提炼**
- 解决什么问题：MiniMax H3 Ref2VA 把每张静帧和每段参考视频都塞进 token 序列，参考喂得越多、本地生成越慢；这条给出剪枝加速的实测账。
- 核心用法（两组实测，RTX 5090、作者自报）：1) 两张静帧 + 两段动作片段生成一条舞蹈视频，原需 58 分钟，同任务同 seed 同设置加 CodecOPSD 后 20 分 26 秒，约 2.86 倍；2) 轻量任务（一图一参考视频）8 分 20 秒降到 4 分 33 秒，约 1.83 倍——两组是不同任务，倍数别混。原理不是换小模型：先用视频 codec 处理参考、丢弃冗余 condition tokens（平均约 70%），再用 2.6 GB、经 on-policy self-distillation 训练的 LoRA 让保留 token 仍正确落位。
- 什么时候用 / 常见坑：官方典型 Ref2VA 任务约 1.87 倍去噪加速，参考更多/分辨率更高/帧数更多/丢弃更激进时最高 8.4 倍（作者转述）；已有 ComfyUI 工作流，标注可在 12–32 GB 显卡运行；帖内未给仓库链接，落地前先找到工作流出处再测画质损失。

**适用场景**：本地 ComfyUI 跑 H3 参考生视频、人物/动作类长耗时生成的加速评估与耗时预算。

**怎么用它搞钱**：本地批量接单时把单条耗时压到三分之一，等于同卡多接两倍量；报价前先按剪枝后耗时重算产能。

**来源**：[@OwnYourCompute](https://x.com/OwnYourCompute/status/2131411183873741145) · 2026-12-11

### @agentbuff_dev：Google AI Ultra 订阅榨干一条龙——小说→漫剧→Colab H3→ChatCut 终剪（MVP 自述跑通）

**核心提炼**
- 解决什么问题：已经付了 Google AI Ultra 订阅（5x $99.99/月、20x $199.99/月），权益散在 Neon、Colab Pro+ 计算单元（5x 每月 1000、20x 最高 2000）、Drive、API 赠金、Flow 音乐积分里；这篇把它们拼成一条小说漫剧生产链，作者自述跑通一集 65 秒 9:16、2.5D 暗黑国漫厚涂风，整轮部署加批量渲染只花不到 4 个计算单元（1000 剩 996.03，均为作者自述、未独立验证）。
- 核心用法（六阶段）：1) 写小说：3 条串联提示词（视觉锚点设定卡 / 卷纲章纲、每 1–2 章 = 1 集 / 滚动上下文正文）加去 AI 味门禁，自述 6 章 12094 纯汉字；2) 小说转剧本：13 套类型模板路由，锁 60–90 秒与 9:16 安全区，先出 180° 轴线锁、可读文字标 `[text_plate]` 留白后期叠加，固定字段输出分集剧本；3) 资产与运镜：四锁登记表加 CH-/GH-/GR-/EX-/IN-/PR-/FX- 编号、24mm 空间母图，自述 Nano Banana Pro 3 用 40 分钟出齐 29/29 项资产、17 分钟出齐 8 镜首帧；运镜用 Z1–Z9×Y1–Y7×X1–X4×F 四维编码加 4 条冲突门禁，单镜三段速度曲线（0–3s/3–7s/7–10s）、全片 music-free；4) Colab 部署：黄金选卡 L4，路线 A 用 dseditor/minimax-h3-colab（88★，暂无 LICENSE，2026-11-05 更新；Cell1 约 47 秒装环境、Cell2 约 3 分钟拉 60GB 模型），路线 B 用 LJMStark/Colab-Tools（60★，MIT，2026-12-07 更新；H3 Flash 6 步、自动抢卡、CU 监控、空闲自动关机），星数与 LICENSE 为 2026-12-12 GitHub API 实测；5) 两大避坑：9B 改写器否定词反噬（「绝对零五彩发光盾牌」被误译成绝对零度淡蓝发光护甲），铁律是只用 100% 正向物理描述、不用自然语言否定词；Ref2V 加开 9B 改写会让 2.5D 漂移成真人，改用 I2V 头尾格首帧图生视频加关 9B 改写加句首强锁英文媒介词，自述 8/8 镜锁死画风，L4 跑 480P/8 步单镜 2–3 分钟；6) 终剪：ChatCut 桌面版 MCP 建 1080×1920 30fps 工程，五轨编排（V1 主视频 + V2 片头字幕 + V3 血字规则 + A1 原生对白音效 anchor + A2 配乐 follower 自动闪避 -8dB），9 帧抽检后导出 65.7 秒成片。
- 什么时候用 / 常见坑：帖文自标「mvp版本」，数据全是作者自述；选档建议 Pro $19.99/月（200 单元）、Ultra 5x 性价比最高、20x 为工作室/矩阵档；Ref2V 只认 @图片N/@圖片N/@imageN，跑完断开运行时省单元。

**适用场景**：已有 Ultra 订阅、想把小说改漫剧全链路成本压到订阅内的独立创作者或小工作室。

**怎么用它搞钱**：用订阅内算力批量出漫剧集数，边际成本接近零，接漫剧代制或自营矩阵号时先跑通一集样片再放大。

**来源**：[@agentbuff_dev](https://x.com/agentbuff_dev/status/2131539860641243413) · 项目：[dseditor/minimax-h3-colab](https://github.com/dseditor/minimax-h3-colab)、[LJMStark/Colab-Tools](https://github.com/LJMStark/Colab-Tools) · 2026-12-12

### @AIchanyi：yovoice 本地音频工作室——配音/克隆/歌曲/分轨一个桌面应用全包

**核心提炼**
- 解决什么问题：配音环节散在多个云端 TTS 里按字计费、素材还要上传；yovoice（leemysw/yovoice，2537★，Apache-2.0，2026-12-12 更新，星数与 LICENSE 为当日 GitHub API 实测）把整个会话放本地磁盘：TTS、零样本声音克隆、带歌词的歌曲、多轨乐谱一个桌面应用完成，本地 GPU/CPU 运行、零云端调用。
- 核心用法（模型架 + 工作流）：底层 audio.cpp v0.9.7，Windows 自带 CUDA 12.4 与 13.3 运行时、Apple Silicon 用 Metal，称无 Conda/PyTorch 冲突。模型架：IndexTTS 2.0/2.5、Qwen3-TTS Base（情绪与克隆）；VoxCPM2、OmniVoice、Qwen3-TTS VoiceDesign（文字描述造声）；XTTS v2（17 语言）；Kokoro-82M（快速旁白）；ACE-Step 1.5 Turbo、YuE2 3B（歌曲）；Stable Audio 3（配乐音效）；HTDemucs、BS-RoFormer（分六轨）；MuScriptor、Lyric Aligner、SheetSage2（反推 MIDI/时序/乐谱）。工作流：克隆参考声→调情绪→逐行指派角色→视频转带时序字幕→分段写词→生成→分轨→GM 音色渲染乐谱→导出 MIDI 与分轨。另有给 Cursor/Claude Code 的 MCP server 与可被 agent 端到端驱动的独立 CLI。
- 什么时候用 / 常见坑：Linux 开箱仅 CPU 且不能自更新；OmniVoice、YuE2、Breeze TTS 2、Voxtral 4B TTS、MuScriptor 等权重仅限非商用，Stable Audio 3 仅年营收低于 100 万美元免费——接商单前逐个模型查权重授权，别只看仓库 Apache-2.0。

**适用场景**：短剧/矩阵号配音与配乐环节本地化、配音素材敏感不想上云、想让 agent 直接驱动配音管线的人。

**怎么用它搞钱**：本地零边际成本批量配音加配乐，接短剧配音外包或给矩阵号供片时省掉云端 TTS 月费。

**来源**：[@AIchanyi](https://x.com/AIchanyi/status/2131598416543354963) · 项目：[leemysw/yovoice](https://github.com/leemysw/yovoice) · 2026-12-12

### @lin86996587：静帧先行 + 时间戳动作表——只描述「怎么动」，不整段文生视频

**核心提炼**
- 解决什么问题：整段文生视频抽卡贵、动作顺序不可控；这条把生成拆成两步：先生成静帧并保留画面（静帧便宜、好改，挑能用的再动起来），只描述它如何运动。
- 核心用法：提示词按时间戳逐段写动作（如 0.00s 坐姿状态、0.25s 伸手、0.50s 上拉抚平、0.70s 手回身侧），用时间轴锁动作顺序，并带固定镜头、面部与服装一致、写实、无文字/水印/剪切等约束。帖内自述规格 15 秒、2560×1440、24fps、约 10 分钟渲染、整段 $0.039，模型为 minimax-h3-comfyui-max（称支持文生视频、图生视频、音频参考）；标题里的 nickel（五美分）是修辞，正文数字以 $0.039 为准。
- 什么时候用 / 常见坑：帖内自述规格与附件媒体元数据（7.296 秒、714×1280）不一致，可能是压缩版，引用成本与规格时注明是作者自述；复现入口是作者个人参数链接，未收录。

**适用场景**：单镜头动作可控性要求高、想压抽卡次数的短剧/广告镜头生产。

**怎么用它搞钱**：静帧筛选加时间戳动作表把废片率压下来，接单镜头代做时按「静帧确认后再动」报价，返工只重动不重画。

**来源**：[@lin86996587](https://x.com/lin86996587/status/2131615777241317794) · 2026-12-12

### @onchainnotes_：weiyu-vibevideo-skills——口播/直播/访谈一键转竖屏切片（人后大字 + 圆窗关系图）

**核心提炼**
- 解决什么问题：长口播、直播、访谈切竖屏短片要人工找钩子、做标题封面、加双语字幕；这个 Skill 让 Claude Code 或 Codex agent 把整条转成带钩子、标题、封面、双语字幕的竖屏切片（sakuraoxo-clio/weiyu-vibevideo-skills，505★，2026-12-05 更新，星数为当日 GitHub API 实测）。
- 核心用法：两种竖屏样式——大关键词压在说话人身后，或角落圆形小窗加人物关系图；`gate.py` 阶段门禁逐步检查、防 AI 跳步；Remotion 剪辑按语音呼吸点切分、Studio 预览、不用 CapCut。
- 什么时候用 / 常见坑：许可 CC BY-NC-SA 4.0，个人免费、禁止商用——自用涨粉可以，拿去接客户切片单不行，先谈授权或换方案。

**适用场景**：知识口播、访谈、直播回放批量切 Shorts/抖音竖屏并做双语字幕的个人创作者。

**怎么用它搞钱**：自有口播号批量切片涨粉再变现；商用接单前先解决非商用许可，别直接套用交付。

**来源**：[@onchainnotes_](https://x.com/onchainnotes_/status/2131622548702101616) · 项目：[sakuraoxo-clio/weiyu-vibevideo-skills](https://github.com/sakuraoxo-clio/weiyu-vibevideo-skills) · 2026-12-12

### @zhngyunfng35866：半夜 X 改弹窗代码险些停摆——自动化管线四条护栏排雷实录

**核心提炼**
- 解决什么问题：靠浏览器自动化跑发布/矩阵管线，平台页面无预警改版就能让整条链停摆；作者记录 24 小时三处故障连环：X 发帖弹窗夜间改版、单句配音超时拖死整组渲染、批量选帧抢抓未渲染空卡（数据为作者工程日志自述）。
- 核心用法（四条护栏）：1) 弹窗域硬锁定：X 弹窗切成原生 `<textarea>`、关闭键变为 `button[aria-label="Close"]`、退出弹 Save post? 二次确认，最初误判登录态过期；修复是新旧界面双探测加用 `[role="dialog"]` 锁定作用域，选择器只在弹窗域内找；2) 配音分级容错：`edge-tts` 4 轮直连/代理交替重试，加备用 Neural 音色，再加本机离线 `say` 兜底，单句超时不拖死整组；3) 异步出图节流：Google Flow 提交间隔 5.5s、等待上限 300s、起始帧池硬过滤占位卡，称 5 幕一次命中、单幕 9–13 分钟；4) 成片双关验收：母片体积、语种匹配、逐幕目检。
- 什么时候用 / 常见坑：真实代价三项——离线语音听感偏平需人工重配单句、5.5s/300s 节流拉长耗时、人眼目检省不掉；原文没有告警机制，靠的是重试加兜底加目检，别把「失败检测告警」记到这条头上。

**适用场景**：靠浏览器自动化跑矩阵发布、批量出图配音的独立工作室运维预案。

**怎么用它搞钱**：管线不停摆就是产能，护栏齐全的自动化代运营服务比「全自动挂机」话术更能留住客户。

**来源**：[@zhngyunfng35866](https://x.com/zhngyunfng35866/status/2131624417944101204) · 2026-12-12

### @TianciZhutc 引 @ModengSir：AI 短剧 180 亿播放背后的亏损账 + 18 条全链路创作与合规方法

**核心提炼**
- 解决什么问题：只算制作成本就立项量产，是 AI 短剧最常见的亏法；这篇年终复盘把账算全（作者综合 DataEye、36氪、红果榜单，未独立核验）：2026 微短剧大盘冲向 1210 亿元、AI 漫剧加仿真人预计 400 亿元，红果《云渺》全系列 180 亿观看；但半年内回本率约 1.3%、约 95% 制作方亏损。
- 核心用法（账本 + 18 条五模块）：成本账：真人实拍 50 万到上百万元，AI 降本 80%–90%，普通 AI 漫剧每分钟 800–1200 元（一部 3 万–5 万）、AI 仿真人剧 6 万–10 万元；同质内容泛滥推高流量竞价，投流买量吃掉总收入 60%–80%。形式格局：AI 仿真人剧占近七成播放，沙雕漫/游戏编辑器漫份额跌至 1% 以下。18 条方法：①立项选型（跟主流避沙雕漫、高口碑替代同质化、先做 1 集 45–60 秒 MVP 样片测自然流）；②剧本与前 3 秒（「预期→但是→所以」、每 15 秒推进消「然后」流水账、主角须有代价感、片尾停在反转前 0.5 秒）；③画面锁脸工具链（先低清试跑 5–7 秒、三视图加人脸元素加动作参考、真人特写加 AI 宏大场面混合产线、配音是半条命）；④合规（AI 标识与肖像声音授权、未成年人边界、学结构不搬运；2026 年底新规含涉未成年人提级审核、压减同质化低质、个人上传全量人审）；⑤投流与商业化（小团队不硬扛 60%–80% 投流、一剧多发出海、B 端交付平衡 IP 风险、沉淀可复用资产库/Skill）。
- 什么时候用 / 常见坑：数字口径别混——180 亿特指《云渺》全系列，3–5 万是普通 AI 漫剧一部、仿真人剧是 6–10 万；淘汰的是低质铺量玩法而非 AI 短剧形态（9.5 分样本《一品布衣》60 亿、《好雨知时节》13 天破 20 亿）。

**适用场景**：短剧量产立项前的成本/投流占比测算、选型与合规自检。

**怎么用它搞钱**：先做 1 集样片测自然流再决定投不投流，用 B 端交付稳现金流，别把预算全砸进买量竞价。

**来源**：[@TianciZhutc](https://x.com/TianciZhutc/status/2131630824886088096) 引 [@ModengSir](https://x.com/ModengSir/status/2131247397942468783) · 2026-12-12

### @EricBlock2100：1 张图拆 4 层情绪字典——原画锁定、模型只补部件、代码管节奏（作者未实测）

**核心提炼**
- 解决什么问题：视频模型靠抽卡（抽 10 次）保角色脸不崩，系列越长成本越高；这套解法源自日本开发者 Hii Studio（@hii_studio_jp）2026-12-12 两条帖，Eric 明确两次声明还没亲自跑通实测，并区分原文/作者说法/自己的加法，引用时带归属。
- 核心用法（三原则 + 四类部件）：原画锁定永不重绘，用 Nano Banana 3 只在原画上补画表情部件，台本只写 1 个情绪词，代码按情绪字典顺序切换部件；原文作者用 Claude Opus 5.5 写代码、Three.js 渲染，仿赛璐璐摄影台。三原则：原画是资产；模型只补部件（画错只重画一个）；节奏交给代码（可复现、可微调）。分工公式：模型管「画什么」，代码管「什么时候动、动多少」。4 类部件为眉/目/口/颊，Eric 估算眉 4×目 5×口 5×颊 3 = 300 种组合、只需画 17 个部件（估算为其加法）；隐藏层：肩和脖子情绪切换时只动一次、表演期屏息，头发弹簧跟随带延迟。情绪字典原文实例仅「害羞」一个，入场顺序目→颊→肩→口→首；6 情绪母版表、错峰 80–150 毫秒、覆盖 80% 镜头均为 Eric 加法。补画唯一约束「除目标部件外一切不许动」；台本格式为时刻加 1 个情绪名（如 0.0s 受惊）。
- 什么时候用 / 常见坑：决策口诀——同一张脸出现 5 次以上拆层、只出现 1 次抽卡；大幅动作/复杂物理/真人写实仍需视频模型。成本账：一条视频抽卡便宜、做系列建库便宜（半天建库：定妆图加 17 部件加 6 行字典）。文内另引 @maobao_ai 开源 Skill「1 张商品图直出 3D 动态海报」（maobao-ai/banana3-3d-poster，140★，MIT，2026-12-11 更新，当日 GitHub API 实测），「100% 不畸变、0 抽卡」为其作者说法、Eric 未实测。

**适用场景**：角色一致性是瓶颈、抽卡成本高的系列短剧/虚拟 IP 管线做实验。

**怎么用它搞钱**：给固定 IP 建一次情绪部件库，后续每集只写台本情绪词批量出片，接系列代制时边际成本骤降。

**来源**：[@EricBlock2100](https://x.com/EricBlock2100/status/2131635129575510116) · 项目：[maobao-ai/banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster) · 2026-12-12

### @lixf888：无对白短剧四平台分发 + 手动修穿帮——别信全自动挂机印钞

**核心提炼**
- 解决什么问题：「AI 全自动挂机印钞」是流水线号最容易被平台清退的打法，作者称 YouTube 正在批量停掉流水线 AI 号的分钱资格（原文未附来源）；反例是抖音「驴略略」38 条无对白 3D 毛驴倒霉短剧攒 22.6 万粉、单条最高 62.8 万赞（原帖数据）。
- 核心用法：AI 出分镜后手动修穿帮、卡好前 3 秒笑点，人工判断只压在最值钱的两处；无对白省了翻译配音，一条片发国内外四个平台、吃四份分成（原文未点名四平台）。文末附 Skill 仓库 10291124jcjc-dotcom/ai-anime-series（538★，暂无明确 LICENSE，2026-10-28 更新，当日 GitHub API 实测）：固定原创角色、一句话出一集，角色设定图加宫格故事板加即梦 Seedance 一次生成，Claude Skill 形态。
- 什么时候用 / 常见坑：作者自回补充本次 API 未返回、无法核验，不引用；仓库无明确 LICENSE，商用前先确认授权；无对白打法适合肢体喜剧/倒霉日常类，强剧情对白戏不适用。

**适用场景**：无脸/无对白短剧矩阵的合规与多平台分发设计。

**怎么用它搞钱**：一条无对白片四平台分发吃四份分成，人工只修穿帮和前 3 秒，产能与合规兼顾。

**来源**：[@lixf888](https://x.com/lixf888/status/2131636490358907003) · 项目：[10291124jcjc-dotcom/ai-anime-series](https://github.com/10291124jcjc-dotcom/ai-anime-series) · 2026-12-12

### @yang_xin19：ACE-Music-V1-Flash 本地配乐——8GB 显存跑写歌模型，省闭源会员费

**核心提炼**
- 解决什么问题：短视频 BGM、海外 UGC 背景音效、AI 短剧配乐每条都付云端写歌会员费；ACE Music 开源轻量版 ACE-Music-V1-Flash（ACE-Music/ACE-Music-V1-Flash，528★，Apache-2.0，2026-12-11 更新，当日 GitHub API 实测）可在本地生成整首歌。
- 核心用法：8GB 显存可在本地运行（原帖说法），有普通独显即可做零边际成本的本地配乐流水线：本地批量生成配乐候选→人工挑一条贴合剧情→再进剪辑管线，避免每条片都付云端生成费。作者称 ACE Music 在 Artificial Analysis 写歌榜排第一、首音延迟和综合表现亮眼，但原文未给出具体延迟数值或榜单链接，属帖内转述。
- 什么时候用 / 常见坑：作者称可免于担心商用版权和按月扣费——仓库 Apache-2.0 已实测，但生成内容的商用边界仍建议按仓库条款自行确认；榜单第一未附证据，别当已核实事实引用。

**适用场景**：短剧/矩阵号配乐环节本地化降本、UGC 背景音批量生成。

**怎么用它搞钱**：配乐环节边际成本归零后，矩阵号每条片省一笔云端生成费；也可打包「本地配乐管线」给同行代搭。

**来源**：[@yang_xin19](https://x.com/yang_xin19/status/2131642707927826925) · 项目：[ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) · 2026-12-12

### @stevefoaur：《自媒体创作干货全集》流水线章节——三层资产、五层智能体编排与单位经济账

**核心提炼**
- 解决什么问题：手册型长文（作者自述花两周收拢算法权重、平台费率、剪辑成本、流水线架构四类可验证内容），其中流水线相关章节可直接当管线设计对照表；费率为第三方聚合、生成单价为 2026-12 刊例，引用时须标日期。
- 三层资产结构：母带（长视频/深度长文）→ 切片（15–30 秒竖屏日更）→ 流水线（智能体批量保吞吐）；切片 KPI 不是收入是筛人（作者口径：1000 万 Shorts 播放约 $80，1000 万长视频播放约 $25,000–50,000），任务是把人捞进长视频与私域；内容复用飞轮要求一条母带至少产出 20 个内容单元（5–7 条短帖、15–30 条竖屏、转写成长文）。
- 智能体五层流水线（编排不是一键成片）：1 采集（Webhook+下载+词级时间戳转写，n8n/yt-dlp/Whisper）2 理解（切块入向量库、引用可追溯）3 编排（Orchestrator 决定出几种格式、派给谁、失败如何回退，n8n AI Agent/LangGraph）4 生成（切片/钩子/长文各专职、必须带时间戳引用）5 校验发布（LLM 裁判打分过线才发）；作者判断 90% 的人卡在第 3 层，跳过编排层错误会复合放大。
- 成本与工具账：Seedance 2.5 720P 约 1.51 元/秒、1080P 约 3.74 元/秒，HappyWan 1080P 约 1.2 元/秒（刊例）；45 秒 1080P 约 54 元、抽 3 次 162 元；剪辑工具栈按「能不能收尾」选，核心工作流是 AI 出粗剪→导出 XML/SRT 进 Premiere/DaVinci→人收尾，让 AI 交付终稿是最大时间浪费；AI 适合空镜/产品/氛围镜头，别用 AI 做「人」。
- 单位经济模型（作者自算示例）：8 分钟长视频 AI 镜头 −540 元、工具摊销 −30 元、时间 6 小时 −1,200 元，收入靠长视频广告+切片+产品转化（0.3%×客单 300 元 = +2,700 元）才成立——单看播放几乎必亏，策划时先想清「接哪个产品」。

**适用场景**：矩阵/多平台内容管线的架构设计、产能与成本预算、母带切片分工。

**怎么用它搞钱**：按五层编排搭最小版（先 1→2→4、编排层人工），一条母带拆 20 个单元分发；报价和接单前先用单位经济表算清每条片到底赚不赚。

**来源**：[@stevefoaur](https://x.com/stevefoaur/status/2131673143056224701) · 2026-12-12

### @nxtxan：Seedance 2.5 制作指南 1.5 万字拆解——草稿先行、只渲染一次、28 个修法

**核心提炼**
- 解决什么问题：把 Higgsfield 51 页 Seedance 2.5 制作指南拆成中文操作手册（六大能力+六条制作流程+八条起步提示词+28 个修法+生成前 14 项检查），核心主张与同日 @XunDavid80270 接单版一致：先出 480p 草稿、只给选中那条渲染成片。
- 六大能力要点：一次最多 50 个参考（30 图/10 视频/10 音频，首尾帧算在图片内），每个文件写名字、角色、范围，一行一个，写清提供什么、忽略什么；Elements 把认可的角色/道具/场景存成可反复 @ 调用的项目级锁定（前缀 char_/prop_/loc_，同物不同状态用不同标签并注明同一件）；设定图是最便宜的保险（产品四角度灰底图、角色全身正背面+特写裁脸、双主体比例参考图）。
- 草稿流程七步：锁定参考和风格→朴素提示词出基线草稿（长场景先 5 秒测关键动作）→开声音完整看、重点查第 5–8 秒和最后一秒→只改一样东西（提示词或参考不能同改）→重复到稳（每镜头按两条预算、复杂三四轮）→渲染前修好（草稿毛病成片也有，在 30 积分阶段解决别留到 160 积分）→只渲染选中的并与草稿对比。
- 六条制作流程示例：产品锁定（15 秒 16:9，草稿 45 积分/成片 105 积分，液体永不盖 logo 之类一条规则绝不打破）、口播种草广告（10 秒 9:16，草稿 30/成片 160 积分，提示词六部分固定顺序，六条全 1080p 要 960 积分、草稿+一条成片 340 积分）、数字人口播（每句 5 秒一条，30 秒脚本拆六条）；Reels 安全区顶部留 14%、底部 35%、左右各 6%，价格与 CTA 在剪辑里加。
- 28 个修法按症状查：脸/产品走样加设定图+Element+POSITIVE LOCKS；出现第二个同主体写明多角度是同一个；镜头融成一团补 HARD CUT 与时间段；不想要慢动作写 real-time motion；口型对不上用干净音轨并写「the only speech in the shot」；台词截断就一条一两句；生成前 14 项检查逐项过（参考命名、排除项、主体数量、焦段光源速度、声音分层、第一次跑草稿等）。

**适用场景**：Seedance 批量生产团队 SOP 底稿、产品/口播/数字人三类广告片的积分预算与质检。

**怎么用它搞钱**：把草稿七步+14 项检查做成接单前置流程，试错成本压在草稿档，只为交付那一条付高清积分；修法表可直接当返工排查清单省抽卡次数。

**来源**：[@nxtxan](https://x.com/nxtxan/status/2131691841041101103) · 2026-12-12

### @anye3141：金尘马本地口播剪辑 Agent Skill——逐字稿即时间轴、动效代码渲染、定量 QA

**核心提炼**
- 解决什么问题：开源本地口播剪辑管线 jinchenma94/jinchenma-ai-video-editing（120★，MIT，2026-12-11 更新，当日 GitHub API 实测），作者称已在 Apple 芯片 Mac 验证，把口播粗剪、工程化动效、成片质检全串进命令行；同日配套分发插件 jinchenma94/jinchenma-social-publisher（20★，MIT）。
- 逐字稿即时间轴：转写出稿后在本地 Markdown 或飞书里审逐字稿，给重录句加删除线即剪掉该段原声，改错字同步改字幕；粗剪气口太紧时报时间点让 Agent 反查原片微调——审稿界面就是剪辑界面。
- 动效靠代码确定性渲染不靠抽卡：templates/motion-kits 底层 GSAP 3.15（需留意 GSAP 自身标准许可），入场、运镜、人物圆窗写成时间 t 的纯函数，配合 HyperFrames 逐帧导出；本地起端口可拖动预览 19 套暗黑科技风演示并复用代码。
- 成片定量 QA：scripts/qa_check.py 用纯 Python+NumPy+FFmpeg 跑全片体检，补 BT.709 电视范围黑帧判定（color_range=tv 时纯黑帧 YAVG 是 16 不是 0）防漏检，排除底部 22% 字幕区的双路静止帧检测，16kHz FFT 互相关卡 ±10ms 音画同步与 -16 LUFS 响度。
- 分发插件：Agent 按 JSON Schema 生成 pub-conf.json，一次传完抖音、小红书、视频号、B 站、YouTube 并填标签封面，最后留人工确认点击发布。

**适用场景**：口播/访谈类账号的本地可控粗剪+动效+质检+多平台分发一条链。

**怎么用它搞钱**：口播切片代剪可把粗剪和 QA 自动化、人工只审逐字稿；定量 QA 清单也可单独打包成「成片体检」服务卖给矩阵号团队。

**来源**：[@anye3141](https://x.com/anye3141/status/2131707378093408551) · 项目：[jinchenma94/jinchenma-ai-video-editing](https://github.com/jinchenma94/jinchenma-ai-video-editing) · 2026-12-12

### @lucky46017：Muse 全权运营微信视频号实测——4 小时跑通链路的 6 个卡点

**核心提炼**
- 解决什么问题：照教程复刻「读一本书→自动选题→写文案→生成 AI 视频画面→豆包语音 TTS 2.0 配音→加字幕→合成发布」的视频号全自动链路，作者自述硬磕 4 小时跑通，核心流程丝滑，但能跑通与能发出去有播放之间隔着必须手调的细节。
- 卡点一二：封面必须单独生图别指望截帧（信息流封面决定点击，自动截帧平平无奇，要单独下高反差构图指令）；6 段视频拼接必须先用「定妆照」锁死人物（分段直出人物长相会飘，先生成高清定妆照做参考锚点锁五官穿搭再跑分镜）。
- 卡点三四：听感决定完播，BGM 情绪要对剧情、豆包 TTS 2.0 别用默认参数（挑贴合人设的音色、手动微调语速与 BGM 音量比）；视频号后台附件上传报错时抓发表接口结构、直接走接口把成品推到后台草稿箱，人工审核再点发布（半托管模式保效率防翻车）。
- 卡点五六：故事视频提示词必须按分镜脚本写（只丢梗概让 AI 自由发挥效果廉价，要先拆逐镜头提示词、把人物特征/机位/光影色调写死）；速度是硬伤，作者做 3 条视频最快 30 分钟、最长近 1 小时，建议走云端显卡免费额度加速生成。

**适用场景**：读书分享/故事类视频号无人值守起号、半托管（AI 生产+人工草稿箱把关）模式评估。

**怎么用它搞钱**：半托管链路可复制到多个故事/读书号矩阵，人工只做封面、音色和草稿箱终审；先算清单条 30–60 分钟的产能再决定矩阵规模。

**来源**：[@lucky46017](https://x.com/lucky46017/status/2131716225763840056) · 2026-12-12

### @mnscz133680：YouTube 全自动运营三 Skill 闭环——爆款模仿→MoneyPrinterTurbo→SEO 自动上架

**核心提炼**
- 解决什么问题：把 3 个开源 Skill 串成「爆款模仿→高质量 AI 视频→SEO 包装+自动发布」闭环，装进 Claude Code/OpenClaw/Codex 用一条指令跑完；作者主张一个 AI 跑多个 YouTube 频道、人工只做选题确认与发布前检查（未给出频道数据，属方案拆解）。
- 第一步爆款模仿：AgriciDaniel/claude-youtube（984★，MIT，2026-04-10 更新，当日 GitHub API 实测），14 个 /youtube 子命令做对标频道审计、差异化选题、带前 3 秒钩子的留存脚本、封面 Brief。
- 第二步自动成片：harry0703/MoneyPrinterTurbo（库内已有条目，本条不重复计项目），脚本导入后自动分镜、配音、动态字幕、BGM，9:16/16:9 一键渲染；质量拉升法是把前 10 秒黄金钩子换成 Kling/Veo/Seedance 电影级镜头、本地素材模式喂入混剪。
- 第三步 SEO+上架：social-media-skills/youtube-skill（4★，MIT）自动转录、反查真实搜索词、生成标题/简介/章节时间戳、截关键帧合成大字封面；smixs/youtube-publisher（8★，MIT）走官方 YouTube Data API OAuth 断点续传上传（后两者星数低、更新较旧，落地前自行验可用性）。
- 避坑三条：先传 Unlisted 人工看 30 秒再公开；高质量核心在前 5 秒；逼真 AI 人物/场景发布时按平台规则勾选合成内容披露，避免变现资格风险。

**适用场景**：faceless/矩阵 YouTube 频道的 Agent 编排闭环搭建与人工终审点设计。

**怎么用它搞钱**：三段闭环可代搭给想做海外无脸频道的客户，或自营多频道时把人工压缩到选题确认+发布前检查两处。

**来源**：[@mnscz133680](https://x.com/mnscz133680/status/2131725430579216720) · 项目：[AgriciDaniel/claude-youtube](https://github.com/AgriciDaniel/claude-youtube) · 2026-12-12

### @Qitiankeaiduola：AI 个性化定制礼品管线——客户供素材、样片菜单测需求、30 秒 1200 元锚点

**核心提炼**
- 解决什么问题：引用 @RachidSettas 拆的抖音 AI 婚礼开场 MV 案例（新人给照片+恋爱故事做电影感短片，30 秒报价 1200 元即 40 元/秒，1000 多粉号已接私人定制，均为转述），提炼成可复用的定制视频量产模式。
- 三个启发：主角换成客户本人就能卖溢价（卖的是婚礼大屏纪念品不是 AI 视频，买家付情绪与专属感）；AI 把传统定制门槛打下来但送礼付费意愿还在；婚礼只是第一个口子，情侣周年、求婚、孩子生日、父母纪念日、宠物纪念、节日等「有节点有对象」场景都能复用。
- 入局四步：先选最窄送礼场景别什么都接；制作拆固定四步跑半自动流程（按客户照片/故事/时长出精确到秒的分镜脚本→授权照片生成多角度参考图锁长相发型服装色调→主流视频模型分段出片→拼接配商用授权音乐加字幕名字，横屏播放版+竖屏社媒版双版交付）；先做 3–5 种风格 30 秒「样片菜单」发小红书/抖音测需求；线上散客+线下渠道（婚庆策划、摄影工作室、宠物店、亲子机构）按单分成。
- 验证动作：挑一个场景用自己的照片先跑一条 30 秒样片发出去，看评论区有没有人问「怎么定制、多少钱」，不用等流程完美。

**适用场景**：定制礼品/纪念短片接单、客户供素材降低生成难度的半自动交付管线。

**怎么用它搞钱**：样片菜单获客+四步半自动交付+双版交付，单价锚 40 元/秒量级；与婚庆/宠物/亲子渠道分成可省冷启动找客成本。

**来源**：[@Qitiankeaiduola](https://x.com/Qitiankeaiduola/status/2131729530897473874) · 2026-12-12

### @TammyBuilds：海外 B2B AI UGC 广告流水线——Meta 找客、双锁出片、一页站、GIF 冷邮件

**核心提炼**
- 解决什么问题：一周从 0 到 1 搭给海外 Shopify 品牌做 AI UGC 广告素材的 B2B 接单闭环，作者自述筛出 7 家在投品牌、发出第一批开发信、收到美国宠物品牌一封礼貌婉拒回信（证明邮件未进垃圾箱、对方点开了演示视频），尚未成交收款。
- 找客法：Meta Ad Library 搜美国区非健康类目，过滤活跃广告 1–6 条（在花钱但缺素材、创意疲劳）+ Shopify 独立站；请求品牌域名 /products.json 拿热销 SKU 名称定价与高清产品图，扫联系页提取邮箱与 IG，记下广告库缺口角度（只有静物图缺视频、或缺成本对比图）。
- 双锁出片：3 套原创 AI 达人底图（亚裔/美式邻家/美式实用男主，零真人肖像风险），防塑料感提示词加 raw unedited iPhone front-camera selfie 与 real skin pores；人物底图+产品图双参考送图生视频，毫秒级三段式时间分槽防口吃与道具消失（0–0.8s 闭嘴蓄力、0.8–4.5s 单次发声 12–14 词、4.5–8s 闭嘴定格），残余口吃用 Whisper 词级时间戳+FFmpeg jump-cut 修复；后处理配方注入轻微传感器噪点+响度对齐 -16 LUFS 去 AI 光滑感。
- 合规与获客：脚本只写客观产品演示不写虚构体验（作者引 FTC 规则），交付附 AI 生成声明；Cloudflare Pages 免费托管一页式英文 Studio 站（首屏一句话 offer、并排样片、三步流程+单一报价卡、合规声明模块），公开作品集必须用无商标通用款、带商标定制片只 1 对 1 私发；冷邮件正文直嵌 3.5MB GIF 预览（前 3.5 秒转 GIF，防白嫖又免下载）+ 500KB 静态图附件，破冰话术先出水印预览、批准后才付 $300。
- Offer 与下一步：$300 测试包 = 5 条 16 秒演示视频+5 张静态图、48 小时交付，月度补量 $800/月起锚定复购；下一步把触达对象换成品牌 Growth/Paid Social 负责人、样本池放大到 30–50 家记录转化漏斗。

**适用场景**：海外 DTC 品牌 AI UGC 广告代制作的找客-出片-建站-冷邮件全管线。

**怎么用它搞钱**：按缺口角度给在投品牌做定制演示片+GIF 冷邮件破冰，$300 测试包切入、月包复购；整套可复制到不同类目批量触达。

**来源**：[@TammyBuilds](https://x.com/TammyBuilds/status/2131730485487304976) · 2026-12-12

### @XunDavid80270：Seedance 草稿 6 步接广告单——9.4 vs 57 美元成本账与报价表

**核心提炼**
- 解决什么问题：把 Higgsfield 51 页 Seedance 2.5 制作指南改成一个人接活的版本：30 秒竖屏广告试 6 次留 1 次，全程 1080p 要 2,880 积分，先 480p 草稿试、只渲染选中那条只要 480 积分；按 Ultra 年付积分单价摊算约 57 美元 vs 9.4 美元（作者估算，Seedance 生成本身未实测、字幕命令本机跑通）。
- 草稿规则（官方说法转述）：480p 带声音预览、单条最长 30 秒；年付 Ultra 送 365 天无限草稿、年付 Plus 60 天、月付不送；仅限网页端一次一条走普通队列，API/MCP/CLI 照常扣积分；条款限个人人工使用、禁止脚本批量与转卖额度；限时每做 6 条草稿送 1 次免费 1080p 放大、每天最多 5 次。
- 成本账：480p 每秒 3 积分、720p 7 积分、1080p 16 积分；同一单全程 1080p 约 56.6 美元（Ultra 口径）、草稿用积分付约 20.1 美元、无限草稿约 9.4 美元；判断是每月稳定接 3 单以上再考虑年付，偶尔接单用积分草稿也能省约 65%。
- 6 步流程：向客户要齐产品四视图/无人物场景图/一句卖点/价格活动（价格不进提示词）；每张参考图写一行管什么不管什么（四视图放参考图不放起始帧）；脚本写成剧组分镜单（每镜头一个动作一个运镜、HARD CUT 标秒数、声音三括号分对白音效配乐、精确文字交给剪辑）；草稿一次只改一行做变体；挑一条只渲染这一条、单处小毛病用 Edit 改不整条重抽；ffmpeg 一条命令加价格字幕出 3 个版本（字幕放 56% 高度避安全区）。
- 报价与避坑：基础版 1 条 30 秒+1 次小改 300–500 元、测试版主片+3 版本 600–900 元、月包每周 2 条按条 8 折（作者口径）；付年费前先确认画质菜单有 480p Draft、无限草稿要手动开开关、生成失败退积分但变脸变形照样扣费、广告价格须与商品页一致且肖像商标要有授权。

**适用场景**：小店带货广告一人接单的成本测算、草稿试版与交付报价。

**怎么用它搞钱**：先拿 6 条零边际成本草稿和客户对方向、只花 1 次 1080p 交付，按基础/测试/月包三档报价；主要成本变成时间而非模型费。

**来源**：[@XunDavid80270](https://x.com/XunDavid80270/status/2131733705370599581) · 2026-12-12

### @kanvis_chen：一条原片交 AI 做完多平台草稿——派活四级与「只进草稿箱」验收规矩

**核心提炼**
- 解决什么问题：作者把一条 9 分 56 秒手机实拍原片交给接进本地电脑的 AI，从剪辑一路做到各平台草稿箱；判断是限制 AI 的往往是派给它的活太小，停在「提问—复制—粘贴」只是更快的输入法，流程不重构效率不涨（蒸汽机换电动机类比）。
- 实测产出（作者自述）：AI 自动转写，切掉开头空白、2 次嘴瓢 NG 和 6 分钟冗余画面，剪出 3 个抖音成片，生成 3:4 竖版与 4:3 横版两套封面，内容进 6 个平台草稿箱并写一篇公众号文章进后台草稿箱；12 月 11 日一次为 3 条视频、2 张封面、6 个平台标题标签进草稿箱；全程没开剪映/PS、没手动复制排版。
- 派活四级：一级写文案改标题，二级剪一条视频人看着改，三级一条原片剪多版本配封面，四级原片进去视频/封面/各平台标题标签/公众号文章一起出来全停草稿箱；每升一级要提前准备的不是更长提示词，而是更清楚的标准（剪辑规范、封面审美、平台规则先写进本地文档）。
- 验收规矩：做得越多越要有人验收，所有平台只进草稿箱不自动发布、人做最后一眼把关；标准没定下来时交得越多返工越多（作者数字人视频推倒重来花一整天的教训）；分工是人拍原始素材、定标准、做最后判断，其余交给 AI。

**适用场景**：个人 IP/团队多平台分发的原片到草稿箱管线、派活粒度与标准文档建设。

**怎么用它搞钱**：把「一条原片→多平台草稿」做成代运营交付形态，人工只终审；先沉淀剪辑/封面/平台规则标准文档，派活升到四级后单人产能按平台数放大。

**来源**：[@kanvis_chen](https://x.com/kanvis_chen/status/2131736669128716362) · 2026-12-12

### PRINTFILM（yi1108/printfilm）

**核心提炼**
- 解决什么问题：AI 漫剧与 AI 营销短视频从文案到成片的分步工作台——创作设置 → 文案与分镜 → 参考图生图 → 图生视频 → 合成预览，每阶段可检查编辑再继续，不是一键黑盒。
- 上手要点：新建默认 AI 视频、3D 动画画风、9:16 竖屏、约 60 秒，也可选静图成片；漫剧线支持项目/分集/剧本解析/分镜编辑/资产库，角色与场景可复用；带管理后台，适合自建给团队用。
- 什么时候用 / 常见坑：想自托管一条「分步可控」的漫剧/带货短视频线时用；MIT 协议可商用改造；需自备模型 API，成片质量取决于所接模型。

**适用场景**：漫剧工作室、电商短视频团队、想把生产管线自托管的人。

**怎么用它搞钱**：自托管后接漫剧/带货视频代做单，分步检查点就是交付质检点；或二次开发成垂直行业（本地生活/服装）出片工具收费。

**来源**：[yi1108/printfilm](https://github.com/yi1108/printfilm) · ⭐7064 · MIT · 更新于 2026-12-11

### Drama Skills（zenstory-ai/drama-skills）

**核心提炼**
- 解决什么问题：面向编剧、漫剧工作室和编导的 AI 短剧创作技能包——十二个技能，从一个点子或一部原著做到分集剧本、分镜、图片/视频提示词和成片，装进 Claude Code / Codex 等 Agent 环境跑。
- 上手要点：按技能分工推进（小说改剧本、视觉设定、分镜、生图/生视频提示词、剪辑成片），每步产物落盘可改；Python 3.9+，有 CI 与正式 Release，不是散装提示词合集。
- 什么时候用 / 常见坑：已有 Agent 编程环境、想把短剧生产标准化成可复用流程时用；MIT 协议；作者另有 zenstory.ai 产品主页，技能包本身开源、生成模型费用自理。

**适用场景**：短剧/漫剧工作室、用 Agent 做内容生产的个人与小团队。

**怎么用它搞钱**：用十二技能流水线接小说改漫剧代做，按集报价；流程固化后产能可复制到多账号矩阵。

**来源**：[zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills) · ⭐6221 · MIT · 更新于 2026-12-24

### LocalMiniDrama 本地短剧助手（xuanyustudio/LocalMiniDrama）

**核心提炼**
- 解决什么问题：本地 AI 短剧 & 漫剧生成工具——从故事到成片一站式，SQLite + 本地文件、素材不上云，数据不出本机；支持 AI 真人剧与 AI 漫剧、Seedance 2 接入。
- 上手要点：Windows 下载即用（Vue3 + Node.js + Electron），Release 版 v1.2.10；本地优先架构适合素材敏感、怕平台封号丢项目的团队；有画布工作流文档可按图搭流程。
- 什么时候用 / 常见坑：客户素材不能上云、或想离线管理多部剧资产时用；MIT 协议；目前以 Windows 为主，模型 API 仍需自备配置。

**适用场景**：短剧工作室、接客户 IP 改编的团队、重视素材私密性的创作者。

**怎么用它搞钱**：本地化交付是接 IP 改编/企业宣传剧的卖点——素材不出客户机器，报价可高于纯云端代做。

**来源**：[xuanyustudio/LocalMiniDrama](https://github.com/xuanyustudio/LocalMiniDrama) · ⭐2729 · MIT · 更新于 2026-12-24

### Claude Remotion Skill（haidrrrry/claude-remotion-skill）

**核心提炼**
- 解决什么问题：把 Claude Code / Claude Desktop 变成动效剪辑师的 Agent Skill——用 Remotion 代码渲染做专业 motion graphics：弹簧动效、交错编排、调色、胶片颗粒、Ken Burns、逐词字幕、声音设计，一句提示词出片。
- 上手要点：核心不是模板而是硬规则 + 强制闭环——渲染 → 抽帧检查 → 修正 → 重渲染，让 Agent 自检而不是盲交；专治 AI 做视频只有平淡淡入淡出、线性运动的问题。
- 什么时候用 / 常见坑：做产品宣传片、知识讲解动画、片头转场等代码驱动视频时用；MIT 协议；需要本地 Node/Remotion 渲染环境，生成式画面仍需另接模型。

**适用场景**：做 MG 动画、产品视频、讲解视频的个人与工作室。

**怎么用它搞钱**：代码动效可批量换文案换品牌色，一套模板服务多客户；接 SaaS 产品宣传片、课程片头等按条收费的单。

**来源**：[haidrrrry/claude-remotion-skill](https://github.com/haidrrrry/claude-remotion-skill) · ⭐1977 · MIT · 更新于 2026-12-24

### MoneyPrinterAICreate（q1uki/MoneyPrinterAICreate）

**核心提炼**
- 解决什么问题：MoneyPrinterTurbo 的动态画面改造版——AI 先生成分镜大纲，再用通义万相 wan2.1 文生视频/图生视频逐镜生成动态素材，解决原版「念 PPT 式」静态拼贴的廉价感。
- 上手要点：先按 MoneyPrinterTurbo 部署，再整体替换为本仓并改 start.bat；填大模型与 wan2.1 API Key（魔搭社区申请，README 称目前免费）；填视频主题与可选风格即可出片，视频来源也可切本地文件。
- 什么时候用 / 常见坑：已在用 MoneyPrinterTurbo 做无脸号、想把画面升级成真动态时用；暂无 LICENSE，商用前先确认授权；依赖万相 API 额度与政策。

**适用场景**：无脸短视频矩阵、故事/科普号批量生产。

**怎么用它搞钱**：动态画面版无脸号完播与观感更好，同一选题矩阵多号分发；或把升级后的管线打包代搭收费。

**来源**：[q1uki/MoneyPrinterAICreate](https://github.com/q1uki/MoneyPrinterAICreate) · ⭐345 · 暂无 LICENSE · 更新于 2026-12-06

### YoLuster Shorts 釉光影（rolfie-han/YoLuster-shorts）

**核心提炼**
- 解决什么问题：独立开发者长期打磨的 AI 短剧创作工作台——从一句想法推进到角色、场景、道具、分镜脚本、连续图片、视频结果和历史资产沉淀，专治各环节断开、资产不能复用。
- 上手要点：设计目标是角色能延续、场景能复用、分镜能继续推进、生成结果沉淀下来接着用；提供 Docker 本地演示包可先跑通再决定是否深入。
- 什么时候用 / 常见坑：做连续剧式短剧、资产复用率决定成本时用；项目仍在持续开发中，LICENSE 未明确（NOASSERTION），商用前先与作者确认。

**适用场景**：连载型 AI 短剧创作者、小型工作室。

**怎么用它搞钱**：资产沉淀型工作台让第二季/同 IP 续作边际成本大降，适合接连载剧长单。

**来源**：[rolfie-han/YoLuster-shorts](https://github.com/rolfie-han/YoLuster-shorts) · ⭐290 · LICENSE 未明确 · 更新于 2026-07-27

### 侠客漫 AI 短剧工具（XiakeMan777/xiakeman-ai-short-drama）

**核心提炼**
- 解决什么问题：AI 漫剧 / AI 仿真人短剧 / Seedance 2.0 专用创作工具——剧本创作、剧本分析、小说改编、AI 分镜、图片资产和 Seedance 2.0 提示词、火山方舟视频生成工作流一条线。
- 上手要点：围绕 Seedance 2.0 + 火山方舟的国内模型栈设计，提示词生成与生成调用在同一工具内完成，省去跨工具搬运；小说改编入口适合网文 IP 快速试播。
- 什么时候用 / 常见坑：主力模型是 Seedance/火山方舟、做国内平台漫剧时用；LICENSE 未明确（NOASSERTION），商用前先确认；模型费用走火山方舟账单。

**适用场景**：国内漫剧/仿真人短剧团队、网文改编试播。

**怎么用它搞钱**：小说改编试播片快速验证 IP，再向版权方/平台谈整季制作单。

**来源**：[XiakeMan777/xiakeman-ai-short-drama](https://github.com/XiakeMan777/xiakeman-ai-short-drama) · ⭐251 · LICENSE 未明确 · 更新于 2026-08-26

### Dramake（xixihhhh/ai-short-drama-skill）

**核心提炼**
- 解决什么问题：导演级、模型中立的文字转 AI 短剧 Skill 包——从梗概、小说、剧本或已有素材出发，串起剧本、分镜、Wan 3/Seedance/MiniMax H3 生成、配音、剪辑与质检，适配抖音、红果短剧和横竖屏。
- 上手要点：带显式关卡——故事、身份一致性、物理、音频、预算、交付六道门，生成前先过门再花钱；模块化 skills 可单拆使用，适配 Codex / Claude Code / OpenClaw / WorkBuddy，有 CI 与 v1.0 Release。
- 什么时候用 / 常见坑：想把短剧生产做成「有预算门、有质检门」的工程流程时用；MIT 协议；关卡多意味着前期配置成本，适合量产而非单条试玩。

**适用场景**：短剧工作室、用 Agent 批量生产横竖屏短剧的团队。

**怎么用它搞钱**：预算门 + 质检门让每集成本可报价、可控损，接代做单时敢报固定价。

**来源**：[xixihhhh/ai-short-drama-skill](https://github.com/xixihhhh/ai-short-drama-skill) · ⭐159 · MIT · 更新于 2026-12-07

### 真人历史短剧 H3 整集生产线（pixelaigc/ai-short-drama-pipeline）

**核心提炼**
- 解决什么问题：把真人历史/宫廷权谋短剧从剧本台词做成可发布整集的端到端流水线——角色设定卡 → 15 秒分段 → H3 七段式提示词 → 分段生成 → 双轨质检 → 补帧 → 字幕 → 封面封装 → 发布终检，是多集实战踩坑固化成的生产流程，不是提示词合集。
- 上手要点：家用电脑 + MiniMax H3（pi-H3 1.5v，2/4 步）实测：单段 2 分 30 秒产出 15 秒 540P 并超分 1080P，整集 10 分钟产出 60 秒正片（4 段并行）；瓶颈从算力回到剧本与质检，六阶段 + 双轨质检专治串台等问题；适用于 WorkBuddy / Claude Code 等支持 SKILL.md 的 Agent 环境。
- 使用层实测（@PixelAigc 2026-12-18）：RTX 4070 家用卡上 workbuddy 一键出 90 秒短剧整集——剧本、角色、首帧、视频、剪辑、字幕、封面一键完成，作者只做局部手工删减调整；Minimax H3 + pi-H3 1.5 不花钱、不用记提示词（[原帖](https://x.com/PixelAigc/status/2133936223408591120)）。
- 什么时候用 / 常见坑：本地 H3 跑真人叙事短剧、要整集交付时用；MIT 协议；性能数字为作者家用机实测，换硬件需自测；远端生成环境搭建另见作者 comfy-remote-console-skill。

**适用场景**：本地部署 H3 的短剧生产者、历史/权谋题材团队。

**怎么用它搞钱**：一台家用机理论日产一部短剧的产能账成立时，整集代做成本主要剩人力质检，可按集接单。

**来源**：[pixelaigc/ai-short-drama-pipeline](https://github.com/pixelaigc/ai-short-drama-pipeline) · ⭐34 · MIT · 更新于 2026-12-15

### @DDJCXX：AI 古文微电影开源 Skill——用免费 Flow 积分跑常青赛道管线

**核心提炼**
- 赛道逻辑：4:3 复古画幅「AI 古文微电影」是常青需求——中考必背古文年年有人背，家长收藏转发率高；作者拆解的标杆号 39 条作品涨粉 134.2 万、合集 24 集播放破 9,017 万（作者拆解数据，未独立核验）。
- 三段式结构：Act 0 历史背景序幕（35–45 秒 4 镜，先立情绪不念原文）→ Act 1–3 单时空慢拍电影（1.5–2 分钟 8–11 镜，文眼金句留主角原生口型对白）→ Part 2 全文画面速记（复用高光切片、0 新增积分，上白原文+下金译文双行字幕）→ Part 3 中考考点尾卡（毛玻璃暗化+渐显 3 个得分点，拉收藏转发）。
- 画幅理由：1440×1080 的 4:3 在竖屏流里比 16:9 高 33%、比 9:16 更有胶片感，底部天然留双行字幕安全带；Flow 只支持 16:9/9:16，提示词须写死主体落在中间 75% 安全区，后期居中裁切不切脸。
- 双后端省钱：后端 A 用 Google AI Ultra 每月白送的 Flow 积分（Nano Banana 生母图+Omni 生视频，先 720p 打样验脸/声/口型再拉 1080p）；后端 B 配 GEMINI_API_KEY 一条命令全自动批量跑；旁白、配乐、剪辑、封面全在本地 Python 0 美元完成。
- 五阶段 SOP 顺序别反：先音频母带+一条不中断连续配乐（声学胶水，防切镜 BGM 断崖）并亲耳听审多音字 → 4 张干净母图锁服化道（主角/配角/内景/外景）→ 单镜 10 秒慢呼吸+Flow 原生「保存快照→首帧动画」零上传尾帧接力+角色声线锁。
- 五个天坑对应五铁律：10 秒塞 4 分镜变鬼畜、前后镜换脸换衣、童声变大叔音、每段各唱各的配乐、16:9 硬裁切脸——全部在 Skill 里用工程规则+三道质量门禁焊死。

**适用场景**：有 Google Ultra/Flow 积分想量产教育类常青内容的人；把一次性爆款做法沉淀成可复用 Skill 的创作者。

**怎么用它搞钱**：古文/诗词/名著微电影是家长向收藏型赛道，靠合集播放+教育类带货/课程引流变现；整套 Skill 开源可改造成其他常青题材（历史人物、成语故事）批量出片接代做。

**来源**：[@DDJCXX](https://x.com/DDJCXX/status/2136310975338889533) · 2026-12-25；项目：[10291124jcjc-dotcom/guwen-cinema-studio](https://github.com/10291124jcjc-dotcom/guwen-cinema-studio)（7★ · MIT · 更新于 2026-12-25，星数/许可经 GitHub API 实测）

### @CyberBinAI + @sunnyfionac：Antigravity + Renoise 一条龙短片——最贵的不是生成，是 95% 后的优化

**核心提炼**
- 分工模型：人只做导演三件事——扔主题、审美拍板、决定继续或停手；Antigravity 当编剧+统筹+剪辑（出立意剧本→拆 53 镜分镜→调 Nano Banana 锁人锁景→调度 Renoise 跑视频→本地 FFmpeg 混音压制）；Renoise 是多模型执行工作台，统一管模型选择、分辨率、积分预检和任务队列。
- 立意先行：一句话主题先被 Agent 拧成「一个具体的人+一个真问题+一个物理文眼」（如蓝印花布刮浆防染），情绪曲线提前排好，人只拍板——别拍成景点报菜名式宣传片。
- 生成前锁死：角色定妆三视图先定（53 镜全靠它锚定）；史料/事实细节逐处打回去重核（冷缸浸染、无背鳍江豚、清末长辫，定向重做单镜 65 积分）；剧本角色史料全敲定才开生成流水线。
- 本地零积分环节最大化：分镜关键帧本地出、总装合片本地 FFmpeg 统一 1920×1080/24fps+字幕+AI 生成标识；积分只花在视频生成本身。
- 成本账（作者实测）：3 分 41 秒 53 镜实际消耗约 7,000–7,300 积分（约 ¥1,000–1,060）；前期细节想透、不打补丁只需约 3,300–3,600 积分——多出来的一半是 95% 阶段「再补一镜再换一版」的学费。
- 95% 三大坑：全片换配音（口型停顿全对不上）、强行插帧+静帧缩放（掉帧抖动）、单镜重绘打补丁（259 积分重跑一镜，线条光影微表情与前后断层）；正确收尾是退回干净底稿，只做不伤画面的小手术（字幕卡波形、压 -2.2dB 柔化、去补帧、克隆替换破音+插 0.55 秒呼吸停顿）。
- @sunnyfionac 引用提炼的四步工作流：①先让 AI 写剧本分镜确认故事打动人 ②锁定角色场景画风先审关键帧 ③少量积分测最难镜头、过关再批量 ④成片后只修具体问题，能剪辑解决别重新生成；算账口径从「每秒生成多少钱」换成「每秒最终可用素材多少钱」。

**适用场景**：用 Agent 编排做短剧/城市片/品牌片、积分预算敏感的个人与小团队。

**怎么用它搞钱**：同一套管线一周并发跑出另外 5 条 1080P/45s 不同题材短片（作者实测）——产能成立后接文旅、品牌、地方宣传片代做，报价按成片算、成本按「可用秒」控，利润来自前期确认省下的那一半积分。

**来源**：[@CyberBinAI](https://x.com/CyberBinAI/status/2136112873751576751) · 2026-12-24；引用提炼：[@sunnyfionac](https://x.com/sunnyfionac/status/2136252609157820480) · 2026-12-25（成本数字为作者自述账本）

### @vastxie：不用 ComfyUI 不学剪映——一个 Agent 对话框 6 步跑通 AI 视频工作台

**核心提炼**
- 底座只有两样：一个能操作本地文件的 Agent（WorkBuddy / Codex / Antigravity / Claude Code 任选）+ 一个生图/生视频 CLI；装工具、查模型报价、生图、生视频、配乐剪辑全交 Agent，人只拍板要什么不要什么。
- 第 1 步先建工作台文件夹四分区：项目区（每条片独立子文件夹）、流程区（跑顺的步骤/命令/参数落文档）、经验区（模型好用与否、价格、易画歪风格随手记）、素材区（角色图/音效/风格参考跨项目复用）——治「每开新对话 Agent 就失忆」。
- 第 2 步让 Agent 自己装工具和环境，回复「已就绪」+报剩余积分才算搭通；出问题让它自己搜或问清需要你提供什么。
- 第 3 步别问「哪个模型最好」：让 Agent 现场查 CLI 接了多少模型、各多少钱，联网核对口碑优缺点，整理成选型参考存进经验区——0 成本摸清价格，避免盲选默认模型烧光额度；新模型发布时重跑这步刷新。
- 第 4 步选题借爆款换核二创：把原片视频下载放进项目目录，让 Agent 按每秒抽帧拆切镜节奏和声音结构（别只看二手文字拆解）；容易画歪的元素（动物变人形、乱码文字）提前写进分镜禁令。
- 第 5 步开拍三动作：定参考图（可选，锁画风/首尾循环）→ 按题材选生成模式 → 先看报价单批积分上限（低清草稿档 vs 高清成片档，没批准绝不扣费）；作者 45 秒成片花一百出头积分。
- 第 6 步沉淀迭代：每拍完一条自动回写经验（好用命令进流程区、坑和实扣单价进经验区、满意参考图进素材区）；刷到新提示词/技巧直接喂给工作台评估合并——工作台越用越懂你。

**适用场景**：零基础想跑通第一条 AI 视频、又不想学 ComfyUI 节点和剪辑软件的人；想把个人出片流程资产化的小团队。

**怎么用它搞钱**：工作台四分区+8 段通用提示词本身就是可交付的「代搭」产品——帮商家/创作者搭好能自迭代的出片工作台收费；自己用则把每条片的经验复利成产能，接批量短视频代做。

**来源**：[@vastxie](https://x.com/vastxie/status/2136117195725824030) · 2026-12-24（Article 全文已读，8 段提示词在原文内）

### @AKhomssi：Claude Code 搭 AI 电影工作室——16 个开源项目按环节拼装地图

**核心提炼**
- 定位先说清：16 个都是专用积木块、不是一键电影工作室，Claude Code 负责把它们连成工作流；每个工具自有安装、硬件和许可要求，拼装前逐个确认。
- 电影创作层：ViMax（多智能体电影生产框架）、Cinematic Skill（Claude 电影化创作工具与工作流）、Vork（3D 动画与视觉特效工作流）。
- 3D 与运动层：Hunyuan3D 2.1（图片生 3D 资产）、GVHMR（视频恢复 3D 人体运动）、Newton（机器人与动画物理模拟）。
- 世界与特效层：Cinematic City（Blender 程序化电影城市场景）、CorridorKey（AI 绿幕与视频合成）、Natron（开源节点式合成）、ntsc-rs（VHS/模拟视频特效）。
- 声音层：VoxCPM（TTS 与声音生成）、YuE（开源音乐生成）、MuseTalk（实时音频驱动对口型）。
- 剪辑层：video-use（浏览器端视频剪辑自动化）、OpenCut（开源剪辑器）、VideoLingo（AI 视频翻译、字幕与配音）。
- 用法：按自己缺的环节挑积木，不要全装；策划层用多 agent 框架、生成层接视频/3D/VFX、后期用开源配音音乐剪辑补齐，Claude Code 做胶水。

**适用场景**：想用开源组合自建 AI 电影/短片管线、替代多个订阅工具的独立创作者与工作室。

**怎么用它搞钱**：开源积木拼管线把边际成本压到算力费，接短片/广告代做时报价空间更大；或把拼装+调通做成「AI 电影工作室代搭」服务卖给不会装环境的人。

**来源**：[@AKhomssi](https://x.com/AKhomssi/status/2136288823034396748) · 2026-12-25（16 仓链接均在原帖内，ViMax/VideoLingo 等库内已有条目不重复计仓）

### @RealMarvelX：9 个开源仓库替代 9 个订阅——AI 视频工作室全流程拼装

**核心提炼**
- 程序化动画双选：Remotion（React 代码生视频/动效，coding agent 可直接建改整条合成）+ Manim（Python 做数学动画、技术讲解、教育视频）。
- 生成层：Wan2.2（文/图生视频、角色动画、语音驱动视频多变体）+ ComfyUI（节点式可复用生图生视频工作流）+ LivePortrait（静态肖像用驱动视频活化，控表情与头动）。
- 声音与字幕层：CosyVoice（多语言配音、样本克隆、语气控制）+ WhisperX（转写+说话人识别+逐词时间戳，字幕精准同步）+ VideoLingo（翻译、字幕对齐、多语言配音）+ ACE-Step 1.5（本地生原创 BGM/配乐/整歌）。
- 拼装顺序：写脚本 → Wan2.2 生场景 → Remotion/Manim 做动画 → CosyVoice 配旁白 → WhisperX 转写同步 → VideoLingo 翻译配音 → ACE-Step 配乐 → 组装渲染成片。
- 坑提前说：部分工具要强 GPU、下载模型或额外配置；Remotion 对大公司有商用授权要求，接单前确认自己规模是否触发。

**适用场景**：faceless/批量内容生产、讲解与教育视频、多语言版本分发，想把渲染字幕配音程序化的人。

**怎么用它搞钱**：9 件套全开源=订阅费归零，批量做讲解号/产品视频/多语言搬运时成本只剩算力；VideoLingo 一条线就能接视频出海本地化代做（翻译+字幕+配音打包报价）。

**来源**：[@RealMarvelX](https://x.com/RealMarvelX/status/2135947483331113245) · 2026-12-24（9 仓链接均在原帖内，多为库内已有项目，本条价值在拼装顺序）

### @AIJinHan：通用模型杀不死专用视频模型——三层分工与成本账

**核心提炼**
- 结论先行：通用大模型不会替代专用视频模型，而是上下游紧耦合交接；按「会替代」去接工作流，团队会在返工上烧掉 3 倍预算（作者论点）。
- 通用模型真正 owns 的：读乱 brief、抓矛盾需求、把活动拆成结构化镜头规格、写管线代码或驱动 3D 软件、第一遍带时间戳质检——压缩的是中间协调/分诊/胶水层。
- 交接方式：通用大脑把模糊意图翻译成结构化镜头契约+显式条件输入（首帧、参考、运动边界）+硬预算上限，再调用专用视频 API 只做代码复刻不了的写实运动，最后把干净片段交给确定性剪辑软件做 logo、价格、本地化。
- 专用模型的护城河：把稠密真实物理压进专用引擎，几十秒、几十美分合成连贯写实运动；正从独立新奇应用进化成 AI 栈的视觉渲染基础设施层，通用 agent 越会拆活，喂给专用引擎的 API 量越大。
- 成本账口径：作者给出原始 API 费可省 40%–56% 的测算，并指出隐藏的审片时间盈亏平衡线——省 API 费但增加人工审片，未必真省（数字为作者测算，未独立核验）。
- 管线设计原则：脚本、分镜、生成、质检拆层，Agent 做调度而非全靠单一模型；按镜头类型分流——关键镜头用贵模型、过渡镜头用便宜方案。

**适用场景**：给商业广告/产品片/本地化社媒视频设计管线、要在模型选型上算总账的团队。

**怎么用它搞钱**：把「通用大脑拆活+专用引擎渲染+确定性后期」做成代做管线的标准架构，报价时用成本账（API 省多少、审片占多少）向客户证明专业度；选型咨询本身也可收费。

**来源**：[@AIJinHan](https://x.com/AIJinHan/status/2135290610869576130) · 2026-12-22（Article 全文已读；文中模型版本与成本数字为作者说法）

### @beegnyc：首帧驱动四步公式——Midjourney 定审美、GPT Image 锁角色、Topaz 放大、视频模型动起来

**核心提炼**
- 第 1 步 Midjourney 出起始帧：作者称它是唯一真正有「品味」的模型，审美定调这一步别省、别用其他模型凑。
- 第 2 步进 GPT Image 2.5 Sunburst 细化细节+锁定角色：把首帧的细节补齐、人物长相锁死，再进视频环节。
- 第 3 步 Topaz 放大：成品帧先放大再图生视频，画质底子决定成片上限。
- 第 4 步丢进 Muse Video 2 或 Seedance 2.6 图生视频：只负责「动起来」，不再让它同时解决审美、一致性和画质。
- 评论区补充（浏览器侧读到）：Midjourney 无 agentic MCP/API，想自动化可用 computer use 类方案接（更耗积分但能建成系统）；也有人建议顺序微调为先放大再进 GPT Image——两种顺序都可实测对比。

**适用场景**：做高审美短片/广告片、首帧质量决定成败的图生视频工作流。

**怎么用它搞钱**：四步公式可固化成批量出片 SOP——首帧环节人工把关审美、后面三步程序化，接品牌视觉短片代做时「审美定调」就是溢价点。

**来源**：[@beegnyc](https://x.com/beegnyc/status/2134746178701201867) · 2026-12-21（北京时间；评论区补充为浏览器侧阅读）

### @Smartpigai：Antigravity + Google Flow 猫咪短剧生产线——3 道确认关卡先拍板再烧点数

**核心提炼**
- 赛道与分发：一鱼五吃——40–60 秒拟人猫咪短剧烧录中英双语字幕，同一素材分发 YouTube Shorts / TikTok / Reels / 抖音 / 视频号，零真人、零语言国界（播放与变现为作者赛道判断）。
- 架构解耦：Cat Story Director（ht426/cat-story-director，MIT）把视觉风格、故事题材、叙事声音拆成 3 个独立扩展库（registry.json 动态加载），V0.3 三维混搭 27 种玩法，支持 9:16 竖屏与 16:9 宽银幕；换画风不用推倒重写提示词。
- 3 道导演确认关卡：立项规格（风格/题材/叙事组合、画幅、字幕样式、BGM）→ 剧本与角色拍板（2–3 个反转方向选一、5 幕剧本 + character_bible.json）→ 分镜与出片拍板（每镜秒数表 + 本地 storyboard.html 核对台词/转场/封面）；没拍板不生图、不烧视频额度。
- 一致性锁：先出角色定妆参考图并视觉质检，再强制挂载定妆照路径生成每镜起始帧；character_bible.json 用 immutable_traits 焊死不可变特征（如耳尖缺口、胸毛形状、真实猫爪严禁人指），跨年龄段角色靠同一组铁征认人。
- 成本账（作者实测自述）：42–50 秒成片 7–8 镜，Flow Veo 3.1 Lite 每镜 5 点、整条 35–40 点；零额外 API Key、零 pip install（Antigravity 内置生图 + Flow 额度 + 12 个零第三方依赖 Python 标准库脚本 + FFmpeg）。
- 三个避坑：英文旁白 8–10 词落在 0.3–4.2 秒窗口内逐词最稳，中文旁白易吞音、改走外部配音插件三轨混音；每条视频提示词死锁「无背景音乐」，只出环境音与人声、后期一首 60 秒纯器乐贯通；断点续作状态机，已批准镜头永不重跑，改字幕 0 点数秒出新片。
- 交付全家桶：FFmpeg 一键出双语烧录版 + 无字幕母带 + SRT/ASS 字幕 + 封面 + 中英标题简介标签与质检报告（publishing.md）。

**适用场景**：有 Antigravity + Flow 额度、想量产萌宠/拟人短剧并多平台分发的人。

**怎么用它搞钱**：猫咪短剧矩阵号一鱼五吃跑海外 RPM 与国内橱窗；三维混搭架构可换皮到其他拟人 IP（狗/熊猫/职场动物）批量接代做，3 道关卡就是给客户的确认节点。

**来源**：[@Smartpigai](https://x.com/Smartpigai/status/2136356303966753210) · 文章：[保姆级教程：用 Antigravity + Google Flow 制作爆款 AI 猫咪短剧](https://x.com/i/article/2136342034793521152) · 2026-12-25；项目：[ht426/cat-story-director](https://github.com/ht426/cat-story-director)（3★ · MIT · 更新于 2026-12-25，星数/许可经 GitHub API 实测；成本为作者实测自述）

### @lixf888：零台词萌宠默剧半自动管线——ComfyUI 锁画风 + MoneyPrinterTurbo 批量出片

**核心提炼**
- 选题判断：AI 编长台词短剧很难起号——口型漂移 + 播音腔，三秒被划走；能跑通的是半分钟零台词萌宠默剧，靠动物反差萌跑自然完播，绕开对白与口型两个死穴。
- 两段管线：ComfyUI（Comfy-Org/ComfyUI，152,973★ GPL-3.0）锁死主角画风出分镜 → MoneyPrinterTurbo（harry0703/MoneyPrinterTurbo，150,792★ MIT，支持 Agent Skill 与批量合成 9:16 竖屏）批量出片，作者称半小时批 5 条（自述）。
- 起号顺序：前 10 条先靠零台词反差萌跑完播，切忌新号一上来硬挂广告链接；破千粉后再开商品橱窗挂高佣宠物零食玩具、接星图商单，或拿中视频分成、同步海外。
- 防同质判重：抖音/视频号/小红书多端同步前微调裁剪比例或更换背景音乐，避免多端同质限流。

**适用场景**：想低成本起萌宠号、没有对白制作能力的新手与矩阵玩家。

**怎么用它搞钱**：萌宠默剧矩阵跑完播后挂宠物橱窗高佣品；半小时 5 条的产能可接宠物品牌短视频代做。

**来源**：[@lixf888](https://x.com/lixf888/status/2136361683450732922) · 2026-12-25（两仓星数/许可经 GitHub API 实测，产能为作者自述）

### @shaojiu1212：OpenTV 开源短剧导演台——50 个 MCP 工具让编程 Agent 跑完整条管线

**核心提炼**
- 定位：OpenTV（nexu-io/opentv，Apache-2.0，OpenDesign 团队，非 Higgsfield/LibTV 官方）把短剧制作放进本地无限画布，交给已在用的编程 Agent 调度，而不是又一个封闭网页工作室。
- Agent 直接导演：50 个 MCP 工具让 Codex / Claude Code / DeepSeek 接手剧本拆解、画布、关键帧、视频、口型和剪辑；画布上每一步可见可改。
- 资产先行：剧本拆解自动抽出角色/场景/道具并分配音色；角色一致性锁定把外形特征与参考帧带进后续生图与参考生视频镜头，减少换脸。
- 两个实用件：一键改编把视频链接/故事/样例/本地视频改成可编辑短剧工作流；同镜多模型并行对比、随时切换版本。
- 成片与成本：本地 FFmpeg 统一 9:16 / 16:9 1080p、混音并封装 SRT 字幕；可自带各家模型 API Key 免登录（接入 MiniMax H3 等），费用按各家模型计；桌面版下载后把仓库链接丢给 Agent 按 install.md 接 MCP，源码安装需 Node.js 22.19+ 与 FFmpeg。

**适用场景**：已在用 Claude Code/Codex、想把短剧管线收进本地 Agent 工作流的人。

**怎么用它搞钱**：本地导演台 + 自带 Key 把单集成本压到模型费，适合短剧/漫剧批量接单；MCP 工具层可二次封装成自己的代做 SOP。

**来源**：[@shaojiu1212](https://x.com/shaojiu1212/status/2136392907951124575) · 2026-12-25；项目：[nexu-io/opentv](https://github.com/nexu-io/opentv)（2,514★ · Apache-2.0 · 更新于 2026-12-25，星数/许可经 GitHub API 实测）

### @AYi_AInotes：把爆款视频逆向编译成导演 Skill——35 词定妆锁 + 50 词减法指令

**核心提炼**
- 三个死穴：肉眼看片扒不出焦段/光位/拟音节拍，只能堆「电影质感」类空词；跨镜头换脸换材质剪不成片；每次从零抽卡、不沉淀可复用资产。破局是把爆款反编译成永久复用的导演 SKILL.md，换产品换故事按原骨骼换皮。
- 四棒接力（作者分工口径）：原生多模态模型扒片出参数表（景别/等效焦段/光位夹角/拟音点位，严禁总结剧情）→ 强逻辑模型脱敏编译成 SKILL.md（剥离品牌人物、留布光铁律与负面词表）→ 生图模型先定死全部首帧（绝不跳过生图裸跑文生视频）→ 视频模型按镜头属性分派（大空间运镜 vs 人手微表情拟音）。
- 35 词同源定妆锁：一段约 35 个英文词的全局物理锚点（主体材质与色彩、唯一主光源方向色温、胶片与镜头标尺）在每张首帧 Prompt 开头逐字复现、一个词不改，锁跨镜头一致性。
- 20 秒四镜节奏：0–3 秒反差钩子远景 → 3–8 秒材质微距 → 8–15 秒真人交互近景 → 15–20 秒 45 度定格主海报（兼作封面）。
- 50 词减法指令：首帧定妆后图生视频指令严禁重抄静态描述，每镜只写 1 个机位矢量 + 1 个单一物理微动 + 2 层原生声音（环境底噪 + 动作同步拟音）。
- 吐稿前自检门禁：删净抽象赞美虚词、校验四镜前 35 词逐字符一致、I2V 指令 ≤50 词零静态复读、每段双层声场齐全。
- 成本账（作者自述）：20 秒四镜成片净成本 $2.30（拆解 $0.12 + 4 张首帧 $0.38 + 4 段 5 秒带声视频 $1.80，含一次重跑实扣 $2.43）；文中含聚合平台合作推广与返利活动，模型名与价格均为作者说法、未独立核验，方法层可脱离该平台复刻。

**适用场景**：做产品短片/带货素材、想把一条爆款的质感沉淀成可复用资产的人。

**怎么用它搞钱**：一套导演 Skill 换皮批量出同质感产品片，接品牌首发片/带货素材代做；35 词锁 + 减法指令可打包成客户交付 SOP。

**来源**：[@AYi_AInotes](https://x.com/AYi_AInotes/status/2136396913951854854) · 文章：[保姆级教程丨把百万爆款视频拆成导演 Skill](https://x.com/i/article/2136371564648202240) · 2026-12-25（Article 全文已读；含平台合作推广，数字为作者自述）

### @liaiyuheping：一个人下班拍 19 集 AI 武侠短剧——三组拆分 + 首尾帧锁脸 + 借位障眼法

**核心提炼**
- 总原则：别当「一边想剧情一边抽视频的盲盒玩家」，把一个人拆成编剧组/资产组/导演组，死守「先定母版与首尾帧、满意再出成片」；作者自述 19 集竖屏武侠短剧、攒下 238 个废片。
- 编剧组只管节奏站位：每集先出伏笔与分集大纲（锁反转点和对白，出视频阶段不改词）+ 场次导演站位表（谁站哪朝哪、180 度正反打与过肩镜头），不管画风提示词。
- 资产组先建固定剧组：主演 DNA 定妆母版每人锁 3–4 条不可丢失铁征；16 人固定群演班底分 4 组混搭防路人撞脸；高频场景备 360 度六向空镜库，日景夜景分两套绝不混用。
- 导演组先审小样再烧积分：低成本出静态首尾帧（首帧卡动作起势、尾帧卡落点），首帧与定妆母版并排核对（脸、多手、否定词幻觉）不过门禁绝不出视频；废除长镜头对打，改 0.5–2.0 秒短镜快切（起势特写→预碰撞→受击反应脸→中远景定落点）叠干声武打音效。
- 4 招借位障眼法：拍不出重击就切旁观者瞳孔特写 + 刀刃闷响；拍不出内力外放就切茶杯震碎/竹叶惊飞 + 低频掌风；同框超 3 人必穿模，改 1 镜远景合围 + 局部 1v1 快闪；连续轻功只留起跳、剪影一掠、落地三拍。
- 6 步防烧钱自检：角色母版锁铁征、场景昼夜分库、提示词清零否定词改正面描写、先审首尾帧再出视频、动作拆短镜快切、0s/2s/4s 三点抽帧验收（后半段冒怪光斑/多手/换脸直接打回）。

**适用场景**：一个人业余做连续短剧/系列动画、被连戏锁脸和动作崩坏卡住的人。

**怎么用它搞钱**：三组拆分 + 资产库让单人能稳定连载整季，跑通后可接短剧整季代做或把资产库方法做成陪跑服务。

**来源**：[@liaiyuheping](https://x.com/liaiyuheping/status/2136411875403510000) · 文章：[一个人下班拍 19 集 AI 武侠短剧：三组拆分与首尾帧锁脸全流程实录](https://x.com/i/article/2136411669077127168) · 2026-12-25（Article 全文已读，集数与废片数为作者自述）

### @qinghaiwu9527：ComfyUI-H3AltAngle 补机位节点——分屏骗 H3 给同一时刻补第二台摄像机

**核心提炼**
- 解决什么问题：短剧少一个机位就得整段重抽；该节点拿已有视频让 MiniMax H3 给同一时刻补第二台摄像机，不训练新模型、靠分屏让 H3 两半一起画。
- 用法：原片钉死画布一半，另一半现画新机位——反打/环绕/侧面/特写/俯拍可选；动作、timing、声音跟原片走，对话戏选反打理论上正好切到对面的人。
- 上手门槛：不用 LoRA、不用改版 ComfyUI，克隆进 custom_nodes 即可、带现成工作流；MIT 协议，权重走 H3 社区许可。
- 常见坑（作者转述原作者说明）：5–12 秒效果最好，别一上来喂 15 秒；有剪辑切点时容易偷懒抄原机位；画布翻倍，耗时约为原片 3–4 倍。

**适用场景**：用 H3/ComfyUI 做短剧、对话戏缺反打机位的人。

**怎么用它搞钱**：补机位把「整段重抽」降为「补一镜」，对话戏返工成本大降，接单时可把双机位剪辑做成加价项。

**来源**：[@qinghaiwu9527](https://x.com/qinghaiwu9527/status/2136414584814866832) · 2026-12-25；项目：[CCpt5/ComfyUI-H3AltAngle](https://github.com/CCpt5/ComfyUI-H3AltAngle)（13★ · MIT · 更新于 2026-12-24，星数/许可经 GitHub API 实测）

### @tangyitong_ai：Agent 管线质检原则——做视频的 Agent 永远不该有最终决定权

**核心提炼**
- 核心原则：制作 Agent 不给最终决定权，另起一个全新 Agent（未参与制作）只审成片；让 AI 给自己作业打分，它会当宽容的老师——制作者会为自己的选择辩护，审查者不会。
- 类比来源：Claude Code auto mode 用第二个 Claude 判断工具调用是否放行；同一思路搬到视频管线就是制作与审查分离。
- 落地方式（按原则展开）：审查 Agent 只拿到成片与验收标准（不带制作过程与辩护上下文），逐项挑错后把问题清单打回制作侧返工，终审通过才进发布环节。

**适用场景**：用 Agent 跑视频管线、成片质检靠同一个 Agent 自评的人。

**怎么用它搞钱**：独立审查环节可做成代做交付的质检门禁——客户看到的是过审成片，返工率下降直接变利润。

**来源**：[@tangyitong_ai](https://x.com/tangyitong_ai/status/2136441555552784471) · 2026-12-25

### @BlackManbn：纯代码视频工作室 10 工具清单——生成额度不够时改走代码精确控制每一帧

**核心提炼**
- 思路：视频生成额度不够用时，把编程 Agent 改造成纯代码视频工作室；生成模型决定抽到什么盲盒，代码视频能精确控制每一帧，两条路线结合才是完整生产力。
- 10 工具分工：Blender（3D 建模/绑定/动画）、Manim（数学可视化科普）、GSAP（动画时间轴/缓动/转场）、WhisperX（语音识别/字幕时间轴对齐）、Motion Design Skill（动效设计原则）、FFmpeg（合成/音频/转码）、Three.js（3D 场景/粒子/镜头）、Remotion（React 程序化视频）、Lottie（轻量矢量动画）、Remotion Skills（Remotion 开发规范）。
- 懒人玩法：把清单丢给编程 Agent，让它检查环境兼容性、安全性和依赖关系、按需安装，搭一套可复用视频制作工作流；思路同样适用于 Codex 与 Claude Code。

**适用场景**：做科普动画、动效短片、数据可视化，且生成额度受限的人。

**怎么用它搞钱**：代码管线零生成费、帧级可控，适合接科普/产品动效代做，边际成本只剩算力与人力质检。

**来源**：[@BlackManbn](https://x.com/BlackManbn/status/2136446605377384858) · 2026-12-25

## 相关分类

- 总索引：[x-viral-video-skills](https://github.com/kkone1238899/x-viral-video-skills) —— 13 个分类导航
- [x-viral-video-scripts](https://github.com/kkone1238899/x-viral-video-scripts) —— 编剧 / 脚本
- [x-viral-video-hooks](https://github.com/kkone1238899/x-viral-video-hooks) —— 标题 / 5 秒钩子
- [x-viral-video-creative-direction](https://github.com/kkone1238899/x-viral-video-creative-direction) —— 创意总监
- [x-viral-video-directing](https://github.com/kkone1238899/x-viral-video-directing) —— 导演
- [x-viral-video-replication](https://github.com/kkone1238899/x-viral-video-replication) —— 复制爆款
- [x-viral-video-breakdown](https://github.com/kkone1238899/x-viral-video-breakdown) —— 拉片
- [x-viral-video-de-ai](https://github.com/kkone1238899/x-viral-video-de-ai) —— 去 AI 味
- [x-viral-video-characters](https://github.com/kkone1238899/x-viral-video-characters) —— 人物构建
- [x-viral-video-editing](https://github.com/kkone1238899/x-viral-video-editing) —— 视听剪辑技巧
- [x-viral-video-prompt-opt](https://github.com/kkone1238899/x-viral-video-prompt-opt) —— 提示词优化
- [x-viral-video-copywriting](https://github.com/kkone1238899/x-viral-video-copywriting) —— 文案
- [x-viral-video-showcase](https://github.com/kkone1238899/x-viral-video-showcase) —— X 病毒视频合集

## 投稿

发现好的流水线 / 生产管线 prompt / skill，欢迎提 Issue 或 PR（格式见 CONTRIBUTING.md）。

## 更新日志

- 2026-12-25：晚档搜集（优先队列第 10 天，第六轮）——X 新增 8 条管线实战帖提炼入库：@Smartpigai Antigravity+Flow 猫咪短剧生产线（ht426/cat-story-director 3★ MIT，三维混搭 27 玩法、3 道确认关卡、35–40 Flow 点/条自述）/ @lixf888 零台词萌宠默剧半自动管线（ComfyUI 锁画风+MoneyPrinterTurbo 批量，半小时 5 条自述）/ @shaojiu1212 OpenTV 开源导演台（nexu-io/opentv 2,514★ Apache-2.0，50 个 MCP 工具）/ @AYi_AInotes 爆款逆向导演 Skill（35 词定妆锁+50 词减法指令，$2.30/20 秒自述，含平台合作推广已注明）/ @liaiyuheping 单人 19 集武侠短剧三组拆分+首尾帧锁脸+借位障眼法 / @qinghaiwu9527 ComfyUI-H3AltAngle 补机位节点（CCpt5/ComfyUI-H3AltAngle 13★ MIT，分屏补第二机位）/ @tangyitong_ai 制作与审查 Agent 分离质检原则 / @BlackManbn 纯代码视频工作室 10 工具清单；8 帖正文与时间戳均经 fxtwitter API 逐条直读核验（北京时间 15:00–20:58，三篇 Article 全文已读），浏览器报告偏差已按原文纠正（@liaiyuheping 成本/工时/废片率原文未见未采用、@AYi_AInotes 模型名与分工以原文为准、@BlackManbn 工具清单以原文 10 项为准、@Smartpigai 仓库为 ht426/cat-story-director 非 smartpigai/cat-drama-skill）；去重/剔除：zenstory-ai/oh-story 为网文写作技能包类目漂移未收，@57163gcc 三路线与 @Lee9Sida 观点帖记信号未收；10 组关键词×Latest+since:2026-12-25，登录态正常、未遇真人验证、全程只读无互动；未查完如实注明：ComfyUI/Claude Code/漫剧/批量生成四组 15:00–19:00 未完全翻完，低赞帖可能漏检；指针推进→人物构建（优先队列第六轮第 11 天）；本轮第 10 天，已形成第六轮第 9+10 天两日汇报（第 9 天标题/5秒钩子 0 条 X + 7 个 GitHub + 第 10 天流水线/生产管线 15 条 X + 9 个 GitHub）

- 2026-12-25：午档搜集（优先队列第 10 天，第六轮）——X 真人验证解除（12-22 晚档起连续 8 档拦截后恢复），新增 7 条管线实战帖提炼入库：@DDJCXX AI 古文微电影开源 Skill（guwen-cinema-studio 7★ MIT，三段式+考点尾卡、4:3 安全区、Flow 免费积分双后端、五阶段 SOP）/ @CyberBinAI Antigravity+Renoise 一条龙（53 镜 3 分 41 秒成本账 7,000+ vs 3,300+ 积分、95% 三大坑，附 @sunnyfionac 四步工作流引用提炼不单独计）/ @vastxie 一个 Agent 对话框 6 步工作台（四分区、模型选型让 Agent 查、报价批上限、沉淀迭代）/ @AKhomssi Claude Code 电影工作室 16 仓拼装地图 / @RealMarvelX 9 仓替代 9 订阅全流程拼装顺序 / @AIJinHan 通用 vs 专用视频模型三层分工与成本账 / @beegnyc 首帧驱动四步公式（Midjourney→GPT Image 锁角色→Topaz→Muse Video 2/Seedance 2.6）；另 @PixelAigc 4070 一键 90 秒短剧实测并入早档 pixelaigc/ai-short-drama-pipeline 条目不单独计，@06pratyushp 离线生成器与库内已有同仓条目重合不重复计；10 帖正文与时间戳均经 fxtwitter API 逐条直读核验（12-18 至 12-25，三篇 Article 全文已读），浏览器报告时间偏差已按 API 原文纠正；13 组关键词×Latest+since:2026-12-12，登录态正常、未遇真人验证、全程只读无互动；未查完如实注明：每组只翻首屏至约 2 屏、多数加 min_faves 过滤，12-12 至 12-17 段覆盖较薄、低互动帖可能漏检；指针未推进（21:00 档负责）；本轮第 10 天，非汇报时点（第六轮第 9+10 天两日汇报待第 10 天晚档形成）

- 2026-12-25：早档搜集（优先队列第 10 天，第六轮）——X 0 条：打开 X 搜索即跳转 account/access 真人/扫码验证页（与 12-22 晚档起连续第 8 档同一拦截），按规则立即停止、未绕过、全程只读无互动，12-12 之后管线类新帖窗口仍未覆盖，待 kk 扫码解除后后续档位补搜；GitHub 新增 9 个项目（yi1108/printfilm 7064★ MIT / zenstory-ai/drama-skills 6221★ MIT / xuanyustudio/LocalMiniDrama 2729★ MIT / haidrrrry/claude-remotion-skill 1977★ MIT / q1uki/MoneyPrinterAICreate 345★ 暂无 LICENSE / rolfie-han/YoLuster-shorts 290★ LICENSE 未明确 / XiakeMan777/xiakeman-ai-short-drama 251★ LICENSE 未明确 / xixihhhh/ai-short-drama-skill 159★ MIT / pixelaigc/ai-short-drama-pipeline 34★ MIT；9 仓 star/license/更新时间均经 GitHub API 实测，README 逐个读过）；去重/排除：文档关键词与补充 8 组前排已入库，MoneyPrinterTurbo 库内已有不重复计，ddean2009/MoneyPrinterPlus（2025-03 后未更新）、jacky-xbb/faceless-video-generator（2025-02）、komojini 节点包（2024-05）按一年内更新线排除，ZeroLu/awesome-seedance 属提示词合集类目漂移；指针未推进（21:00 档负责）；本轮第 10 天，非汇报时点（第六轮第 9+10 天两日汇报待第 10 天晚档形成）

- 2026-12-12：晚档搜集（优先队列第 10 天，第五轮）——X 新增 9 条管线实战帖提炼入库：@stevefoaur 自媒体手册流水线章节（三层资产/五层智能体编排/单位经济账，费率第三方聚合已注明）/ @nxtxan Seedance 2.5 指南 1.5 万字拆解（草稿七步/六条流程/28 修法/14 项检查）/ @anye3141 金尘马本地口播剪辑 Skill（jinchenma94/jinchenma-ai-video-editing 120★ MIT+分发插件 20★ MIT，逐字稿即时间轴+定量 QA）/ @lucky46017 Muse 运营视频号 4 小时实测 6 卡点（定妆照锁人/接口推草稿箱/单条 30–60 分钟）/ @mnscz133680 YouTube 三 Skill 闭环（AgriciDaniel/claude-youtube 984★ MIT，youtube-skill 4★/youtube-publisher 8★ 星低已注明，MoneyPrinterTurbo 库内已有不重复计）/ @Qitiankeaiduola AI 定制礼品管线（婚礼 MV 30 秒 1200 元锚点转述、样片菜单+四步半自动+双版交付）/ @TammyBuilds 海外 B2B AI UGC 流水线（Meta 找客+双锁出片+一页站+GIF 冷邮件，首封婉拒回信、未成交已注明）/ @XunDavid80270 Seedance 草稿 6 步接广告单（9.4 vs 57 美元摊算、报价 300–900 元作者口径、生成未实测已注明）/ @kanvis_chen 一条原片到多平台草稿（派活四级+只进草稿箱验收）；9 帖正文与时间戳均经 fxtwitter API 逐条直读核验（stevefoaur/nxtxan/mnscz133680/TammyBuilds/XunDavid80270 五篇 Article 全文已读），浏览器报告偏差已按原文纠正（XunDavid80270 成本为积分口径 2880→480、报价 300–900 元非 $300-800，TammyBuilds 首封为婉拒回信非成交，kanvis_chen 正文 API 全文已读非截断，PixelAigc 串为 5 回复非 9 条）；去重与剔除：@lianshangbiji weiyu-vibevideo-skills 与午档 @onchainnotes_ 同仓库不重复计，@oudianxi 10 Skills 清单多项已在库内（HyperFrames/video-use/Remotion/ffmpeg-skill 等）清单型不收，@PixelAigc 60 秒短剧 6 阶段串内细节 API 无法核验且 pi-H3 仓库已在库内未收；多组关键词×Latest，登录态正常、全程只读无互动、未遇真人验证，覆盖至约 21:09；未查完如实注明：英文组多只翻首屏+1–2 页，@LiEvancool 等候选未逐条深读，评论区与引用链中可能仍有漏网；指针推进→人物构建（优先队列第五轮第 11 天）；本轮第 10 天，已形成第 9+10 天两日汇报（第 9 天标题/5秒钩子 23 条 X + 1 个 GitHub + 第 10 天流水线/生产管线 38 条 X + 0 个 GitHub）


- 2026-12-12：午档搜集（优先队列第 10 天，第五轮）——X 新增 10 条管线实战帖提炼入库：@OwnYourCompute CodecOPSD 参考 token 剪枝（H3 Ref2VA 58 分钟→20 分 26 秒约 2.86 倍、轻量任务 1.83 倍为另一组）/ @agentbuff_dev Google AI Ultra 一条龙（小说→漫剧→Colab H3→ChatCut 五轨终剪，65 秒样片自述、不到 4 计算单元，dseditor/minimax-h3-colab 88★ 暂无 LICENSE + LJMStark/Colab-Tools 60★ MIT）/ @AIchanyi yovoice 本地音频工作室（leemysw/yovoice 2537★ Apache-2.0，配音/克隆/歌曲/分轨，权重非商用限制已注明）/ @lin86996587 静帧先行+时间戳动作表（整段 $0.039 自述、规格与媒体元数据不一致已注明）/ @onchainnotes_ weiyu-vibevideo-skills 口播转竖屏切片（505★，CC BY-NC-SA 非商用已注明）/ @zhngyunfng35866 X 改弹窗排雷四护栏（弹窗域硬锁定/配音分级容错/出图节流/双关验收）/ @TianciZhutc 引 @ModengSir 短剧亏损账+18 条全链路方法（回本率 1.3%、投流吃 60%–80%）/ @EricBlock2100 1 图拆 4 层情绪字典（源自 Hii Studio、作者未实测，maobao-ai/banana3-3d-poster 140★ MIT 附记）/ @lixf888 无对白四平台分发（驴略略 38 条 22.6 万粉，10291124jcjc-dotcom/ai-anime-series 538★ 无明确 LICENSE）/ @yang_xin19 ACE-Music-V1-Flash 本地配乐（528★ Apache-2.0、8GB 显存，榜单第一为帖内转述）；10 帖正文与时间戳均经 fxtwitter API 逐条直读核验（agentbuff_dev/EricBlock2100/zhngyunfng35866/ModengSir 四篇 Article 全文已读），浏览器报告偏差已按原文纠正（agentbuff「未完全跑通」与原文相反、OwnYourCompute 1.83x 为第二组任务非叠字矛盾、lin86996587 五美分实为 $0.039、zhngyunfng35866 无告警机制、lixf888 自回补充无法核验未采用、JonSunx4rf「可接第三方 API/本地模型」原文没有）；去重与剔除：@JonSunx4rf just4lee/jellyfish 为 3★ fork、库内已有 Forget-C/Jellyfish 不重复计，@abdullahformuli claude-shorts-skills 0★ 与库内 fahniazz/claude-shorts-skills 同名重合不重复计，@k6qnbd 10 个视频 Skills 与早档 @LilianaRam53375 同一清单不重复计，@tantanyuli short-video-factory、@dofo926 muse-video-prompt-skill、@kuibenge MoneyPrinterTurbo 均与库内已有项目条目重合不重复计，@zaihexx 37 外挂清单数字对不上账（3+8+29 拼合）且引流成分明显未收，@rayhonestfake DELULU 桥接无仓库无实现细节未收；18 组关键词×Latest，登录态正常、全程只读无互动、未遇真人验证，覆盖至约 14:51；未查完如实注明：同质 Skills 清单帖只保留代表条、两条 handle 无法核实的候选放弃，各关键词组主要翻首屏外 1–2 页，评论区与引用链中可能仍有漏网；指针未推进（21:00 档负责）；本轮第 10 天，非汇报日（第 9+10 天两日汇报待晚档形成）


- 2026-12-12：早档搜集（优先队列第 10 天，第五轮）——X 新增 19 条管线实战帖提炼入库：@RachidSettas Codex 四 Skill 一人团队（Seedance 分镜→HyperFrames 动效→Video Use 剪辑→Remotion 批量）/ @TraceJie 2400 万播放拒付拆解（YPP 两档门槛、RPM 分档、可返工 6 步、单镜成本账本）/ @kenngohbuilds tiktok-reframe 后期 playbook / @Luke_Jazzlife 关键帧 QA 五类高风险时刻 / @locomeonn Narrator AI 影视解说 CLI / @AjdPe Claude Code Vox 讲解管线（9 条 8 天约 500 观看、9 个挑战）/ @CalixAVelarde Agentic 剪辑 9 课 / @06pratyushp 本地开源 AI Video Studio / @Mulight 反重力+Flow 光厂售卖（720p 坑纠正）/ @zhngyunfng35866 60 秒模型五段式混合管线 / @zaihexx n8n 海外矩阵流水线 / @langbenai MAGI-2 批量 0.3 元/秒 / @hx0000001 粘土科普流水线（Skill 需解锁、未实测）/ @zaihexx 不露脸起号四步 / @KOF97AI Cloudflare 字幕规则变更 / @studiohe289 无脸频道 4 岗位看板（引流帖、数字为示例）/ @fanju_ai ComfyUI H3 Ref2VA 两图转视频 / @LilianaRam53375 Claude 十 Skill 变现流 / @zhngyunfng35866 Seedance 本地自动静音 MV；GitHub 新增 0 个（文档关键词与补充关键词均无新项目）；23 个项目条目 star 刷新（gflow-cli 1182→2110、autoclip 18151→23847、video-shotcraft 23368→26538、stickman-video-director 8916→11283、gemini-api-cli 4358→5116、huobao-drama 18088→18370 等）+ short-video-factory 6153→6451；gflow-cli 条目增补 Nano Banana 3 零积分生图；19 帖正文与时间戳均经 fxtwitter API 逐条直读核验，浏览器报告多处偏差已按原文纠正（@TraceJie 与 @zaihexx 起号文摘要大面积编造已按原文重写、@RachidSettas 第 4 件为 Seedance Skill OS 非 ffmpeg、@Mulight 720p 说法写反已纠正、@studiohe289 薪资与渠道全错位已按原文、@fanju_ai 169 秒数字原文没有已删、@LilianaRam53375 skill 名按原文更正）；去重与剔除：@0xGky short-video-factory 与 @star_flow_ai/@0xKillCoin gflow-cli 已在库内有项目条目不重复计、@leijing66 清单帖仅记信号、@slsushanth 纯设计方案未实测未收、@HarjobandeepSv2 与 @yohirakun 边缘候选无可复用细节未收；17 组关键词全部查完，登录态正常、全程只读无互动、未遇真人验证；未查完如实注明：提问帖评论区未逐条穷尽，faceless 组一篇疑似 11-30 文章无法再次检索到未计入；指针未推进（21:00 档负责）；本轮第 10 天，非汇报日（第 9+10 天两日汇报待晚档形成）


- 2026-11-29：晚档搜集（优先队列第 10 天，第四轮）——X 新增 14 条管线实战帖提炼入库：@MoyuAI Cashflow Radar Vol.003（AI 视频三线并进：openmotion +2.6k 星 14,600→17,220、hyperframes +3.2k、autoclip +4.1k、Concat +2.8k，VoiceStudio 115,970→119,388 放缓；Agent 游戏工作室卡片：nexu-io/opengame 4 天 2,959 星、25 个 HTML5/Three.js 模板、12 个 MCP 工具，70+ 玩法模板 Agent 批量换皮、代做 2,999–9,999 元/款，7 天改 1 款微信小游戏提审；Wizstar R1 产品视频 0.06 美元/秒，卖"生成"不如卖"工作流"）/ @pche2020 编码 Agent 做短剧（Orange AI 后台最火 Skill 是 AI 短剧全流程剧本分镜工具，拆角色、排大纲、做设定、写剧本、切分镜写成稳定工作流规则，编码 Agent 就是多步骤内容生产引擎；Skill 名引自 11-28 Orange AI 原帖未独立核验、帖内无仓库链接不单独立项）/ @cheery9998 自媒体三件套自动化（agy-vcp-cards 1★：Antigravity MCP 卡片插件，7 种卡片框、16 套配色；gemini-flow 10★：丢商品链接自动出带货视频，Gemini Pro + Flow，3 张关键帧、产品名读错自动纠音；WanGP2Gcolab 0★：Colab 免费 GPU 跑 WanGP + FFmpeg 自动合成压字幕；三仓均未过 20★ 线、暂无 LICENSE，按早期项目记本条内不单独立项）/ @naodai87 ComfyUI 换人/舞蹈工作流优化（深度图和白模都是多余的，优化后 6 分钟出一条，23 秒四格对比演示）/ @Dunduncoming dunseek-colabflow（Google Pro 白嫖视频工作流：Nano Banana 2.1 定妆图 0 积分锁主角 → veo-lite i2v + r2v 20 积分 → Gemini TTS 配音 0 积分 → Colab 后期 2 分 14 秒全自动；实测 22.59 秒片 30 积分 + 约 0.10 CU、15.26 秒片 20 积分 + 几乎 0 波动，合计 50 积分 + 0.17 CU，月免费 1000 积分 + 200 CU 够约 50 条 15 秒或 33 条 22 秒；3 坑：colab exec 加 --timeout 300、faster-whisper 转 PCM + CPU int8、gflow telemetry off；Skill 仓 Yinmu/dunseek-colabflow-skill 1★ MIT 刚开源；浏览器版"三幕式 Gemini 3 Pro / 无声单镜头 Veo 3.1 Fast"与原文不符已按原文重写）/ @SolhawkGo Claude 做视频五种工具链选型（Python 最自由 / Motion Canvas 干净顺滑 / Remotion 批量模板化 / Three.js 网页实时渲染 / Blender 电影级光影但渲染最慢；浏览器报告误写"四种"已纠正为五种）/ @GitTrend0x claude-shorts-skills（fahniazz/claude-shorts-skills 409★ 暂无 LICENSE：4 个 Claude Code 技能把家用电脑变竖屏短视频工作室，55~70 秒 3D 卡通故事短片一条龙 + 绿幕字幕 + Minecraft 故事片，three.js + Remotion 本地渲染）/ @KOF97AI 固定拟人橘猫 IP + 周边带货闭环（批量生成上班/洗澡/拆快递生活向短视频，单条约 86 万赞；2 天卖出 288 单、销售额破 3.1 万元、近 5000 元带货佣金；数据为作者自报）/ @kassadin_brad 5-Step AI Video Production Workflow（一句话到 25 秒竖屏：分镜表 S01–S10 → 4 张核心参考图 → 图生视频逐镜头多拍 → Suno 反推音频提示词 → 按节拍剪辑 + ASMR 音效 + 黑场收尾）/ @superfang119 H3 双架构同题盲测（8 秒 192 帧：62 帧硬切、110 帧换装、136 帧补全身锚点、146 帧后特写；四坑：下半身旧衣泄漏、爆燃死白 RGB>248、死黑 8.5%–28% 超 6.0% 门禁、PromptRelayEncodeTimeline 不支持 H3；架构 A 四点潜空间硬钉 183.78 秒 vs 架构 B 六段式 Ref2VA 173.46 秒，切点误差都是 0 帧，B 第 110 帧半截混搭、特写脸漂移；帧差中位数 0.0078、第 62 帧 0.5070；RelayVSR 2x 超分真 2.5K 仅 52.95 秒；母带翻车：黑脚 0.056 测出 7.01% FAIL，微调 0.066 后死黑 0.31%、过饱和 20.4%→3.28%、音画差 0.00 毫秒；三铁律：Prompt 只准两个 Picture 槽位、爆燃后补全身锚点、768p 禁粗胶片颗粒词）/ @lycpush VoiceStudio（debpalash/VoiceStudio 120097★ AGPL-3.0：本地版 ElevenLabs，克隆/设计声音、视频配音、听写转文字、有声书批量朗读，646 种语言，字幕时间窗压缩拉伸旁白、双语 SRT 逐行克隆、兼容 ElevenLabs 接口、本地 API+MCP、接 Twilio；硬限制：默认 OmniVoice 权重 CC-BY-NC 不可商用、接单前换可商用模型，别克隆他人声音，AI 配音按平台要求标注；Pro 定价 199 vs 299 美元 Lifetime 口径冲突未采信）/ @swordBluesy 无脸 YouTube 频道七步（ClickPop 11-28 DEV 教程编译：选赛道 → 定格式 90 天每周一篇 → 写脚本钩子—痛点—证据—行动 → 固定工具/音色/字幕样式、单镜头 5–8 秒 → CapCut 剪辑 + 封面不超四词 → 风格一致 → 发布复盘三指标；批量重复视频才是风险、无脸本身不是问题；ClickPop 定价为原文末尾产品介绍、非必选工具）/ @DL_ZeroOne 28 个免费开源视频仓库七类选型地图（9 个新带入：anime.js 75247★ MIT、Theatre.js 13156★ Apache-2.0、React Three Fiber 34020★ MIT、Babylon.js 26528★ Apache-2.0、Wan 2.1 17518★ Apache-2.0、MoviePy 15233★ MIT、chengfeng-videocut-skills 3287★ Apache-2.0、NarratoAI 11966★ MIT、sweety-handdraw-video 1318★ MIT；"累计 110 万+ Stars"为作者说法未独立加总）/ @dmts_hu4195 MAGI-2 价格战（Sand AI MAGI-2 图生视频榜单第一、与 Seedance 2.5 统计平局，0.08 美元/秒 vs 0.57 美元/秒差七倍；4800 亿参数 MoE、1080p 25 帧带音频、最长 30 秒、20 个参考素材；已上 Higgsfield 和 VidMuse；结论：工作流握在自己手里比押模型值钱；"榜单第一"未注明来源，同日掘金实测文交叉印证 1080P 约 0.5 元/秒）；GitHub 新增 3 个项目（X 帖带入：Yinmu/dunseek-colabflow-skill 1★ MIT（Google Pro 白嫖视频工作流 Skill，gflow + google-colab-cli，刚开源）、fahniazz/claude-shorts-skills 409★ 暂无 LICENSE（4 个 Claude Code 技能，家用电脑竖屏短视频工作室）、debpalash/VoiceStudio 120097★ AGPL-3.0（本地版 ElevenLabs，配音环节，默认模型权重 CC-BY-NC 不可商用已注明））；老条目 star 刷新 5 个（MoneyPrinterTurbo 146318→146426，v1.3.11 新增 Agent Skill；HyperFrames 92234→92386，@xiaoanlab Article 深挖并入：3 用法、4 步 CLI、9 个 Skill、frame.md、Studio Pro $25/25000 credits、4 个 11 月真实翻车 Issue #9033/#8840/#8640/#8892 + 已修 #9032；seedance-2.0 8342→8356；pixelaigc 89→98；opengame 为 MoyuAI 条目内新带入 3237★ Apache-2.0）；去重：@Airbagsooo pixelaigc 首尾帧 + 同步音频与库内已有条目同仓重合，并入已有条目不重复计；@Huahuazo 18:45 三项目（moyin-creator、waoowaoo、huobao-drama）均与库内已有条目同仓重合不重复计；@Huahuazo 20:49 Seedance 2.0 Skill OS 与库内已有条目同仓重合，并入已有条目不重复计；@Leo_zhang2018 MoneyPrinterTurbo v1.3.11 与库内已有条目同仓重合，并入已有条目不重复计；@xiaoanlab HyperFrames 深挖与库内已有条目同仓重合，并入已有条目不重复计；@gb9886 全景多角色对口型实测警示并入 @dapeng667 选型地图条目不重复计；@MarkBaii 15 工具清单与午档 @GaoShanZkk 15 仓条目完全相同（同一批 15 个仓库），不重复计，且浏览器报告所列 MotiMate/Upscayl/VibeKit/Krita AI/Paints-UNDO 五项在原文中不存在；剔除：@Xozfj6 20 台手机矩阵无方法步骤、后半段为 Polymarket 跟单引流不收；22 帖正文与时间戳均经 fxtwitter API 逐条直读核验（4 篇 Article 全文经 API blocks 直读：MoyuAI 195 块、Dunduncoming 125 块、xiaoanlab 52 块、superfang119 48 块；浏览器报告多处偏差已按 API 原文纠正：Dunduncoming"三幕式 Gemini 3 Pro / 22.59 秒无声单镜头 Veo 3.1 Fast"与原文不符，原文为两条均带配音短片、Nano Banana 定妆 + veo-lite + Gemini TTS + Colab 压制，"100 积分无声短片约 20 CU"原文未见不采用；SolhawkGo"四种"实为五种工具链；xiaoanlab"npm install -g / --format mp4 / export --format html"四步与原文不符，原文为 npx init/preview/render，"近 4 万 Fork、800 多位贡献者"原文未见不采用，4 个翻车以原文 Issue #9033/#8840/#8640/#8892 为准；MarkBaii 清单以 API 原文 15 项为准）；3 条浏览器未点开线索未核验：@ihavenliu 约 17:08"学做 AI 视频翻 5 个账号"帖、@lapaaa 约 19:01"AI 视频拐点"帖、@xiaomovps 约 15:10 Antigravity 插件帖（网页搜索未定位到原帖，@lapaaa 账号 fxtwitter 返回 404），留待下档；未查完如实注明：14 组关键词×Latest + 9 位作者时间线抽查，登录态正常、全程只读无互动、未遇真人验证；每组搜索主要核查最新约 6 条结果，更深历史结果未逐条翻完；视频类帖子视频内口播未转录（@MarkBaii 35 秒、@Xozfj6 22 秒、@swordBluesy 约 58 秒、@naodai87 23 秒为画面演示无口播）；Dunduncoming 与 superfang119 长文个别句子在浏览器页面提取中被截断，但全文已由 fxtwitter API blocks 直读核验；覆盖至约 21:15，之后新帖不在本次范围；指针推进→人物构建（优先队列第 11 天，第四轮）；本轮第 10 天，已形成第 9+10 天两日汇报（见 final message）
- 2026-11-29：午档搜集（优先队列第 10 天，第四轮）——X 新增 14 条管线实战帖提炼入库：@JoeBuildsAI Claude 剪视频（一次只派一个小任务，Whisper 转文字 + FFmpeg 按时间戳剪）/ @KOF97AI Antigravity 四步（gflow-cli 360p 32 点 + FFmpeg 交叉淡化 + google-colab-cli L4 Real-ESRGAN 43 秒超分 1080p + 自动关机，0.52 CU；@lixf888 补充 gflow-cli 配 MCP 接 Antigravity、一句话调 Veo 3.1 首尾帧、无损拼接破 8 秒、防封串行）/ @27huff AI 视频 GitHub 仓库三类 watch 指南（Seedance 与提示词仓/短剧与分镜工作台/模型与生成底座，先拿一个镜头试、别整条照搬）/ @KOF97AI flow-studio（Mac 台前调度抢焦点，后台独立 space 隔离，帖内未给仓库链接、GitHub 搜索未定位）/ @KobinFlow Colab 选卡实测（59 万顶点八轮，A100 比 L4 慢一倍、每帧贵 9.1 倍，3D 光追/微调/提深度图锁死 L4，--timeout 0 防空烧、finally 销毁主机防丢片）/ @superfang119 118 篇实作总索引（6 大卡点 + 7 栏目，pi-H3 站队、武侠 LoRA 动量 +46%、三手怪根治、死黑 19.99%/过饱和 42.44%）/ @superfang119 H3 原生多硬切重拍 2.5K MV（36 镜压 17 段，16 段一遍过，切点误差 -3ms，MotionContext 22 帧补偿公式，4 大坑：PromptRelay 不认 H3、续写吃 22 帧、M17 大角度转身翻车、字幕退化；浏览器版 4 坑说法与原文不符已按原文重写）/ @GaoShanZkk 15 仓 Claude 动画工具链选型地图（分镜→动画→风格→画质→剪辑发布，15 仓合计 910008★，星数与 LICENSE 均经 API 实测）/ @tangxc9ke 播客切片代剪服务（8 工具链路，7 客户每月 $4,200，收入未经证实、作者原文已注明）/ @dapeng667 6 个 AI 短剧自动化项目选型地图（Pixelle-Video 30595★ Apache-2.0 与 ViMax 13059★ MIT 为新带入，其余 4 个库内已有；waoowaoo 帖内链接 saturndec 与 waooAI 同仓同星）/ @JM866866 Google Flow 省三倍积分（Nano Banana 定三视图 + Omni Flash 1.2 360p 每秒 1 点、8 秒 8 分，工具内免费放大 1080p，出图改 x1，50 日额度当晚清零；Fast/Omni 1.1 将于 12 月 5 日下线）；GitHub 新增 3 个项目（X 帖带入：Vincentwei1021/video-shotcraft 23368★ Apache-2.0（124 配方卡/150 可预览镜头、固定种子确定性、ClipCard 双轨混剪、5 条质检铁律、Motion Workbench + 剪映草稿导出、3 个边界）、lixiaoxiao9888-create/manju-laoli-skill 3374★ MIT（1 总控 + 10 子技能，入口 short-drama-director，Seedance 2.5/2.0，作者自声明没跑过）、Emily2040/seedance-2.0 8342★ MIT（28 个 Skill，7 大功能：分镜/运镜/人物表演/视觉设计/声音设计/长视频/废片诊断，Codex/Claude Code 指令安装、即梦出片））；gflow-cli 条目增补 MCP 批量用法与生态接力复盘（4 天 452→1000+ 星、17 衍生项目）；老条目 star 刷新 6 个（gflow-cli 1171→1182、huobao-drama 18079→18088、Jellyfish 7437→7443、Toonflow 21900→23180、waoowaoo 14865→15015、HyperFrames 84757→92234；MoneyPrinterTurbo 原 ddean2009 地址已 404，迁移至 harry0703/MoneyPrinterTurbo，146318★ MIT）；8 条午档线索全部核查：4 条命中/已收（@JoeBuildsAI 09:01、@KOF97AI 09:08、@27huff 09:09、@superfang119 HyperFlow H3 在 118 篇索引内），4 条窗口外未收（@JM866866 Colab 长帖 11-28 18:48、@KobinFlow 五档帖 11-28 18:18、@27huff Toonflow 约 11-28 傍晚、@xaiwind 推广帖 08:01）；23 帖正文与时间戳均经 fxtwitter API 逐条直读核验（Hugh96Mh video-shotcraft Article 全文已读、superfang119 118 篇索引正文前 111 行已读、superfang119 多硬切 Article 全文已读、KobinFlow 五档帖经引用链核对为 11-28 18:18 窗口外；浏览器报告多处偏差已按 API 原文纠正：Hugh96Mh 5 条质检铁律以 API 原文 5 条硬指标为准、superfang119 多硬切 4 大坑以 API 原文为准、公式跟帖"多硬切时间轴公式"未在帖内出现不采用、RachidSettas 7 大功能以 API 原文分镜/运镜/人物表演/视觉设计/声音设计/长视频/废片诊断为准、ddny09 Remotion 原文无"发布到各大平台"说法、KOF97AI Antigravity 4 步全文在帖内非外链长文）；去重：@KOF97AI MoneyPrinterTurbo 与库内 7 套选型地图条目同仓重合不重复计，仅更新仓库迁移与星数；@lixf888 gflow-cli 接 Antigravity 并入 @KOF97AI Antigravity 条目不重复计；@liangzhu_AI gflow-cli 用法与 @0xlangeai gflow-cli 爆发复盘并入 gflow-cli 项目条目不重复计；@27huff 8 位实战者信号源列表无方法未收、记信号；@ddny09 Remotion 产品演示玩法与库内已有 Remotion 条目重叠未收；@medfac_opc 自推自家产品 ohmymv.com 无方法未收；@JM866866 图文起号十步为夸克网盘资源分享帖、十步小标题只在图中未核验，按网盘包不收先例未收；未查完如实注明：关键词 Latest 流每组只翻首屏、未逐条翻查各作者全部回复与评论区推荐，视频类帖子视频内口播未转录（@JoeBuildsAI 1 分 15 秒、@KOF97AI MoneyPrinterTurbo 21 秒、@GaoShanZkk 35 秒），@KobinFlow 标准脚本模板图与 @JM866866 课程目录截图文字未逐字转录，15:09 之后新帖不在本次范围；指针未推进（21:00 档负责）；本轮第 10 天，非汇报日（第 9+10 天两日汇报待第 10 天晚档形成）
- 2026-11-29：早档搜集（优先队列第 10 天，第四轮）——X 新增 25 条管线实战帖提炼入库：@ccb117117 个人创作者 AI 视频流水线（选题雷达→爆款拆解→AI 写文案/出画面/配音剪辑→人工审核→四平台发布，蓝鲸工具 brucetools.com 免费）/ @vanchYe EasyColab Canvas V8 自主短剧流水线（Colab G4 96GB、11 CU/小时，模型链 TriPrism-TurboFusion 33B→Sulphur-3→MiniMax-H3→Qwen3-TTS/Drama-3→WeMM→ReCaVSR 4K，三道质量门，3 部实测成片 Clockmaker Noir 53.70 秒 9.8 分 11 CU / Cyber IP Reversal 73.10 秒 12 CU / Funeral Tea V8 85.20 秒 25 CU，7 条教训，SwiftUI 无限画布 26,161 行、30 预设、67/67 单元测试）/ @changyong007 生成视频 vs 制作视频（AI 写代码→渲染器→逐帧→MP4，Blender 精细产品广告/3D/VFX、Remotion 动态 PPT/科普/课件，跨境电商批量四优势）/ @Rk1ngggg 代码渲染批量生产法（5 层架构内容结构→视觉模板→渲染执行→合成分发→验收回滚，评审与执行分离，"能结构化的交给代码，不能结构化的交给模型"）/ @CryY666666 Claude 写代码做视频 5 套技术栈选型（Manim 数学动画/科普、Motion Canvas 动态信息图/技术教程、Remotion React 组件化/批量、Three.js 3D/粒子/沉浸式、Blender+Python 三维建模/电影级光影/产品宣传片）/ @CryY666666 Claude + Manim 科普号 6 步（文案→动画分镜→Manim 代码→本地渲染→配音字幕→FFmpeg 合成，经济学/物理/计算机原理/数学公式）/ @CryY666666 Remotion JSON 模板批量渲染（标题/文案/图片/字幕/BGM 全参数化，财经/历史/读书/产品介绍日更）/ @leaf_sanren Google Colab 保姆级（Pro 200 CU/月≈L4 86 小时，4 次实测共 22 CU：360p 超分 0.52 CU、720p 0.12 CU、人脸"小丑妆"坑、Blender+Gemini Omni 航拍 2.7 CU、ComfyUI+H3 15 秒 2.24 CU、关键帧桥接 1.52 CU 胜逐帧 2.88 CU，LoRA 约 5–6 CU、批量 Whisper 100 小时约 11–12 CU、G4 321B 私人接口 102 tok/s，抢卡攻略 30 秒轮询/错峰/闲置回收/12 小时会话上限）/ @xaiwind Google 视频大全（5 路线 Gemini App/Flow/Neon/Antigravity/Colab，订阅 Plus $4.99/Pro $19.99/Ultra $99.99+，Omni API 360p $0.023/秒、720p $0.07/秒、1080p $0.104/秒、4K $0.209/秒，Flow 存档点打法，Colab 官方笔记本 + Secrets，12 个坑含 12 月 5 日模型下线与订阅≠API 免费）/ @JM866866 Google Flow 攻略（积分表 + 存档点流水线：1000 积分=125 条 8 秒草稿 vs 41 条直出 720p，[0-3 秒][3-6 秒][6-10 秒]分段 + Camera，360p+Colab 超分组合，gflow-cli 实测 Windows 11 最快 1 分钟/108 积分/6 条 720p）/ @JustLikeBit Antigravity + Flow 硬搓 10 分钟长视频（8–10 章节拆分 + 尾帧接首帧批量关键帧 + 分批喂 Flow + .srt 时间戳卡死 + FFmpeg 一键无损拼接，坏一镜只返工 8 秒）/ @octopusaia 15 仓拼 3D 短片流水线（FLUX→TripoSG+Hunyuan3D 2.1→UniRig+MoMask+4D-Humans+SMPL-X+Audio2Face-3D→Blender MCP→MMAudio→调色+RIFE+Real-ESRGAN+Auto-Editor，30 秒，作者自声明未端到端实测）/ @hodu382759 Muse 自动剪片流水线（faster-whisper CPU INT8 + FFmpeg 字幕→高光切片→30–60 秒 9:16 + 中文字幕→标题/封面/文案→打包，作者自声明 Muse 联动尚需实测）/ @MoyuAI 21 仓 Motion Studio（转述 @grok 11-20 清单，每段一个主力：Remotion/Anime.js/Three.js/Tone.js/faster-whisper/FFmpeg，Remotion 商用授权提醒）/ @YULAN4569218142 10 个 Video Skills 选型（video-use、talking-head-editor、video-editing-pipeline、ffmpeg-usage、caption-clip、claude-shorts、video-wrapper、remotion-video、product-launch-video、claude-code-video-toolkit，链路素材→粗剪→字幕→包装→切片→发布→复盘）/ @MoyuAI 7 件套内容工作室（转述 @Alexvx_nft 11-16 原帖：MiniMax-H3-Image、cinematic-skill、tiny-voca、PeakCut、Phone Use、STE80 Humanizer、Hikaku，附 30 个假 Gemini-Config-Checker 仓库预警、每仓约 473 星 0 fork）/ @loyu266934 + @AKhomssi Muse 拍电影三件套（muse-video-prompt-skill 6 段式提示词≤10 秒/尾帧接续/音频口型人工终审 + muse-animated-short-film 8 步/《The Last Lantern》+ muse-video-skill 6 角色/38 案例）/ @xaiwind 火柴人视频导演 A/B 模式（A 模型引擎走 Flow，B 代码引擎本地渲染不烧积分、人物更稳、适合长讲解；Codex/Claude/DeepSeek 写提示词→Flow→剪映拼接，360p 先试）/ @iqtauhid n8n 产品视频自动化（表单传图 + 名称→Drive 文件夹→自动去背景→Kling 图生视频→写回产品表→邮件通知，工作流文件需评论区发 PRODUCT 并关注才给）/ @mertnoodle 无真人动画号 5 件套（Claude 脚本→ElevenLabs 配音→ChatGPT 画面→Kling 动画→CapCut 剪辑，先跑通 30 秒再放大）/ @KOF97AI AI 虚拟宠物号自动化（Claude 锁死人设→趣味对话脚本→互动配音 + 数字宠物→分发，垂直小众胜过泛流量）/ @KOF97AI Mac 本地高保真 TTS 配置（fp16 + 40 步 CFM + emo_alpha 0.25–0.30 + afftdn，IndexTTS-2-fp16 + mlx-indextts + SoulX-Podcast，10 仓一句话选型 Qwen3-TTS/CosyVoice/Kokoro/Chatterbox/IndexTTS/Dia/Fish Speech/F5-TTS/GPT-SoVITS/ChatTTS 非商用提醒）/ @Aaron_Lallaa 成本与合规长文（Dreamina Ultra 年付 $2,999.50、Seedance 2.5 30 天窗口 11 月 17–30 日、Gemini Ultra Colab 1000/2000 月、Flow 免费 50/天，每 8 秒 1080p API 价 Veo 3.1 Lite $0.64 至 Seedance 2.5 $4.55，租卡 4090 $0.34/小时、5090 $0.69/小时，许可证 Wan 3.0 不开源/LTX-2.5 千万美元以下免费商用/MiniMax H3 排除美欧英韩、YouTube 2025 年 7 月"非真实内容"与 2026 年 7 月变现收紧、今年 1 月 16 个 AI 频道约 3500 万订阅归零 11 封 5 清空）/ @modimorph RTX 4090 跑 FastH3 Omni（432p 渲染 163–167 秒 + SPAN x2 超分 9 秒≈3 分钟出 30 秒 1080p，块稀疏注意力留 10%：10 秒 136 秒 vs 463 秒 3.4 倍、字错率 13.6%→4.5%、脸部锐度降 19%，720p 路线 12.7 分钟实测，原生 1080p 预估 55–60 分钟且 24GB 装不下，30 秒提示词纪律 6 行每秒 3 词 + 8 步 Euler + guidance 1.0 + 身份 LoRA 0.8，45–60 秒单镜头编造台词，5×13 秒拼接 447 秒字错率 6% 但接缝可见，两阶段质检 CPU 约 3.5 分钟/30 秒，LoRA 七轮第 4 轮动分最大、Seed-VC 换声 0.717→0.760）/ @superfang119 pi-H3 实测基准（RTX PRO 6000 96GB、1344×768、124 帧带音频：2 步 + DWD 热启动 23.53 秒、4 步 41.80 秒，DWD 只省 3.61 秒、提速靠 pi-Flow V2 砍步数，峰值皆约 43GB，2 步音频 -31.0 dB vs 4 步 -18.9 dB，按显存选 FreeVideo/pi-H3 INT8/pi-H3 2–4 步/分层接力，HyperFlow 与 FreeVideo 为社区基准非同卡实测）；GitHub 新增 11 个项目（X 帖带入 7 个：kaomei/stickman-video-director 8916★ MIT、google-gemini/gemini-api-cli 4358★ Apache-2.0（官方实验性 CLI，给 Codex/Claude Code/Antigravity 等 agent 接 Gemini API）、ffroliva/gflow-cli 1171★ MIT（MCP + CLI 批量跑 Flow）、Lakonik/ComfyUI-piFlow 515★ Apache-2.0（pi-H3 节点，权重在 HuggingFace）、LuoJiangYong/muse-video-skill 219★ MIT（6 角色虚拟摄制组 + 38 案例）、sonlovinbot-team/muse-animated-short-film 193★ MIT（8 步动画短片流程）、pixelaigc/ComfyUI-MiniMax-H3-pi-H3-Workflow 89★ 暂无 LICENSE（FL2VA 首尾帧 + 2/4 步适配器，Windows + RTX 3060 12GB 实测）；补充关键词 `ai video factory` 命中 4 个：ersinkoc/AI-Video-Factory 762★ MIT（Claude agents 写脚本排分镜 + Remotion 渲染，64 风格包 + 4 视觉模式 + Studio 审批）、gongnyang/reelforge 149★ Apache-2.0（韩文为主，一行简报→电影感动态图形，v7 画廊优先环 + 方向 lint 门禁 + 1fps 全量质检）、summitsingh/ai-video-factory 28★ MIT（20–30 分钟纪录片长视频，引用逐条验 HTTP 200、本地 TTS、卡拉 OK 字幕、质检门禁，刚过收录线先验证再量产）、dineshbarri/AI-Video-Factory-Veo3-Automation-Pipeline 26★ MIT（n8n + Veo 3 出片 + Gemini 写标题标签 + Drive/Sheets/YouTube/Gmail 全自动，刚过收录线先验证再量产）；文档关键词 `ai video pipeline`/`video generation workflow` 0 新；`video pipeline skill` 全 ≤4★ 不收）；老条目 star 刷新 8 个（huobao-drama 17526→18079、autoclip 10518→18151、Jellyfish 7190→7437、automate-faceless-content 3300→3359、AI-Faceless-Video-Generator 540→553、autovio 37→40、OpenMontage 80726→84086、NickQi688 60★ 不变仅更新日期 2026-10-25→2026-11-29；blcaptain-lingjian-video 256★ 与 coleam00 22★ 未变；autoclip 两周 +7633 星、反超 huobao-drama 成库内第一；更新时间按北京时间）；29 帖正文与时间戳均经 fxtwitter API 逐条直读核验（三篇长文 leaf_sanren 371 行、xaiwind 348 行、modimorph 434 行全文已读，JM866866 191 行已读 0–157 行；vanchYe 两篇 Article 经 fxtwitter 只返回开头部分，成片数据与 7 条教训来自浏览器全文阅读，已在条内注明；JM866866 尾部隐藏 Pro 福利与结尾段仅浏览器读取，已在条内注明；浏览器报告偏差已按 API 原文纠正：@Aaron_Lallaa"1 月 16 日"实为 16 个 AI 频道、@CryY666666 三帖评论区"渲染是瓶颈"等说法未在原文出现不采用、@KOF97AI 两帖评论区说法未核验不采用、gemini-api-cli 帖称 2600★ 实测 4358★、stickman 帖称"8800 多 Star"实测 8916★、leaf_sanren G4 私人接口模型名未在文章正文出现不采用、@loyu266934 父帖未单独核验）；去重：OpenMontage 三帖（@MuRong97358、@charlieonai×2、@tantanyuli 1.33 美元案例）与库内已有条目同仓重合不重复计；@dapeng667 Jellyfish 与 @koffuxu HyperFrames 同仓重合不重复计；masonmosen/muse-video-prompt-skill 已在提示词优化库收录，跨库不重复计；@PixelAigc pi-H3 回复（虚拟内存调大、30 秒对话到结尾容易乱）并入 pixelaigc 条目常见坑与 superfang119 条目，不重复计；剔除：@the15frame Seedance Mini 价目与 @zycbat888 MiniMax 配音价目过薄、@HeyThani 11-26 价差套利无管线方法、@Superxppxpp 前十清单项目名只在图中正文未核验、@he1zkurayz 短剧行业观点无方法、@FootballAnt247 11-29 08:39 提示词技巧属提示词优化类目记信号；两条引用链子帖（@leaf_sanren 11-27 gflow-cli 帖、11-25 广告单帖）ID 未核验不计；12 组关键词×Latest + 作者时间线组合搜索抽查（from: + OR + since:2026-11-16 首屏），登录态正常、全程只读无互动、未遇真人验证；未查完如实注明："AI 视频 流水线"关键词流只回溯约 15 小时（至 11-28 上午），11-17–11-27 该流帖子未全扫，其余 10 组关键词只翻首屏，作者抽查为 from: 搜索组合、未逐一翻时间线，09:00 之后新帖不在本次范围；09:00 之后 3 帖留给午档（@JoeBuildsAI 09:01 Claude 剪视频、@KOF97AI 09:08 Antigravity 四步 + gflow-cli、@27huff 09:09 AI 视频 GitHub 仓库指南），另 5 条午档线索（@JM866866 Colab 长帖、@KobinFlow Google AI 五档任务分流、@27huff Toonflow 帖、@superfang119 HyperFlow H3 文章、@xaiwind 约 7 小时前推广帖）；指针未推进（21:00 档负责）；本轮第 10 天，第四轮
- 2026-11-16：晚档搜集（优先队列第 10 天，第三轮）——X 新增 10 条管线实战帖提炼入库：@chsengni muse 登录 hark 自动二创短剧推广（素材回传死结→muse 取素材→hark 剪闪白空镜→自动发平台，实测仅 2 个号、YouTube 审核老不过、昨天拉新 1 人收益 $0）/ @Mikocrypto11 Fable 5.2 动画视频 20 开源工具与 Skills 清单（4 组：Motion Design Skills 6 个 + 3D 场景与视觉特效 6 个 + 动画编排与视频生成 4 个 + 音效字幕导出 4 个，起步组合 Remotion Skills + Remotion + GSAP + Manim + FFmpeg，流水线：创意→场景→动画→音效→字幕对齐→渲染导出）/ @369Serena 个人视频工作流七步法（Serena Script 写稿 + Serena Review 双 Agent 审稿 + design.md 设计规范 + 豆包 TTS 速度 5 + Claude 调 ChatGPT 网页版出人物图 + Serena AI Video 分镜人工检查后本地脚本渲染提速一半 + 半预览检查后统一出 2K，最大瓶颈仍是稿子）/ @fhwofjow51260 连镜无限画布工作台（小说/剧本→大纲分集→角色场景道具→按分镜生成视频，节点直连传参考，内置营销工作室批量做带货短视频，zaylora/video-canvas 138★ MIT）/ @KOF97AI 免费版 Gemini 批量起号流（8 个结构化提示词分步推进、一次 30 条无人出镜分镜脚本，先爬对标赛道完播痛点、15–30 秒锁死单句字数、台词导剪映或 Edge-TTS 批量合成 + 免费 Pexels 素材出片）/ @KOF97AI ComfyUI 工作流归档三步法（记录依赖与素材身份 + 区分编辑与执行格式 + 干净环境重跑验证，存的是重做结果的能力）/ @wlzh 一个人搭一座 AI 内容工厂（转述 Helena 10 仓库：选题 Local Deep Research + ScrapeCreators→后厨 OpenCreator→声音画面 Kokoro + ACE-Step 1.5 + FLUX.2→成片切片 Short Video Factory + AI YouTube Shorts Generator + Podcastfy→分发 Social Media Agent，人工收口三件：选题自己定、终稿自己看、发布自己点，10 仓星数与 LICENSE 均经 GitHub API 实测）/ @FiniYang YouArt 桌面端 + Fable 5.2「教程视频」流程（4 段手机触控实机 + 锁死台词进、25 秒手游上手教程出，4 段配音 + 25% 游戏底音压低 + 暗金招式高亮字幕 + 进度条一次串好，自带复盘：178 字塞 25 秒、语速 1.64 倍偏紧）/ @superfang119 176 篇实作文章地图（12 栏目：幕后手记 13 / 知微学导演 25 / 前沿志 5 / 古诗词 18 / AI 视频制作剪辑与复刻 25 / 代码动画 20 / 图像设计与声音实验 10 / Codex Skill 与自动化实作 27 / 写作配图与内容生产 12 / X 运营推荐研究与创作者收款 11 / AI 副业与商业观察 6 / 学习与个人成长 4，6 个入门问题 + 三条阅读路线，栏目 05 含五工具流水线/309.5 秒长片逐镜验收/director 短剧复刻/自动切片复刻）/ @flxrnc Fable 5.2 Motion Playbook（40 部完成片拆 9 课：Effort 跑 High 不跑 Max/数字优先/弹簧阻尼比/Motion QA 量"动"/先写时间线定"完成"/规则少而精/Blender 脚本驱动/Agent 小组评审分离/Medium 迭代 High 出片，十分钟第一循环 6 步：选模型与 Effort→学契约→粘 starter prompt→GPU 逐帧渲染→两项检查→导出，Encore 案例 32 子帧/0.45 快门/RTX 4060 上 2,351 帧约 19 分钟，钢琴家 39.18 秒实测账：2,039 词提示词 + 24 次跟进 + 496 音符 + 172→284 bpm，乐谱就是时钟）；13 帖正文与时间戳均经 fxtwitter API 逐条直读核验（11-11 01:30／11-12 23:53／15:03／15:33／16:37／16:48／18:08／19:33／20:26／20:27／20:46／20:57／20:58 北京；superfang119 Article 12 栏目与 flxrnc Article 9 课 + 第一循环全文已读）；浏览器报告多处偏差已按 API 原文纠正（@369Serena 大纲/打磨初稿/20 条原则打磨师/Nano Banana + Veo 3.1 + HailuoMiniMax 分镜/剪映对位剪辑/MiniMax 配音 + 真人口播 + CapCut 口型同步/"改了 30 多遍"均未在原文出现，本条以 API 原文七步为准；@Mikocrypto11 声音类 ElevenLabs/Suno/Wav2Vec/Whisper 与图像类 flux/Midjourney/Recraft 及 p5.js/Motion 均未在原文出现，本条以 API 原文 20 项为准；@KOF97AI Gemini 帖"每段 1 钩子 1 画面 1 台词/先排选题表/可替换空白项换赛道"未在原文出现不采用；@KOF97AI 归档帖"只写用 Qwen-Image"举例与评论区 @YourPoseDIY 补充未在原文核验到不采用；@wlzh"六步流水线 Tavily→Outline Writer→Nano Banana→Video Publisher→Social Media Tracker/Orchestrator 等 5 个 Agent 角色/Markdown 统一规则/Google A2A 协作/人只做三件事/省钱原则"均未在 Article 原文出现，本条以 Article 原文结构为准；@flxrnc"烧掉 200+ 美元积分/每条 0.15–0.25 美元/VEO vs MiniMax 选型/10 个示例场景"未在 Article 原文内找到不采用，改为已核验的 6 个短循环示例；@FiniYang 同日 @vintcessun 转评补充未核验不采用；@KOF97AI Gemini 帖配图提示词未逐字核验）；去重：@linus11227 HyperFrames 直连用法（npx hyperframes init→Agent 改 index.html→npx hyperframes render，Node 22+、FFmpeg）与库内已有条目同仓重合，并入已有条目不重复计；@ruyi3699 短视频工厂（YILS-LIN/short-video-factory）与库内已有条目同仓重合不重复计；@WendyLabAI AI Canvas 评论区流程（分轨排镜→绑定参考→转 H3 结构化提示词→接 ComfyUI 工作流，改一镜不用整段重跑）与午档已收 AI-Canvas-tauri 条目同工具，并入已有条目不重复计；@wlzh 条内 Short Video Factory 已在库内有独立条目、Kokoro 仅在省钱链路提及，其余 8 仓为本条新带入；12 组关键词×Latest＋17 位作者时间线组合搜索抽查（from: + OR + since:2026-11-16 首屏），登录态正常、全程只读无互动、未遇真人验证；未查完如实注明：关键词组均只翻首屏、未做深度滚动，21:08 之后新帖不在本次范围，17 位作者时间线未逐一打开主页向下翻完；GitHub 侧本档不做（一天一次、早档已做 16 个）；指针推进→人物构建（优先队列第 11 天，第三轮）；本轮第 10 天，已形成第 9+10 天两日汇报（见 final message）
- 2026-11-16：午档搜集（优先队列第 10 天，第三轮）——X 新增 3 条管线实战帖提炼入库：@Chenfacai0 Infinite 开源本地 AI 短剧创作工具（无限画布 + 10 类节点工作流 + 默认 100 集批量规划 + 2D 导演台，LZ1226-OSS/infinite 19★ 暂无 LICENSE）/ @CY160909 AI Canvas Tauri 一个画布搞定 AI 短剧（分集画布 + 共享角色库 + 分镜接图片/视频生成节点 + 内置剪辑器 + 支持 ComfyUI 工作流 + 画布可让 Agent 操作，Tenney95/AI-Canvas-tauri 371★ 暂无 LICENSE）/ @sol0founder 最简剪辑自动化（Claude Code + ffmpeg 口头描述剪辑，Whisper 字幕、Remotion 动效，评论区回复）；3 帖正文与时间戳均经 fxtwitter API 逐条直读核验（14:13／14:16／14:45 北京）；去重：两仓均与库内已有条目不同仓（Infinite ≠ infinite-creation）；剔除：@TheEasySale1 90% 自动化断言无步骤、@FootballAnt247 6.24 美元复刻断言无方法、@tetumemo 二手转述 11-14 工具汇总、@ScarletKc 观感散文无方法、@Mike_Andreuzza Remotion 模板推广；14 组关键词×Latest + 18 位作者时间线抽查，登录态正常、全程只读无互动、未遇真人验证；未查完如实注明："视频 自动化"未加引号组噪声大只扫前两屏，09:00–13:00 时段可能有漏网；@KOF97AI、@FootballAnt247、@awe0_io 等高频回复账号只看首屏未逐条翻完今日全部回复；ComfyUI 组初载曾现 @zhaoyan_ai Seedream 4.5 + Wan2.2 工作流帖，状态 ID 打开不存在、按账号名打开显示账号不存在，无法二次核实未计入；覆盖截至约 15:06，之后新帖不在本次范围；指针未推进（21:00 档负责）；本轮第 10 天，非汇报日（第 9+10 天两日汇报待第 10 天晚档形成）
- 2026-11-16：早档搜集（优先队列第 10 天，第三轮）——X 新增 27 条管线实战帖提炼入库（25 个条目：@zdt0403 social-auto-upload 分发实测 / @somi_ai OCR 自检闭环 / @Manorgw 魔因漫创 + oowaoo（火宝短剧已在库内不重复）/ @KOF97AI H3 导演级工作流 / @snakeace 错误别传到下一层 + 独立 agent 盲审 / @l1483705 短剧流水线四层架构 / @PixelAigc 双语 MV 单人流水线 / @swordBluesy n8n 三道防线控成本 / @awe0_io 8 个视频 AI 选型 / @macdog 30 条灵修视频 README-first 博客 / @DylanGrabowski "cut that" 口播流水线 + 递归学习 / @HeLi8866 20 仓库动效工作室 / @Chenfacai0 14 个开源项目交 Opus 5.5 / @KOF97AI MiniMaxDirector 三轨道时间线 / @beebidao 5 件套 Muse 工具链 / @GeekCatX AI 美女七步复刻教程 / @vintcessun Freefield 清单驱动 / @AgentSparko LTX 许可证选型 / @xiaojiangtt 先管人物一致性再谈批量 / @GitTrend0x mileson 中文视频全流水线 / @daodao166888 极限生存 + 人类冷知识双案例 / @shengtang135754 Antigravity + Colab G4 预装 H3 / @Manorgw + @xoyif63862452 OpenMontage 12 条流水线 + 1.33 美元案例 / @don_tech1 ffmpeg-skill 42 工具本地剪辑 / @aigcgu Gemini Decisions API 分层判断）；GitHub 新增 16 个项目（X 帖带入 10 个：AIMixer/ComfyUI_MiniMaxH3_Director 2817★、imbutus/ComfyUI-MiniMaxDirector 131★、neuregex/freefield 1443★、kajisho5/ffmpeg-skill 5977★、MemeCalculate/moyin-creator 4855★、waooAI/waoowaoo 14865★、mileson/chaojifeng-video-content-creator 86★、dreammis/social-auto-upload 16568★、OpenMontageInc/OpenMontage 80726★、andyhuo520/vibe-knowledge 673★；补充关键词 `ai video agent` 命中 6 个：openfilm 7521★、baocut 1772★、video-db/Director 1587★、Pilipili-AutoVideo 210★、ai-video-agent 163★、showvi 127★；文档关键词 `ai video pipeline`/`video generation workflow` 0 新、`ai video automation` 补充 0 新）；老条目 star 刷新 24 个（hyperframes 68514→84757、hypit 27564→30013、Toonflow 18670→21900、huobao-drama 16962→17526、autoclip 9601→10518、Y2A-Auto 3936→5011、Jellyfish 6791→7190、huashu-motion 1194→2743、vibe-knowledge-film 484→1345（已迁移 HeyChengC）、awesome-claude-video-skills 772→2156、automate-faceless-content 3170→3300、short-video-factory 6031→6153、infinite-creation 189→347、ComfyUI-MiniMax-H3-Workflow 130→474、ComfyUI-H3-Motion-Context 1339→1370、aid-studio 1275→1434（已迁移 shijue-aid）、AI-Faceless-Video-Generator 521→540、shuohao-skills 4883→6685、autovio 34→37、hermes-video-toolchain 1→19、write-screenplay-skill 8→12、dark-infographic-video-skill 0→2、psych-kepu-video-skill 0→1、blcaptain-lingjian-video 254→256；NickQi688 60★ 不变仅更新日期）；27 帖正文与时间戳均经 fxtwitter API 逐条直读核验，浏览器报告多处偏差已按原文纠正（HeLi8866 与 awe0_io 两份清单原文与报告完全不符、snakeace 无 Seedance/Fable 句、DylanGrabowski 无切语气词/字幕说法、swordBluesy 主帖为三道防线而非成本表、PixelAigc 无 H3 参数与 90/10 拆分、GeekCatX 无 15 张免费图/5 秒 80 积分说法、macdog 博客无 30 条低于 3 美元/27 条一次过说法、Manorgw 第三项为 huobao-drama 而非 Sume Director Studio、KOF97AI 链接实为 huangserva/ComfyUI_MiniMaxH3_Director、beebidao 原文为 Muse 而非 Claude、xiaojiangtt 合规点为接已登录 Muse 而非调第三方 API、AgentSparko 父帖无时间戳修片说法、aigcgu 解法部分为同串后续自回复未逐条核验、zdt0403 文章无 50MB 约 40 秒/7-8 成功说法）；去重：@Manorgw huobao-drama 与 shuohao-skills、@justloveabit Hypit 均与库内已有条目同仓重合不重复计，仅刷新星数；@itsyhy 日更流水线 Article 已在病毒视频合集库收录，跨库不重复计；剔除：@MinamiAiStudio MCP 工作流（细节未公开、候补名单引流）、@KOF97AI CreatorHub（跨平台搬运工具、合规风险）、@itsyhy Grok Bot 流水线（文字无步骤）、@FootballAnt247 呼吸肩膀提示词（属提示词优化类目，记信号）；14 组关键词×Latest + 31 位作者时间线抽查，登录态正常、全程只读无互动、未遇真人验证；未查完如实注明：作者抽查用 from: 关键词搜索而非逐条翻时间线、未含关键词的帖子可能漏检，窗口最后 1 小时（11-16 08:00–09:00）靠补查覆盖、不能保证无遗漏，@superfang119 的 11-12 索引长文只看了摘要；指针未推进（21:00 档负责）；本轮第 10 天，非汇报日（第 9+10 天两日汇报待第 10 天晚档形成）
- 2026-11-03：晚档搜集（优先队列第 10 天，第二轮）——X 新增 8 条管线实战帖提炼入库：@Alinsees AI 视频小白指路（3 条变现路 × 3 条画面路线 × 6 层工具架构全局选型地图，云端 1080p 约 0.08–0.15 元/秒、2 分钟成片约 100–130 元，OPC 接单按分钟交付）/ @PixelAigc 最稳 H3 工作流（首尾帧/文生/图生视频 + Turbo LoRA，8G 4080 与 12G 3060 均可跑，pixelaigc/ComfyUI-MiniMax-H3-Workflow 130★ 暂无 LICENSE）/ @superfang119×2（Infinite Creation 小说一键转长视频本地 Agent 流水线：人物圣经 + 风格指南 + 场景站位表、35 个 Skill、66 种风格模板，SwotAtmk/infinite-creation 189★ MIT；知微学导演 12 长视频连续性：故事状态表 + Motion Context OFF/ON 对照选片、返工 138 帧、两窗均"局部接受保留偏差"，工具 NikoDemon80/ComfyUI-H3-Motion-Context 1339★ GPL-3.0）/ @jarvis11x Muse 工具实测（一句话拆 N 个 10 秒镜头、批量抽卡 + 自动选片拼长片，帖内无仓库链接只收方法）/ @evals_ag 一个 AI 导演 × 4 模型（任务书不写分镜、定妆照先行、8 段式骨架、Seedance 拒拍后换机补拍、对白分工）/ @TanLuAI ComfyUI 保姆级教程（节点/连线/工作流入门 + H3 官方模板 21 节点拆解、快速模式开关、缓存机制）/ @AGUI72678775 Google Flow + Veo 3.1 西安旅游 31.67 秒全流程（四幕 ×7.9 秒、强制静音演员、侧链闪避混音、字幕安全区）；10 帖正文与时间戳均经 fxtwitter API 逐条直读核验，浏览器报告三处偏差已按原文纠正（@superfang119 连续性课非"ON 更优"、实为两窗一 OFF 一 ON 且均保留偏差；@evals_ag 非"改写提示词绕过拒绝"、实为换 Kling 3.0 Pro 补拍；@TanLuAI 文章无"批量排队 10–20 条、配音字幕 BGM 导出 1080p"说法）；去重：@Manorgw huobao-drama 帖与库内已有条目同仓重合不重复计，仅刷新星数 16453→16962；@ganfanren_ai MoneyPrinterTurbo 帖与库内 7 套选型地图条目同仓重合不重复计（仓库当日核验 138001★ MIT）；10 组关键词×Latest + 10 位作者时间线抽查全部查完，登录态正常、全程只读无互动、未遇真人验证；指针推进→人物构建（优先队列第 11 天，第二轮）；本轮第 10 天，已形成第 9+10 天两日汇报（见 final message）

- 2026-11-03：午档搜集（优先队列第 10 天，第二轮）——X 新增 4 条管线实战帖提炼入库：@cug_denghy 小学语文讲解视频全流程（1 分 54 秒、15 镜绘本式图片视频：三源核课文、人物配置锁定、每句≤15 字、分镜导出脚本、免费配音缓存与静音裁剪、一条命令合成、三道人工关、A 轻量动 + 少量 B 关键镜头混合升级路线）/ @egguy7 小说改短剧工业化转译（国内外双模式、动作解耦原子节拍、四步去 AI 味，egguy886/write-screenplay-skill 8★ MIT）/ @XunDavid80270 散装素材拼片提示词（先问 5 问、只认实测时长、按秒配旁白、字幕与拼接命令成套出、抽帧验片只改不合格一步）/ @sunbaolong_2001 Pika H3 Flex 上 ComfyUI（4090 上 5 秒 29 秒 / 10 秒 61 秒、两阶段渐进采样、附 6 条在线工作流）；5 帖正文与时间戳均经 fxtwitter API 逐条直读核验，浏览器报告偏差已按原文纠正（@cug_denghy 文章工具链与浏览器报告不符、本条以文章原文为准，浏览器所称"每镜抽 3–4 次、双人对话"文章无此说法；@sunbaolong_2001 主帖 11:00→11:10、漏列第 6 条工作流）；去重：@Manorgw 的 shuohao-skills 前期流程帖与库内已有条目（eternityspring/shuohao-skills）同仓重合不重复计，仅刷新星数 4883→5928；剔除：@guanmo_ai Opus 导演 + Seedance 渲染 30 秒一镜到底（仅两段式分工结论 + 成片分镜描述、无可复用步骤）、@TaoTaoOps 与 @Aiwithpoonam 提示词串文中的制作系统条目（仅阶段清单、无工具与步骤）、@SwordXyj Remotion 代码驱动视频（非 AI 生成式管线、库内已有 Remotion 条目）；8 组关键词×Latest + 10 位作者时间线抽查，登录态正常、全程只读无互动、未遇真人验证；指针未推进（21:00 档负责）

- 2026-11-03：早档搜集（优先队列第 10 天，第二轮）——X 新增 12 条管线实战帖提炼入库：@XunDavid80270×3（4090 本地批量成本账：MiniMax H3 15 秒 8 分钱、同档 43–53 倍非 94 倍 / Flow 免费档 50 积分 7 步：先做对 6 张关键帧、2 天额度出 1 条 50 秒短片 / Higgsfield 包周卡：129 美元 Ultra、7 天跑满 14 条 20 秒才回本）/ @PixelAigc×2（muse 一键 300 秒：提示词+旁白提取+3 封面+6 平台文案 / 超长流水线：拆段→锁人→逐段生成→全片质检→组装→整段配音）/ @Manorgw×3（AID Studio 短剧一站式平台 1275★ MIT / 短视频工厂桌面端批量 6031★ AGPL-3.0 / Hypit 参考视频驱动 Agent 管线 27564★，为 10-21 选型地图的增量）/ @superfang119 H3 提示词环节工具 LightX2V Ref2VA / @Rk1ngggg 两条路线选型（作者自声明非实测）/ @zdt0403 faster-whisper 字幕环节（hotwords 65→89、int8 线程坑）/ @guanmo_ai HDR 混合管线（Midjourney 定调→H3 动态→DaVinci HDR）；15 帖正文与时间戳均经 fxtwitter API 逐条直读核验，浏览器报告多处偏差已按原文纠正（4090 篇非 WAN2.6/6 秒、Flow 篇非 5 秒 8 积分 6 条、DDJCXX 8 技能清单与原文完全不符、短视频工厂 Qwen 工具链帖文未写、HDR 篇色彩参数原文无）；剔除：@Huahuazo 夸克网盘教程包（按网盘包不收先例）、@DDJCXX 8 技能盘点（与原文不符且多项已在库内/属代码动效类目）、@mago_studio_ai 开源长视频工作室（帖内无仓库链接、GitHub 搜索未定位、流程细节未核验，记信号）；GitHub 0 个（`ai video pipeline` 唯一 >20★ 为已入库 autovio；`video generation workflow` 的 ZeroLu/awesome-seedance 为提示词合集类目漂移、komojini 节点包非端到端管线、eudoramarlowe 单厂商 MCP 绑定，均不收）；老条目 star 刷新 2 个（autovio 33→34、coleam00 21→22）；6 组关键词×Latest + 10 位作者时间线抽查，登录态正常、全程只读无互动、未遇真人验证；指针未推进（21:00 档负责）

- 2026-10-21：晚档搜集（优先队列第 10 天）——X 新增 8 条管线实战帖提炼入库：@awe0_io Y2A-Auto 无人搬运流水线（YouTube 扒片→AI 翻译→B 站/AcFun 一键发布）/ @linda6248130564 17 岁少年 AI 矩阵（Claude 选题→ElevenLabs 配音→CapCut 成片→Python 定时发布）/ @zdt0403 Remotion 批量做视频实测长文（模板化+三道验收+7 步搭自动出片线）/ @SPCXBTC《AI 短剧交战手册》（成本/工具/团队/分账公式/风险一篇拆完）/ @Justin_lords 电商广告素材自动化管线（Gemini 拆解竞品→Seedance/Kling 生成→FFmpeg 自动拼接）/ @zhu185178×2（Codex Agent 全流程做视频 + Opus 5.5 vs Codex 效率对比差 3 倍）/ @Steel_web agent studio 架构自回复链（spec.md+assets/+render.py，edit 就是 git diff，午档线程的增量补充）；fqscfqj/Y2A-Auto 经 API 核验（3936★ · GPL-3.0 · 更新于 2026-10-20）；8 帖正文与时间戳经 fxtwitter API 逐条直读核验；15 个指定账号时间线全部抽查完毕，无遗漏；全程只读、未遇真人验证（@Steel_web 帖子页曾误触回复按钮，已立即关闭未发布）

- 2026-10-21：午档再补录（优先队列第 10 天）——第二份迟到报告（重派任务）送达，确认 14 命中，X 新增 4 条提炼入库：@ai_goge Claude+Cursor+Remotion 12 官方 Skill 全流程（10 分钟跑通/批量路线）/ @Decoded08 4 prompt 动态排印广告管线（brief.md single source of truth）/ @GoSailGlobal 16 个视频 skill 同题实测（只推 3 个，合集 772★）/ @S1MP23503787 本地 ComfyUI AI 模特图+视频全流程（RTX 5070 12GB，Qwen-Image 2.1+MiniMax H3）；@Steel_web 线程确认为 5 帖（已收录 3 帖核心无误）；@CrazyKaomei 火柴人风格 5 仍按宁缺毋滥未收；4 帖正文与时间戳经 fxtwitter API 逐条直读核验

- 2026-10-21：午档补录（优先队列第 10 天）——迟到的浏览器任务报告送达（15 组关键词×Latest+10 账号时间线全量执行），X 新增 8 条管线实战帖提炼入库：@yuanliuwei×4（暗黑数据科普 Skill 6 步流水线 / Vibe 知识大赏保姆级复刻教程 / Grok Bot 0 员工短视频工作室 7 条产线 / 心理科普 Skill 5 步流水线，均 MIT 开源）+ @justloveabit huashu-motion（一句话出 30 秒 4K 宣传片，"指着画面改"，1194★）+ @xiaohu AI 日报视频版 Demo（Claude Code 全流程+模板自动化）+ @lisenhai9999 YouTube Shorts 月入 $1200 四步管线 + @aisongman Claude Code 全自动 MV（2K 唇形同步，232 credits）；@CrazyKaomei 火柴人风格 5 为技能更新帖非管线方法论、按宁缺毋滥未收；8 帖正文与时间戳均经 fxtwitter API 直读核验，6 个仓库 star/更新时间经 API 核验

- 2026-10-21：午档搜集（优先队列第 10 天）——X 新增 2 条管线实战帖提炼入库（@Steel_web Claude Code 代码驱动动效管线：spec.md+render.py+ffmpeg，"edit 就是 git diff" / @drahcir_rahl Hermes 端到端视频工具链：OpenScreen 采集+HyperFrames 制作+无头后期装成一个 skill，仓库 rahlquist/hermes-video-toolchain 经 API 核验真实）；浏览器任务报告链路故障（任务执行完毕但报告未送达），2 条为任务执行中实际打开核验的帖子经 fxtwitter API 直读补全

- 2026-10-21：早档搜集（优先队列第 10 天）——X 新增 6 条管线实战帖提炼入库（@techniqco n8n 企业级 Shorts 管线 / @Chenfacai0 Toonflow 短剧流水线 / @xoyif63862452 7 套 Skills 选型地图 / @qinghaiwu9527 WorkBuddy 漫剧智能体团队 / @justloveabit HyperFrames 实操 / @zhu185178 Opus 5.5 广告分镜师）+ GitHub 新增 3 个项目（AutoVio / Video Generation Workflow Skill / Remotion Idea to Video），6 个老条目 star 与更新时间刷新

- 2026-10-12：6 个项目条目按铁律升级（表格→小节：补核心用法 / 常见坑 / 适用场景 / 来源，Star 数与更新时间重验）
- 2026-10-11：首版，6 个项目，持续收录中
