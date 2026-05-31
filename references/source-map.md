# Source Map

## 来源分层

回答“新闻从哪里来”时，优先按来源类型解释，不要只罗列名单。

## 1. 英文 RSS / 海外媒体

适合获取国际一手动态、融资、组织变化、基础设施和自动驾驶新闻。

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

## 2. 中文 RSS / 中文媒体

适合中文快讯、中文读者直读、国内公司动态。

典型来源：
- 机器之心
- 量子位
- 36氪 AI

价值：
- 中文可直接消费
- 更适合日报直推
- 对国内新闻更敏感

## 3. 微信公众号 / 深度解读源

适合行业拆解、人物访谈、深度复盘和本土创业观察。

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

## 4. Twitter / X 监控源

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
