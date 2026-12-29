# pi-ui 开发工作流

## 项目结构

```
pi-ui/
├── extensions/
│   ├── <plugin-name>/          # 每个插件一个子目录
│   │   ├── index.ts            # 入口文件（export default function）
│   │   └── ...                 # 插件的源码、测试等
│   └── ...
├── package.json                # 顶层 pi 包清单，声明所有插件入口
├── tsconfig.json               # 顶层 TypeScript 配置
└── README.md                   # 插件列表 + 安装说明
```

**关键规则**：每个插件在 `extensions/<name>/` 下，顶层 `package.json` 的 `pi.extensions` 里显式列出每个入口。外观/UI 类插件放这里，实用类插件放 [pi-utils](https://github.com/sjet47/pi-utils)。

## 新增插件

1. 在 `extensions/<plugin-name>/` 下写入口文件和源码
2. 顶层 `package.json` 的 `pi.extensions` 数组加一行 `"./extensions/<plugin-name>/index.ts",`
3. 合并依赖：runtime deps → `dependencies`，`@earendil-works/*` → `peerDependencies`，`typescript`/`@types/node` 等 → `devDependencies`
4. 更新 `tsconfig.json` 的 `include` 数组，加入 `"extensions/<plugin-name>"`
5. 更新 `README.md` 的插件表格
6. 在 `package.json` 的 `scripts.test` 里接入该插件的测试（如有）

### pi 插件能力速查

| 能力 | API | 说明 |
|------|-----|------|
| 注册命令 | `pi.registerCommand("name", { description, handler })` | 用户输 `/name` 触发 |
| 注册快捷键 | `pi.registerShortcut("f3", { description, handler })` | F3 键，或 `Key.ctrlShift("f")` |
| 注册工具 | `pi.registerTool({ name, description, parameters, execute })` | LLM 可调用 |
| 注册 flag | `pi.registerFlag("my-flag", { type, default })` | CLI 参数 `--my-flag` |
| 拦截请求 | `pi.on("before_provider_request", handler)` | 修改发给 AI provider 的 payload |
| 状态栏 | `ctx.ui.setStatus("key", text)` | 显示在 footer |
| 通知 | `ctx.ui.notify(message, level)` | level: info/warning/error |
| 持久化 | `pi.appendEntry(type, data)` | 写入 session，跨 /new 不丢 |
| 自定义渲染 | `ctx.ui.custom()` | 复杂 UI 覆盖层 |
| 存储 | `pi.on("session_shutdown", ...)` → 写文件 | session 生命周期管理 |

完整 API 参见 pi 官方文档中的 [extensions.md](https://github.com/earendil-works/pi-coding-agent/blob/main/docs/extensions.md)。

### 状态栏设计模式

开关型功能的状态栏呈现（以「开启但当前不适用」为例）：

| 状态 | 显示 | 颜色 | 含义 |
|------|------|------|------|
| OFF | *(空)* | — | 不占空间 |
| ON + 生效 | `⚡fast` | accent | 正在工作 |
| ON + 暂不适用 | `⚡` | muted | 开了但闲置 |

原则：不用星号或 warning 颜色表达「暂不适用」，那只传达「有问题」的错误信号。

## npm 依赖管理

- 纯 JS 依赖（如 `typebox`）直接写进 `dependencies`
- 提交 `package-lock.json`，保证确定性安装
- native addon 的 `allowScripts` 放行规则与 Node 运行时约束见 [pi-utils](https://github.com/sjet47/pi-utils) 的 AGENTS.md

## 两套 git clone 管理

pi 通过 `pi install git:github.com/sjet47/pi-ui` 会克隆到：

| 路径 | 用途 |
|------|------|
| `~/repo/pi-ui/` | **开发仓库** — 改代码、提交 |
| `~/.pi/agent/git/github.com/sjet47/pi-ui/` | **pi 运行时克隆** — 加载插件 |
| `~/dotfiles/pi-agent/git/github.com/sjet47/pi-ui/` | **备用的 dotfiles 路径**（视配置） |

**提交流程**：

```bash
# 1. 在开发仓库改代码、提交、推送
cd ~/repo/pi-ui
git add -A && git commit -m "..." && git push

# 2. 更新 pi 运行时克隆（不然 /reload 的还是旧代码）
cd ~/.pi/agent/git/github.com/sjet47/pi-ui
git fetch origin && git merge --ff-only origin/main

# 3. 如果有 dotfiles 路径也要更新
cd ~/dotfiles/pi-agent/git/github.com/sjet47/pi-ui
git fetch origin && git merge --ff-only origin/main
```

## 安装与调试

```bash
pi -e .                 # 从源码目录直接测试（不需要发布）
npm run typecheck       # 检查 TypeScript 类型
pi list                 # 查看 pi 加载了哪些扩展
```

TUI 里输入 `/reload` 实时重载；错误日志在 `~/.pi/agent/pi-debug.log`。

## 测试

```bash
npm test                                                     # 全部测试
node --import tsx --test extensions/pi-footer/tests/*.test.ts
node --import tsx --test extensions/pi-mr/tests/*.test.ts
node --import tsx --test extensions/pi-wordle/test/*.test.ts
vitest run --config extensions/pi-recap/vitest.config.ts
cd extensions/pi-execution-time && node --test tests/*.test.ts
cd extensions/pi-compact-calls && node --test tests/*.test.ts
```

测试原则：优先测 store/纯逻辑层，mock pi 事件层；store/DB 测试用 `mkdtempSync` 创建临时目录，测试完清理。
