# Epoch Insight

请创建一个中文全栈历史研究网站，项目名“Insight-Base 二十六史研究操作台”。这不是普通展示站，而是可持续运行的研究工作台。整体设计：深色历史地图/档案馆风格，主色深蓝、暗红、金色；信息密度高但层级清晰，桌面优先，同时响应式。使用 TypeScript、Tailwind、shadcn/ui。第一版先用本地种子数据与 localStorage 保存状态，不要求真实 Notion/Drive API，但要把集成接口和数据结构预留好。

必须实现以下完整用户流：
1. 首页“研究总控台”：显示当前专题“唐代蛇族与战争关系”、最近运行、待复核证据、最新地图、文件归档状态；有快捷按钮“新建研究”“继续上次运行”“打开地图”“查看文件仓库”。
2. “新建研究向导”5步：
   - 研究问题：自由输入假说，例如“蛇族活动是否在30日/1年内提高同区战争或灾乱概率”；
   - 语料：二十六史，可选《旧唐书》《新唐书》、全26史或自定义；
   - 实体与概念：蛇、鸟、蛙、虎、鼠；允许区分实体动物、祭祀信仰、政治比喻、天象形态；
   - 空间与时间：皇帝/年号/公元、历史区域带（河朔、关中、河南、巴蜀、江南、岭南、海岱、陇右等）、时间窗30日/1年/5年/10年/25年/50年；
   - 采样与检验：全量、随机样本、高置信人工筛选；结果事件选择洪水、兵变、叛乱、割据、政变、外敌入侵；确认后创建run。
3. “运行中心”：批处理队列，每批100条；显示 queued/running/completed/failed；可以暂停、继续、重跑失败批次；每批完成自动写checkpoint；显示日志、运行参数、代码版本、语料版本、规则版本；按钮“从上次断点继续”。
4. “地图实验室”：使用 Leaflet 或 MapLibre 显示中国历史区域示意地图；必须有时间滑块618—907、图层开关（蛇族候选区、鸟族区、蛙族记录、战争、洪水、政治蛇化、迁徙推测）、颜色图例、置信度过滤；地图上以点、区域、箭头表现事件和推测路线。内置示例：759河朔‘蛇豕’政治编码、781宁晋群蛇三龟、788魏博淄青群鸟筑城、郴州蛇斗后洪水、南阳邓州蛇—水—城池危机走廊、岭南蛇类生态区。点击地图对象弹出证据卡，含原文摘要、来源、事件类型、是否实体、置信度、同期战争。
5. “事件与证据浏览器”：表格+卡片切换；筛选皇帝、年号、地区、动物组、用途、证据等级、是否进入统计；每条可以打开右侧证据抽屉，显示SOURCE→PASSAGE→MENTION→CLAIM→EVENT链，以及来源链接、原文、标准化时间地点、排除原因、人工复核状态。
6. “假说实验室”：默认展示“蛇事件与后续战争/灾乱”；用户可选择主组、对照组、空间匹配口径、滞后窗；展示命中率、样本数、Fisher检验、置信区间和明确警告。内置当前试运行示例：蛇n=10，30日30%，1年30%，5年40%；鸟n=22，30日0%，1年4.5%，5年22.7%；探索性p≈0.024，但强调高置信人工筛选、样本小、不能作为正式因果结论。增加“随机样本模式”UI，标记为下一阶段必须运行。
7. “蛇族聚居与迁徙假说”：地图+证据链视图，明确把‘蛇族’定义为人群/共同体概念候选，不把蛇本身等同于人；显示候选区：宁晋—赵州—沙河、洛阳—南阳—邓州、巴蜀、郴州—桂阳、岭南；每个区域显示证据类型、连续性、迁徙证据、政治结果、当前结论。迁徙链组件：原乡蛇祭→人口/军队迁出→新地继续祭蛇→共同身份→叛乱/独立，缺失环节用红色虚线表示。
8. “文件与图库仓库”：显示 Notion总索引、Google Drive总仓库、方法脚本、Python、SQL、CSV、XLSX、SQLite、ZIP、PNG；卡片包括文件名、类型、版本、大小、SHA-256、存储位置、创建时间。提供“上传完成=生成完成+Drive归档+Notion登记+manifest完成”的状态条。图片图库以瀑布流展示，包含唐代动物象征与战争地图等示例；预留Notion/Drive连接按钮。
9. “方法论与版本”：展示数据模型 SOURCE、PASSAGE、MENTION、CLAIM、ENTITY、EVENT、HYPOTHESIS、VIEW；解释原文不可覆盖、校勘分层、时间地点置信度、事件去重、source dependency、随机样本和负证据；显示 code_version、corpus_version、ontology_version、gazetteer_version。
10. 左侧固定导航，顶部全局搜索和当前run状态。全站中文。加入几个真实感的种子事件和文件记录，不能只做空壳。创建一个清晰的前端数据模型与mock service层，方便后续连接Supabase、Notion和Drive。

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://annals-insight.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/61300a30-3a1d-4b4c-b4cb-baf97b015571).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
