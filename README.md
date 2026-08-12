# 6AM BBKING Run PPT Skill

一个可公开安装的 Codex Skill：把已经确认的 6AM BBKING 英文例会流程做成离线 HTML 串场 PPT，并保留现场使用的持久计时器。

## 主要能力

- 固定 `1920x1080` 舞台，浏览器自动等比缩放
- 英文优先的 6AM 晨间视觉和串场结构
- Standard、Speech Marathon、Workshop、Contest 等真实流程驱动
- 演讲辅助页与主串场统一导航
- 键盘、点击、触控、滚轮、全屏、页码和进度
- **现场秒表：单击开始/暂停，双击归零，翻页和刷新不丢计时**
- 会议 JSON 校验、HTML/JavaScript/资源/计时器静态检查
- 单文件离线运行，无 npm、无构建步骤、无远程运行依赖

## 安装

安装到当前用户：

    git clone https://github.com/FelixMaofei/6am-bbking-run-ppt.git ~/.codex/skills/6am-bbking-run-ppt

安装到单个项目：

    git clone https://github.com/FelixMaofei/6am-bbking-run-ppt.git .agents/skills/6am-bbking-run-ppt

安装后重新打开相关 Codex 任务，让 Skill 被重新发现。

## 使用

在 Codex 中发送：

    用 $6am-bbking-run-ppt 根据这份会单做一份带现场计时器的英文串场 PPT。

可以提供已确认的会单、角色接龙、`meeting.json`、演讲辅助页或图片。Skill 会先整理并校验会议事实，再生成和检查串场 HTML。

## 计时器

公开版保留了原现场版本的秒表逻辑：

- 单击或轻触：开始 / 暂停
- 双击或双击触控：归零
- `T`：开始 / 暂停
- `R`：归零
- 翻页、全屏、缩放和刷新不会静默清零

计时器与页码使用同一个版本化 storage key，避免多个会议互相污染状态。

## 随包内容

- `assets/run-deck-starter.html`：已测试的匿名离线 starter，包含完整计时器和导航
- `examples/meeting.example.json`：匿名会议输入示例
- `scripts/validate_meeting.py`：会议事实与时间轴校验
- `scripts/check_run_ppt.py`：成品 deck 静态检查
- `references/`：输入、流程和视觉标准

## 隐私与商标

仓库不含真实会员名单、会议 ID、内部链接、API 凭据、Felix 本机路径或历史会议成品。

仓库不分发 Toastmasters 官方 Logo。Toastmasters International 名称及标识属于其各自权利人；本项目是社区制作工具，不代表 Toastmasters International 官方背书。MIT License 只覆盖本仓库原创代码和文档，不授予任何商标或第三方素材权利。

欢迎通过 GitHub Issue 或 Pull Request 提交改进。分享真实会议案例前，请先移除联系方式、会议链接、会议 ID 和非必要个人信息。
