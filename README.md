# code-cdoe-skill · 科研数据分析与复现

让 Claude Code、Codex 或 Hermes Agent 帮你整理、运行和检查 Bash、R、Python 分析。每个可以单独运行和验收的分析阶段放在一个文件夹里，包含输入、脚本、结果和说明。拿到文件夹的人可以知道用了什么数据、怎样运行、哪些结果已经验证。

适用于新建分析、修改脚本、重跑结果、修复图件，以及根据服务器上的脚本和日志恢复分析步骤。

## 快速上手

### 1. 安装 Skill

[下载 ZIP](https://github.com/Lbirds/code-cdoe-skill/raw/refs/heads/main/downloads/code-cdoe-skill.zip) 后，直接解压到所用客户端的技能目录。压缩包内已包含 `code-cdoe-skill` 文件夹，无需改名。解压后应能在技能目录下直接找到 `code-cdoe-skill/SKILL.md`。

| 客户端 | 默认个人安装位置 | 在对话中调用 |
|---|---|---|
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/code-cdoe-skill/` | `$code-cdoe-skill` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/code-cdoe-skill/` | `/code-cdoe-skill` |
| [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills/) | `~/.hermes/skills/code-cdoe-skill/` | `/code-cdoe-skill` |

`~` 表示用户主目录。只在当前项目使用时，Codex 和 Claude Code 分别使用项目下的 `.agents/skills/` 和 `.claude/skills/`。自定义了 Hermes 主目录或配置档案时，以当前启用的技能目录为准。

安装后新开会话，使用上表中的命令调用 Skill。运行分析前，请准备相应的解释器和依赖包。

### 2. 试跑一个例子

把 [assets/minimal](assets/minimal/) 整个复制到工作目录，在副本中打开终端，使用 Python 3.11 或更高版本执行下面的命令。示例只依赖标准库，包含 4 条合成数据。

```sh
python code.txt
```

成功后，`output/summary.tsv` 中 A、B 两组各有 2 个样本，均值分别为 **3 和 7**。`output/means.svg` 会显示对应的柱状图。详见[示例说明](assets/minimal/readme.md)。

### 3. 说清楚要整理还是要运行

**只整理已有材料**

> 按文件名前缀分组，每个前缀一个文件夹，里面只保留四件套。把每组用到的辅助代码合并到 code.txt。保留原始数据及必要证据，列出缺失的输入和参数。本次只整理并检查入口，不运行分析。

**实际分析、绘图并检查结果**

> 用 Python 读取 A.tsv，按 group 计算 value 的均值并画柱状图。检查环境后实际运行，核对每组样本数、均值和图中标签。把表格和图写入 output，检查结果后在 readme.md 中简述观察到的差异。

**修复 R 图件并验证迁移**

> 修复所有面板的分组标签，保留已确认的统计方法和参数。把模块单独复制到临时目录，从空的 output 开始运行，核对图件、源数据和退出码。保留原有结果，说明哪些运行方式经过了实际验证。

## 一个分析阶段的四件套

```text
03_GWAS/
├── input/
├── output/
├── code.txt
└── readme.md
```

| 名称 | 放什么 |
|---|---|
| `input/` | 本阶段实际读取的数据、分析图像，或必要且有效的数据链接 |
| `code.txt` | 可以直接执行的脚本，包含分析、绘图、参数、路径处理和必要检查 |
| `output/` | 脚本生成的结果数据和图件，默认平铺存放 |
| `readme.md` | 数据来源、方法与参数、软件版本、运行命令、结果、验证范围和需要的解读 |

同一项分析及其配图可以放在一起，例如 GWAS 结果表和曼哈顿图。后续若以 GWAS 结果为输入独立运行 COJO，则另建一个阶段。四件套适用于新建或明确要求整理的分析阶段。仅修改代码或重跑已有项目时，优先沿用原入口和目录。

脚本负责计算和绘图。Agent 核对实际结果后，将独立图注、文字报告和分析解读写入 `readme.md`。

## 如何在另一台电脑运行

复制完整的分析文件夹，保留内部相对路径。先看该模块的 `readme.md`，确认脚本语言和依赖。`code.txt` 是统一的入口文件名，每次只用对应语言运行。

| 环境 | 运行方式 |
|---|---|
| RStudio | 在 Console 执行 `source(file.choose(), encoding = "UTF-8")`，选择该模块的 R 版 `code.txt` |
| R 命令行 | 在模块目录执行 `Rscript code.txt` |
| Python、VS Code、PyCharm | 选择项目解释器，在模块目录的终端执行 `python code.txt` |
| Jupyter | 用当前内核的 `sys.executable` 启动已保存的脚本，见[示例](assets/minimal/readme.md) |
| Bash | 在具备 Bash 的环境中进入模块目录，执行 `bash code.txt` |

### 环境和依赖

运行前，Skill 会检查解释器、软件版本和依赖，优先复用已有的兼容环境。详见 [R 环境指南](references/environment.md) 和 [Python 环境指南](references/python.md)。

### 输入文件太大怎么办

只做绘图时，可以随模块带上足以重绘的完整结果表，保留必要的标识、精度和数据来源。需要从原始数据复现时，不能擅自换成抽样数据或汇总表。

多组分析共用大型矩阵或基因型时，可以用只读链接或可配置的数据路径，记录版本、校验信息和重新连接方法。**依赖共享数据的文件夹，单独复制后仍需接入数据。** 如果要求离线独立运行，应把必要数据和配套文件放进 `input/`，再用隔离副本验证。详见[大文件处理规则](references/environment.md#large-inputs)。

## 怎样判断任务完成

实际运行后，检查退出码和本次生成的文件，核对表格数据和图件。运行失败时，保留已有结果和诊断信息。

从服务器恢复历史分析时，详见[历史分析恢复指南](references/server-snapshot.md)。

Skill 帮助检查执行和结果的一致性。统计方法是否适合、实验设计是否合理、结论是否得到支持，仍需结合研究问题和证据判断。

## 仓库内容

| 位置 | 用途 |
|---|---|
| [SKILL.md](SKILL.md) | Agent 的核心工作规则 |
| [references/agents.md](references/agents.md) · [agents/openai.yaml](agents/openai.yaml) | 客户端集成说明与可选的 Codex 界面信息 |
| [scripts/python_environment.py](scripts/python_environment.py) · [scripts/r_environment.R](scripts/r_environment.R) | Python 和 R 环境预检工具 |
| [assets/minimal/](assets/minimal/) · [tests/](tests/) | 可单独运行的合成数据示例与自动化测试 |

## 许可协议

本项目使用 [MIT 许可证](LICENSE)。
