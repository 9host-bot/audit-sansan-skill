---
name: audit-sansan
description: |
  审计整书能力入口：覆盖审计底稿三表链条与勾稽、科目审计（货币资金、存货、往来、固定资产、薪酬、费用、税项）、存货监盘、抽凭与截止测试、函证四段闭环、三类调整与跨年滚调、重要性抽样、税会差异与企业所得税税审、专项审计与审计意见判断、装订归档，以及事务所选所谈薪、执业监管与 AI 使用边界。
metadata:
  cangjie.generated-by: cangjie-tools v2.5.0
  cangjie.variant: single
  cangjie.bundle-id: bundle.audit-sansan
  cangjie.capability-count: 41
  cangjie.entrypoint-count: 1
---
# 审计三三 B 站视频合集（372 条，审计实操 + 职业规划） — 全书能力入口

## 触发与不触发

**适用**：与本书能力域相关的咨询与任务（见下方路由表的意图列）。
**不适用**：
- 灰产操作（替票凑额、放飞机、倒签日期）只作案例与边界警示，不固化成流程模板。
- 软件界面与单元格级操作（Excel 公式写法、VBA、平台点选）随版本失效，只保留判断原则。
- 税务筹划与避税安排、法律意见与诉讼代理、资产评估与内控外包等非审计鉴证业务。
- 准则条文原文检索与最终审计意见的签字判断：只给判据与程序，不代替签字注册会计师下结论。

## 核心原则（常驻速览，概览类问题读到这里即可回答）

1. 底稿是证据链的载体，不是表格的填充：每一格都要追到凭证、合同或盘点记录，追不到就等同于没做。
2. 未审数取报表数而不是科目余额表余额，账表一致是第一道闸门；这道错了，后面所有勾稽都是自洽的错。
3. 调整必须分层：账表调整、重分类、账项调整不能混层；滚动调整每年重算、只改期初，不把差额累计进本期损益。
4. 取证三手段各有主体与失效点：监盘要分清企业数、审计监督与审计自数；抽凭看证据链是否闭合；函证是通道选型—发函控制表—回函处理—替代程序四段闭环。
5. 报告与归档决定前面全部工作能否交付：审计说明写成事项—程序—结论三步，装订按目录驱动，归档有期限。
6. 行业与职业是经济学问题：事务所是加盟制，审计费先被介绍费与管理费瓜分，判断要落到部门与带你的人，而不是「某所好不好」。

## 能力路由（先读本表，按意图加载 1 张能力卡）

| 用户意图 | 先读 | 补读/备注 |
|---|---|---|
| 余额表和报表差了一笔，这算账表调整还是重分类？；底稿里应交税费挂成负数，是不是要做重分类？；企业把押金记成管理费用了，调整分录怎么写？；审定数到底该从账面数推还是从报表数推？；复核别人的底稿只有结果没有过程，怎么反查？ | references/capabilities/audit-adjustment-layering.md | references/capabilities/audit-cutoff-rollforward.md、references/capabilities/audit-workpaper-chain.md |
| 这张几千行的名单能直接丢给 AI 去重吗？；AI 写的审计说明能直接放进底稿吗？；AI 说这条是财政部的回复，真的存在吗？；扫描的合同能让 AI 批量抽字段吗？；AI 会不会把审计这行取代掉？ | references/capabilities/audit-ai-usage-boundary.md | references/capabilities/audit-excel-functions.md、references/capabilities/audit-pdf-ocr-tools.md |
| 客户给了对账单和日记账，让我编余额调节表。；几千条银行流水怎么跟账逐笔对上？；跑出来全部未核对，是不是客户藏了账户？；流水里有转出又退回的记录，算未达账项吗？；外币户账面是人民币、对账单是美元，怎么比？ | references/capabilities/audit-bank-account-reconcile.md | references/capabilities/audit-cash-bank-confirmation.md |
| 我干了两年半了，是不是该跳了？；我想去四大，还差什么？；现在投还是等忙季再投？；先去小所攒经验再跳大所靠谱吗？；做了三年还是只会几个科目，正常吗？ | references/capabilities/audit-career-path.md | references/capabilities/audit-firm-hiring.md、references/capabilities/audit-job-resume.md |
| 客户把科目余额表发来了，货币资金底稿从零怎么填？；银行只回我填了的账号，剩下的怎么办？；定期存款能不能留在货币资金里？；账户清单少了保证金户，函证怎么发全？；现金盘点数和账面差 7 块，分录怎么写？ | references/capabilities/audit-cash-bank-confirmation.md | references/capabilities/audit-bank-account-reconcile.md、references/capabilities/audit-confirmation-channel.md |
| 现流表跟资产负债表货币资金差 3 万，怎么也调不平。；没有明细账，能用资产负债表和利润表倒推经营现金流吗？；手续费算经营活动还是筹资活动？；复核别人做的附表，折旧数看着像去年的。；几千条流水怎么分到三类活动？ | references/capabilities/audit-cashflow-statement.md | references/capabilities/audit-cash-bank-confirmation.md、references/capabilities/audit-workpaper-chain.md |
| 这个账户余额只有 2 块，也要发函吗？；函被退回来说印章不符或盖糊了，怎么办？；二次发函还是没回，替代程序要做到什么程度？；怀疑回函是假的，怎么验？；跟员工个人的往来怎么取证？ | references/capabilities/audit-confirmation-alternative.md | references/capabilities/audit-confirmation-reply.md、references/capabilities/audit-confirmation-channel.md |
| 明天要发一批银行询证函，走函证中心还是自己寄还是上门？；银行只回了我们填的那几个账号，剩下的说没填就没回。；函证被银行以格式或账号校验不过退回。；经理说先做完全部程序再发函，来得及吗？；函证信息表要不要单独盖章？ | references/capabilities/audit-confirmation-channel.md | references/capabilities/audit-confirmation-reply.md、references/capabilities/audit-confirmation-alternative.md |
| 回函有好多不符，是不是直接按对方金额调账？；怎么判断这封回函是不是原件？；不符的原因客户只口头说了，能算吗？；替代测试要抽多少凭证？；负数的其他应收款要不要发函？ | references/capabilities/audit-confirmation-reply.md | references/capabilities/audit-confirmation-channel.md、references/capabilities/audit-confirmation-alternative.md |
| 长期股权投资和子公司实收资本差 20 万，抵销分录怎么调？；长投函证要确认哪几项？权益法下还要不要发函？；子公司权益变动沿革去哪查？；合并报表附注要填哪些段落？；抵销清单看着平，合并报表还是不平。；编了合并报表还要不要附母公司报表？ | references/capabilities/audit-consolidation-elimination.md | references/capabilities/audit-related-party.md、references/capabilities/audit-report-opinion.md |
| 12 月 15 号出库、12 月 31 号记账，这算跨期吗？；上年有笔调整企业没采纳，今年期初对不上怎么办？；客户说去年已经调过了，还要不要再调？；要出两年比较报表，年初数怎么处理？；跨年付款的费用该进哪一年？ | references/capabilities/audit-cutoff-rollforward.md | references/capabilities/audit-adjustment-layering.md、references/capabilities/audit-expense-period.md |
| 这个项目到底能不能接，初步业务活动看什么？；预审从年初审到几月，切在哪？；进场日选盘点日还是结账后？；资料清单什么时候发才不会来回要？；报告前缺资料和归档时才发现，处置一样吗？ | references/capabilities/audit-engagement-flow.md | references/capabilities/audit-workpaper-chain.md、references/capabilities/audit-internal-control.md |
| 这一列公式要统一加个 ROUND，几千行怎么批量改？；这列数字求和是 0，是不是文本格式？；底稿上这个数是粘死的还是活的？；筛选状态下复制粘贴，隐藏行会不会跟着走？；两个口径算出来的合计对不上，先查哪？ | references/capabilities/audit-excel-functions.md | references/capabilities/audit-workpaper-chain.md、references/capabilities/audit-pdf-ocr-tools.md |
| 管理费用有 27 个明细，底稿要不要全填？；这笔水电费该进管理费用还是制造费用？；发现科目记错了，调整分录怎么写、调整数填哪一行？；利息收入是负数，底稿公式算出来翻倍了。；截止测试抽哪些凭证，怎么判断跨期？ | references/capabilities/audit-expense-period.md | references/capabilities/audit-payroll-payable.md、references/capabilities/audit-cutoff-rollforward.md |
| offer 写 5000 底薪加 150 差补加 1% 提成，能签吗？；我干的活值多少钱，钱被谁拿走了？；奖金说年底发，但我打算 3 月走，还拿得到吗？；出差 200 天，差补算收入吗？；想挂靠一个牌子开所，成本怎么算？ | references/capabilities/audit-firm-economics.md | references/capabilities/audit-firm-hiring.md、references/capabilities/audit-industry-context.md |
| 这家八大和那家小所，去哪个？；面试说月薪 7000，这个数算高吗？；长期实习不转正、不缴社保，这所还能去吗？；大所是不是一定学得到东西？；社招五年经验该谈什么条件？ | references/capabilities/audit-firm-hiring.md | references/capabilities/audit-firm-economics.md、references/capabilities/audit-job-interview.md |
| 客户把固定资产台账和折旧表发来了，底稿从零怎么做？；在建工程早完工了企业一直不转固，折旧从哪个月算？；折旧全对不上，想抽几笔折旧凭证看看。；房屋按 3 年提折旧，跟税法最低年限不一致怎么处理？；有栋老厂房没有房产证，权属怎么确认？ | references/capabilities/audit-fixed-asset.md | references/capabilities/audit-intangible-longterm.md |
| 网上都说事务所压榨，是真的吗？；合伙人哭穷说今年行情不好，能信吗？；临发奖金前突然开始挑我毛病，为什么？；听说有人不要工资也愿意去，这样对吗？；行业下行是不是说明我不适合干这行？ | references/capabilities/audit-industry-context.md | references/capabilities/audit-firm-economics.md、references/capabilities/audit-career-path.md |
| 无形资产明细要出底稿，摊销和减值一起做。；研发支出有费用化也有资本化，报表该怎么列？；客户把还不能用的软件挂在无形资产里，可以吗？；减值准备计提了，汇算清缴怎么填？；专项资产清查报告，范围和表格怎么定？ | references/capabilities/audit-intangible-longterm.md | references/capabilities/audit-fixed-asset.md、references/capabilities/audit-expense-period.md |
| 客户给了一本九百多页的内控手册，从哪看起？；第一次访谈不知道问什么，有现成清单吗？；怎么判断哪些岗位不相容，依据该引哪个文件？；国企经责审计的三重一大、联签怎么核？；采购循环抽 25 笔有 3 笔偏差，内控还能依赖吗？ | references/capabilities/audit-internal-control.md | references/capabilities/audit-engagement-flow.md、references/capabilities/audit-regulation-search.md |
| 实习三个月天天抽凭拍照，什么都没学到。；经理从来不教我，问多了就烦。；公司说今年没有转正名额，让我先实习着。；忙季结束就把我裁了，还不给赔偿。；HR 说要在我离职证明上写能力不行。 | references/capabilities/audit-intern-survival.md | references/capabilities/audit-career-path.md、references/capabilities/audit-firm-hiring.md |
| 制造费用是不是要先转生产成本，结转分录顺序我老搞错；客户存货余额对不上，成本结转过程怎么重算一遍；库龄表出来了，怎么把库龄变成该提多少跌价；有一批委外加工的物资不在仓库里，还算不算我们的存货；合同履约成本是列存货还是列其他非流动资产 | references/capabilities/audit-inventory-cost.md | references/capabilities/audit-inventory-count.md |
| 年底要去客户仓库监盘，监盘计划怎么写；客户给的仓库清单，怎么确认没漏掉租赁仓和第三方仓；盘出来差 350 张，库管员说是前一天晚上入库没录台账，能信吗；现场只能盘到 13%，剩下的在委外厂商那，报告还能出吗；盘点日是 1 月 5 日，报表日是 12 月 31 日，数量怎么倒回去 | references/capabilities/audit-inventory-count.md | references/capabilities/audit-inventory-cost.md、references/capabilities/audit-materiality-sampling.md |
| 这张发票右下角没有章，是不是假的；全电发票没有发票代码，查验的时候填什么；城建税、房产税、印花税到底记管理费用还是税金及附加；印花税按合同金额还是按发票金额申报；供应商一直不给发票，预付账款挂了一年多怎么办 | references/capabilities/audit-invoice-verification.md | references/capabilities/audit-tax-vat.md、references/capabilities/audit-pdf-ocr-tools.md |
| 明天面试，自我介绍不知道讲什么、讲多久；面试官问最大的困难，我没有特别牛的经历怎么答；HR 问能不能加班出差，我该怎么回；面试最后让我提问，问什么才不显得没水平；离职原因怎么说才不掉价 | references/capabilities/audit-job-interview.md | references/capabilities/audit-job-resume.md、references/capabilities/audit-firm-hiring.md |
| 我的简历太单薄了，除了上课什么都没写；审计助理的工作经历怎么写才不像百度百科；Excel 熟练这种话要不要写，怎么写才有区分度；简历上籍贯、政治面貌这些要不要留；一份简历能不能同时投审计和会计岗 | references/capabilities/audit-job-resume.md | references/capabilities/audit-job-interview.md |
| 经济责任审计报告要写哪几部分，套话段能直接抄吗；领导干部任期审计，问题怎么落到他个人责任上；农村三资的合同清理，「四个明显」具体怎么套；财政资金绩效评价，光看财务指标不够怎么办；国有资本保值增值率的公式和出处在哪 | references/capabilities/audit-legal-entity.md | references/capabilities/audit-special-report.md、references/capabilities/audit-regulation-search.md |
| 这个项目重要性水平该定多少；抽凭到底抽多少张才够，有没有比例表；重要性水平能不能直接抄行业基准表；客户说 100 万以上全抽，这样定对吗；利润波动很大，基准该用收入还是利润 | references/capabilities/audit-materiality-sampling.md | references/capabilities/audit-workpaper-chain.md、references/capabilities/audit-inventory-count.md |
| 应付职工薪酬期末还有余额，要不要调整；工资直接走银行存款没经过薪酬科目，怎么调；个人和单位承担的社保公积金，分录怎么分开；借调人员的工资挂在其他应付款，算不算薪酬；现金流量表支付给职工的现金和薪酬发生额对不上 | references/capabilities/audit-payroll-payable.md | references/capabilities/audit-expense-period.md、references/capabilities/audit-tax-difference.md |
| 这些扫描的合同能不能直接提字段出来；AI 说合同没约定利率，可我印象里有；几十上百份询证函怎么一次批量生成；文件夹里几百个影像名字全是乱码，怎么理；OCR 抽出来的日期是空的，是原件没填还是没认出来 | references/capabilities/audit-pdf-ocr-tools.md | references/capabilities/audit-excel-functions.md、references/capabilities/audit-invoice-verification.md |
| 其他应收款里股东占用的钱怎么定性和计提；期末账龄和期初对不上，是不是哪里算错了；应收和应付同一家都有余额，能不能直接抵掉；应付账款出现借方余额，是不是要重分类到预付；新准则三阶段和账龄组合法，我这个项目该用哪个 | references/capabilities/audit-receivable-payable.md | references/capabilities/audit-related-party.md、references/capabilities/audit-confirmation-channel.md |
| 这条法规现在还有效吗；报告里这条问题该引哪条法规；官方库只搜到条例，搜不到实施细则怎么办；北大法宝看不了全文，去哪找正文；行政处罚该引哪个条例，处理处罚依据怎么配 | references/capabilities/audit-regulation-search.md | references/capabilities/audit-legal-entity.md、references/capabilities/audit-regulatory-risk.md |
| 现场负责人不签字也会被罚吗；事务所被处罚了，是不是换个所就没事；注协和财政部的检查什么时候来、重点查什么；挂名签字风险到底有多大；自查报告要写哪些内容，瞒了会怎样 | references/capabilities/audit-regulatory-risk.md | references/capabilities/audit-regulation-search.md、references/capabilities/audit-report-opinion.md |
| 关联方清单要不要把股东的子公司全列上；两家公司同一个实控人，算不算关联方；关联方太多写不完，能不能只披露有交易的；对联营企业的联营企业，算关联方吗；关联方借款利率超过银行同期，怎么调整 | references/capabilities/audit-related-party.md | references/capabilities/audit-receivable-payable.md、references/capabilities/audit-report-opinion.md |
| 什么情况下出保留意见，什么情况出无法表示意见；客户不肯调这笔错报，意见该怎么定；强调事项段和关键审计事项段有什么区别；出了非无保留意见，尾款和换所会怎么走；同一套人马用两个所出报告，这算什么 | references/capabilities/audit-report-opinion.md | references/capabilities/audit-workpaper-review.md、references/capabilities/audit-special-report.md |
| 验资报告的正文和附件到底要哪些；高新专项审计的研发费用附件怎么编；土地增值税清算鉴证报告项目名能写楼盘名吗；竣工财务决算审核的程序表怎么写；专项报告的结论段该怎么表述 | references/capabilities/audit-special-report.md | references/capabilities/audit-report-opinion.md、references/capabilities/audit-legal-entity.md |
| 汇算清缴税审的底稿分几种颜色，各是什么；业务招待费限额怎么算，账载数和实付不一致怎么办；稳岗补贴要不要做不征税收入，申报表怎么填；税审报告和审计报告的结论能互相替代吗；税审报告的复核事项说明该怎么写 | references/capabilities/audit-tax-audit.md | references/capabilities/audit-tax-difference.md、references/capabilities/audit-tax-vat.md |
| 这笔行政罚款能不能税前扣除；合同违约金和罚息，哪个能扣哪个不能；广告费和业务招待费的限额公式是什么；资产减值准备计提当年和核销当年怎么填申报表；跨年发票汇算前拿到和汇算后拿到，处理一样吗 | references/capabilities/audit-tax-difference.md | references/capabilities/audit-tax-audit.md、references/capabilities/audit-tax-vat.md |
| 应交税费底稿怎么和增值税申报表对上；账上销项税比申报表多一块，差在哪；待认证进项税额期末数怎么算，能手填吗；进项税额转出和销项税额抵减有什么区别；期末留抵 100 万，报表上列哪一行 | references/capabilities/audit-tax-vat.md | references/capabilities/audit-tax-difference.md、references/capabilities/audit-invoice-verification.md |
| 审定表、明细表、检查表到底有什么区别；底稿的未审数该取报表数还是科目余额表；审计调整的分录该在哪张表里体现；管理费用明细 403 条，抽 30 个为什么会有重复凭证；上年漏记的费用今年怎么做分录 | references/capabilities/audit-workpaper-chain.md | references/capabilities/audit-workpaper-review.md、references/capabilities/audit-adjustment-layering.md |
| 复核意见怎么写才不是『基本可以』；底稿还缺银行函证回函，报告已经出了怎么办；归档有时间要求吗，超了会怎样；客户一直拖着不给资料，怎么施压；底稿装订和封面有什么硬性要求 | references/capabilities/audit-workpaper-review.md | references/capabilities/audit-workpaper-chain.md、references/capabilities/audit-cutoff-rollforward.md |

**非能力类查询**：
- 书名/作者/章节/整书概览 → references/overview.md
- 术语解释 → references/glossary.md
- 决策规则速查（不需要原文依据时） → references/cheatsheet.md
- 完整意图与关键词索引（本表未覆盖的意图先查这里） → references/capability-index.md

## 加载规则

- 每次任务先读本文件，再按路由表加载 **1** 张能力卡；任务明确跨域时最多加载 2 张。
- 概览/书名类问题不加载能力卡，用「核心原则」与 overview.md 回答。
- 路由表与 capability-index.md 都无法命中的意图，明确告知超出本书范围，不要硬套。

## 边界与判停

- 拿不到基础资料（科目余额表、明细账、凭证、盘点清单、申报表）时停止出结论，先列出缺件清单；清单每条必须写成「缺什么 → 找谁要 → 拿到后怎么用」，无责任人、无用途的条目不算完成。
- 被要求编造证据、补签记录或对已执行的程序倒签留痕时立即停止，并说明这是执业风险而非效率问题。
- 法规或准则时效无法核验（是否已废止、是否有新版）时停止定性判断，先完成检索与版本确认。
- 涉及意见类型、舞弊定性、监管报送等需签字人判断的事项时，交付判据与底稿，不交付最终结论。

## 出处与仓库

- **来源**：B 站 UP 主「审计三三」 — https://space.bilibili.com/27219987/ （372 条视频，4,421 分钟口播转写）
- **仓库**：https://github.com/9host-bot/audit-sansan-skill
- **蒸馏流水线**：仓库内 `SOURCE.md`（切分 / 归类 / 三重验证 / 晋级门 / 构卡 / 压力测试 / 编译 全过程）
- **编译工具**：cangjie-skill v2.5.0（RIA-TV++ 方法论）
- **引文核对**：卡片 R 段引文均带 BV 号与视频时间点，可回原片逐字比对

