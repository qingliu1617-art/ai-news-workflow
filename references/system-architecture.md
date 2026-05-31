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

> 多源抓取 → 统一入库 → AI 分类打分 → 核查与去重 → 日报推送 → 周报沉淀。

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
- `fetcher.py`：RSS / 公众号抓取
- `twitter_monitor.py`：Twitter/X 抓取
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
