# 菜瓜AA指南 v0.1.1

新增 Windows x64，并更新 macOS Apple Silicon 版本。

![菜瓜AA指南主界面](https://raw.githubusercontent.com/879825362/caigua-aa-guide-releases/main/screenshots/main-dashboard.png)

## 软件介绍

菜瓜AA指南是一款免费、macOS 与 Windows 本地 A 股研究工具，把实时看盘、回测、基本面、AI分析、复盘经验卡、相似行情检索、模拟交易和提醒放在同一套工作台里。AI 接口完全可选，不填写 API Key 也能使用本地规则分析；自选、持仓、经验卡和备份均只保存在本机。

## 解决哪些痛点

- 行情、资金、资讯和 AI 分析散落各处，缺少统一上下文。
- 回测只给一条漂亮收益曲线，看不到具体买卖、费用和成交约束。
- 几笔盈利交易容易被当成稳定策略，缺少样本门槛与跨股验证。
- 复盘靠截图和记忆，相似行情、冲突和验证等级无法追踪。
- 带成长属性的模拟交易，让平仓案例可以进入复盘并积累经验。

## 下载

- [macOS Apple Silicon（arm64）](https://github.com/879825362/caigua-aa-guide-releases/releases/download/v0.1.1/CaiguaAAGuide-macOS-arm64.zip)，SHA-256：`51e8c5b439fd3feb2c7d7336f6b3c5c5f971668d29c40e85325f91f32409ff69`
- [Windows x64 Portable EXE](https://github.com/879825362/caigua-aa-guide-releases/releases/download/v0.1.1/CaiguaAAGuide-Windows-x64.exe)，SHA-256：`c68f717549b1732d075e36250206847281800e65c53376c7d5ecf8dcdb63e45a`
- [Windows x64 免安装 ZIP](https://github.com/879825362/caigua-aa-guide-releases/releases/download/v0.1.1/CaiguaAAGuide-Windows-x64.zip)，SHA-256：`8ba06f9389a1b515947c81d2dc0d8420be3af1208223b3e8f7fdaf57c2683282`

## macOS 首次打开提示

当前版本使用临时签名，未经 Apple 公证。核对 SHA-256 后，在“系统设置 → 隐私与安全性”中点击“仍要打开”。如果哈希不一致，或系统提示应用已损坏、可能损害电脑，不要继续打开，也不要关闭系统安全保护。

## Windows 首次运行提示

当前版本没有 Windows 代码签名证书，SmartScreen 可能提示“未知发布者”。核对 SHA-256 后，点击“更多信息 → 仍要运行”。如果哈希不一致或系统提示存在病毒，不要运行。

## 更新检查

应用每次启动时检查 GitHub 最新正式版。发现新版后只提示并打开下载页面，不自动下载或覆盖安装。

## 更新内容

- 新增 Windows x64 Portable EXE 与免安装 ZIP
- 更新 macOS Apple Silicon 0.1.1
- 修复分时成交额、换手率的数据源与展示
- 日线当天成交额、换手率直接取实时行情
- 历史日线元数据支持低频重试和长期本地缓存
- 修正跨平台菜单、退出流程和更新提示
- 修复应用图标透明区域与主体尺寸
- 默认不配置 API Key
- 默认自选股、经验卡与模拟持仓为空
- 用户数据仅保存在本机应用数据目录

## 风险提示

本工具免费提供，源码不公开。行情、AI分析、回测、胜率、提醒和模拟结果仅供参考，不构成投资建议。
