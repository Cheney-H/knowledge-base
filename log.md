# 知识库记账日志（Log）

> 倒序记录每次 Ingest / Distill / Lint 事件。最新在最上。
> 格式：`- YYYY-MM-DD [动作] 范围 — 摘要（由谁/哪个 Agent）`

## 事件

- 2026-12-01 [Ingest] projects/jingmate — 新增 评测集-战略竞争分析报告.md（v1 草稿）：战略分析师视角，估值、投资回报这类金融视角算跑题；评分卡 5 维 × 20 分（对比结构 / 差距量化 / 归因 / 趋势与拐点 / 行动指向），另有数错、口径混用、无来源、编造、视角跑题等扣分项；24 题分 6 类，只用竞Mate 已接入的数据源（Xsignal / QM / GenAI / SensorTower / Similarweb / 画像 / 留存 / 大盘）；F 类专考设备口径（Xsignal device=0 为 Android+iOS，GenAI device=0 为 PC）、拒答营收估值、数据缺失和批量导出；overview 加链接（Ducc）

- 2026-10-10 [Distill] knowledge/ + projects/jingguan — 技术团队承接战略讨论沉淀：新增复利页《方法-技术团队杠杆承接上级OKR》(method, source=jingguan)——技术团队挂战略下别任务承接、做杠杆承接+价值链上移(把技术折算成上级货币/KR主语换货币/摆翻译表对齐考核)，2027 落地为三座桥(洞见引擎/数据底座/投资弹药)+提效；回写 jingguan/lessons L5，链到《lesson-基础设施型团队的战功困境》《方法-跑通到押注的三道闸》，更新 INDEX（Ducc）

- 2026-10-10 [Distill] knowledge/ + projects/jingguan — 抓取中台方向讨论沉淀：新增复利页《lesson-基础设施型团队的战功困境》(lesson, source=jingguan)——基础设施/协作方团队稳但随上游大盘(百度APP)衰落、果实被下游摘、战功难归属，解法=守成榨成本当养人田+出彩押命脉自主线(竞观/竞Mate)+三线不必都出彩；回写 jingguan/lessons L4，链到《方法-跑通到押注的三道闸》《参考-2027AI发展趋势预判》，更新 INDEX（Ducc）

- 2026-10-10 [Distill] knowledge/ + projects/jingguan — 竞观组 2027 数据供应线讨论沉淀：新建 projects/jingguan（竞观组 2026Q4+2027 规划总档，路 B，竞Mate 细节挂 [[jingmate]]），新增复利页《方法-跑通到押注的三道闸》(method, source=jingguan)——跑通≠押注，过可规模化(PoC≠引擎)/命脉自主/战功归属三闸，过不了降 gated 实验、不立北极星；回写 jingguan/lessons（数据线降副线=退出拼量+放弃自研CoT+Benchmark不AllIn / 技术做成≠战功先对齐褚高斯战功口径 / 三道闸+止损），链到《参考-2027AI发展趋势预判》《方法-Benchmark后验难度验收》《方法-AI产品对标追赶的评测驱动》，更新 INDEX（Ducc）

- 2026-10-10 [Distill] knowledge/ + projects/jingmate — 竞Mate 2027 规划讨论沉淀：新建跨 repo 项目档案 projects/jingmate（overview+lessons，路 B），新增复利页《方法-AI产品对标追赶的评测驱动》(method, source=jingmate)——AI 产品不如标杆先归因 Harness/Eval 非模型、建"自己 vs 标杆"评测基准驱动 gen-verify loop 追赶、遗留系统别硬 AI 化(keep-alive+迁移 sunset)；链到《参考-2027AI发展趋势预判》，更新 INDEX，回写 jingmate/lessons（Ducc）

- 2026-10-08 [Ingest] knowledge/ — 记录 2027 AI 发展趋势预判（为某 AI 公司 2027 规划讨论整理）：新增复利页《参考-2027AI发展趋势预判》(method, source=2027规划讨论)，覆盖模型/Harness/世界模型/具身/推理经济学/能源六大块 + 规划收敛建议，更新 knowledge/INDEX。无归属项目，暂作点时快照，后续被复用再按原子化判据拆分（Ducc）

- 2026-10-07 [Distill] knowledge/ + projects/kw-benchmark — 南方电网中长期战略(单一企密件改造Research题)沉淀:新增复利页《方法-单源件评测的引用维度》(内部页码可追溯+内部一致性校验替代外部双源),《方法-Benchmark后验难度验收》补"第三次实证+提前止损"段(QM/CONS-002/南方电网三证天花板),回写 kw-benchmark/lessons.md,用户拍板冷跑FG1=93.9%即如实标注入库为口径纪律基线题(Ducc)

- 2026-10-02 [Distill] knowledge/ + projects/second-brain + AGENTS.md — 调研六家 PKM 大牛经验提炼复利页《方法-知识库避免沦为坟墓》(source=外部素材)，AGENTS.md 补"原子化+满30页按概念拆+建MOC+渐进式提炼"判据，回写 second-brain progress-log（Ducc）

- 2026-09-30 [Distill] knowledge/ + projects/kw-benchmark — CONS-002 四轮加难全败定稿:为《方法-Benchmark后验难度验收》新增"可判定性-难度两难"边界段(数据齐备型报告题<80%不可达+四杠杆失效根因+三条跳出方向),回写 kw-benchmark/lessons.md,用户拍板如实标注入库(Ducc)

- 2026-09-30 [Distill] knowledge/ + projects/kw-benchmark — CONS-002(华泰二合游戏研报改造为 Research 评测题)沉淀:扩充《lesson-口径隔离避坑》新增研报口径陷阱(单值vs区间/IAPvs流水/跨源/币种/两套并列),回写 kw-benchmark/lessons.md 报告类 PPTX 构造经验(Ducc)
- 2026-09-29 [Distill] knowledge/ + projects/kw-benchmark — 将《金融领域数据说明书》提炼为复利页《参考-金融Agent评测数据构造标准》(method)，回写 kw-benchmark/lessons.md 已提炼段（Ducc）

- 2026-09-29 [Distill] projects/kw-benchmark + knowledge/ — 切换本库为路 B（跨项目总档案馆）：为跨 repo 项目 kw-benchmark 建档（overview/lessons），两页复利资产 sources 由"外部素材"改挂 kw-benchmark，更新 AGENTS.md 建档规则（Ducc）
- 2026-09-29 [Distill] knowledge/ — 从 QuestMobile benchmark 构造会话提炼两页复利资产《方法-Benchmark后验难度验收》《lesson-口径隔离避坑》，来源标外部素材、不建 projects 档案（Ducc）
- 2026-09-29 [Distill] knowledge/ — 沉淀 Clippings 中 4 篇 PKM 素材，新增《方法-PKM实践经验》《方法-无限画布深度思考》两页复利资产（Ducc）
- 2026-09-29 [Distill] knowledge/ + projects/aistock — aistock 首次沉淀：新增《方法-实验消融诚实归因》《lesson-回测评估避坑》，回填 aistock/lessons.md（Ducc）
- 2026-09-29 [Distill] knowledge/ + projects/second-brain — 提炼《参考-AI时代个人知识管理方法》，建立 second-brain 元项目档案（5+lessons）（Ducc）
- 2026-09-29 [Distill] knowledge/ — 从"搭建第二大脑"对话提炼首个复利页《方法论-第二大脑搭建》（method），并登记入 knowledge/INDEX（Ducc）
- 2026-09-29 [Setup] 全库 — 搭建三层架构：新增 knowledge/、log.md、AGENTS.md/CLAUDE.md、模板，aistock 补 lessons.md（Ducc）
