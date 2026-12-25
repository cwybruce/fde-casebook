# FDE Casebook｜FDE 实战案例库

**给要入行 FDE（Forward Deployed Engineer，前线部署工程师）的人：一座持续更新的真实案例拆解库。**

FDE 是 2025 年以来科技行业增长最快的岗位之一：OpenAI、Anthropic、Palantir 和国内大厂都在抢人，年包百万的新闻满天飞。但一个绕不开的问题是——**网上几乎找不到"一个 FDE 项目从头到尾是怎么走完的、每一步卡在哪"的真实拆解**。概念科普很多，现场实录很少。

这个仓库就补这一块：持续搜集真实的 FDE / 企业 AI 落地案例（官方工程博客、一手从业者自述、可信媒体深访），按统一的全流程 7 环节拆开，加上点评，给想入行、正在入行、或想理解企业 AI 落地的人当指南用。

> v0.1（2026-10-24）：首批 4 个案例上线，持续更新中。案例每天在搜集，宁缺毋滥——没有真实过程细节的，不收。

## 怎么读这个库

每个案例都按同一把尺子拆——**全流程 7 环节**：

1. **选场景**：怎么发现痛点、怎么判断值不值得做、ROI 怎么算
2. **摸现场**：进驻调研、摸清老系统/数据/人，预期与现实差在哪
3. **定方案**：最小闭环/样板间怎么定，POC 边界与验收标准
4. **数据与集成**：脏数据、系统不开放、权限与合规、接口之痛
5. **开发交付**：Agent/RAG/工具链选型、评估（evals）怎么做、效果不达标怎么调
6. **上线采用**：培训、用户习惯、组织阻力、没人用怎么办
7. **迭代扩单**：效果怎么度量、怎么续费/扩到其他部门、踩过的坑与复盘

**拆解纪律**：每个环节只写来源里真实讲到的；来源没讲的，明确标注「来源未披露」，绝不脑补。数字一律注明口径（官方口径/作者自报/媒体观察），未独立核验的会写明。案例的可迁移启示写在每篇末尾的「对入行者的启示」，点评结论写在 verdict 里：学 / 不学，为什么。

## 案例索引（按形态分类呈现，全榜与评分见 [LEADERBOARD.md](LEADERBOARD.md)）

**项目型**
| 编号 | 标题 | 来源 | 行业 | 评分 |
|---|---|---|---|---|
| [FDE-002](cases/FDE-002-openai-deployment-gap.md) | OpenAI 的 FDE：删掉 90% 定制代码 | OpenAI 官方博客（FDE 负责人亲笔） | 半导体 / 电信 | 92 · S |
| [FDE-009](cases/FDE-009-cnzhihao-funds-report.md) | 一张资金报表的流程改造：9 天把每天“打仗”的手工赶表变成自动发 | 智昊 @cnzhihao，一手从业者自述 | 制造业（资金管理） | 81 · A |
| [FDE-011](cases/FDE-011-21jingji-manufacturing-quotation.md) | 五金制造企业报价从 2–5 天变 15 分钟：半年驻场，先问员工最烦什么 | 21世纪经济报道，驻场 FDE 本人口述 | 制造业（五金制造） | 73 · A |
| [FDE-006](cases/FDE-006-john-deere-ai-customer-success.md) | 约翰迪尔：用 AI 客户成功模型卖精准农业 | OpenAI 官方博客（客户方高管访谈） | 农业（精准农业 / 农机） | 76 · A |
| [FDE-013](cases/FDE-013-ai-xiaomu-kindergarten-ai.md) | AI + 幼儿园：三方痛点拆得清，落地证据却没跟上 | 黄小木 @ai_xiaomu，一手从业者自述 | 教育（幼儿教育） | 66 · B |
| [FDE-014](cases/FDE-014-quanlei-rd-ai-transformation.md) | 从个人提效到组织能力，500 人研发团队的 AI 转型战报 | 权记，一手从业者自述 | 金融（基金投研，研发团队） | 75 · A |
| [FDE-015](cases/FDE-015-northern-trust-microsoft-onboarding.md) | 北方信托 × 微软：开户智能体，数据准备 2.5 周压到 3 天 | 微软官方新闻稿 + 特写 | 金融（资产托管 / 资产服务） | 72 · A |
| [FDE-017](cases/FDE-017-luyufeng-embroidery-ai.md) | 芦宇峰：诸暨刺绣厂，Computer Use 走不通，改标注 + 后训练 | 芦宇峰，一手从业者自述（InfoQ） | 传统制造（刺绣） | 72 · A |
| [FDE-018](cases/FDE-018-luyufeng-customs-1039.md) | 芦宇峰：义乌 1039 报关，杂糊照片里跑 Agent 识别 | 芦宇峰，一手从业者自述（InfoQ） | 外贸报关 | 65 · B |
| [FDE-020](cases/FDE-020-miles-mazy-chip-testing-fde.md) | miles 转述：芯片封测厂，3 天驻场找到停机黑洞、私有化本地跑通 | @miles_mazy，二手转述（转述 95 后 FDE 同行项目） | 半导体制造（芯片封测） | 67 · B |
| [FDE-021](cases/FDE-021-miles-mazy-factory-data-cleanup.md) | 传统制造厂 FDE，差点被逼退钱：先按住老板的“业务大脑”，花大半个月理烂账 | @miles_mazy，一手从业者自述 | 传统制造 | 73 · A |
| [FDE-022](cases/FDE-022-zhang-dafei-ai-coo.md) | 张大飞 AI COO：制造业公司三个月把组织协调交给 AI | 公司内部人员一手自述（掘金） | 制造业 | 79 · A |
| [FDE-023](cases/FDE-023-rajesh-medampudi-zero-reuse.md) | 第一个驻场交付上线了，平台复用率却是 0% | Rajesh Medampudi，一手从业者自述 | 建筑 / 室内装修 | 64 · B |
| [FDE-024](cases/FDE-024-camunda-legacy-migration.md) | 复杂遗留流程迁移，设计与构建 1,100 多小时压到约 48 小时 | Camunda 官方博客，FDE 负责人自述 | 企业流程现代化 | 68 · B |
| [FDE-025](cases/FDE-025-carbon-arc-data-pipeline-factory.md) | 数据管道工厂，生成压到 2.5 小时，瓶颈转到人评审 | AWS 博客，Carbon Arc 合著自述 | 数据基础设施 | 75 · A |
| [FDE-026](cases/FDE-026-workbuddy-shenzhen-standards-institute.md) | WorkBuddy × 深圳市标准技术研究院：先发文、再验真，把专家判断装进系统 | 腾讯研究院王鹏，现场观察实录 | 标准/检测认证 | 79 · A |
| [FDE-027](cases/FDE-027-elevenlabs-motorway-voice-agent.md) | ElevenLabs × Motorway：语音客服 Hattie，小试点后不到五周上线 | ElevenLabs 官方客户案例 | 二手车电商 / 客户支持 | 62 · B |
| [FDE-028](cases/FDE-028-tecace-claude-adoption-one-month.md) | TecAce：驻场一个月，让全员在原系统上用起 Claude | TecAce FDE 团队驻场实录 | 消费品电商 / 运营 | 70 · A |
| [FDE-029](cases/FDE-029-wps365-resident-coach.md) | WPS 365「驻场家教」：通威六千题、树可蒸馏采购专家、合肥良率秒级报告 | 字母榜媒体报道 | 能源 / 电商家居 / 半导体 | 63 · B |
| [FDE-030](cases/FDE-030-ivan-kyuchukov-health-tech-ai-enablement.md) | 受监管健康科技 SaaS 的 AI enablement 全程复盘 | Ivan Kyuchukov，一手从业者自述 | 健康科技 SaaS | 84 · A |
| [FDE-031](cases/FDE-031-ghazi-khan-ask-tv-ai-analyst.md) | B2B 赢单/丢单分析平台 AI 助手，demo 级原型六个月推上生产 | Ghazi Khan，一手从业者自述 | B2B 销售分析 SaaS | 75 · A |

**推广型**
| 编号 | 标题 | 来源 | 行业 | 评分 |
|---|---|---|---|---|
| [FDE-007](cases/FDE-007-bbva-chatgpt-enterprise-rollout.md) | BBVA：3300 到 120000，高度监管银行的 ChatGPT 推广 | OpenAI 官方博客（合作扩展公告） | 银行（金融服务） | 69 · B |

**方法型**
| 编号 | 标题 | 来源 | 行业 | 评分 |
|---|---|---|---|---|
| [FDE-008](cases/FDE-008-morgan-stanley-eval-first.md) | 摩根士丹利：先建考题，再谈上线 | OpenAI 官方博客（客户案例） | 银行 / 金融服务（财富管理） | 77 · A |
| [FDE-010](cases/FDE-010-miles-mazy-data-cleaning.md) | 美妆企业数据清洗：海量多模态数据，怎么洗成一套可信数据 | @miles_mazy，一手从业者自述 | 美妆（舆情 / 竞品 / 营销复盘） | 71 · A |
| [FDE-012](cases/FDE-012-miles-mazy-trusted-query.md) | 可信取数：四次踩坑之后，才敢让 AI 每天查数 | @miles_mazy，一手从业者自述 | 美妆（舆情 / 口碑查询） | 74 · A |

**框架型**
| 编号 | 标题 | 来源 | 行业 | 评分 |
|---|---|---|---|---|
| [FDE-005](cases/FDE-005-bylixing-agent-into-enterprise.md) | 众人拾柴火焰高：实体企业上 Agent，用一流模型，选二流方案 | 张立行 @bylixing，一手甲方自述 | 电商（跨境电商） | 86 · S |
| [FDE-016](cases/FDE-016-pragmatic-engineer-fde-deepdive.md) | Pragmatic Engineer：FDE 到底是什么，为什么 2026 年还在抢人 | Gergely Orosz，The Pragmatic Engineer | 通用 | 81 · A |
| [FDE-001](cases/FDE-001-liangzhu-fde-framework.md) | 为什么企业买了 AI 却用不起来：FDE 定义与三层漏斗 | 良竹 @liangzhu_AI，一手从业者自述 | 通用 | 68 · B |

**观察型**
| 编号 | 标题 | 来源 | 行业 | 评分 |
|---|---|---|---|---|
| [FDE-003](cases/FDE-003-miles-mazy-geely-training.md) | 站在吉利近 500 人面前讲 FDE：企业培训现场 | @miles_mazy，一手从业者自述 | 汽车 | 58 · B |

**拼图型**
| 编号 | 标题 | 来源 | 行业 | 评分 |
|---|---|---|---|---|
| [FDE-004](cases/FDE-004-china-entrepreneur-fde-truth.md) | 一天一万元疯抢 FDE，落地的残酷真相 | 《中国企业家》媒体深度报道 | 跨行业 | 78 · A |
| [FDE-019](cases/FDE-019-jiemian-fde-in-china.md) | FDE在中国：很热、很早、很乱——5 位一线 FDE 的口述拼图 | 界面新闻·镜相工作室，媒体深度报道 | 跨行业 | 74 · A |

## 榜单与入选标准

- **网页版榜单（推荐）**：https://cwybruce.github.io/fde-casebook/ —— 国内/海外双榜 + 每案五维分数与评价 + 「阅读原文」直达按钮

- [FDE 榜单（LEADERBOARD.md）](LEADERBOARD.md)：不排热度，排含金量——案例精选主榜 + 分类全榜 + 人物榜（值得长期盯的一手来源）
- [入选标准（STANDARDS.md）](STANDARDS.md)：硬门槛一票否决 + 100 分五维评分 + 三维分类，全部公开
- [证书栏目（CERTIFICATIONS.md）](CERTIFICATIONS.md)：FDE 专项证书的分辨工具——先讲清"没有一张证书被雇主普遍认可"，再按五条维度逐张拆（首批：腾讯云 FDE、ADaSci、IIT Roorkee）

## 入行指南（跨案例提炼）

- [全流程 7 环节能力地图](guide/7-stage-map.md)：每个环节要解决什么问题、真实项目里最常见的困难、入行者该练什么（随案例增多持续更新）

## 适合谁

- 想入行 FDE / AI 应用开发 / 企业 AI 交付，正在准备面试、想知道"这行到底在干什么"的人
- 已经在做 to B 交付、想看看别人踩过哪些坑的人
- 对企业 AI 落地感兴趣的产品、销售、创业者

## 维护与来源说明

- 维护者：Bruce Cao（X：[@sycbruce](https://x.com/sycbruce)），AI 应用工程师，长期实践并跟踪企业 AI 落地。
- 本仓库所有案例卡均为**对公开来源的学习拆解与点评**：事实与引文归原作者所有，引文均为短引并注明出处与直链；归纳、点评与「对入行者的启示」为维护者原创。数字口径以原文为准。
- 发现错漏、或你是原作者认为引用不当，欢迎开 Issue，指正会第一时间处理。
- 如果这个库对你有帮助，欢迎 Star，让更多想入行的人找得到它。

## License

本仓库的拆解、点评等原创内容以 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 发布；所引用来源内容的版权归原作者/原发布方所有。
