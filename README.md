# dev-preset

DeepSeek Harness (DSH) 的 Agent 预设 bundle：**「编程开发模式」**（preset id `dev`）。

在内置 `minimal` 精简组合的基础上追加 `str_replace_editor` 编辑工具，并把 persona 换成一组「先给结论、再列步骤」的输出规范。

## 预设概览

| 项目 | 值 |
| --- | --- |
| preset id | `dev` |
| 显示名 | 编程开发模式 |
| 说明 | 精简组合 + 编辑器：探索走持久 shell，改文件走 str_replace_editor |
| roster order | 3 |
| 包名 | `@local/dsh-dev-preset` |
| 外部依赖 | 无，只组合 dsh 自带插件 |

## 插件组合

| 条目 | 插件 | 作用 |
| --- | --- | --- |
| `persona` | `@deepseek-ai/dsh-persona` | 角色前缀；`complete: true`，`includeRuntimeContext: false` |
| `tool-fs` | `@deepseek-ai/dsh-tool-fs` | 只开 `readImage`，不开 `read` / `write` / `edit` |
| `compaction` | group | `isolate: { compaction: true }`，内含 `compaction-basic` 与 `/compact` 命令 |
| `persistent-shell` | group | `isolate: { terminals: true }`，持久 shell，跨命令保留状态 |
| `tool-str-replace-editor` | `@deepseek-ai/dsh-tool-str-replace-editor` | 追加项：Claude Code 风格编辑器，落盘走 Host `ctx.fs` |

### 平台分流

`persistent-shell` 组内四条按 `process.platform` 用 `!!js` 表达式互斥启用，因此同一时刻只有一个 shell 工具在线：

| 条目 | 生效平台 | 说明 |
| --- | --- | --- |
| `terminal-bash` / `persistent-bash` | 非 Windows | bash 方言，超时 300000 ms |
| `terminal-pwsh` / `persistent-pwsh` | Windows | `shellDialect: pwsh`，超时 300000 ms |

`!!js` 表达式由 `agent-preset` 的 group 标记原样保留，在各插件自身加载时才求值，不在本文件里执行。

## 与内置 `minimal` 的差异

内置声明位于 `@deepseek-ai/dsh-web-app` 的 `presets/minimal.patch.yml`，本 bundle **不修改**它，而是用 `insert` 插入一条独立声明，与 `minimal` 并列供会话选择。相对 `minimal` 只有两处改动：

1. `persona.prefix` 换成「先给结论、再列步骤、结尾给一个两分钟内可执行的动作」的规范。
2. 追加 `tool-str-replace-editor`。

其余条目（`tool-fs`、`compaction`、`persistent-shell` 及其全部参数）与 `minimal` 逐字一致。

## 工具面

- 可用：持久 shell（bash 或 pwsh）、`str_replace_editor`、`read_image`。
- 不可用：`read`、`write`、`edit`、`glob`、`grep`。

探索和验证走 shell，改文件走 `str_replace_editor`。如果你想要常规的读写工具，直接用内置 `standard` 或 `minimal` 更合适。

## 安装

### 方式一：作为 profile 的 git 依赖（本仓库当前的用法）

在 profile 的 `package.json` 里把本仓库加为依赖，并在 `dsh.profile.bundles` 中启用：

```json
{
  "dsh": {
    "profile": {
      "bundles": ["@local/dsh-dev-preset"]
    }
  },
  "dependencies": {
    "@local/dsh-dev-preset": "github:fuqiang-lab/dev-preset"
  }
}
```

然后在 profile 目录重新安装依赖，重启 DSH 后生效。

### 方式二：直接装本地目录

把本目录复制到任意位置，在 DSH 的 **插件（Plugins）** 里选 **添加插件（Add plugin）**，选择该目录。包装过程由插件管理器完成，不需要手工改 profile。

## 生效范围

- 装在 profile 里，**影响该 profile 的所有会话**，重启后仍然存在。
- 已经创建的会话及其子 Agent 保持启动时的插件组合；改动只在**新建会话**的预设选择器里体现。
- 预设声明激活失败时仍会留在列表中并附带诊断信息，修好文件后重装即可。

## 目录结构

```
.
├── package.json        # 包清单；dsh.bundle.patch 指向下方文件
├── cordis.patch.yml    # 唯一有实际内容的文件：预设声明
├── README.md           # 本文件
└── .gitattributes      # 固定 LF，避免 YAML 被转成 CRLF
```

`.gitignore` 有意不提交，本机忽略规则放在 `.git/info/exclude`。

## 修改建议

- 改 `persona.prefix` 是调整行为最低风险的方式，不会动工具集合。
- 想加工具就往 `plugins` 列表里追加条目；插件名必须能在 dsh 安装或 profile 里解析到，否则激活失败。
- 想整体替换内置预设（而不是并列新增），把 `- insert:` 换成按行 id 覆盖，例如 `- id: preset-minimal`，并且必须重述完整的 `config`——覆盖会整段替换，不会合并。
- 改完要重装 bundle 并新建会话才能看到效果。
