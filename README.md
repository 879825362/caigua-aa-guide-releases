<div align="center">
  <img src="assets/steam-hero.svg" alt="菜瓜AA指南：把每一笔交易，变成可验证的经验" width="100%">
  <br><br>
  <img src="assets/feature-badges.svg" alt="macOS、Windows、本地保存、可选 AI、更新进度可视" width="820">
  <br><br>
  <a href="https://github.com/879825362/caigua-aa-guide-releases/releases/latest">
    <img src="assets/download-button.svg" alt="免费下载最新版本" width="440">
  </a>
  <br>
  <strong>免费使用 · 本地保存 · API 可选 · 不自动覆盖安装</strong>
</div>

> [!NOTE]
> **行情、AI分析、回测、胜率、提醒和模拟交易仅供研究，不构成投资建议。**

## 🎮 这款工具是什么

菜瓜AA指南是一款免费、macOS 与 Windows 本地 A 股研究工具。它不是又一个只报涨跌的看盘网页，而是把**行情观察、基本面与资讯、策略回测、复盘归档、模拟交易和提醒**串成一套能留下研究记录的工作台。

你可以查看 A 股日线与分时走势、技术指标和主力意图，运行双均线、MACD、区间突破或自定义条件回测，再把回测和模拟交易沉淀为经验卡。跨股验证、样本门槛和相似行情检索会区分“几笔赚钱交易”和“真正经过验证的模式”；样本不足或方向冲突时不会硬喊买卖。

| 项目 | 说明 |
| --- | --- |
| **类型** | A股行情、策略回测、复盘与模拟研究 |
| **平台** | macOS Apple Silicon、Windows x64 |
| **价格** | 免费使用 |
| **数据位置** | 默认保存在本机应用数据目录 |
| **AI 能力** | 可填写自己的 OpenAI 兼容 API；不填写也可用本地规则 |
| **当前版本** | [v0.1.2](https://github.com/879825362/caigua-aa-guide-releases/releases/tag/v0.1.2) |

## ✨ 核心卖点

<table>
<tr>
<td width="33%" valign="top">
<h3>🧠 经验卡系统</h3>
<p>把一笔交易拆成可复盘案例：入场环境、盈亏、最大浮盈、最大浮亏、交易动作和策略标签都会保留。</p>
</td>
<td width="33%" valign="top">
<h3>📊 高胜率策略统计</h3>
<p>只统计已确认复盘且未标记无效的案例，支持按胜率排序，并明确提示胜率仅供参考。</p>
</td>
<td width="33%" valign="top">
<h3>🛡️ 逐级验证</h3>
<p>原始案例不会自动变有效经验，必须经过人工复盘、个股门槛、跨股验证和样本外验证逐级升级。</p>
</td>
</tr>
</table>

<table>
<tr>
<td width="33%" valign="top">
<h3>🎯 A股规则回测</h3>
<p>支持 100 股整手、佣金、卖出印花税、双边滑点，以及涨跌停无法成交后的下一交易日顺延。</p>
</td>
<td width="33%" valign="top">
<h3>🔍 相似行情检索</h3>
<p>用当前走势特征检索股票池里的历史经验，同时显示样本数、冲突、相似度与验证等级。</p>
</td>
<td width="33%" valign="top">
<h3>⚡ 内置更新器</h3>
<p>新版本可在软件内查看下载进度、取消或重试，下载完成自动校验 SHA-256，再打开文件所在目录。</p>
</td>
</tr>
</table>

<table>
<tr>
<td valign="top">
<h3>🌊 分时主力资金与主力意图</h3>
<p>查看分时周期的实时主力净流入，把当日累计净额拆成每个时段的净流入/净流出增量柱，再用 5 时段均线观察资金节奏。右侧股价模块同步显示当日主力净流入总额。</p>
</td>
</tr>
</table>

## 📸 实机画面

<p align="center">
  <a href="screenshots/main-dashboard.png">
    <img src="screenshots/main-dashboard.png" alt="菜瓜AA指南实时看盘与回测工作台" width="100%">
  </a>
</p>

### 🌊 分时主力资金与主力意图

<p align="center">
  <a href="screenshots/intraday-main-intent.png">
    <img src="screenshots/intraday-main-intent.png" alt="5分钟分时主力净流入与主力意图图" width="100%">
  </a>
</p>

- 右侧直接显示当日**主力净流入**
- 5 分钟柱展示相对上一时段的**主力净流入/净流出增量**
- 黄色曲线表示**5 时段均线**
- 鼠标指向副图时同步显示对应时段的净量数值

<sub>分时资金截图使用宏桥控股真实本地资金流档案与真实行情数据。</sub>

<table>
<tr>
<td width="50%" align="center" valign="top">
<a href="screenshots/experience-cards.png">
<img src="screenshots/experience-cards.png" alt="经验卡池：待复盘、已复盘和有效样本" width="100%">
</a>
<br>
<strong>复盘卡池</strong><br>
<sub>待复盘、已复盘与有效样本分池管理</sub>
</td>
<td width="50%" align="center" valign="top">
<a href="screenshots/high-win-strategies.png">
<img src="screenshots/high-win-strategies.png" alt="已确认策略胜率排序" width="100%">
</a>
<br>
<strong>已确认策略胜率</strong><br>
<sub>按有效样本与胜率倒序查看</sub>
</td>
</tr>
</table>

<sub>经验卡与胜率界面使用隔离演示数据，仅展示功能形态，不代表真实交易记录、未来收益或收益承诺。</sub>

## 🧠 为什么经验卡不是玄学

<p align="center">
  <img src="assets/experience-ladder.svg" alt="L1 到 L5 的经验升级阶梯" width="100%">
</p>

- **原始案例只归档**：回测可以批量生成案例，但不会自动算成有效经验。
- **L1 人工确认**：只有你确认复盘后，案例才进入有效样本。
- **L2 个股模式**：至少需要 8 个样本，并结合胜率方向和收益中位数判断。
- **L3 跨股验证**：至少覆盖 3 只股票、12 笔有效交易，并限制单股占比和方向冲突。
- **L4 / L5 继续升级**：分别用样本外区间和模拟盘前瞻案例检验稳定性。
- **提醒宁可不喊**：样本不足、待重验、方向冲突或等级不够时，提醒系统只观察，不强行制造买卖信号。

## 🧩 它还解决什么痛点

- **信息散得满屏都是**：行情、资金、基本面、新闻和 AI 分析放进同一套上下文，不再来回切标签页。
- **盘中资金只有总数，没有节奏**：分时“主力意图”把净流入拆成逐时段增量，配合 5 时段均线观察资金是在持续进场、冲高兑现还是弱势流出。
- **回测数字好看，却没法复盘**：B/S 标记、交易明细、费用、剩余资金、盈利和权益曲线都能回看。
- **“赚钱方法”全靠印象**：原始、待复盘、已复盘和有效经验分层沉淀，不把几笔盈利吹成秘籍。
- **换个股票就露馅**：策略统计和跨股验证按当前股票池重新计算覆盖率、胜率与方向。
- **带成长属性模拟交易**：模拟买卖、持仓、订单和交易档案都留在本地；平仓案例可以进入待复盘，人工确认后才形成经验。

## ⬇️ 下载

前往 [GitHub Releases](https://github.com/879825362/caigua-aa-guide-releases/releases/latest) 下载最新正式版。

| 平台 | 推荐文件 | 格式 |
| --- | --- | --- |
| macOS Apple Silicon | `CaiguaAAGuide-macOS-arm64.zip` | ZIP，解压后得到「菜瓜AA指南.app」 |
| Windows x64 | `CaiguaAAGuide-Windows-x64.exe` | 单文件 Portable EXE |
| Windows x64 | `CaiguaAAGuide-Windows-x64.zip` | 免安装 ZIP，解压后运行 |

目前 macOS 支持 Apple Silicon（M 系列芯片）与 macOS 12 或更高版本；Windows 支持 x64。

## 🔄 应用内更新

从 **v0.1.2** 开始，软件会在启动时检查 GitHub 最新正式版。发现新版后可以：

- 在软件内查看下载进度、已下载大小和百分比
- 取消下载或失败重试
- 下载完成后自动核对 SHA-256
- 复用已经下载且校验一致的更新包
- 完成后直接打开安装包所在文件夹

软件不会静默下载、强制退出或自动覆盖当前版本。仍在使用 v0.1.1 或更早版本的用户，需要最后前往 GitHub 下载一次 v0.1.2。

## 🚀 首次运行

### macOS

当前版本使用临时签名，未经 Apple Developer 正式签名或公证。核对 SHA-256 后：

1. 打开“系统设置 → 隐私与安全性”。
2. 在“安全性”中找到“菜瓜AA指南”。
3. 点击“仍要打开”。

如果哈希不一致，或系统提示应用已损坏、可能损害电脑，不要继续打开。

### Windows

当前版本没有 Windows 代码签名证书，SmartScreen 可能显示“未知发布者”。核对 SHA-256 后：

1. 点击“更多信息”。
2. 点击“仍要运行”。
3. 解压 ZIP 版时，先完整解压再运行内部 `.exe`。

如果哈希不一致，或系统提示文件可能包含病毒，不要运行。

## 🔐 数据与隐私

- 默认不配置 AI API Key，由用户自行填写
- 自选股、经验卡、模拟账户、策略验证等数据仅保存在本机
- 软件不提供云同步，不会上传个人持仓和模拟记录
- 点击 AI 分析时，只会向用户配置的模型接口发送该次分析所需数据
- 软件启动时会向 GitHub 查询最新正式版，不发送自选股、持仓或设置

完整说明见 [PRIVACY.md](PRIVACY.md)。

## 🛠️ 问题反馈

请在 [公开下载仓库 Issues](https://github.com/879825362/caigua-aa-guide-releases/issues) 中反馈。请勿上传 API Key、个人持仓截图或备份文件。

## ⚖️ 风险提示与许可

本工具不提供自动荐股、代客理财或真实券商交易。行情、AI分析、回测、胜率、提醒和模拟结果仅供参考，不构成投资建议、收益承诺或交易依据。

本软件免费使用但不开源，具体见 [LICENSE.txt](LICENSE.txt)。
