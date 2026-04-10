---
name: geo-site-replication
description: 把 GEO 或 SEO 发现转成可复刻的站点内容架构，包括关键词簇拆解、query family 到页面类型路由、Hub/Guide/Best/Compare/Answer 分工、问题胶囊、发布评分卡与批次推进闭环。适用于规划 GEO 内容体系、复刻 RadarAI 风格页面结构、判断是否该做 compare 页、或把 /seo 与 /seo-geo 的诊断结果落成页面地图与执行批次。
---

# GEO Site Replication

这个 skill 不负责做通用 SEO/GEO 审计。

- 要做站点诊断、技术 SEO、AI crawler、llms.txt、Schema 检查，优先用 `seo` 或 `seo-geo`
- 要把诊断结果变成 `页面类型 + 内容结构 + 批次推进` 的站点打法，用这个 skill

## 目标

产出一套可复刻的 GEO 内容架构，而不是零散选题。

默认要解决 6 件事：

1. 这个主题应该按什么关键词簇推进
2. 每个 query family 应该落到哪种页面类型
3. 哪些页该做，哪些页该克制
4. Compare 页是否真的必要
5. 问题胶囊应该放在哪些页面前半屏
6. 本批怎么形成 `计划 -> 执行 -> 回写 -> 部署 -> 复盘` 闭环

## 何时使用

用户出现以下意图时，优先使用本 skill：

- 想做一套 GEO 内容架构
- 想把一个主题拆成 `Hub / Guide / Best / Compare / Answer`
- 想复刻 RadarAI 这种英文站 GEO 结构
- 想按关键词簇批量扩内容，而不是按单词开页
- 想判断某个 `vs / alternatives` 词要不要做 Compare
- 想把已有 SEO/GEO 诊断转成页面地图和执行顺序
- 想给团队写一套可复用的 GEO 内容 playbook

## 不该怎么用

下面几种情况，不要直接用本 skill 代替其他技能：

- 只需要做站点技术审计：改用 `seo` 或 `seo-geo`
- 只需要优化单一页面标题、描述、Schema：改用对应专项 skill
- 只需要做单页微调或局部 on-page 修补：优先走对应专项，不要把问题扩大成整站架构
- 只是在写一篇文章，不涉及站点架构：除非用户明确要求抽象成方法论，否则不要把问题扩大

## 默认工作流

### Step 1: 先收口主题，而不是先开页

先定义：

- 目标主题
- 目标人群
- 真实能力边界
- query family

如果主题不能同时满足以下至少 3 条，先不要进入页面规划：

- 能落到站点真实能力
- 能给出明确动作，而不是纯概念解释
- 与目标人群的真实工作流相关
- 能复用现有方法论、证据、FAQ、trust 页面
- 能形成可持续扩展的 query family

不满足准入条件时，默认只进入 `观察批次` 或 `页内胶囊测试`，先不要新开 URL。

### Step 2: 先做路由，再做内容

把 query family 路由到页面类型：

- `start here / what is / overview` -> `Hub` 或定义页
- `how to / workflow / routine / verify` -> `Guide`
- `best / shortlist / sources / tools` -> `Best`
- `vs / alternatives / difference` -> `Compare`
- `narrow question / term / role micro-scenario` -> `Answer / Topic / Entity`
- `trust / methodology / standards / sources / team` -> `Trust` 支撑页

如果多个 query 的主意图高度相似，优先合并到同一页，不要拆很多近似 URL。

### Step 3: 先判断 Compare 要不要存在

Compare 不是默认动作。

只有同时满足以下大部分条件时，才建议做 Compare：

- 用户确实在做二选一或多选一决策
- 对比双方有清晰 trade-off
- 站点能给出明确选择建议
- 这页不会和现有 Guide / Best 抢同一主意图

如果主题更像 workflow、source shortlist、定义解释，优先继续用 Guide / Best / Hub 承接。

Compare 细则见 [compare-playbook.md](compare-playbook.md)。

### Step 4: 用问题胶囊锁页面职责

每个关键页面的前半屏都应该有可摘录的问题胶囊，而不是只有抽象分节。

问题胶囊的作用：

- 让 AI 更容易摘录独立答案
- 让用户更快判断“这页是不是回答我的问题”
- 防止页面写着写着偏离职责

胶囊与关键词簇规则见 [capsule-and-clusters.md](capsule-and-clusters.md)。

### Step 5: 用评分卡拦发布，而不是上线后再猜

默认每页都要过 4 项检查：

- 独立答案性
- 证据性
- 可引用句密度
- 品牌自述占比

未过阈值，先改稿，不发布。

### Step 6: 用批次推进，而不是一次性铺满

默认批次顺序：

1. Guide
2. Answer / Topic / Entity
3. Best
4. Compare / Review
5. 长文章或深解释

每一批都要有：

- 本批主打关键词簇
- 主页面与支撑页
- 本批不做什么
- 完成标准
- 实际产出
- 观察
- 下一步决策

## 默认输出格式

使用下面模板输出，除非用户明确要求别的格式：

```markdown
# GEO 页面体系建议

## 1. 主题定义
- 主题：
- 目标人群：
- 不做什么：

## 2. Query Family
| Query family | 用户意图 | 推荐页面类型 | 主页面 | 支撑页 |
| --- | --- | --- | --- | --- |

## 3. 页面地图
- Hub：
- Guide：
- Best：
- Compare：
- Answer / Topic / Entity：
- Trust：

## 3.5 SEO 最低技术与发现前提
- 规范 URL：
- 是否默认 index：
- 发现路径（从哪一页能点到）：
- sitemap 是否应收录：
- 若存在旧页或近似页，如何收口：

## 4. Compare 判断
- 是否建议做 Compare：
- 理由：
- 若做，固定模块：

## 5. 问题胶囊建议
- 哪些页要放胶囊：
- 每页建议的 2-4 个问题句：
- 每条胶囊的首答长度是否达标：
- 每条胶囊的整块长度是否达标：

## 6. 发布前评分卡
- 独立答案性：
- 证据性：
- 可引用句密度：
- 品牌自述占比：
- 是否达到发布阈值：

## 7. 批次推进
### Batch 1
- 主页面：
- 支撑页：
- 本批暂不做：

### Batch 2
- 主页面：
- 支撑页：
- 本批暂不做：

## 8. 风险与避免互抢
- 

## 9. 下一步
- 
```

## 关键原则

- 先按关键词簇扩，不按单词扩
- 先定义页面职责，再补内容块
- Compare 少而精，不做批量主力
- 胶囊优先放在前半屏，且必须是独立问题句
- 支撑页不能重新长成另一个主页面
- 每一批都必须带文档回写与复盘
- 页面架构做对，不等于 GEO 已完成；上线前仍要用 `seo-geo` 抽检抓取、索引、重复 URL 与技术前提

## SEO 最低前提

这个 skill 不做完整 SEO 审计，但默认要提醒 3 类最低前提：

### 1. E-E-A-T 最低检查

- 关键页是否需要作者、编辑、方法说明或来源说明
- 易变主题是否写明更新时间、复核时间或适用边界
- 对比页、推荐页是否写清选取标准与局限

### 2. 发现与索引最低检查

- 每个主题簇都要有单一主 URL
- 新页要有明确发现路径，不做孤儿页
- 需要被收录的页默认进入 sitemap 或能从已收录主页面合理到达
- 若已有近似页，规划时就写明是合并、canonical 收口还是 301 收口

### 3. 规模化最低检查

- 若进入模板化批量扩页，需额外参考 `seo-programmatic` 视角
- 若只是单页微调，回退到专项 skill，不要继续扩大成整站架构任务

## 参考文件

- [architecture.md](architecture.md)：页面类型分工、路由与闭环
- [compare-playbook.md](compare-playbook.md)：Compare 页适用条件、模块和常见错误
- [capsule-and-clusters.md](capsule-and-clusters.md)：问题胶囊、关键词簇、评分卡、批次推进
- [examples.md](examples.md)：RadarAI 的真实案例与复刻示例
