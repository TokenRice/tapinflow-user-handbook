# TapInFlow 用户手册

<p align="center">
  <a href="./README.md"><img src="https://img.shields.io/badge/English-2563EB?style=for-the-badge" alt="English"></a>
  <a href="./README_ZH.md"><img src="https://img.shields.io/badge/简体中文-E11D48?style=for-the-badge" alt="简体中文"></a>
  <a href="./README_ES.md"><img src="https://img.shields.io/badge/Español-16A34A?style=for-the-badge" alt="Español"></a>
  <a href="./README_FR.md"><img src="https://img.shields.io/badge/Français-9333EA?style=for-the-badge" alt="Français"></a>
  <a href="./README_JA.md"><img src="https://img.shields.io/badge/日本語-F59E0B?style=for-the-badge" alt="日本語"></a>
  <a href="./README_KO.md"><img src="https://img.shields.io/badge/한국어-0EA5E9?style=for-the-badge" alt="한국어"></a>
  <a href="./README_DE.md"><img src="https://img.shields.io/badge/Deutsch-64748B?style=for-the-badge" alt="Deutsch"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/🤖-AI_驱动-8B5CF6?style=flat-square" alt="AI 驱动">
  <img src="https://img.shields.io/badge/⚡-实时互动-10B981?style=flat-square" alt="实时互动">
  <img src="https://img.shields.io/badge/📊-数据可视化-3B82F6?style=flat-square" alt="数据可视化">
  <img src="https://img.shields.io/badge/📱-移动端优先-F59E0B?style=flat-square" alt="移动端优先">
  <img src="https://img.shields.io/badge/🖥️-大屏演示-0EA5E9?style=flat-square" alt="大屏演示">
  <img src="https://img.shields.io/badge/📋-洞察报告-EC4899?style=flat-square" alt="洞察报告">
  <img src="https://img.shields.io/badge/📄-PDF_导出-DC2626?style=flat-square" alt="PDF 导出">
  <img src="https://img.shields.io/badge/🌍-7_种语言-F97316?style=flat-square" alt="7 种语言">
</p>

> TapInFlow —— AI 驱动的实时投票与观众互动平台

TapInFlow 是一款 AI 原生的观众互动平台。输入主题或导入文件，AI 自动创建互动问卷，一键发起实时投票并导出专业报告。

适用于：工作坊、讲座、团队复盘、产品调研、全员大会、市场调研等场景。

官网：[tapinflow.com](https://tapinflow.com)

---

## 目录

- [产品概览](#产品概览)
- [快速开始](#快速开始)
  - [主持人流程](#主持人创建互动任务)
  - [参与者流程](#参与者加入投票)
- [核心功能](#核心功能)
- [演示模式](#演示模式)
- [支持的文件格式](#支持的文件格式)
- [题目类型](#题目类型)
- [套餐与定价](#套餐与定价)
- [使用场景](#使用场景)
- [支持的语言](#支持的语言)
- [常见问题](#常见问题)
- [反馈与建议](#反馈与建议)

---

## 产品概览

TapInFlow 将人工智能应用到观众互动、实时投票和现场反馈场景，帮助演讲者、教育者、主持人和团队负责人将被动观众转化为主动参与者。

```mermaid
flowchart LR
    A([🎯 输入主题]) --> B([🤖 AI 生成]) --> C([🚀 发起互动]) --> D([📋 导出报告])

    style A fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0C4A6E
    style B fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F
    style C fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    style D fill:#FCE7F3,stroke:#DB2777,stroke-width:2px,color:#831843
```

只需四步，即可让你的演讲从「单向输出」变成「实时互动」。

---

## 快速开始

### 主持人：创建互动任务

```mermaid
flowchart LR
    A([登录]) --> B([新建任务]) --> C([编辑问题]) --> D([发起互动]) --> E([查看报告])

    style A fill:#F8FAFC,stroke:#64748B,stroke-width:2px,color:#0F172A
    style B fill:#F8FAFC,stroke:#64748B,stroke-width:2px,color:#0F172A
    style C fill:#F8FAFC,stroke:#64748B,stroke-width:2px,color:#0F172A
    style D fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
    style E fill:#F8FAFC,stroke:#64748B,stroke-width:2px,color:#0F172A
```

1. **访问官网** — 打开 [tapinflow.com](https://tapinflow.com)，点击「发起互动」
2. **登录账号** — 使用 Google 账号或邮箱密码登录（首次登录自动注册）
3. **命名任务** — 输入任务标题和你希望 AI 围绕生成问题的主题描述
4. **导入内容（可选）** — 上传演示文件、粘贴 URL 或提供参考文本，让生成结果更贴合你的内容
5. **一键生成** — AI 自动准备多种题型的候选问题
6. **编辑调整** — 自由编辑、排序、删除或添加问题，完全由你掌控
7. **发起互动** — 一键启动，系统生成加入码和二维码
8. **分享现场** — 在大屏上展示加入码或二维码，或直接分享链接

### 参与者：加入投票

```mermaid
flowchart LR
    A([输入加入码或扫码]) --> B([选择昵称]) --> C([参与投票])

    style A fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0C4A6E
    style B fill:#F8FAFC,stroke:#64748B,stroke-width:2px,color:#0F172A
    style C fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D
```

1. **打开网站** — 访问 [tapinflow.com](https://tapinflow.com)，点击「加入投票」
2. **输入加入码** — 输入主持人分享的加入码
3. **选择昵称** — 可选；留空默认为「Guest」
4. **开始互动** — 根据屏幕提示回答问题即可
5. **无需注册** — 参与者无需创建账号即可参加

---

## 核心功能

### 🤖 智能出题

输入主题或上传文件，即可获得高质量的候选问题 — AI 自动组合单选、多选、开放文本和评分量表。

- 多格式文件与 URL 导入
- 多轮问题，自由编辑
- 每场最多 10 轮

### 📊 实时互动

观众回答时，大屏同步展示丰富的可视化结果，让数据一目了然。

- 词云 / 环形图 / 柱状图 / 评分仪表盘
- 实时参与人数显示
- 移动端优化，扫码即用

### 📋 洞察报告

互动结束后自动生成专业报告，帮助你提取关键发现、主题和建议。

- 总结摘要与逐题分析
- 关键发现与参与者引述
- AI 生成的建议与行动项
- 导出为 PDF 或 Markdown

---

## 演示模式

TapInFlow 提供全屏演示模式，专为大屏场景设计：

- **全屏展示** — 无干扰，内容优先
- **键盘控制** — 方向键切题，空格键推进
- **亮暗主题** — 一键切换适配不同现场
- **屏幕二维码** — 观众扫码即加入
- **实时人数** — 实时查看响应到达

**键盘快捷键：**

| 按键 | 功能 |
|------|------|
| `→` 或 `Space` | 下一题 / 激活第一题 |
| `←` | 上一题 |
| `T` | 切换亮色 / 暗色主题 |
| `Esc` | 退出演示模式 |

---

## 支持的文件格式

| 格式 | 说明 |
|------|------|
| PPTX | PowerPoint 演示文稿 |
| PDF | PDF 文档 |
| DOCX | Word 文档 |
| Markdown | Markdown 文本文件 |
| TXT | 纯文本文件 |
| URL | 网页链接（自动提取内容） |

---

## 题目类型

| 类型 | 说明 | 展示形式 |
|------|------|----------|
| 单选题 | 从多个选项中选择一个 | 环形图 / 饼图 / 柱状图 |
| 多选题 | 从多个选项中选择多个 | 柱状图 |
| 开放文本 | 自由输入文字回答 | 词云 |
| 1–5 评分 | 在 1 到 5 分之间评分 | 评分仪表盘 |

---

## 套餐与定价

```mermaid
flowchart LR
    A([🆓 免费版]) --> B([💳 入门包]) --> C([💎 专业包]) --> D([👑 订阅版])

    style A fill:#F0FDF4,stroke:#16A34A,stroke-width:2px,color:#14532D
    style B fill:#EFF6FF,stroke:#2563EB,stroke-width:2px,color:#1E3A8A
    style C fill:#FAF5FF,stroke:#9333EA,stroke-width:2px,color:#581C87
    style D fill:#FEFCE8,stroke:#CA8A04,stroke-width:2px,color:#713F12
```

| 套餐 | 价格 | 场次 | 说明 |
|------|------|------|------|
| 免费版 | $0 | 5 场 | 无需绑定信用卡 |
| 入门包 | $9.99 | 20 场 | 一次性购买，适合偶尔使用 |
| 专业包 | $24.99 | 120 场 | 一次性购买，单场性价比最高 |
| 月度订阅 | $19.99/月 | 不限 | 随时取消 |
| 年度订阅 | $119.99/年 | 不限 | 比月度节省 50% |

> 1 场 = 1 次完整互动活动，最多 10 轮问题。

**所有套餐均包含：**
- AI 智能出题
- 实时投票与可视化展示
- 文件上传与 URL 导入
- 完整 AI 分析报告与洞察
- PDF 与 Markdown 导出

**订阅版**在每个计费周期结束时自动续费，可随时取消。

---

## 使用场景

TapInFlow 适用于任何需要收集结构化反馈、快速得出数据驱动结论的场景：

| 场景 | 说明 |
|------|------|
| 工作坊与培训 | 即时衡量培训效果 — 参与者评分、标记知识盲区、提出改进建议 |
| 讲座与学术课堂 | AI 根据课件生成理解测试；学生扫码作答，老师即时掌握掌握情况 |
| 团队复盘 | 匿名复盘让每个人的声音被听到 — 系统自动标识共识与分歧 |
| 产品调研与反馈 | AI 生成用户体验、功能优先级和满意度问题 — 实时收集结构化数据 |
| 全员大会 | 领导层演讲同时员工实时投票，AI 汇总情绪分析与可执行建议 |
| 市场调研 | 在展会或路演中导入演示文稿；参与者扫码作答，结果导出为 PDF |

---

## 支持的语言

TapInFlow 支持 7 种语言，在导航栏切换：

| 语言 | 代码 |
|------|------|
| English | en |
| 简体中文 | zh |
| Español | es |
| Français | fr |
| 日本語 | ja |
| 한국어 | ko |
| Deutsch | de |

AI 出题与报告会根据你选择的语言生成。

---

## 常见问题

### Q: 支持哪些登录方式？
**A:** Google 登录和邮箱密码登录。首次登录自动注册，无需额外步骤。

### Q: 参与者需要注册账号吗？
**A:** 不需要。参与者只需输入加入码即可参与，无需注册或登录。

### Q: 可以免费试用吗？
**A:** 可以。新用户可免费使用 5 场互动，包含全部功能，无需绑定信用卡。

### Q: 一场互动可以有多少轮问题？
**A:** 每场互动最多支持 10 轮问题。AI 自动生成多种题型，你可以自由编辑、增删。

### Q: 生成的问题可以修改吗？
**A:** 可以。生成的问题仅供参考，你可以自由编辑、排序、删除或添加自定义问题。

### Q: 支持哪些设备？
**A:** TapInFlow 是网页应用，支持电脑、平板和手机浏览器。参与者端针对移动设备做了优化，无需安装应用。

### Q: 如何导出报告？
**A:** 互动结束后，在报告页面点击「导出」，可下载 PDF 或 Markdown 格式。

### Q: 我的数据安全吗？
**A:** 安全。网站全站启用 HTTPS 加密传输，数据存储采用标准安全防护。详见 [隐私政策](https://tapinflow.com/privacy)。

### Q: 可以退款吗？
**A:** 一次性购买的次数包交付后不退款。订阅可在下一计费周期前随时取消。详见 [退款政策](https://tapinflow.com/refund)。

### Q: 如何取消订阅？
**A:** 可随时在账户设置中取消。取消后访问权限保留至当前计费周期结束。

---

## 反馈与建议

发现问题或有改进建议？欢迎在本仓库 [提交 Issue](https://github.com/TokenRice/tapinflow-user-handbook/issues)。

也可通过邮件联系我们：[ai@tokenrice.com](mailto:ai@tokenrice.com)

我们重视每一条用户反馈，会持续改进产品体验。
