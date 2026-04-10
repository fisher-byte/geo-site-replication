# 案例与复刻示例

这份文件不要求照抄 RadarAI 的页面，而是把真实经验拆成：

- 原始问题
- 页面分工
- 为什么这样分
- 如何复刻

说明：

- 这里提到的 `docs/...` 路径以本仓库为准
- 如果别的项目没有这些路径，优先复用方法步骤，不必强依赖同名文档

## 案例 1：监测工作流簇

### 原始问题

用户不是要看泛 AI 新闻，而是要：

- 低噪音追踪
- 每周固定复盘
- 判断哪些 AI 更新值得行动

### 页面分工

- `Guide` 承接 workflow
- `Answer / Topic` 承接更窄问题
- `Best` 只在需要 shortlist 或 source selection 时补入
- `Compare` 不作为第一批主力

### 相关项目文档

- `docs/plans/功能规划-英文站GEO批量拓展第二阶段.md`
- `docs/geo-scorecard-and-keyword-clusters.md`
- `docs/geo-30day-content-pipeline.md`

### 可复刻方法

1. 先定义 1 个主题簇，不要先列 10 个 URL
2. 先确认 2-3 个主 Guide
3. 再补 3-5 个窄问题页做语义支撑
4. 如果 shortlist 缺口明显，再补 1 个 Best
5. 首批不急着做 Compare

## 案例 2：China AI 四层分工

### 原始问题

同一个主题下，既有：

- broad start-here intent
- workflow intent
- sources intent
- structured watchlist intent
- narrow support intent

如果全塞进一页，页面职责一定会乱。

### 页面分工

- `Hub`：`/en/china-ai-english-sites`
- `Guide`：`/en/guides/follow-china-ai-in-english`
- `Best`：`/en/best/sites-to-follow-china-ai-in-english`
- `Models List`：`/en/china-ai-models-list`
- `Article`：`/en/articles/how-to-track-china-ai-developments-in-english`

### 相关项目文档

- `docs/geo-china-ai-english-keyword-matrix.md`
- `计划与进度.md`
- `docs/历史已使用内容/实施记录/2026-04-01-China-AI-引用优化与models-list上线.md`

### 可复刻方法

1. 先按 intent 分层，而不是按内容素材分层
2. broad intent 独立交给 Hub
3. workflow 与 sources 明确拆开
4. 结构化事实源单独成 tracker，不塞回 Guide
5. 窄问题继续留在 support article，不急着升独立页

## 案例 3：Compare 页补齐

### 原始问题

Compare 页容易只停留在“有一张对比表”，但不够像真正帮助决策的页面。

### 页面问题

在项目盘点里，Compare 页普遍需要补：

- `Decision in 20 seconds`
- `Who this is for / not for`
- 更明确的比较维度
- 3 个典型场景
- `Pitfalls`
- `Quotable summary`

### 相关项目文档

- `docs/geo-en-page-inventory.md`
- `docs/plans/功能规划-英文站GEO批量拓展第二阶段.md`

### 可复刻方法

如果你已经有 Compare 页，但页面不够强，先不要新开 Compare。

先补齐固定模块：

1. 一句话结论
2. 谁适合谁
3. 维度表
4. trade-offs
5. 场景
6. pitfalls
7. 可摘录总结

## 案例 4：12 个问题胶囊先落页内，不急着拆新 URL

### 原始问题

细词很多，但公开结果还没稳定。如果立刻把每个细词都拆成独立页，容易继续分散信号。

### 已采用方法

先把 12 个细词落到 4 个页面的 questions-first 胶囊中，分别归到：

- `Guide`
- `Best`
- `Models List`
- `Article`

### 相关项目文档

- `docs/geo-china-ai-english-keyword-matrix.md`
- `docs/历史已使用内容/实施记录/2026-04-01-China-AI-引用优化与models-list上线.md`

### 可复刻方法

当你面对很多窄词时，先问：

- 这些词真的需要独立 URL 吗
- 还是先用问题胶囊把它们落到已有页面更稳

默认优先顺序：

1. 先落问题胶囊
2. 观察公开结果与站内命中
3. 再决定哪 2-4 个词值得升独立页

默认胶囊写法可直接套用：

- 首答优先控制在英文 `40-60` 词
- 整块优先控制在英文 `120-180` 词
- 先结论，再边界，再证据或 next step
- 细则见 `capsule-and-clusters.md`

## 三个复刻场景

### 场景 A：新主题簇规划

输入：

- 一个全新主题
- 一组 query family

期望输出：

- 页面地图
- 页面分工
- 首批执行顺序

### 场景 B：是否该做 Compare

输入：

- 一个 `X vs Y` 主题
- 当前已有 Guide / Best / Hub

期望输出：

- 是否建议做 Compare
- 若不做，回到哪种页面类型
- 若做，固定模块是什么

### 场景 C：旧页改造

输入：

- 一个现有 Guide 或 Best
- 一组窄词或弱命中 query

期望输出：

- 应补哪些问题胶囊
- 当前评分卡缺口是什么
- 是否要升支撑页或独立页

## 反面案例

### 反面 1：同义词拆两页

现象：

- 两张页面的主问题几乎一样
- 只是标题换了一个近义词
- 站内还都把自己当主页面

为什么不好：

- 容易互抢
- 内链与锚文本分散
- 搜索和 AI 都更难判断谁是主版本

更好的做法：

- 收口成一个主 URL
- 细分问法改成页内胶囊或支撑段落

### 反面 2：批量页只有名词替换

现象：

- 模板一样
- 结构一样
- 只有标题和几个实体名不同

为什么不好：

- 很容易变成薄内容
- 缺少独立信息增量
- 很难形成真正可引用的页面

更好的做法：

- 每页至少补一个独立场景、判断标准、边界或证据块
- 不够独立时先别开新 URL

### 反面 3：Compare 变成宣传页

现象：

- 开头只讲“为什么我们更好”
- 对手的优势和适用场景几乎不写
- 没有真实 trade-off

为什么不好：

- 用户难信
- AI 也不容易把它当作中立比较信息源

更好的做法：

- 先写比较标准和适用边界
- 再写谁更适合谁
- 最后再写品牌优势
