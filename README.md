# 舰队 Collection 出击任务规划与改修规划

Chrome 和 Edge 共用一个联合扩展。出击和改修可以分别显示。poi 的两个插件独立安装，下方的 poi ZIP 只含出击任务规划，改修规划通过 poi 的插件管理器安装和更新。

| 插件端 | 适用场景 | 操作 |
| --- | --- | --- |
| poi 插件 | 适合使用 poi 浏览器的玩家。根据 poi 读取的数据自动更新任务、持有舰娘和装备等信息。 | [最新版](https://github.com/auluu/task-planner-releases/releases/latest/download/poi-plugin-task-planner.zip) · [发布历史](https://github.com/auluu/task-planner-releases/releases) · [使用指南](guides/poi.md) |
| Chrome / Edge 联合扩展 | 查同图任务组合与改修排班，跟踪库存和耗材。首次使用先解压到固定目录。 | [最新版](https://github.com/auluu/task-planner-releases/releases/latest/download/task-planner-chromium.zip) · [发布历史](https://github.com/auluu/task-planner-releases/releases) · [使用指南](guides/chromium.md) |

## 分端能力差异说明

| 能力 | poi 插件 | Chrome / Edge 联合扩展 |
| --- | --- | --- |
| 同图任务组合、路线和奖励 | 支持 | 支持 |
| 任务状态和进度 | 自动读取、补记，支持手动修正 | 自动读取，连接期间记录常规出击，支持手动修正 |
| 舰娘和装备 | 按用户持有量核对 | 按用户持有量核对 |
| 个人编队和配装 | 按账号保存在本机 | 在当前扩展按账号保存 |
| 改修规划、耗材和开发公式 | 另装改修规划插件 | 内置，可在「设置」隐藏 |
| 公共资料 | 离线可用，联网自动检查 | 离线可用，联网自动检查 |

纯 HTML 版已归档。最后一版 v0.28.1 可在[发布历史](https://github.com/auluu/task-planner-releases/releases)中找到。
