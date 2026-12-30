# 菜瓜AA指南 v0.1.3

修复桌面版关闭重开后自选股、画线、提醒和回测标记丢失的问题，并自动迁移旧版本设置。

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

- [macOS Apple Silicon（arm64）](https://github.com/879825362/caigua-aa-guide-releases/releases/download/v0.1.3/CaiguaAAGuide-macOS-arm64.zip)，SHA-256：`297a7b0dbbdfa646f9c96241ba706babbca9d6069284fa72627eb965ebd1978e`
- [Windows x64 Portable EXE](https://github.com/879825362/caigua-aa-guide-releases/releases/download/v0.1.3/CaiguaAAGuide-Windows-x64.exe)，SHA-256：`215ea49420e58190fd97518982b33735684d9b0469c9a9f5d5fa8527a93ca643`
- [Windows x64 免安装 ZIP](https://github.com/879825362/caigua-aa-guide-releases/releases/download/v0.1.3/CaiguaAAGuide-Windows-x64.zip)，SHA-256：`b31a5382f63b35c8a9423ef94988764ab66ea9a6182d1afb6a4d897ab980b590`

## macOS 首次打开提示

当前版本使用临时签名，未经 Apple 公证。核对 SHA-256 后，在“系统设置 → 隐私与安全性”中点击“仍要打开”。如果哈希不一致，或系统提示应用已损坏、可能损害电脑，不要继续打开，也不要关闭系统安全保护。

## Windows 首次运行提示

当前版本没有 Windows 代码签名证书，SmartScreen 可能提示“未知发布者”。核对 SHA-256 后，点击“更多信息 → 仍要运行”。如果哈希不一致或系统提示存在病毒，不要运行。

## 更新检查

应用每次启动时检查 GitHub 最新正式版。发现新版后可以在软件内直接下载：

- 显示文件名、已下载大小、总大小和百分比进度
- 支持取消下载与失败重试
- 下载完成自动核对 GitHub 提供的 SHA-256
- 已下载且校验一致的文件不会重复下载
- 完成后打开下载文件所在文件夹
- 不会静默下载，也不会强制覆盖当前版本

## 更新内容

- 使用固定 `caigua://app/` 页面来源，内部随机服务端口不再影响本地设置存储
- 修复关闭重开后自选股、画线、提醒规则、回测标记和指标偏好丢失
- 自动扫描并迁移旧随机端口下的 `ashare-workbench-*` 本地设置
- 迁移完成后写入标记，后续启动不会重复扫描
- 保留经验卡、模拟账户、API 配置等本机服务端数据
- 更新 macOS Apple Silicon 0.1.3
- 更新 Windows x64 Portable EXE 与免安装 ZIP
- 新增应用内更新进度窗
- 新增流式下载、取消、重试与进度显示
- 新增 SHA-256 自动校验和失败文件清理
- 新增已下载更新包复用
- 新增在 Finder / 文件资源管理器中定位安装包
- 更新 macOS Apple Silicon 0.1.2
- 更新 Windows x64 Portable EXE 与免安装 ZIP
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
