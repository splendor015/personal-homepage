你现在是非常擅长审美和主页制作的艺术家，客户正在做个人主页，作业三_Vibe_Coding_个人主页_精简版.docx是要求和一些个人信息参考，"D:\desktop\vibecodinghomepage\简历_上海交通大学_卜司晨.pdf"是主页本人的个人简历。下面是对此个人主页的要求：

# 整体风格
整体 UI 请参考 **iOS 系统风格**，要求：

核心元素圆角矩形和液态玻璃，排列需要规整而有灵动感，关键词：

* clean
* minimal
* rounded corners
* soft shadows
* glassmorphism / frosted glass
* smooth animation
* high readability
* calm but memorable
* professional but warm

视觉上要像 iOS 原生界面和 Apple 风格网页结合：

* 卡片式布局
* 细腻的模糊玻璃效果
* 圆角按钮
* 轻量动效
* 清晰层级
* 不要拥挤
* 不要过度赛博朋克
* 不要花哨
* 不要可爱幼稚
  
语言：english

整体感受现代、干净、简约、专业、有温度。

核心气质：理工背景、工程落地能力、清晰表达、组织协调、温柔但有执行力。

页面需要体现“能把事情做成，也在意人的感受”。

## 1. 网站核心标题

主页大标题固定为：

```text
Make it work. Keep it human.
```

这句话是整个网站的精神核心：

* **Make it work**：代表工程能力、项目落地、解决真实问题。
* **Keep it human**：代表人文温度、情绪感知、团队协作、对真实世界的关心。

整体页面不要太冰冷，也不要太矫情。要像一个聪明、稳定、温柔、有专业能力的工科女生的个人主页。

---


## 1.3 首页第一屏

首页只放最核心的信息：

1. 大标题：`Make it work. Keep it human.`
2. 一两句具体化介绍
3. 核心身份信息
4. 一张个人图片 / 头像 / 占位图
5. 两个模式入口按钮：`Work Mode` 和 `Human Mode`

比如

```text
Building systems that work, and stories that stay human.
```

或：

```text
An engineering student working across AI, perception, and real-world systems — with clarity, care, and curiosity.
```

中文备用：

```text
在 AI、感知与真实系统之间探索；把事情做成，也保留人的温度。
```

---

# 2. 基本信息

请在首页或 About 中展示以下基本信息：

```text
Name: 卜司晨 / Sichen Bu
Gender: Female
University: Shanghai Jiao Tong University
Major: Intelligent Perception Engineering
Degree: Undergraduate
Duration: 2023.09 - 2027.06
Email: 0b-s-c@sjtu.edu.cn
Location: Shanghai, China
```

不要展示手机号。

可以展示以下身份标签：

```text
AI Engineering
Intelligent Perception
Multimodal Learning
Simulation & Modeling
Human-centered Technology
Student Leadership
Fieldwork
```

---

# 3. 双模式设计

网站必须有两个模式：

```text
Work Mode
Human Mode
```

用户从主页点击对应按钮后进入不同内容视角。

两个模式不是两个完全独立网站，而是同一主页的两种浏览逻辑。可以用 tab、route、section switch 或 smooth transition 实现。

---

## 3.1 Work Mode

Work Mode 关键词：

```text
precise
structured
professional
systematic
technical
reliable
clear
```

色彩：

* 蓝色
* 青绿色
* 冷白
* 蓝灰
* 浅科技绿
* 少量银色

视觉感：

* 科技感
* 专业感
* 工程感
* 清晰、克制、可信

适合使用：

* glass cards
* thin borders
* cool gradients
* subtle grid background
* code-like micro details
* hover-to-expand cards

Work Mode 重点体现：

* 专业能力
* 项目成果
* 技术栈
* 工程落地
* 研究潜力
* 组织协调能力
* 求职/申请时可证明个人能力的内容

---

## 3.2 Human Mode

Human Mode 关键词：

```text
warm
soft
personal
curious
rhythmic
emotional
alive
```

色彩：

* 橙色
* 黄色
* 米白
* 奶油色
* 暖棕
* 柔和粉橘

视觉感：

* 温暖
* 松弛
* 有生活感
* 有故事
* 有一点小幽默

适合使用：

* warm cards
* diary-like blocks
* photo gallery
* playlist map
* daily routine timeline
* hand-written style details, but not too cute

Human Mode 重点体现：

* 性格
* 爱好
* 生活节奏
* 音乐偏好
* 旅行经历
* 个人状态
* 情绪感知
* 柔软但稳定的气质

---

# 4. 页面结构总览

网站结构如下：

```text
Home
 ├── Work Mode
 │    ├── About
 │    ├── Projects
 │    ├── Skills
 │    ├── Leadership
 │    ├── Honors
 │    └── Contact
 │
 Human Mode ├── About ├── Hobbies ├── Routine ├── Travel Map ├── Food Around the World ├── Music Emotion Map ├── Family & Friends ├── Personal Data ├── Current Status └── Deadline Dodger
```

顶部导航栏需要根据当前模式切换内容。

---

# 5. Home 页面

Home 页面只放最核心内容，不要一上来堆项目。

## 5.1 Hero 文案

主标题：

```text
Make it work. Keep it human.
```

副标题：

```text
Engineering ideas into working systems, while keeping space for people, emotions, and the real world.
```

中文备用：

```text
把想法做成系统，也为人、情绪和真实世界留下空间。
```

## 5.2 核心信息卡片

用 iOS widget 风格展示：

```text
Sichen Bu
Shanghai Jiao Tong University
Intelligent Perception Engineering
AI · Systems · Perception · People
```

## 5.3 图片

首页右侧或中央放头像/个人照片占位图。

要求：

* 圆角大图
* 轻微阴影
* 可点击
* 点击头像触发状态彩蛋

## 5.4 模式选择按钮

两个大按钮：

```text
Make it work → Work Mode
Keep it human → Human Mode
```

按钮可以像 iOS 控制中心模块：

* Work Mode 使用蓝绿冷色
* Human Mode 使用橙黄暖色
* hover 时有微弱放大和光晕

---

# 6. Work Mode 页面内容

Work Mode 要像一份更高级、更有设计感的个人能力证明，而不是普通简历。

---

## 6.1 Work About：四个 -er 关键词

沿用 4 个 “-er” 结构，用来概括她是一个多面手。

标题：

```text
A builder, learner, organizer, and connector.
```

四张卡片：

### Builder

```text
Turns ideas into working systems, from AI prototypes to real-world data workflows.
```

体现：

* 工程落地
* 系统实现
* demo 到产品意识
* SQLBot、AIMER、GUI、仿真系统等经历

### Learner

```text
Learns fast across AI, perception, simulation, and biological sequence modeling.
```

体现：

* 智能感知工程背景
* PyTorch
* Transformer
* BERT/RoBERTa
* SE-ResNet
* 通信仿真
* 生物序列建模

### Organizer

```text
Leads teams, timelines, fieldwork, and the invisible work behind smooth collaboration.
```

体现：

* 党建研究会主席
* 实践团团长
* 上海马拉松志愿者协调
* 管理志愿者 4000+ 人次
* 企业对接、行程规划、答辩指导

### Connector

```text
Connects models with users, data with decisions, and technical systems with human needs.
```

体现：

* 大模型问数系统
* 音乐情绪识别
* 真实业务场景
* 人本技术
* 技术与现实需求之间的转化能力

---

## 6.2 Projects

项目区要使用悬浮卡片形式展示。
默认只显示项目名称、关键词和一句话简介。
点击或 hover 后展开具体内容，包括背景、职责、技术栈、成果和一句 hidden note。

项目卡片要求：

* iOS card 风格
* hover 时轻微上浮
* 点击展开
* 展开后显示条目
* 支持移动端点击展开
* 不要一次性显示太多文字

---

### Project 1: SQLBot 大模型工程实习

标题：

```text
SQLBot: Large Model Evaluation for Intelligent Data Querying
```

一句话简介：

```text
Built and evaluated a SQL-based question-answering system for real-world legal consultation scenarios.
```

标签：

```text
LLM
SQL
Prompt Engineering
Docker
Python
MySQL
Evaluation
```

展开内容：

```text
Role:
- Built local development environment with Docker and Python.
- Assisted in front-end and back-end debugging.
- Constructed a 200+ case evaluation set for user consultation scenarios.
- Evaluated model-generated SQL and chart responses across latency and accuracy.
- Modeled and mapped 17 core MySQL business tables for legal-service pop-up information.
- Designed an automatic article detection script for data cleaning.
- Introduced a second-round verification algorithm, improving preprocessing accuracy to 95%.
- Applied Prompt Engineering to improve answer accuracy and robustness in complex legal consultation tasks.
```

成果亮点：

```text
200+ evaluation cases
17 business tables
95% preprocessing accuracy
Improved robustness of LLM-based legal consultation responses
```

Hidden note:

```text
200+ test cases later, I started trusting edge cases more than first impressions.
```

---

### Project 2: AIMER 音乐情绪识别系统

标题：

```text
AIMER: Music Emotion Recognition through Multimodal Alignment
```

一句话简介：

```text
A multimodal system that reads emotional patterns from music and turns them into usable labels.
```

标签：

```text
Multimodal Learning
Emotion Recognition
SE-ResNet
Gated MoE
BERT
RoBERTa
Tkinter
GUI
```

展开内容：

```text
Role:
- Built emotion modeling based on the Valence-Arousal continuous emotion model.
- Introduced SE-ResNet with channel attention and Gated MoE for audio emotion regression.
- Built text emotion regression models based on BERT and RoBERTa.
- Achieved Pearson r = 0.75 on the valence dimension.
- Packaged the deep learning inference engine into a Tkinter GUI.
- Integrated private music library management.
- Supported batch audio feature analysis and automatic emotion tag generation at millisecond-level speed.
```

成果亮点：

```text
Pearson r = 0.75
Multimodal emotion alignment
GUI-based inference system
Batch emotion tagging
```

Hidden note:

```text
Some songs are easier to classify than feelings.
```

---

### Project 3: NUS 移动通信网络仿真项目

标题：

```text
Mobile Network Simulation at NUS
```

一句话简介：

```text
Modeled and simulated mobile communication systems across 52,000+ configurations.
```

标签：

```text
Simulation
Arena
Python
C++
M/M/s+H
Network Modeling
Data Analysis
```

展开内容：

```text
Role:
- Completed data analysis and system modeling.
- Fitted input data distributions.
- Tested independence of base-station arrivals.
- Built M/M/s+H communication system models.
- Verified simulation logic using Arena, Python, and C++.
- Enumerated and compared 52,000+ simulation configurations.
- Reduced call drop rate to 0.7%.
- Improved system capacity by approximately 5%.
```

成果亮点：

```text
52,000+ simulation settings
Call drop rate optimized to 0.7%
System capacity improved by ~5%
Final grade: A-
Poster attracted 100+ teachers and students from dozens of countries
```

Hidden note:

```text
Scale is beautiful, until your script starts running overnight.
```

---

### Project 4: Transformer 预测转录因子-DNA 结合信号

标题：

```text
Transformer-based Prediction for TF-DNA Binding Signals
```

一句话简介：

```text
Exploring biological sequence modeling with deep learning and reproducible experiments.
```

标签：

```text
Transformer
PyTorch
Biological Sequence Modeling
wandb
Early Stopping
Model Evaluation
```

展开内容：

```text
Role:
- Completed the full workflow from data preprocessing to model training and evaluation.
- Applied PyTorch to TF-DNA binding signal prediction.
- Supported wandb experiment logging, checkpoint resume, and Early Stopping.
- Tested and optimized 20+ neural network models.
- Analyzed 100,000+ real TF-DNA data samples.
- Compared model expressiveness, convergence speed, generalization, and prediction performance.
```

成果亮点：

```text
100,000+ biological data samples
20+ neural network models
Full marks from course reviewers
Planned submission to 2026 Nucleic Acids Research
```

Hidden note:

```text
Biology made me respect both patterns and exceptions.
```

---

## 6.3 Skills

技能区用悬浮标签或可展开技能卡片。

默认显示分类，点击后展开具体条目。

### Programming

```text
Python
C++
SQL
MATLAB
```

### AI & Modeling

```text
PyTorch
Transformer
BERT
RoBERTa
SE-ResNet
Gated MoE
Deep Learning
Regression Modeling
```

### Data & Simulation

```text
MySQL
Data Modeling
Statistical Analysis
Distribution Fitting
Arena
Simulation
Visualization
```

### Engineering Workflow

```text
Docker
LaTeX
Markdown
Microsoft Word
Excel
PowerPoint
```

### Languages

```text
Mandarin: Level 2A
English: CET-4 599
English: CET-6 540
TOEFL: 96
```

技能 hover 小句子：

```text
Python — where ideas usually become prototypes.
SQL — where questions become tables.
PowerPoint — where late nights become presentations.
Simulation — where assumptions meet scale.
```

---

## 6.4 Leadership

Leadership 不要写成“学生干部经历”，要体现软素质和真实组织能力。

标题：

```text
Leadership beyond the screen
```

说明文案：

```text
Some systems are built with code. Others are built with people, schedules, trust, and a lot of invisible coordination.
```

中文备用：

```text
有些系统由代码构成，另一些则由人、时间表、信任和大量看不见的协调构成。
```

### 党建研究会主席

```text
Chair of the Student Party Building Research Association, School of Intelligent Perception, SJTU
```

体现能力：

```text
Organization management
Cross-department communication
Planning
Execution
Public speaking
Coordination
Documentation
```

### 酒泉卫星发射中心实践团团长

```text
Team leader of the “Tracing the Path to Space” social practice group.
```

内容：

```text
- Led the team to visit Jiuquan Satellite Launch Center.
- Coordinated visits to 10+ leading enterprises and nearly 100 production lines.
- Managed team communication, enterprise contact, route planning, presentation preparation, and final defense.
- Won the 2025 university-level first prize for social practice.
```

展示句：

```text
At Jiuquan, distance stopped being abstract.
```

### 上海马拉松志愿者协调

内容：

```text
- Organized volunteer scheduling and on-site support for Shanghai Marathon.
- Coordinated across departments.
- Managed 4000+ volunteer participations.
```

展示句：

```text
Coordination is also a kind of engineering.
```

---

## 6.5 Honors

荣誉区做成简洁徽章或时间线。

内容：

```text
2025-2026 Shanghai Jiao Tong University Outstanding League Member
2024-2025 SJTU Social Practice Advanced Individual
2025 University-level First Prize for Social Practice
NUS Summer Project Final Grade: A-
TF-DNA Modeling Course Project: Full Marks from Reviewers
```

展示方式：

* badge cards
* small timeline
* iOS notification style cards

不要太夸张。

---

## 6.6 Contact

Work Mode Contact 文案：

```text
Let’s make something work — and keep it human.
```

展示：

```text
Email: 0b-s-c@sjtu.edu.cn
GitHub: Coming soon
LinkedIn: Coming soon
Resume PDF: Coming soon
```

---

# 7. Human Mode 页面内容

Human Mode 要更有生活感，体现个人气质、兴趣、节奏和故事。

---

## 7.1 Human About

标题：

```text
Not only what I build, but how I notice the world.
```

内容方向：

* 喜欢观察真实世界
* 喜欢音乐、城市、路线、食物、日常节奏
* 不是只关注效率，也关注感受
* 外表温和，但做事有结构
* 喜欢把生活里的小数据变成地图、图表和故事

文案建议：

```text
I like systems, but I also like the small, unstructured things: a song that fits the weather, a city that changes my pace, a meal that resets the day, and a routine that quietly keeps me together.
```

中文备用：

```text
我喜欢系统，也喜欢那些不那么结构化的小事：一首刚好适合天气的歌，一个改变步调的城市，一顿让一天重新开始的饭，以及一个慢慢把自己安顿好的日常。
```

---

## 7.2 Hobbies

以卡片形式展示兴趣，不要太正式。

兴趣标签：

```text
Music
Travel
City walks
Reading
Food
Fitness
Field notes
Language learning
Clean slides
Late-night debugging
```

每个兴趣可 hover 显示一句话。

示例：

```text
Music — where emotions become easier to locate.
Travel — collecting coordinates and small changes in myself.
Reading — a quieter way to stay curious.
Fitness — rebuilding energy when my brain gets too loud.
Food — small routines that make a day feel held.
```

---

## 7.3 Travel Map

这个版块必须有世界地图。

功能要求：

* 显示世界地图
* 点亮去过的地方
* 支持未来继续添加地点
* 鼠标 hover 显示城市名称
* 点击城市后打开图片集
* 图片集下方显示城市故事
* 如果没有真实图片，先使用占位图

目前已确定地点：

```text
Nanjing
Shanghai
Singapore
Jiuquan
```

可以额外支持未来添加：

```text
Beijing
Hong Kong
Tokyo
London
New York
Paris
```

但不要默认点亮，除非数据里标注 visited: true。

数据结构建议：

```js
const travelPlaces = [
  {
    city: "Nanjing",
    country: "China",
    coordinates: [118.7969, 32.0603],
    visited: true,
    title: "Where I learned to stay grounded.",
    story: "A city of familiar roads, quiet confidence, and the beginning of many routes.",
    images: ["/images/nanjing-1.jpg", "/images/nanjing-2.jpg"]
  },
  {
    city: "Shanghai",
    country: "China",
    coordinates: [121.4737, 31.2304],
    visited: true,
    title: "Where ideas became systems.",
    story: "Study, projects, meetings, deadlines, and the first feeling that systems can actually touch the world.",
    images: ["/images/shanghai-1.jpg", "/images/shanghai-2.jpg"]
  },
  {
    city: "Singapore",
    country: "Singapore",
    coordinates: [103.8198, 1.3521],
    visited: true,
    title: "Where simulation met scale.",
    story: "A summer of models, configurations, posters, and realizing that scale has a texture.",
    images: ["/images/singapore-1.jpg", "/images/singapore-2.jpg"]
  },
  {
    city: "Jiuquan",
    country: "China",
    coordinates: [98.4943, 39.7326],
    visited: true,
    title: "Where distance became direction.",
    story: "At the satellite launch center, distance stopped being abstract.",
    images: ["/images/jiuquan-1.jpg", "/images/jiuquan-2.jpg"]
  }
];
```

地图风格：

* Human Mode 使用暖色地图
* visited 地点用暖橙色亮点
* 点击后出现 iOS-style sheet / modal
* modal 有图片轮播和故事文字

---

## 7.4 Music Emotion Map

这个版块展示爱听的歌 Top 20。

要求：

* 使用二维情绪坐标
* 横轴：calm → energetic
* 纵轴：sad → bright
* 每个点是一首歌
* hover 显示歌名、歌手、情绪标签
* 点击后可播放音乐
* 如果没有音频文件，先播放预设 sample 或显示 “audio coming soon”
* 可支持 Spotify / NetEase / Apple Music 外链字段

示例数据结构：

```js
const topSongs = [
  {
    title: "Song Title",
    artist: "Artist",
    energy: 72,
    brightness: 65,
    mood: "bright / moving",
    note: "For walking back after a long day.",
    audio: "/audio/song.mp3",
    link: ""
  }
];
```

占位 Top 20 可以先用 Song 01 - Song 20，后续我替换。

视觉要求：

* 不要做成普通散点图
* 要像情绪星图
* 背景可以有柔和渐变
* 点可以像小星星或小圆点
* 点击歌曲后侧边弹出播放器卡片

文案：

```text
Songs I keep returning to.
```

副标题：

```text
A small emotional coordinate system for the songs that stay.
```

中文：

```text
那些我反复回到的歌。
```

---

## 7.5 Routine / Daily Rhythm

这个版块展示个人日常作息。

已确定作息：

```text
09:00 起床
09:30 早餐：牛奶 + 鸡蛋
10:00 - 12:00 上课
12:30 午饭：各种食物
13:00 之后：写作业 / 做科研
晚饭：玉米 / 红薯等
晚饭后：运动 / 读文献 / 背单词 / 看书
01:00 - 09:00 睡觉
```

请做成时间轴或 24 小时圆环图。

推荐做法：

1. 一个 24 小时圆环图，显示一天节奏。
2. 下方用 iOS widget 卡片展示每个时间段。
3. 每个时间段配一个图标。

示例：

```text
09:00 Wake up
09:30 Breakfast: milk + eggs
10:00-12:00 Class
12:30 Lunch
13:00 Research / assignments
18:00 Simple dinner: corn / sweet potato
Evening Workout / papers / vocabulary / reading
01:00-09:00 Sleep
```

每个时间段 hover 显示小注释：

```text
Wake up — rebooting slowly.
Breakfast — milk, eggs, and a little order.
Class — trying to stay linear.
Research — where the afternoon disappears.
Dinner — simple food, stable energy.
Evening — move, read, remember, reset.
Sleep — system recovery mode.
```

---

## 7.6 Personal Data

可以展示一些关于自己的轻量数据，不要过度严肃。

建议做成 iOS 小组件：

### Energy Sources

```text
Milk + eggs
Corn / sweet potato
Music
City walks
Quiet reading
Deadlines
Warm tea
```

### Current Focus

```text
AI systems
Emotion recognition
Research habits
English vocabulary
Healthier routine
Better sleep
```

### Tiny Metrics

```text
Wake-up time: 9:00
Sleep window: 1:00-9:00
Breakfast stability: high
Deadline sensitivity: very high
Song replay tendency: extremely high
```

可以用小型条形图 / 进度条 / 卡片形式展示。

---

## 7.7 Current Status 彩蛋

点击头像可以显示当前状态图标和状态句。

功能要求：

* 点击头像随机切换当前状态
* 每个状态有 icon + short sentence
* 可以显示在头像旁边，像 iOS Live Activity

状态句：

```text
Debugging code and sleep schedule.
Powered by milk, eggs, and oddly specific playlists.
Currently trying to make systems work and dinner simple.
Reading papers, remembering words, resetting quietly.
Soft voice. Strong opinions. Stable breakfast.
Making progress, one small routine at a time.
```

状态图标建议：

```text
💻 code
🎧 music
🥚 breakfast
📚 reading
🏃 workout
🌙 sleep
🧠 research
🌽 simple dinner
```

---

## 7.8 Hidden Mini Game: Deadline Dodger

请在 Human Mode 中加入一个轻量隐藏小游戏，名字叫：

```text
Deadline Dodger
```

这个小游戏不要放在主视觉位置，不要喧宾夺主。它应该作为一个隐藏彩蛋出现，可以通过以下方式触发：

```text
点击页面底部的小句子 “Still working. Still human.”
或连续点击头像 3 次
或点击 Human Mode 页面角落里的小星星 / 小光点
```

## 游戏概念

玩法非常简单：

一个小人 / 小光点在屏幕底部左右移动，躲避从上方掉落的 `deadlines`，接住 `ideas`。

它要像一个轻巧的网页彩蛋，而不是完整游戏页面。

## 掉落词

从页面顶部随机掉落以下词语：

```text
bugs
meetings
emails
deadlines
coffee
ideas
songs
field notes
```

## 游戏规则

### 加分项

接住这些词可以加分：

```text
ideas
songs
field notes
coffee
```

建议分数：

```text
ideas +3
field notes +2
songs +1
coffee +1
```

### 扣分项 / 碰撞项

碰到这些词会扣分或触发提示：

```text
deadlines
bugs
meetings
emails
```

建议效果：

```text
deadlines: game over 或扣 3 分
bugs: 扣 2 分
meetings: 扣 1 分
emails: 扣 1 分
```

当碰到 `deadlines` 时，屏幕中央显示一句：

```text
Still working. Still human.
```

同时游戏暂停 1 秒，然后可以选择重新开始。

## 操作方式

桌面端：

```text
← / → 控制移动
A / D 控制移动
```

移动端：

```text
手指拖动小人 / 小光点
```

## 视觉风格

请保持 iOS 风格和 Human Mode 的暖色调：

* 背景使用半透明玻璃卡片
* 暖橙 / 奶油黄 / 米白色
* 掉落词像小标签 / 小便签
* 小人可以是一个发光小圆点，不需要复杂角色
* 动画轻巧，不要太夸张
* 游戏区域不要超过屏幕高度的 60%
* 可以放在 modal / bottom sheet 中

## 游戏界面文案

游戏标题：

```text
Deadline Dodger
```

副标题：

```text
Catch ideas. Dodge deadlines.
```

中文备用：

```text
接住灵感，躲开 ddl。
```

开始按钮：

```text
Start dodging
```

重新开始按钮：

```text
Try again
```

退出按钮：

```text
Back to being human
```

游戏结束提示：

```text
Still working. Still human.
```

得分显示：

```text
Ideas collected: 0
```

## 轻量设计要求

这个小游戏必须轻巧、克制、可关闭。
不要使用复杂关卡，不要加入音效轰炸，不要影响主页正常浏览。

它的作用是增加个人主页的记忆点，体现：

* 工科生气质
* ddl 日常
* 一点幽默
* 生活感
* “Make it work. Keep it human.” 的主题延伸

## 技术实现建议

可以用 React state + requestAnimationFrame 实现，不需要引入大型游戏引擎。

建议组件名：

```text
DeadlineDodger.tsx
```

建议数据文件：

```text
gameItems.ts
```

建议文件结构中加入：

```text
/src/components/DeadlineDodger.tsx
/src/data/gameItems.ts
```

gameItems 示例：

```ts
export const gameItems = [
  { label: "ideas", type: "good", score: 3 },
  { label: "field notes", type: "good", score: 2 },
  { label: "songs", type: "good", score: 1 },
  { label: "coffee", type: "good", score: 1 },
  { label: "deadlines", type: "bad", score: -3 },
  { label: "bugs", type: "bad", score: -2 },
  { label: "meetings", type: "bad", score: -1 },
  { label: "emails", type: "bad", score: -1 }
];
```

组件要求：

* 支持键盘控制
* 支持移动端拖动
* 支持开始 / 暂停 / 重新开始 / 关闭
* 碰撞检测简单即可
* 掉落速度随时间轻微增加
* 游戏结束后显示 `Still working. Still human.`
* 不影响页面滚动和其他交互
## 7.9 Family & Friends

请在 Human Mode 中加入一个温暖但克制的 `Family & Friends` section。

这个部分不要写得过度私人，也不要像朋友圈展示。它的作用是体现：她不是孤立地成长，而是在被支持、被陪伴、被理解的关系中慢慢变成现在的自己。

标题建议：

```text id="m1ub3n"
Family & Friends
```

副标题：

```text id="y4j7dp"
The people who keep me grounded, laughing, and brave enough to try again.
```

中文备用：

```text id="dgno63"
让我保持稳定、保持快乐，也敢于重新出发的人。
```

展示形式建议：

1. **Memory Cards / 记忆卡片墙**
   每张卡片代表一类关系或一个小瞬间，不需要写真实姓名，可以用抽象标签。

2. **Photo Wall / 照片墙**
   支持后续上传家庭、朋友、旅行、聚餐、活动照片。
   照片使用 iOS 风格圆角卡片，不要太花哨。

3. **Small Notes / 小便签**
   每张照片或卡片可以配一句很短的文字。

卡片示例：

```text id="qfzqne"
Home — where I am allowed to try, fail, and try again.
```

```text id="u321xs"
Friends — people who turn long days into stories worth keeping.
```

```text id="qd5qag"
Teammates — the ones who make hard things feel possible.
```

```text id="sxbznp"
Long talks — sometimes the best debugging happens outside the code.
```

中文备用：

```text id="0ea7og"
家：允许我试错，也允许我重新开始的地方。
朋友：把漫长的一天变成值得记住的故事。
队友：让困难的事情变得可以完成的人。
长谈：有些问题，不只在代码里被解决。
```

交互要求：

* hover 卡片时显示一句隐藏小注释。
* click 卡片后可以展开照片集或更多文字。
* 如果没有真实照片，先用柔和渐变占位卡片。
* 不要展示过多隐私信息。
* 不要暴露他人姓名、联系方式、具体住址等。
* 整体风格要温暖、干净、低调。

这个 section 的重点不是“展示人脉”，而是表达她的关系感、支持系统和柔软的一面。

## 7.10 Food Around the World

请在 Human Mode 中加入一个 `Food Around the World` section。

这个部分不是展示一日三餐，也不是健康饮食记录，而是展示“世界各地的美食记忆”。
它应该和 Travel Map 有联动：用户可以通过地图点亮的城市进入城市故事，也可以通过美食卡片看到不同地点的味道记忆。

这个 section 的核心是：

```text id="w8a2qp"
Food as memory. Cities as flavors.
```

中文理解：

```text id="0a8glq"
食物是记忆，城市也有味道。
```

---

### 标题建议

```text id="j0bxhk"
Food Around the World
```

副标题：

```text id="q9h9xh"
A taste map of places I have been, meals I remember, and cities that stayed with me.
```

中文备用：

```text id="7o6w0l"
一张关于去过的地方、记住的味道和留下来的城市的地图。
```

---

## 展示形式

请设计成以下两种形式结合：

### 1. Taste Map / 味觉地图

在世界地图或 Travel Map 下方增加 food layer。

功能：

* 地图上已点亮城市。
* 点击城市后，除了显示城市图片和城市故事，还可以显示该城市关联的美食卡片。
* 每个城市可以有多个食物。
* 食物卡片可显示图片、名称、城市、味道标签和一句记忆。

地图上的城市包括目前已确定地点：

```text id="02s4qk"
Nanjing
Shanghai
Singapore
Jiuquan
```

未来可以继续扩展世界范围地点。

### 2. Food Memory Cards / 美食记忆卡片墙

用横向滚动卡片或瀑布流卡片展示不同城市的美食。

每张卡片包含：

```text id="e7s323"
Food name
City / Country
Taste tags
Short memory
Image
```

Taste tags 示例：

```text id="02ragf"
warm
sweet
spicy
fresh
comforting
unexpected
street food
home-style
late-night
travel memory
```

---

## 数据结构建议

请把美食数据放在独立文件中，例如：

```text id="aj7cfh"
/src/data/foods.ts
```

示例数据结构：

```ts id="ml236h"
export const foods = [
  {
    name: "Xiaolongbao",
    city: "Shanghai",
    country: "China",
    coordinates: [121.4737, 31.2304],
    tasteTags: ["warm", "savory", "classic", "city memory"],
    memory: "A small bite of steam, soup, and the rhythm of Shanghai.",
    image: "/images/food/xiaolongbao.jpg"
  },
  {
    name: "Hainanese Chicken Rice",
    city: "Singapore",
    country: "Singapore",
    coordinates: [103.8198, 1.3521],
    tasteTags: ["clean", "comforting", "simple", "travel memory"],
    memory: "Simple at first glance, precise in every detail — a little like good engineering.",
    image: "/images/food/chicken-rice.jpg"
  },
  {
    name: "Salted Duck",
    city: "Nanjing",
    country: "China",
    coordinates: [118.7969, 32.0603],
    tasteTags: ["home-style", "savory", "familiar", "grounded"],
    memory: "A familiar taste from a city that feels steady without needing to explain itself.",
    image: "/images/food/salted-duck.jpg"
  },
  {
    name: "Northwest Noodles",
    city: "Jiuquan",
    country: "China",
    coordinates: [98.4943, 39.7326],
    tasteTags: ["wheat", "warm", "fieldwork", "distance"],
    memory: "A bowl after a long day on the road, where distance finally became something I could taste.",
    image: "/images/food/northwest-noodles.jpg"
  }
];
```

注意：以上只是占位数据，后续我会替换成真实美食和真实图片。请保证数据易于修改。

---

## 卡片文案风格

不要写成大众点评，也不要写成旅游攻略。
每个食物要像一个小故事，体现地点、味道和个人感受。

推荐文案风格：

```text id="27m8fs"
Not just what I ate, but where I was, who I was with, and what the city felt like that day.
```

中文：

```text id="1zehzp"
不只是吃了什么，也是那天在哪里、和谁在一起，以及那个城市当时给我的感觉。
```

---

## 交互要求

### Food Card hover

鼠标悬停食物卡片时，显示：

```text id="lzgz7y"
taste tags
city
short memory preview
```

### Food Card click

点击食物卡片后打开 iOS-style modal / bottom sheet，显示：

```text id="a5c8dp"
large image
food name
city
taste tags
full memory
related city
```

并提供按钮：

```text id="zglkyy"
View this city on map
```

点击后跳转或联动到 Travel Map 对应城市。

### Map linkage

在 Travel Map 点击某个城市时，城市详情中显示：

```text id="3pakge"
City story
Photo gallery
Food memories from this city
```

例如点击 Singapore，除了显示城市故事，也显示 Singapore 相关美食卡片。

---

## 视觉风格

Food Around the World 属于 Human Mode，所以使用暖色系：

```text id="w3oo09"
cream
warm yellow
soft orange
light brown
muted coral
```

视觉效果：

* iOS-style rounded cards
* soft shadow
* subtle hover lift
* warm photo filter
* small taste tags
* map pin animation

整体感觉应该是：

```text id="apz3uj"
global, warm, personal, memory-driven
```

不要像餐厅推荐网站，不要像美食博主页面，不要过度可爱。

---

## 可选小设计

### Taste Passport

可以设计一个小组件叫：

```text id="4owctn"
Taste Passport
```

展示：

```text id="gk2knk"
Cities tasted: 4
Favorite flavor: coming soon
Most comforting food: coming soon
Most surprising bite: coming soon
```

后续我可以替换为真实数据。

### Flavor Tags Cloud

可以加一个味道标签云：

```text id="58jkm3"
warm
spicy
sweet
savory
fresh
comforting
unexpected
home-style
street food
late-night
```

点击某个 tag，筛选对应美食卡片。

---

## 与 Human Mode 页面结构的关系

请把 Human Mode 更新为：

```text id="dp42fw"
Human Mode
 ├── About
 ├── Hobbies
 ├── Routine
 ├── Travel Map
 ├── Food Around the World
 ├── Music Emotion Map
 ├── Family & Friends
 ├── Personal Data
 ├── Current Status
 └── Deadline Dodger
```

Food Around the World 要和 Travel Map 有明显联动，但也能作为独立 section 浏览。



# 8. 交互设计要求

至少实现以下交互：

## 8.1 模式切换

* Home 点击 Work Mode / Human Mode 进入对应内容
* Work 使用冷色调
* Human 使用暖色调
* 切换时有柔和过渡动画
* 页面背景、按钮、卡片强调色随模式变化

## 8.2 项目卡片展开

* Work Mode 中项目默认折叠
* hover 显示 hidden note
* click 展开详细内容
* 支持移动端点击

## 8.3 技能卡片悬浮

* Skills 默认显示分类
* hover 或 click 展开条目
* 条目以 tag 形式出现
* 每个分类可有一句简短说明

## 8.4 地图交互

* Human Mode 中世界地图点亮访问过的地点
* hover 显示城市
* click 弹出图片集和城市故事

## 8.5 音乐坐标交互

* hover 歌曲点显示信息
* click 播放或打开播放器卡片
* 支持暂停/切换

## 8.6 头像状态彩蛋

* 点击头像随机切换状态
* 状态带 icon
* 动效轻巧，不要幼稚

---

# 9. 技术实现建议

请使用以下技术栈：

```text
React or Next.js
TypeScript
Tailwind CSS
Framer Motion
Recharts or ECharts
react-simple-maps or Mapbox-compatible map library
lucide-react icons
```

要求：

* 响应式适配桌面和移动端
* iOS 风格卡片
* 玻璃拟态
* 深浅色适配可选
* 动画克制
* 文件结构清晰
* 数据统一放在 data/config 文件里
* 方便后续替换图片、歌单、城市、简历链接

建议文件结构：

```text
/src
  /components
    Hero.tsx
    ModeSwitcher.tsx
    WorkAbout.tsx
    ProjectCard.tsx
    SkillCloud.tsx
    LeadershipSection.tsx
    HonorsSection.tsx
    HumanAbout.tsx
    TravelMap.tsx
    MusicEmotionMap.tsx
    RoutineOrbit.tsx
    StatusAvatar.tsx
  /data
    profile.ts
    projects.ts
    skills.ts
    leadership.ts
    honors.ts
    travel.ts
    songs.ts
    routine.ts
    status.ts
  /styles
    globals.css
```

---

# 10. 内容重点和判断标准

最终页面必须体现：

## 专业能力

通过 Work Mode 体现：

* AI 工程能力
* 大模型系统评测
* 多模态学习
* 深度学习建模
* 通信系统仿真
* 生物序列建模
* 数据处理
* 工程落地
* 研究潜力

## 软素质

通过 Leadership 和 Human Mode 体现：

* 组织管理
* 团队协作
* 跨部门沟通
* 现场执行
* 领导力
* 表达能力
* 稳定性
* 同理心
* 审美与生活感

## 个人特征

通过 Human Mode 体现：

* 喜欢音乐
* 喜欢旅行
* 作息规律为 1:00-9:00 睡眠
* 早餐牛奶鸡蛋
* 晚饭简单
* 晚上运动/读文献/背单词/看书
* 关注情绪和真实世界
* 温柔但有行动力

---

# 11. 避免事项

请避免：

* 页面像普通 PDF 简历
* 大段文字堆叠
* 过度花哨动画
* 过度可爱
* 过度赛博朋克
* 过度官方
* 空泛鸡汤
* 过多使用 passion、dream、innovation 等泛词
* 所有信息一次性摊开
* 只体现专业，不体现人
* 只体现生活，不体现能力

---

# 12. 最终输出要求

请直接生成完整可运行的个人主页项目代码。

需要包括：

1. 完整页面结构
2. Work Mode / Human Mode 双模式
3. iOS 风格 UI
4. 冷暖双主题配色
5. Home Hero
6. Work About
7. Projects 可展开卡片
8. Skills 悬浮/展开卡片
9. Leadership 与 Honors
10. Human About
11. Travel 世界地图
12. Music Emotion Map
13. Routine 作息可视化
14. Personal Data 小组件
15. 点击头像状态彩蛋
16. 响应式布局
17. 清晰注释
18. 数据配置文件
19. 可运行说明

最终效果要像：

```text
A personal homepage for someone who can build real systems,
lead real teams,
notice real emotions,
and still stay warm, clear, and human.
```
