# Blast Radius Agent 示例

语言：[English](README.md) | 中文

这个示例定义了一个 Docker-backed 单 agent，用来回答一个很具体的工程问题：
一次变更可能影响哪里？

它不是泛用 PR reviewer，而是专门在实现或合并前输出影响面地图：代码、测试、文档、
配置和部署路径。`octobus_servers` 和 qualified `capset_ids` 展示了如何给同一个
agent 授权项目级 OctoBus 能力，而不依赖 daemon 全局 OctoBus gateway。

## 前置条件

- `agent-compose` daemon 正在运行。
- 只有真正启动 agent sandbox 时才需要 Docker。
- 真正运行前，本地需要有 `agent-compose-guest:latest` 镜像。
- 真正调用模型需要可用的 Codex 凭证或 API 访问。
- OctoBus 对配置校验是可选的；让 agent 调用真实能力前，需要替换占位 server。

如需构建 guest 镜像，在仓库根目录执行：

```bash
task image:agent-compose-guest
```

继续前先检查 daemon：

```bash
agent-compose status
```

如果从源码树运行，把 `agent-compose` 替换为 `go run ./cmd/agent-compose`。

## Compose 文件

```yaml
name: blast-radius-agent

workspaces:
  current:
    provider: file
    path: .

octobus_servers:
  workbench:
    url: https://octobus.example

agents:
  blast-radius:
    display_name: Blast Radius Agent
    provider: codex
    image: agent-compose-guest:latest
    driver:
      docker: {}
    workspace:
      name: current
    capset_ids:
      - workbench/repo_tools
    system_prompt: |
      You are Blast Radius Agent, an engineering impact analyst.
```

本地 `file` workspace 的 `.` 是相对当前 compose 文件所在目录。日常使用时，
把这份 compose 文件放到要分析的仓库根目录，这样 agent 看到的 workspace 就是目标项目。

`workbench/repo_tools` 是项目级 OctoBus 声明。`workbench` 用于选择
`octobus_servers.workbench`，OctoBus 实际收到的 capset ID 是 `repo_tools`。

## 校验和应用

在这个目录下执行：

```bash
agent-compose config
agent-compose up
agent-compose ls
```

从仓库根目录直接用源码运行：

```bash
go run ./cmd/agent-compose --file examples/agent-compose/blast-radius-agent/agent-compose.yml config
go run ./cmd/agent-compose --file examples/agent-compose/blast-radius-agent/agent-compose.yml up
go run ./cmd/agent-compose --file examples/agent-compose/blast-radius-agent/agent-compose.yml ls
```

预期结果：

- `config` 打印规范化后的 `workspaces`、`octobus_servers` 和 `capset_ids`。
- `up` 创建或更新 project 和 `blast-radius` agent。
- `ls` 显示该 agent 使用 Docker 和 `agent-compose-guest:latest`，scheduler 为 `false`。

## 可选 OctoBus 配置

把占位 server 替换成你的 OctoBus 地址，并把 token 放到 dotenv 文件或环境变量里：

```yaml
env_file:
  - .env

octobus_servers:
  workbench:
    url: ${OCTOBUS_URL}
    token: ${OCTOBUS_TOKEN}
```

URL 必须是绝对 `http` 或 `https` origin，例如 `https://octobus.example`，
不能包含 path、query、fragment 或 userinfo。

## 示例 prompt

实现前使用：

```bash
agent-compose run blast-radius --prompt "We plan to add project-scoped OctoBus servers to agent-compose.yml. What could this affect?"
```

review 前使用：

```bash
git diff --stat
git diff
agent-compose run blast-radius --prompt "Review the current diff as a blast-radius analysis. Focus on tests, docs, config compatibility, and deployment risk."
```

清理 project 和正在运行的 project sandboxes：

```bash
agent-compose down
```
