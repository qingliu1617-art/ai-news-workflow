# Source Map

## 来源分层

回答“新闻从哪里来”时，优先按来源类型解释，不要只罗列名单。

这套系统采用混合采集架构：

| 来源类型 | 默认抓取方式 | 是否 RSS | 默认能拿到正文 |
| --- | --- | --- | --- |
| 媒体网站 | 标准 RSS | 是 | 通常是摘要，有时包含部分正文 |
| 微信公众号 | “今天看啥”第三方 API | 否 | 否，主要拿文章列表和原文链接 |
| Twitter/X | 网页端 API | 否 | 推文本身 |
| 网站正文 / 微信正文 | 按需页面解析 | 否 | 视目标页面和反爬限制而定 |

不要把微信公众号描述成 RSS，也不要把正文补抓描述成主流程默认能力。

## 1. 媒体网站：标准 RSS

默认方式：
- 在 `sources.yaml` 中配置 `type: rss` 和 feed URL
- 抓取层请求 feed
- 使用 RSS 解析器提取标题、链接、作者、发布时间、摘要或 feed content
- 统一入库

特点：
- 最标准、最直接
- 通常能拿到标题、链接和摘要
- 部分 feed 会返回部分正文
- 稳定性通常高于网页解析

### 英文 RSS / 海外媒体

适合获取国际动态、融资、组织变化、基础设施和自动驾驶新闻。

典型来源：
- TechCrunch AI
- The Verge AI
- Ars Technica AI
- Bloomberg Technology
- Bloomberg AI
- Financial Times Tech
- Reuters Tech
- WSJ Tech
- Electrek
- InsideEVs
- The Information

价值：
- 时效强
- 原始信息更早
- 海外头部公司和资本市场信息更完整

### 中文 RSS / 中文媒体

适合中文快讯、中文读者直读、国内公司动态。

典型来源：
- 机器之心
- 量子位
- 36氪 AI

价值：
- 中文可直接消费
- 更适合日报直推
- 对国内新闻更敏感

## 2. 微信公众号：“今天看啥”第三方 API

默认方式：
- 在 `sources.yaml` 中为公众号配置 `type: jintiankansha` 和公众号 `slug`
- 调用“今天看啥”接口：
  `http://www.jintiankansha.me/api3/query/get_topics_by_one_column`
- 请求参数包括 `user`、`token`、`slug`
- 从返回结果中提取文章列表、发布时间和公众号原文链接 `original_url`
- 统一入库

能力边界：
- 这不是 RSS
- 这不是直接爬取 `mp.weixin.qq.com` 正文
- 接口主要提供文章目录和原文链接，`content` 通常为空
- 需要正文时，再针对 `original_url` 单独做页面解析

适合行业拆解、人物访谈、深度复盘和本土创业观察。

### 深度解读源

以下来源应按公众号 `slug` 映射配置，而不是当作 RSS URL：

典型来源：
- 51CTO技术栈
- AI前线
- 智能涌现
- 量子位(公众号)
- 新智元
- 自动驾驶之心
- 九章智驾
- 智驾最前沿
- 焉知智能汽车
- XR Vision
- 宝玉AI
- 晚点LatePost
- AI寒武纪
- Founder Park
- 海外独角兽
- Z Finance
- 十字路口Crossing
- 硅谷科技评论
- Z Potentials

价值：
- 深度更强
- 适合周报和管理层材料
- 能补足中文语境与产业视角

## 3. Twitter/X：网页端 API

默认方式：
- 使用独立的 Twitter/X 监控流程
- 使用浏览器 Cookie，例如 `auth_token`、`ct0`
- 配合网页端 Bearer Token 调用 Twitter/X GraphQL 或 Web 接口
- 抓取监控账号的推文内容、链接和发布时间后统一入库

能力边界：
- 这不是 RSS
- 这不是简单 HTML 页面解析
- 更接近网页端 API 抓取
- 依赖 Cookie，对登录状态、接口变化和风控更敏感

适合追踪一手官方动态和早期信号。

典型对象：
- 官方：OpenAI、Anthropic、Google DeepMind、xAI、NVIDIA、Meta AI、Mistral、DeepSeek
- 人物：Sam Altman、Elon Musk、Karpathy、François Chollet、Jim Fan
- 自动驾驶 / 机器人：Tesla、Waymo、Unitree、Figure
- Agent 生态：LangChain、Cursor、Cognition Labs
- 信息挖掘者 / KOL：Tibor Blaho、AK、宝玉、Dotey、歸藏

价值：
- 最快
- 适合发现新品、功能上线、论文线索
- 适合作为线索源，再回查官方页面或主流媒体

## 4. 网站正文 / 微信正文：按需页面解析

主抓取流程默认先收集新闻条目和原文链接，不要求每条都抓正文。

需要补充正文时：
- 访问媒体文章页或 `mp.weixin.qq.com` 原文链接
- 对 HTML 做正文提取
- 微信文章需考虑反爬和页面可达性
- 将补抓正文视为后处理，不要和来源发现混在一起

## 5. manual_pending 源

当用户指定了新来源但尚未补全 slug / RSS / API 信息时：
- 先记录来源名
- 标记为 `manual_pending`
- 默认 `active: false`
- 后续补齐映射后再启用

## 来源使用原则
- 原始 / 官方源优先于转述源
- 主流媒体优先于自媒体
- 周报可用深度解读源，但关键事实最好回查原始信源
- 抓取方式按来源类型选择，不要默认所有来源都能转成 RSS
- 抓到链接不等于抓到正文；输出前确认当前数据是否真的包含正文
