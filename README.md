# 舰队Collection 出击规划

本仓库为舰队Collection出击规划插件发布仓库。可按需下载分端插件整包。

| 插件端 | 适用场景 | 操作 |
| --- | --- | --- |
| HTML 本地版 | 适合担心安装浏览器扩展有风险、也不使用 poi 浏览器的玩家。任务状态与进度在本地手动更新。 | [最新版](https://github.com/auluu/task-planner-releases/releases/latest/download/sortie-atlas.zip) · [发布历史](https://github.com/auluu/task-planner-releases/releases) · [使用指南](guides/html.md) |
| poi 插件 | 适合使用 poi 浏览器的玩家。根据 poi 读取的数据自动更新任务、持有舰娘和装备等信息。 | [最新版](https://github.com/auluu/task-planner-releases/releases/latest/download/poi-plugin-task-planner.zip) · [发布历史](https://github.com/auluu/task-planner-releases/releases) · [使用指南](guides/poi.md) |
| Edge / Chrome 插件 | 适合使用原生浏览器、愿意安装开发版扩展的玩家。根据舰 C 游戏响应更新任务和持有信息。 | [最新版](https://github.com/auluu/task-planner-releases/releases/latest/download/task-planner-chromium.zip) · [发布历史](https://github.com/auluu/task-planner-releases/releases) · [使用指南](guides/chromium.md) |

## 分端能力差异说明

| 能力 | HTML | poi 插件 | Edge / Chrome 插件 |
| --- | --- | --- | --- |
| 同图任务组合、路线和奖励 | 支持 | 支持 | 支持 |
| 任务状态和进度 | 手动记录 | 自动读取、补记，支持手动修正 | 自动读取，连接期间记录常规出击，支持手动修正 |
| 舰娘和装备 | 按全图鉴规划 | 按用户持有量核对 | 按用户持有量核对 |
| 个人编队和配装 | 保存在当前浏览器 | 按账号保存在本机 | 在当前扩展按账号保存 |
| 公共资料 | 离线可用，联网自动检查 | 离线可用，联网自动检查 | 离线可用，联网自动检查 |
