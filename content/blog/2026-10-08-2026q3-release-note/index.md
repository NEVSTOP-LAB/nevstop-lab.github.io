---
title: "2026Q3 Release: Linux 路径兼容、全局日志过滤与 Python 模块调试"
description: "CSM 2026Q3 更新说明：四个 CSM 仓库统一发版，重点是 Linux 路径兼容、全局日志过滤规则与 Python 模块调试支持。"
date: 2026-10-08T18:00:00+08:00
draft: false
contributors:
  - "nevstop"
---

> 【2026Q3 精简公告】CSM 2026Q3 已发布。本期把上一季度的 Linux 兼容性验证推进到具体功能层面：新增 `String to Path.vi`，API-String 与 INI-Variable 同时接受 `/` 与 `\` 作为路径分隔符；全局日志新增广播过滤规则、`SyncMsg`/`AsyncMsg Complete` 日志类型与自定义 USERLOG；Debug Console 支持 Python CSM 模块的 API 读取与自动补全。同时修复了状态注册参数可能被外部消息打断的问题。建议从 v2026.Q2 升级，并重点回归日志过滤配置与路径类参数。

2026 年 10 月的 CSM 2026Q3 更新已经发布到 GitHub Release，VIPM 上的测试包同步更新。如果你觉得 CSM 对你有帮助，请在 GitHub / Gitee 上 star 对应的仓库！也欢迎有经验的 LabVIEW 高手参与到 CSM 的开发中来，NEVSTOP-LAB 开放申请，详情参考 github 组织主页描述。

![NEVSTOP-LAB 开放申请，详情参考 github 组织主页描述](img-01.jpg)

- GitHub: https://github.com/NEVSTOP-LAB
- Gitee: https://gitee.com/NEVSTOP-LAB
- VIPM: https://www.vipm.io

## 版本亮点

- Linux 支持从"能跑起来"推进到"路径不出错"：Core 新增 `String to Path.vi` 统一处理带反斜杠的路径，API-String 与 INI-Variable 的路径解析在 Linux 下同样可用。
- 全局日志新增广播过滤规则，既可以配全局规则，也可以按模块单独配规则；新增 `[SyncMsg Complete]`、`[AsyncMsg Complete]` 两种日志类型，并在日志后追加响应内容。
- 自定义 USERLOG 可以指定名称，也可以被全局过滤规则管理——上一版本里 USERLOG 不受过滤规则约束的问题已修复。
- Debug Console 支持 Python CSM 模块：读取 Python 模块的 CSM API 列表并缓存，API 下拉框自动补全，也允许发送未预定义的 API。
- 安装体验优化：安装时不再分离编译代码，并跳过 LLB 全量编译与 mutation history 清理，安装更快、装完打开更快。
- 修复状态注册的参数可能被外部消息打断的问题（#632）。

## 按仓库变更

### 1. Communicable-State-Machine

**核心框架**

- [新增] `String to Path.vi` 加入 csm-shared，统一把带反斜杠的路径转换为平台可用路径，CSM 由此可以在 Linux 下正常工作
- [更新] [#587](https://github.com/NEVSTOP-LAB/Communicable-State-Machine/issues/587) 把更多内部 VI 改为 inline，降低运行时开销
- [更新] [#593](https://github.com/NEVSTOP-LAB/Communicable-State-Machine/issues/593) 增强 `SafeStr` 参数：源字符串本身含有 `%` 时也能正确转换
- [更新] [#633](https://github.com/NEVSTOP-LAB/Communicable-State-Machine/issues/633) 安装时把「Separate compiled code from source file」置为 false，安装后 VI 打开更快
- [更新] 安装时跳过 LLB 的 mass compile 与 mutation history 清理，缩短安装时间
- [修复] [#632](https://github.com/NEVSTOP-LAB/Communicable-State-Machine/issues/632) 修复状态注册的参数可能被外部消息打断的 Bug

**全局日志**

- [新增] [#462](https://github.com/NEVSTOP-LAB/Communicable-State-Machine/issues/462) 全局日志过滤设置支持广播过滤规则，覆盖「Global Rules」（所有模块）与「Module Rules」（指定模块）
- [新增] [#636](https://github.com/NEVSTOP-LAB/Communicable-State-Machine/issues/636) 新增 `[SyncMsg Complete]` 与 `[AsyncMsg Complete]` 日志类型，并把响应内容追加到这两类日志
- [新增] [#635](https://github.com/NEVSTOP-LAB/Communicable-State-Machine/issues/635) 支持自定义 USERLOG 名称，由「UserLog Name」输入指定
- [新增] [#638](https://github.com/NEVSTOP-LAB/Communicable-State-Machine/issues/638) 自定义的用户日志可以按全局过滤规则筛选
- [更新] 细化 `[Module Created]` 全局日志的内容
- [修复] [#634](https://github.com/NEVSTOP-LAB/Communicable-State-Machine/issues/634) 修复 USERLOG 不受全局过滤规则管理的问题

**调试工具**

- [新增] [#639](https://github.com/NEVSTOP-LAB/Communicable-State-Machine/issues/639) Debug Console 支持 Python CSM 模块：读取 Python 模块的 CSM API 列表并缓存
- [更新] [#639](https://github.com/NEVSTOP-LAB/Communicable-State-Machine/issues/639) API 下拉框自动补全 API 范围，并允许发送未预定义的 API

**文档与选板**

- [文档] 更新 en-us 与 zh-cn 两套 VI 说明文档：Python CSM API、全局日志过滤规则，以及本版本新增的 VI

**用户收益**

- 同一套代码在 Windows 与 Linux 上都能处理路径参数，跨平台工程不用再为分隔符写分支。
- 日志过滤可以按模块收敛，同步/异步消息的响应内容直接进日志，定位一次调用到底回了什么不再需要额外加探针。
- 自定义 USERLOG 有了名字也能被过滤规则管住，长期运行的工程日志体积更可控。
- 用 Python 写的 CSM 模块可以直接在 Debug Console 里调，调试链路和 LabVIEW 模块一致。

### 2. CSM-API-String-Arguments-Support

**功能改动（重点）**

- [更新] [#113](https://github.com/NEVSTOP-LAB/CSM-API-String-Arguments-Support/issues/113) 增强路径支持：`\` 与 `/` 都可作为路径分隔符，路径参数在 Linux 下正确转换
- [修复] [#111](https://github.com/NEVSTOP-LAB/CSM-API-String-Arguments-Support/issues/111) 设置参数时，未找到的参数不再把整个移位寄存器内容替换为默认值

### 3. CSM-INI-Static-Variable-Support

**功能改动（重点）**

- [修复] [#100](https://github.com/NEVSTOP-LAB/CSM-INI-Static-Variable-Support/issues/100) [#101](https://github.com/NEVSTOP-LAB/CSM-INI-Static-Variable-Support/issues/101) 支持 Linux 风格路径：`[__include]` 段中 `\` 与 `/` 都可作为路径分隔符
- [新增] 新增 `Convert API String to Cluster with Log(Default in Key).vim` 与 `Convert API String to Cluster with Log(Default in Session).vim`。行为与已有的 Convert API String to Cluster VI 一致，额外把解析出的数据作为 API String 广播到 CSM 全局日志，便于追溯每个值的来源

### 4. CSM DAQ Example

**功能改动（重点）**

- [修复] [#50](https://github.com/NEVSTOP-LAB/CSM-Continuous-Meausrement-and-Logging/issues/50) 修复声卡输入设备工作异常时 `SoundInput-DAQ` 反复刷错误日志的问题
- [更新] [#48](https://github.com/NEVSTOP-LAB/CSM-Continuous-Meausrement-and-Logging/issues/48) 在 `SoundInput-DAQ` 界面上为「Sound Input Device ID」添加说明，Linux 下更容易选到设备
- [修复] [#49](https://github.com/NEVSTOP-LAB/CSM-Continuous-Meausrement-and-Logging/issues/49) 修复界面在 Linux 下的字体与图标显示问题
- [更新] 清理包的构建目标，忽略生成的 `*.lvcsm` 文件
- [重构] 把 `Check_Broken_VIs` 与 `Build_VIPM_Library` 两个 CI 工作流合并为统一的 `labview-ci.yml`

## 同期其他更新

2026Q3 时间窗内，组织内还有几个仓库单独发版：

- [CSMScript](https://github.com/NEVSTOP-LAB/CSMScript-Development) v0.4：维护性更新
- [LabVIEW-Version-Selector](https://github.com/NEVSTOP-LAB/LabVIEW-Version-Selector) v2.1：替换 WMIC 相关功能
- [LabVIEW-QuickDrops-Manager](https://github.com/NEVSTOP-LAB/LabVIEW-QuickDrops-Manager) v2026.09.29：升级到 LabVIEW 2017
- [Try-Beta-Version-of-CSMF](https://github.com/NEVSTOP-LAB/Try-Beta-Version-of-CSMF) v2026.August：发布到 VIPM

## 完整变更来源

- Communicable-State-Machine: https://github.com/NEVSTOP-LAB/Communicable-State-Machine/releases/tag/v2026.Q3
- CSM-API-String-Arguments-Support: https://github.com/NEVSTOP-LAB/CSM-API-String-Arguments-Support/releases/tag/v2026.Q3
- CSM-INI-Static-Variable-Support: https://github.com/NEVSTOP-LAB/CSM-INI-Static-Variable-Support/releases/tag/v2026.Q3
- CSM-Continuous-Meausrement-and-Logging: https://github.com/NEVSTOP-LAB/CSM-Continuous-Meausrement-and-Logging/releases/tag/v2026.Q3

## 结尾

欢迎大家升级到 2026Q3 并反馈实际使用体验，尤其是 Linux 下的路径处理与日志过滤配置。你可以通过 GitHub / Gitee 提交 issue、讨论改进方向，或直接参与 CSM 生态共建。
