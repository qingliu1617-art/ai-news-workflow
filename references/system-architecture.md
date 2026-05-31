# System Architecture

## 目标

构建一套稳定的 AI 新闻工作流，覆盖：
- 每日自动获取新闻
- 多来源聚合
- 自动分类与打分
- 事实核查与低幻觉输出
- 多层去重
- 生成早报 / 晚报
- 每周形成周报建议

## 推荐链路

完整链路建议固定为：
1. 新闻源配置
2. 定时抓取
3. 原始入库
4. 语义分类与打分
5. 事实核查
6. 多层去重
7. 早报 / 晚报推送
8. 周报沉淀

一句话概括：

> RSS + 公众号聚合 API + Twitter/X 网页端 API → 统一入库 → AI 分类打分 → 核查与去重 → 日报推送 → 周报沉淀。

## 混合采集架构

不同来源按各自适合的方式抓取，不要统一假设为 RSS：

| 来源 | 默认入口 | 说明 |
| --- | --- | --- |
| 媒体网站 | 标准 RSS | 获取标题、链接、发布时间、摘要或部分 feed content |
| 微信公众号 | “今天看啥”第三方 API | 按公众号 `slug` 拉文章列表和 `original_url`，通常不含正文 |
| Twitter/X | 网页端 API | 使用独立监控流程抓取推文内容、链接和时间 |
| 网站正文 / 微信正文 | 按需页面解析 | 作为后处理补抓，不是主抓取流程默认入口 |

详细配置、接口和能力边界见 `source-map.md`。

## 推荐频率

建议定时任务如下：
- 每 3 小时：抓取 + 分类
- 每天 9:00：生成早报
- 每天 18:00：生成晚报
- 每天 23:00：标记过期新闻

## 推荐模块拆分

### 配置层
- `sources.yaml`：新闻源配置
- `taste.yaml`：分类标准、权重、过滤词
- `twitter_accounts.yaml`：监控账号

### 执行层
- `fetcher.py`：按来源类型分发 RSS 与公众号抓取
  - `type: rss` → 标准 RSS 抓取
  - `type: jintiankansha` → “今天看啥”API 抓取公众号文章列表和原文链接
- `twitter_monitor.py`：通过网页端 API 抓取 Twitter/X 监控账号
- 正文补抓模块：按需解析媒体网页或微信公众号文章页
- `auto_classify.py`：分类、打分、标题翻译
- `daily_push.py`：日报生成
- `feedback.py`：记录 adopted / skipped 反馈

### 数据层
新闻表建议包含：
- `id`
- `title`
- `title_zh`
- `url`
- `source`
- `content`
- `published_at`
- `created_at`
- `dimension`
- `signal`
- `perspective`
- `relevance_score`
- `reasoning`
- `status`
- `pushed`

## 推荐状态机
- `pending`：待处理
- `adopted`：进入周报素材池
- `skipped`：人工跳过
- `expired`：过期但保留历史

## 使用原则
- 日报看时效
- 周报看洞察
- 原始来源优先
- 不确定信息降级表述
- 去重按事件，不只按链接
