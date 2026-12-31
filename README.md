# PTE Question Studio · PTE 专项训练室

> A responsive, browser-based PTE Academic practice tool with modular question banks, audio-assisted exercises, progressive essay hints, and local progress tracking.

面向 PTE Academic 自主备考的轻量级专项训练工具。从最初的 RS 点播跟读网页逐步扩展为多题型训练平台，重点支持高频题练习、独立题库更新、错题复习及写作观点训练。

**当前版本：v5.0.0（2026-12-30）** · [版本更新日志](CHANGELOG.md) · [题库导入规范](docs/question-bank-format.md)

## 核心功能

- **15 种题型**：涵盖口语、写作、阅读和听力，支持按题型独立练习。
- **模块化题库**：导入 JSON 即可更新题目，支持原题、答案、译文、解析、图片及来源信息；无需修改网页源码。
- **语音辅助**：支持浏览器系统英语语音及可选 Kokoro AI 语音，可调语速、重复次数和间隔；部分题型支持下一题自动播放。
- **专项筛选**：按高频、预测、新增、未练习和待加强等标签筛选；相关标签取决于导入题库提供的资料。
- **WE 写作训练**：六组中英文观点分 12 步展开，配合 20 分钟计时、字数统计、四段式结构提示、草稿和自评。
- **复习与进度管理**：记录练习结果、错题、待加强及当前位置，支持旧版进度导入和跨设备手动备份。
- **自适应界面**：兼容电脑与手机，提供淡粉和薄荷绿两套配色，各含深色和浅色模式。

## 支持题型

| 模块 | 题型 |
| --- | --- |
| 口语 Speaking | RA、RS、DI、RTS、ASQ、SGD、RL |
| 写作 Writing | SWT、WE |
| 阅读 Reading | FIBRW（Dropdown）、FIBR（Drag & Drop）、RO |
| 听力 Listening | SST、FIBL、WFD |

按主要练习模块分类；部分 PTE 题型同时影响多个技能分数。本工具支持上述 15 种题型，并非完整官方考试模拟器。

## 快速开始

### 本地使用

1. 下载本仓库的 `index.html`，使用 Chrome、Edge 或 Safari 等现代浏览器打开。
2. 点击 **题库管理 / 导入**，选择符合格式的题库 JSON 文件。
3. 如持有原有私人基础题库和 WE 观点题库，可分别导入 `PTE_基础题库_3635.json` 和 `PTE_WE_37题观点题库.json`（合计 3,672 条记录）。
4. 若从旧版迁移，先导入题库，再使用 **导入进度** 恢复学习记录。
5. 选择题型及筛选条件，开始练习。

本仓库不提供培训机构题库。没有导入题库时，训练室不会自动生成完整题目。

### 在线使用与部署（可选）

如果仓库已经启用 GitHub Pages，可直接访问仓库 Pages 设置所显示的网址。每位使用者在自己的浏览器中导入题库，独立保存进度。

部署步骤：在 GitHub 仓库中上传程序文件，确保 `index.html` 位于根目录；打开 **Settings → Pages → Build and deployment**，选择 **Deploy from a branch → main → / (root)**，保存后使用 GitHub 提供的网址。

免费公开仓库可以部署 GitHub Pages；若暂不公开，可使用私人仓库管理代码并继续本地运行。请勿将私人题库或进度备份上传至公开仓库。[GitHub Pages 官方说明](https://docs.github.com/en/pages/quickstart)。

## 导入新题库

统一使用 UTF-8 JSON（`format: pte-bank`，`version: 1`）。一个文件可包含一个或多个题型，字段说明和完整示例见 [题库导入规范](docs/question-bank-format.md)。

下面是一个自编的格式示例，并非考试预测题：

```json
{
  "format": "pte-bank",
  "version": 1,
  "name": "WFD sample",
  "kind": "update",
  "banks": {
    "WFD": [
      {
        "id": "WFD-DEMO-001",
        "text": "The lecture will begin in ten minutes.",
        "zh": "讲座将在十分钟后开始。",
        "source": "自编示例"
      }
    ]
  }
}
```

导入时校验格式并合并完全相同的练习内容；冲突版本保留，已有题目 ID 和练习记录不随意重编号。更新包中的非空参考资料可更新同题对应字段。新 PDF、Excel 或其他资料需先整理成约定 JSON 格式，不支持直接解析任意原始资料。

## 数据与隐私

- 题库主要存储于浏览器 IndexedDB，练习进度独立保存在本地。题库不会因导入操作而被自动上传至 GitHub。
- 每个浏览器配置文件及站点存储环境独立。共享同一设备、同一浏览器配置和同一站点的人可能共用记录；不同设备不会自动同步。
- 学习进度支持 JSON、文本及手机分段备份。完整题库应另行导出；WE 草稿不包含在学习进度备份中。
- 更换设备、网址或从本地 HTML 迁移至在线站点前，请备份题库与进度。浏览器清理缓存后可能需要重新导入。
- 本程序无需注册账号，无自建后台。可选 AI 语音会联网下载模型，系统语音的实际离线能力取决于设备及语音服务。中文译文来自导入资料，本版本不调用 MyMemory。

## 项目结构

```text
pte-question-studio/
├── index.html                 # 网页程序
├── README.md                  # 项目说明
├── CHANGELOG.md               # 版本档案
├── .nojekyll                  # GitHub Pages 静态发布配置
└── docs/
    └── question-bank-format.md # 题库格式规范
```

技术实现：HTML、CSS、原生 JavaScript、IndexedDB、localStorage、Web Speech API；可选 Kokoro TTS。核心程序无需安装 npm 依赖或搭建服务器。

## 版本管理与维护

本项目采用 `MAJOR.MINOR.PATCH` 三段版本编号。新增题库与网页程序分开维护；仅更新题库时，无需升级网页版本。每次正式修改程序应同时更新 [CHANGELOG.md](CHANGELOG.md)，必要时建立 GitHub Release。

## 声明

本项目为独立的个人学习工具，与 Pearson、PTE 官方及培训机构无隶属关系。合成语音不是考试原音频；自评、录音辅助和字数检查不等同于官方评分，不保证考试成绩。浏览器、系统语音与可选 AI 模型的兼容性存在差异。

请仅导入、使用和分享有权使用的学习资料。仓库不附带机构原始题库、个人备份或私人历史版本；相关资料的权利归其权利人所有。项目源码许可证尚未指定，公开仓库不代表自动授予开源许可证。
