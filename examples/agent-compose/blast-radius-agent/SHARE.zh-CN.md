# 【AC&OC分享】用 Agent-Compose + OctoBus 做一个 Blast Radius Agent

这次我做了一个很小的 agent demo：`Blast Radius Agent`。它的目标不是替代
PR reviewer，也不是做一个万能聊天助手，而是专门回答研发工作里经常被低估的问题：

> 这次变更可能影响哪里？

输入可以是一段需求、bug 描述、commit diff 或 PR 说明。它输出影响面地图：
可能受影响的模块、应该重点看的文件、要跑或要补的测试、文档和部署检查项、风险等级，
以及最小验证计划。

## 为什么选这个方向

我参考了一些 agent-compose demo：聊天 agent、创建 agent 的 agent、定时 agent、
事件驱动工作流、动态工作流。它们都能展示控制面能力，但我更想做一个日常开发里能
马上用起来的 agent。

`Blast Radius Agent` 的边界比较清楚：

- 实现前，帮你判断需求会牵动哪些模块。
- review 前，帮你从 diff 推断测试、文档、配置和部署风险。
- 排查 bug 时，帮你列出最小验证路径。
- 默认不自动改代码，只输出风险地图，适合放在团队流程前置环节。

## Agent-Compose 负责什么

Agent-Compose 在这个 demo 里承担三件事：

1. 用 `agent-compose.yml` 声明 agent，而不是把运行方式散落在脚本里。
2. 用 Docker driver 给 agent 一个隔离 sandbox。
3. 用 `workspace` 把待分析项目复制成一次运行的快照，避免 agent 直接改原目录。

核心配置如下：

```yaml
name: blast-radius-agent

workspaces:
  current:
    provider: file
    path: .

agents:
  blast-radius:
    provider: codex
    image: agent-compose-guest:latest
    driver:
      docker: {}
    workspace:
      name: current
```

这里的 `path: .` 是相对 compose 文件所在目录，所以这个 demo 最适合直接放到
目标仓库根目录使用。

## OctoBus 负责什么

OctoBus 更适合做能力层：代码索引、仓库查询、issue/PR 信息、CI 状态、内部系统等。
Agent-Compose 只负责声明 agent 可以用哪些 capability set。

这个 demo 用的是项目级 OctoBus server：

```yaml
octobus_servers:
  workbench:
    url: https://octobus.example

agents:
  blast-radius:
    capset_ids:
      - workbench/repo_tools
```

`workbench/repo_tools` 里，`workbench` 是 Agent-Compose 用来选择上游 OctoBus
server 的名字，真正传给 OctoBus 的 capset ID 是 `repo_tools`。

真实环境里可以改成：

```yaml
env_file:
  - .env

octobus_servers:
  workbench:
    url: ${OCTOBUS_URL}
    token: ${OCTOBUS_TOKEN}
```

token 不会注入 sandbox，只由 daemon 在代理 capability 调用时使用。这一点很重要：
agent 能调用被授权的能力，但不直接拿到 OctoBus 凭证。

## 踩坑记录

### 1. workspace 的路径不能逃出 compose 所在目录

一开始我想把示例目录里的 compose 直接指向仓库根目录，例如 `../../..`。这会被
Agent-Compose 拒绝，因为本地 workspace path 必须停留在 project root 内。

正确做法是：demo 目录用于展示和校验；实际使用时，把 `agent-compose.yml`
放到要分析的项目根目录。

### 2. 顶层必须写 `workspaces`

项目级 workspace 的顶层字段是复数 `workspaces`。Agent 选择 workspace 时才使用
单数 `workspace`：

```yaml
workspaces:
  current:
    provider: file
    path: .

agents:
  blast-radius:
    workspace:
      name: current
```

### 3. OctoBus URL 必须是 origin

项目级 OctoBus server 的 URL 需要是 `http` 或 `https` 的绝对 origin。
不能带 path、query、fragment 或 userinfo。也就是说：

```yaml
url: https://octobus.example
```

而不是：

```yaml
url: https://octobus.example/api?tenant=dev
```

### 4. `capset_ids` 的 qualified 写法只是路由选择

`workbench/repo_tools` 不是把完整字符串传给 OctoBus。Agent-Compose 会用
`workbench` 找到项目里的 OctoBus server，然后把 `repo_tools` 作为 capset ID
传给 OctoBus。

这个设计可以让一个项目同时接多个 OctoBus 实例：

```yaml
capset_ids:
  - internal/repo_tools
  - public/search
```

### 5. system prompt 要约束输出形态

如果只写“帮我分析影响面”，agent 容易变成泛泛建议。这个 demo 的 system prompt
强制输出固定结构：

- Change summary
- Likely affected areas
- Files or directories to inspect
- Tests to run or add
- Documentation or deployment checks
- Risk level
- Smallest useful validation plan

这样结果更容易进入真实开发流程。

## 使用方式

校验配置：

```bash
agent-compose config
```

应用 project：

```bash
agent-compose up
```

实现前分析：

```bash
agent-compose run blast-radius --prompt "We plan to add project-scoped OctoBus servers to agent-compose.yml. What could this affect?"
```

review 前分析当前 diff：

```bash
git diff
agent-compose run blast-radius --prompt "Review the current diff as a blast-radius analysis. Focus on tests, docs, config compatibility, and deployment risk."
```

## 后续可以怎么扩展

这个 demo 现在保持单 agent，后续可以接更多能力：

- OctoBus repo search：查询历史实现和相似变更。
- OctoBus issue/PR：补充相关 issue、review 讨论和回归记录。
- CI capability：读取最近失败的 job，把验证计划变成具体命令。
- scheduler：每天生成项目风险雷达，但仍然复用同一个 agent。

我的结论是：Agent-Compose 很适合声明和运行 agent，OctoBus 很适合把外部能力收敛成
受控 capability。两者组合起来，最好的第一个 demo 不一定是复杂工作流，而是一个
边界清楚、输出稳定、能马上嵌入研发流程的小 agent。
