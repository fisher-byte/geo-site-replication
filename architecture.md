# 页面架构手册

这份文件负责回答一个问题：

一个 GEO 主题，应该拆成哪些页面，以及这些页面如何避免互抢。

## 一、页面类型分工

### 1. Hub

适合承接：

- broad start-here intent
- overview
- what is this topic
- where should I start

要回答的核心问题：

- 这个主题到底是什么
- 我应该先看哪一页
- 这个主题下面有哪些子问题

不该做的事：

- 不要试图覆盖所有细词
- 不要把自己写成 Guide 或 Best 的合体

### 2. Guide

适合承接：

- how to
- workflow
- routine
- verify
- decide whether something matters

固定模块建议：

- `Decision in 20 seconds`
- `Who this is for / not for`
- 时间盒
- SOP 或 checklist
- 可复制模板
- 常见错误
- FAQ
- Quotable summary

Guide 的本质不是解释概念，而是帮用户完成动作。

Guide 里的 `Decision in 20 seconds`，回答的是：

- 这件事要不要做
- 第一动作应该是什么

### 3. Best

适合承接：

- best
- shortlist
- sources
- tools
- selection criteria

固定模块建议：

- selection criteria
- shortlist 表格
- best for / not for
- when to combine
- 与 Guide 的边界说明

Best 的本质不是“列一堆名字”，而是帮用户做选择。

### 4. Compare

适合承接：

- vs
- alternatives
- differences
- choose A or B

固定模块与判断规则见 [compare-playbook.md](compare-playbook.md)。

Compare 里的 `Decision in 20 seconds`，回答的是：

- 在多个选项里先选谁
- 为什么这不是另一个 Guide

### 5. Answer / Topic / Entity

适合承接：

- 更窄的问题
- 术语
- 特定角色小场景
- 单一实体或单一判断点

这类页的价值是：

- 更适合规模化扩展
- 更适合 AI 搜索摘录
- 能给主页面补内链地基

但窄页也必须有可摘录首段，不能只有定义堆砌或背景说明。

### 6. Trust

包括但不限于：

- Methodology
- Sources
- Editorial standards
- Team
- Corrections
- Changelog

这类页面不负责抢主词，负责提供：

- 可验证性
- 信任信号
- 方法论解释
- 品牌边界

## 二、Query Family 到页面类型

优先按下面的默认路由判断：

| Query family | 推荐页面类型 | 判断逻辑 |
| --- | --- | --- |
| `what is / overview / start here` | Hub | 需要总入口与分流 |
| `how to / workflow / routine / verify` | Guide | 用户要动作与方法 |
| `best / shortlist / sources / tools` | Best | 用户要筛选与推荐标准 |
| `vs / alternatives / difference` | Compare | 用户要做选择与看 trade-off |
| 窄问题与补充问法 | Answer / Topic / Entity | 用户问题足够单点、适合直接回答 |
| `team / standards / methodology / sources` | Trust | 支撑可信度，不抢主词 |

如果一个 query 既像 Guide 又像 Best，先问：

- 用户是想知道怎么做，还是想知道看什么

回答偏动作，用 Guide。
回答偏选择，用 Best。

## 三、避免互抢的硬规则

### 1. 一页只回答一个主问题

如果一页同时想做：

- workflow
- shortlist
- compare
- definitions

最后通常什么都做不强。

### 2. 先收口主页面，再写支撑页

默认顺序：

1. 先确定一个主题簇只有谁是主页面
2. 再确定哪个页面负责支撑
3. 最后才决定是否需要新增 Compare 或 Answer 页

### 3. 支撑页不能升级成第二主页面

支撑页要在前半屏明确写清楚：

- 它回答什么问题
- 它不替代哪个主页面

### 4. Query 重合时优先合并，不优先新增 URL

如果两个候选页面的主问题差不多，先合并成一页，靠问题胶囊与分节承接细分问法。

合并后要继续把内链和锚文本收口到主 URL，避免多个近似页面一起分散可引用信号。

## 四、内链与发现路径最小规范

为了避免页面做出来却收不到信号，默认至少满足下面几条：

1. 每个主题簇都指定一个单一主 URL，其他支撑页围绕它服务
2. 主页面必须能下链到支撑页，支撑页也必须能回链到主页面
3. 锚文本优先用问题句或结论短语，不要让多个近似页抢同一商业词
4. 新页不能是孤儿页，至少要从 Hub、Guide、Best 或相关索引页中的一个入口被发现
5. 若站内已有近似 URL，优先规划合并、canonical 收口或 301 收口，而不是并行保留两套主版本

这里的目标不是展开技术实现，而是在架构阶段先把“主版本是谁、用户和爬虫从哪里发现它”写清楚。

## 五、推荐的生产顺序

默认优先级：

1. Guide
2. Answer / Topic / Entity
3. Best
4. Compare / Review
5. 深解释长文

原因：

- Guide 最容易贴近真实工作流
- 窄问题页最容易规模化补语义覆盖
- Best 适合做选择，但必须建立在标准清楚之上
- Compare 高意图，但更适合精选慢扩

## 六、批次推进闭环

每一批都应固定输出以下信息：

- 本批主题簇
- 主页面
- 支撑页
- 本批暂不做
- 完成标准
- 实际产出
- 观察
- 下一步

另外建议每批都补一行最小 SEO 检查：

- 本批主 URL 是否明确
- 发现路径是否已建立
- sitemap / canonical / 收口方式是否已想清楚

建议模板：

```markdown
### Batch X：{主题簇名称}

#### 本批目标
- 

#### 本批范围
- 主页面：
- 支撑页：
- 暂不做：

#### 实际产出
- 新增：
- 强化：
- 调整：

#### 观察
- 

#### 下一步
- 
```

## 七、文档分工建议

如果项目要长期做 GEO，不要只留一篇计划文档。

推荐分工：

- 总计划文档：持续更新本阶段主线、批次与状态
- 进度文档：只记关键里程碑与阶段判断
- 实施记录：记录某轮上线、部署、核验和经验总结

这样方法论才是滚动积累，而不是每次重来。
