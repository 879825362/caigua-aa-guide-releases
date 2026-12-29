# 菜瓜AA指南 v0.1.0

首个 macOS Apple Silicon 正式下载版。

![菜瓜AA指南主界面](https://raw.githubusercontent.com/879825362/caigua-aa-guide-releases/main/screenshots/main-dashboard.png)

## 软件介绍

菜瓜AA指南是一款免费、闭源的 macOS 本地 A 股研究工具，把实时看盘、回测、基本面、AI分析、复盘经验卡、相似行情检索、模拟交易和提醒放在同一套工作台里。AI 接口完全可选，不确定 API Key 也能使用本地规则分析；自选、持仓、经验卡和备份均只保存在本机。

## 解决哪些痛点

- 行情、资金、资讯和 AI 分析散落各处，缺少统一上下文。
- 回测只给一条漂亮收益曲线，看不到具体买卖、费用和成交约束。
- 几笔盈利交易容易被当成稳定策略，缺少样本门槛与跨股验证。
- 复盘靠截图和记忆，相似行情、冲突和验证等级无法追踪。
- 模拟交易只有盈亏，没有可供复盘和积累经验的交易档案。
- 不想把策略、自选和持仓交给云平台。

## 下载

- [Apple Silicon（arm64）](https://github.com/879825362/caigua-aa-guide-releases/releases/download/v0.1.0/CaiguaAAGuide-macOS-arm64.zip)
- 支持 macOS 12 或更高版本
- [SHA-256：`0b630d8a7cc1feee7929fb2a1d455dd4f04b0c2ce6da6c695d9c5bd9de56a1fa`](https://github.com/879825362/caigua-aa-guide-releases/releases/download/v0.1.0/CaiguaAAGuide-macOS-arm64.zip.sha256)

## 首次打开提示

当前版本使用临时签名，未经 Apple 公证。核对 SHA-256 后，在“系统设置 → 隐私与安全性”中点击“仍要打开”。如果哈希不一致，或系统提示应用已损坏、可能损害电脑，不要继续打开，也不要关闭系统安全保护。

## 更新检查

应用每次启动时检查 GitHub 最新正式版。发现新版后只提示并打开下载页面，不自动下载或覆盖安装。

## 更新内容

- 完成 macOS Apple Silicon 桌面版打包
- 默认不配置 API Key
- 默认自选股、经验卡与模拟持仓为空
- 用户数据仅保存在本机应用数据目录
- 修复应用图标透明区域与主体尺寸

## 风险提示

本工具免费提供，源码不公开。行情、AI分析、回测、胜率、提醒和模拟结果仅供参考，不构成投资建议。
