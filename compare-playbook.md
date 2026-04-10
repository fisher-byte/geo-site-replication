# Compare Playbook

Compare 页最容易被滥用。

这份手册的目标，不是教你多做 Compare，而是教你什么时候该做、什么时候不该做，以及做了以后怎样不和 Guide / Best 互抢。

## 一、先判断该不该做

### 建议做 Compare 的情况

- 用户确实在做二选一或多选一决策
- 各选项之间存在清晰 trade-off
- 页面可以给出明确倾向，而不只是“都不错”
- 这个 query 的主意图不是 workflow，也不是 shortlist
- 做出 Compare 后，不会稀释已有主页面

### 暂不建议做 Compare 的情况

- 主题本质上是 workflow
- 主题本质上是 sources / tools shortlist
- 现有 Guide / Best 还没收口清楚
- query 还处在 broad start-here 阶段
- 页面写完后只会重复已有结论，没有新增决策价值

默认原则：

Compare 是高意图页，但不是批量主力页。

## 二、Compare 页必须回答的 6 类问题

先钉死一个边界：

- Guide 的首屏承诺，是告诉用户“这件事怎么做”
- Compare 的首屏承诺，是告诉用户“几个选项里先选谁，为什么”

如果你的首屏更像在讲 SOP，而不是在讲取舍，说明这页更像 Guide，不像 Compare。

每张 Compare 页至少要回答：

1. 一句话先选谁
2. 谁更适合谁
3. 核心 trade-off 是什么
4. 在什么场景下该选 A，不该选 B
5. 用户最容易误判什么
6. 如果要组合使用，怎么组合

## 三、标准模块

建议固定模块顺序：

1. `Decision in 20 seconds` 或 one-line choice
2. `Who this is for / not for`
3. 比较维度表
4. trade-offs
5. 典型场景
6. pitfalls
7. quotable summary
8. FAQ

## 四、比较维度默认模板

至少覆盖下面几项：

| 维度 | 要回答的问题 |
| --- | --- |
| cadence | 更新频率是否符合使用场景 |
| workflow fit | 是帮你做决定，还是只是增加阅读量 |
| evidence | 能否追到来源、方法或证据 |
| maintenance | 要不要自己维护很多输入与规则 |
| cost | 金钱、时间、学习成本分别是什么 |
| failure modes | 最容易在哪一步失败 |

如果是多方 Compare，可以在这套维度上横向展开，不要为了“看起来全面”无限加维度。

## 五、场景模块默认模板

Compare 页最好至少给 3 个典型场景：

- Founder
- PM
- Developer

如果目标人群不是这 3 类，就替换成对应角色，但必须是“真实使用场景”，不是空泛用户画像。

## 六、常见错误

### 1. 把 Compare 写成品牌宣传页

现象：

- 结论一开始就只讲“为什么我们更好”
- 没有真实 trade-off
- 看不到对方为何会被用户选择

修正：

- 先写用户该如何做选择，再写品牌优势

### 2. 把 Compare 写成第二篇 Guide

现象：

- 页面大量在讲 SOP
- 几乎不讲选项之间的差异

修正：

- 把 workflow 段落缩到只保留“什么时候选”
- 更详细的方法流程回链到 Guide

### 3. 把 Compare 写成第二篇 Best

现象：

- 页面列很多选项
- 缺少明确的 A vs B 决策

修正：

- 收窄到最关键的 2-3 个对比对象

### 4. 过早扩 Compare

现象：

- 主页面职责还没收口
- 公开结果与站内结构都还不稳定

修正：

- 先稳住 Guide / Best / Hub
- 只有当主页面边界已经清楚，Compare 才值得进入下一批

## 七、China AI 或强 GEO 语境下的补充维度

如果主题涉及跨语言来源、结构化 watchlist、验证动作，额外补这几项：

| 维度 | 要回答的问题 |
| --- | --- |
| English accessibility | 是否天然适合英文使用者 |
| source traceability | 能否追到一手来源 |
| translation lag | 距原始发布有多慢 |
| license or access | 是否容易忽略许可、区域访问或 API 限制 |

## 八、信任与公平性最低要求

Compare 页不只要会下结论，还要让人相信这个结论不是硬推销。

默认至少补 4 件事：

1. 写清对比范围与主问题，不偷偷把问题改成更有利于自己的版本
2. 写清选项标准或比较标准，避免只挑对自己有利的维度
3. 易变主题优先写明更新时间、复核时间或适用边界
4. 如果存在明显局限或不适用场景，要明确写出来

如果站内已经有同题或近题 Compare，优先强化、合并或收口，不默认新增一张新 Compare 页。

## 九、输出模板

```markdown
## Compare 判断
- 是否建议做：
- 主 query：
- 不做的原因：

## 如果做，这页的固定模块
- Decision in 20 seconds
- Who this is for / not for
- Comparison dimensions
- Trade-offs
- 3 个场景
- Pitfalls
- Quotable summary

## 这页不能替代什么
- 不替代的 Guide：
- 不替代的 Best：
```

## 十、RadarAI 可复用经验

可以复用的不是具体文案，而是这几个判断：

- Compare 控制数量，不作为批量主力
- Compare 必须先有 one-line choice
- Compare 的价值在“帮用户做决定”，不是“把功能多列一遍”
- Compare 要和 Guide / Best 明确分工，否则互抢几乎一定发生
