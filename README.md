# 舰队 Collection 出击任务规划与改修规划

## Chrome / Edge 联合扩展

[下载浏览器扩展 ZIP](https://github.com/auluu/task-planner-releases/releases/latest/download/task-planner-chromium.zip) · [安装与使用指南](guides/chromium.md) · [发布历史与校验文件](https://github.com/auluu/task-planner-releases/releases)

解压到固定目录，加载一次即可使用出击任务规划和改修规划。在「设置」里可以分别开关两个模块，选择点击图标时打开侧边栏或独立页。

## poi 浏览器

两个插件分别安装。安装完成后，在「设置 → 扩展程序（插件）」中启用需要的插件。

| 插件 | 安装方法 |
| --- | --- |
| 改修规划 | 打开 poi 的「设置 → 扩展程序（插件）」，在「输入插件的包名」中填入 `poi-plugin-kai-planner`，点击「安装」或按回车。输入框只填包名。 |
| 出击任务规划 | [下载历史版 v0.29.0](https://github.com/auluu/task-planner-releases/releases/download/v0.29.0/poi-plugin-task-planner.zip)。退出 poi，将解压后的 `poi-plugin-task-planner` 文件夹放入 poi 用户目录的 `plugins-extra/node_modules/`，然后重启 poi。Windows 默认路径为 `%APPDATA%\poi\plugins-extra\node_modules\`。 |

出击任务规划暂未在 npm 发布，请按[手动安装指南](guides/poi.md)检查目录。已安装 v0.29.0 的玩家可继续接收兼容的公共资料更新。

## 分端能力差异说明

| 能力 | poi 插件 | Chrome / Edge 联合扩展 |
| --- | --- | --- |
| 同图任务组合、路线和奖励 | 支持 | 支持 |
| 任务状态和进度 | 自动读取、补记，支持手动修正 | 自动读取，连接期间记录常规出击，支持手动修正 |
| 舰娘和装备 | 按用户持有量核对 | 按用户持有量核对 |
| 个人编队和配装 | 按账号保存在本机 | 在当前扩展按账号保存 |
| 改修规划、耗材和开发公式入口 | 另装改修规划插件 | 内置，可在「设置」隐藏 |
| 公共资料 | 离线可用，联网自动检查 | 离线可用，联网自动检查 |

纯 HTML 版已归档。最后一版 v0.28.1 可在[发布历史](https://github.com/auluu/task-planner-releases/releases)中找到。
