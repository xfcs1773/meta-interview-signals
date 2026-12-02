# Meta 面试高频题清单：coding 考什么？BQ 十个信号怎么备？系统设计挂在哪？（附刷题工具价格对比）

Meta 的 coding 轮现在基本只出高频题，难度集中在 easy 和 medium，有候选人的原话是「就刷 90 天高频就行了」。但另一条信号同样值得记住：有人三道题全答对，最后还是被拒，Meta 的录用决定看整体信号，BQ 和系统设计才是多数人真正挂掉的地方。这篇文章整理最新的高频题清单（带题号）、OA 与流程的新变化、BQ 固定信号模板和系统设计的真实挂因，最后按预算讲清楚这类「一道题层层加 follow-up」的考法用什么工具练最省时间。

> **选购速览**：Meta 的 follow-up 逻辑本质是在考 pattern 迁移，AlgoMonster 的产品思路正好对上。多数人 **Pro（年付约 $69，2026 年 11 月底第三方核验价）够用**；战线长、还要面多家公司，可以考虑 $99 一次性买断的 Lifetime。两者都有免费版可先试。👉 [查看 AlgoMonster 各套餐当前价格](https://algo.monster/subscribe?fpr=li69)

## 三档套餐对比

只准备 Meta 一家、周期在几个月内的话，Pro 就够用；Free 的内容和 AI 用量有限，用来先验证方法足够。

| 套餐 | 包含内容 | 价格 | 计费周期 | 购买入口 |
| --- | --- | --- | --- | --- |
| Free | 基础内容可访问，功能与 AI 用量受限 | 免费 | — | [ 免费注册试用](https://algo.monster/subscribe?fpr=li69) |
| Pro | Core Patterns、公司题库、AI 编码面试练习、Low-Level Design、Foundation、LLM Fundamentals、Agentic Workflows，内容免费更新 | 约 $69 | 年付 | [ 开通 Pro 年付](https://algo.monster/subscribe?fpr=li69) |
| Lifetime | 含 Pro 全部内容，另有一次与创始人的 1:1 辅导和后续更新 | 约 $99 | 一次性买断 | [ 查看 Lifetime 特价页](https://algo.monster/special-offer?fpr=li69) |

价格说明：上表数字来自 2026 年 11 月底完成核验的第三方优惠信息页，**下单时以官网结算页显示的价格为准**。还有一条官方页面写明的限制：与外部方合作的专项课（比如 Quant SWE Interview Prep）单独售卖，不包含在上面任何一档里。

## Meta 高频 coding 题清单（带题号）

coding 轮常是 45 分钟写两道题，也有「第一轮面了三道 easy 题」的反馈，整体难度偏 easy/medium。近一年反复出现的题目集中在这里：

| 题目 | LC 题号 | 考法与高频 follow-up |
| --- | --- | --- |
| 合并区间 | 56 | 原题几乎不出现；常见变形是扫描线求峰值、算最多重叠区间数 |
| 离原点最近的 K 个点 | 973 | 堆是基础解；常被追问用 Quick Select 压到 O(N) |
| 验证回文串 | 680 | 原题只删一个字符；follow-up 允许删 K 个，要转 DP，dp(i,j) 表示子串变回文的最少删除次数 |
| 和为 K 的子数组 | 560 | 前缀和加哈希表；follow-up：含负数、求最长或最短子数组、二维矩阵降维处理 |
| Complete Binary Tree Inserter | 919 | 完全二叉树的插入设计题 |
| Goat Latin | 824 | 字符串模拟，考手速和边界处理 |
| Is Graph Bipartite? | 785 | 二分图判定（染色法） |
| Toeplitz Matrix | 766 | 矩阵性质检查，easy |
| 课程表（拓扑排序） | — | 有向图判环，逐个移出入度为零的节点 |
| Building With Ocean View（变形） | — | 从右往左遍历维护 maxHeightSoFar，单次 O(n) |

2026 年还出现过不带题号的变形：BFS 找路径，路口单向怎么走；进阶版是路口有一扇门、需要先找到对应钥匙才能开锁，这时要在 BFS 的状态里带上钥匙信息。树类题占比不低，早些时候出现的二叉树左右侧视图合并（两个字典分别存每个深度第一次和最后一次出现的节点）和垂直顺序遍历（根节点 column 记 0，左右子节点 ±1，BFS 加 hashmap），也值得放进清单。

形式上有几个细节：Zoom 进行，coding 有时不要求跑通代码，更看思路。固定节奏是澄清问题、讲思路、敲代码、dry run 加时空复杂度，边写边把想法说出来。有些岗位的 coding 轮会先给一个七八个文件组成的小 codebase，面试官花七八分钟讲背景再开始，动笔前先把文件结构读完。

必须泼一盆冷水：有人三道题全答出来还是挂了，收不到任何 feedback。coding 全对不等于过，决策看的是 BQ、SD、表达和 follow-up 的整体信号。把 coding 当底线来准备，正确率拉满之后就该把时间挪给后面两块。

## 流程新变化：OA 和 Tech Screening 合并成一场

最新的面经里已经出现「OA 和 Tech Screening 同一场完成」的记录。平台是 CodeSignal 风格，4 个 level，90 分钟，题面写得很长。一条很实用的提醒：先完整读完题再动笔，别边读边写。旧攻略里「OA 是 70 分钟 4 题」的说法已经对不上当前流程，按 90 分钟、4 level 的节奏练。

Tech Screening 部分是偏排查的开放题。一个真实案例：用户反馈 app 的域名访问有问题，排查路径从「是否单机房故障」开始缩小范围，查负载均衡逻辑，发现 7 层 nginx 没有日志，最后定位到主机上 nginx 二进制缺可执行权限，还被追了一层「chmod 也缺权限怎么办」。这类题卡住可以直接问面试官要 hint，不用硬憋。

流程结构上有三个容易踩坑的点：

- 电面可以同时约两个 team（general 与非 general 各一），onsite 只能选一个。有候选人前后面了 8 轮：第一轮非 general 挂了，换另一个 team 继续，最后被降级 E4 还加面了一轮系统设计，至今仍在走 team match。
- 非 general 的 onsite 是 5 轮：两轮 coding、两轮 System Design、一轮 BQ。
- 「加面」通常说明 hiring committee 对你有兴趣，但不等于通过。有人 11 月初第一轮 VO，两天后就通知加面；另一条时间线从 6 月 HR 联系到 12 月才拿到 offer，中间经历了 coding 加面。收到 move forward 之后一周内没排上面试属正常，超过两周没消息再主动问 recruiter。

## BQ：45 分钟采固定信号，故事要经得起三层追问

Meta 官方把软件工程行为面试定为 45 分钟，建议很直接：复习简历、诚实面对不完美的项目、用 STAR、给具体例子而不是理论。真实面试里，面试官按一组固定信号采集，采完就收，留约 8 分钟给你反问。高频信号模板是这十个：

- Proud Project（最拿得出手的项目）
- Biggest Challenge
- 和难相处的同事共事
- 项目中途变更方向
- 收到 manager 的反馈
- 当前在学什么
- 指导过谁
- 在很紧的时间线下运转
- 与 manager 意见分歧、被 pushback
- 面对没头绪的问题怎么推进

追问才是真正的筛选器。面试官会顺着你简历上的具体信息往下问：当时怎么 approach 的、具体细节（数字、决策、冲突）、事后反思和下次怎么做。有候选人整个 BQ 轮一直被追问，最后连反问时间都没混到。编出来的故事通常在第二层追问就露馅。

每个故事按这个骨架准备，控制在两三分钟：情境一两句话，你的职责和目标，用「我」陈述行动以及为什么这么做，结果带一个数字，再加一句下次会怎么做得不同。官方示例里的结果都是可量化的：用峰值流量测试化解团队分歧后，通知服务上线零事故；访谈八位用户后把激活率拉高五个百分点；改了 code review 反馈方式后，周转从两天降到一天。

要避开的坑：通篇「我们」却没有你的角色、结果没有数字、故事完美但没有教训、说前同事坏话、背公司价值观口号。

准备量按 6 到 8 个 STAR 故事来，每个练三层追问。另外提前熟悉 Meta 自家产品（Facebook、Instagram、Reels、Marketplace）的功能与核心目标，「Why Meta」类问题答起来会自然得多。

## System Design：第一版方案被否之后，你的反应就是考点

非 general onsite 有两轮 SD。近期的真题：design a gaming leaderboard、design an in-memory concurrent cache、design a quest log telemetry API（重点是各种 event 怎么调这个 API、走什么传输，类似在 Android 上设计一个 log interface）。更早出现过的还有 Ticketmaster（抢票高峰怎么扛、付款超时怎么处理、waitlist 退票优先通知靠前用户）、给数十亿产品设计商品目录（会被追问「为什么选最终一致性而不是强一致性？业务影响是什么」）、广告点击聚合（Kafka 削峰、流式聚合的窗口与 Watermark、热数据放 Redis 冷数据落 Cassandra/Hive、Exactly-Once 语义防止广告主被重复计费）。

面试官最关心 decision-making 和 trade-off 分析，没有标准答案。一个很典型的挂因案例：「我说用 redis 来做 ranking 的时候面试官不买账，后面我大脑空白就胡言乱语了，挂在意料之中。」

被否之后有一套可以练熟的标准动作：先问「你觉得这个方案最大的问题是什么」，按反馈改，给出第二版，主动讲新方案的 trade-off。把这套流程练熟，SD 轮的下限会高很多。

深度没有固定口径。有人被明确引导「别浪费时间做估算，把 user flow 和各 component 都有的图画出来就行」，也有人被一路追问一致性与成本的取舍。按面试官现场的引导调整深度，比套固定框架重要。

还有一个正在出现的挂点：AI 辅助编码轮。有人反馈「除了 AI 轮其他轮面的都不错」，一周后 HR 通知没过。准备方式是平时就用顺手的 AI 工具完整做完一个任务（包括写测试用例），别只让 AI 给代码自己照抄。

## 备考路径：按 Meta 的考法决定练什么

时间分配可以这么排：

1. **Coding 当底线。** 刷 90 天高频清单，把正确率拉满，目标是稳定写出 bug-free 解。这部分靠熟练度，不值得无限投入。
2. **BQ 花大力气。** 6 到 8 个故事、三层追问，把「how to do better」当必答题练。
3. **SD 练 pivot 流程。** leaderboard、cache、telemetry API 三类至少各过一遍，重点练被质疑后的应对。

Meta 的 follow-up 逻辑和 pattern 训练完全对得上：合并区间追问扫描线求峰值，是「区间」这个 pattern 的延伸；验证回文串追问删 K 个字符，是双指针到 DP 的跳转；Top K 从堆问到 Quick Select，是同一道题在不同约束下换解法。这正是 AlgoMonster 的设计思路：先用 Flowchart 把一道新题定位到 pattern，再靠约 48 个可复用模板写出干净代码，300 道精选题（官方的说法是用 300 道教 pattern，而不是 3000 道随机刷）配 Speedrun 快速自测哪些 pattern 没真正记住。它还有 AI 编码面试练习和 Low-Level Design 内容，分别对得上 Meta 新出现的 AI 轮和偏 OOD 的小 codebase 题。

优惠码方面，第三方优惠站在 2026 年 11 月底仍标注两个 10% 码可用：LEARNPATTERNS 和 PIRATE，结账时试一下；页面上还有一个标 45% off 的 BF45，看前缀像黑五活动码，有效与否以结账为准，别为了等它把整个下单计划押上去。👉 [到订阅页结账试试优惠码](https://algo.monster/subscribe?fpr=li69)

## 按你的情况怎么选

- 只备 Meta 一家、几个月内面试：Pro 年付（约 $69）够用，公司题库加 Speedrun 覆盖高频题训练足够。
- 战线长、还要面 Amazon、Google 等多家，或者想要那次与创始人的 1:1 辅导：Lifetime（约 $99 买断）比两年 Pro 还便宜，一次付清不用操心续费。
- 不确定这套方法合不合自己：先用免费版跑完一个完整 pattern，跟得上再付费。

下单前确认两件事：官网结算页的价格可能和第三方核验价不同，以结算页为准；官方页面没有公开退款条款，付费前把它当一次性投入来衡量。优惠码结算不生效就直接按原价买，别为一个小折扣多耗几天。

👉 [开通 AlgoMonster，开始刷 Meta 高频题](https://algo.monster/subscribe?fpr=li69)
