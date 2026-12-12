# 📅 Dayflow · 日程流

[![微信小程序](https://img.shields.io/badge/微信-原生小程序-07C160?logo=wechat&logoColor=white)](https://github.com/BUG423/app-dayflow/pull/1)
[![Pull requests](https://img.shields.io/github/issues-pr/BUG423/app-dayflow?label=开发进度)](https://github.com/BUG423/app-dayflow/pulls)

> **Dayflow** 把每日计划、训练打卡和习惯记录放在同一条时间轴上。

---

## 🧭 开发与体验

- [基础版本 #1](https://github.com/BUG423/app-dayflow/pull/1) 包含七日时间轴和训练打卡。用微信开发者工具体验前，请先看[启动说明](https://github.com/BUG423/app-dayflow/blob/0405219c0581089c8fe464046deb9f57ab23407f/README.md#启动)。
- [日常流程简化](https://github.com/BUG423/app-dayflow/pull/9) 展示「今日」「计划」「我的」三个入口及验证记录。

上述功能在开发分支中。安装依赖和运行测试请参照[对应版本的 README](https://github.com/BUG423/app-dayflow/blob/26bc9d659c4bae5541a7f5c0b58131afb3de861d/README.md)。

---

## 📌 项目说明

以时间为入口、以行动为核心的微信原生小程序（TypeScript）。

## 当前版本 M1

- 周一至周日自动定位当天；支持上一周、下一周与指定日期切换
- 今日时间轴：固定占用 / 并行任务 / 顺序训练
- 自动识别当前和下一时间块，支持折叠展开
- 吉他与声乐独立勾选；训练动作逐项打卡
- 本地保存完成状态，昨日复盘，周度完成情况
- 内置七日**示例**日程；工作时间和训练动作数据不代表医学建议

> 当前仅使用微信本地存储。云端身份隔离、照片打卡、批量导入、时间编辑、订阅提醒、阶段解锁将在后续里程碑开发。未接入微信云环境，不会上传任何个人数据。

## 启动

1. 在 Windows 安装微信开发者工具和 Node.js。
2. 克隆仓库，在微信开发者工具中**导入项目**（选择仓库根目录，含 project.config.json）。
3. 将 project.config.json 的占位 appid 改为你自己的小程序 AppID；不要将个人本地配置提交进仓库。也可通过 project.private.config.json 在本机配置。
4. 工具设置启用 TypeScript 编译插件；本项目 project.config.json 已配置 useCompilerPlugins。
5. 在项目根目录执行 npm install、npm run typecheck、npm test。
6. 点击微信开发者工具「编译」，在模拟器内打开「今日」。

## 工程目录

- miniprogram/pages：今日、计划、训练详情、统计、我的
- miniprogram/data：可编辑的演示周计划
- miniprogram/utils：日期与完成率的纯逻辑
- miniprogram/services：本地执行记录
- tests：Node 内置测试框架单元测试
- docs：产品需求和架构约定

## 隐私及安全

公开仓库仅包括泛化的计划示例，不包括个人医疗情况、用户记录、照片、凭证、AppSecret、云环境密钥。涉及动作强度的示例必须由使用者按实际情况咨询专业人员后使用；用户可跳过或停止任务。请勿把该模板宣传为康复处方。

## 开发进度

- M1：日程展示与初始数据（当前 PR）
- M2：完善执行体验、状态与昨日反馈
- M3：用户数据、编辑、导入、照片
- M4：统计、应急降级、进阶规则
- M5：安卓/iOS 真机测试、合规提醒、发布流程
