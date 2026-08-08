# Don't Mess Around / 不要乱搞

A Codex skill for writing transparent, single-path research data code that follows the researcher's rules exactly.

一个面向科研数据处理的 Codex skill：要求 AI 忠实执行研究者给出的转换规则，保持代码线性、透明、便于人工审核，不为了“保证跑通”而擅自增加备用处理路径。

## Why this skill exists / 为什么需要它

AI-generated data code often tries to be overly defensive. It may add speculative `if/else` branches, catch errors, switch matching keys, coerce values, fill missing data, or silently skip problematic records. Although this can make a script finish successfully, it can also hide how the data was actually transformed.

在科研分析中，代码能够运行并不是唯一目标。研究者还需要确认：

- 哪些数据发生了变化；
- 转换按照什么顺序执行；
- 哪些记录被筛选或合并；
- 是否存在未经确认的缺失值、异常值或类型处理；
- 报错时，程序是否偷偷换了一套处理方式。

This skill tells Codex to optimize for faithful transformation and low-cost human review instead of maximum abstraction or fault tolerance.

## Core behavior / 核心行为

When this skill is active, Codex should:

- treat the user's stated research rules as the complete transformation contract;
- write scientifically meaningful transformations in visible execution order;
- prefer descriptive intermediate variables over long chains and generic wrappers;
- avoid speculative guards, retries, fallback algorithms, and silent data repair;
- let real errors surface at the transformation that caused them;
- add compact progress output and useful data-state summaries;
- inspect or plot the relevant data after a real failure instead of pre-building recovery paths;
- ask before making a change that would alter scientific meaning.

启用后，Codex 应当：

- 只执行用户明确指定的数据转换；
- 按真实运行顺序展开核心处理逻辑；
- 使用清楚的中间变量，避免把转换藏进笼统函数；
- 不预设大量 `if/else`、重试、默认值或替代算法；
- 不擅自填补、删除、去重、强制转换或模糊匹配数据；
- 在关键步骤打印进度、数据形状和筛选前后数量；
- 遇到真实错误时停下来检查，而不是自动绕过去；
- 任何会改变科学规则的修复都交由研究者决定。

## Example / 示例

Without this skill, an agent may invent a fallback:

```python
if "subject_id" in clinical.columns:
    key = "subject_id"
else:
    key = "patient_id"

try:
    merged = clinical.merge(laboratory, on=key)
except Exception:
    merged = clinical.merge(laboratory, on="name")
```

With this skill, the requested transformation remains explicit:

```python
print("[1/2] Merge laboratory data by subject_id")
print(f"clinical rows: {len(clinical)}")
print(f"laboratory rows: {len(laboratory)}")

merged = clinical.merge(
    laboratory,
    on="subject_id",
    how="left",
)

print(f"merged rows: {len(merged)}")
```

If `subject_id` is missing or incompatible, the operation fails visibly. The researcher can then inspect the relevant data and decide how the rule should change.

如果 `subject_id` 不存在或不兼容，代码会直接暴露错误。研究者随后可以检查相关数据，并亲自决定是否以及如何修改规则。

## Installation / 安装

Clone the repository into the Codex skills directory on a Linux server:

```bash
git clone https://github.com/Xusunzzz/dont-mess-around.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/dont-mess-around"
```

Windows PowerShell:

```powershell
git clone https://github.com/Xusunzzz/dont-mess-around.git `
  "$env:USERPROFILE\.codex\skills\dont-mess-around"
```

Restart the Codex CLI session after installation so the skill can be discovered.

安装完成后，重新启动 Codex CLI 会话，让 Codex 重新发现这个 skill。

## Usage / 使用

Invoke the skill explicitly at the beginning of a task:

```text
Use $dont-mess-around to process this dataset according to the following rules:
1. Keep observations with age >= 18.
2. Join laboratory.csv using subject_id.
3. Do not impute missing values.
4. Save the result as analysis_data.csv.
```

中文也可以：

```text
使用 $dont-mess-around 按照以下规则处理数据：
1. 保留 age >= 18 的记录。
2. 使用 subject_id 合并 laboratory.csv。
3. 不填补缺失值。
4. 将结果保存为 analysis_data.csv。
```

The skill controls **how Codex writes and debugs the code**. The task prompt must still define **how the data should be transformed**.

这个 skill 负责约束“AI 应该怎样写代码和处理报错”；具体“数据应该怎样转换”，仍然需要由任务提示词说明。

## Best suited for / 适用范围

- exploratory scientific analysis;
- Jupyter notebooks and R Markdown;
- researcher-reviewed Python, R, Julia, or SQL scripts;
- data cleaning, filtering, joining, reshaping, derivation, and summarization;
- workflows where scientific transparency matters more than fault tolerance.

它不应默认用于明确要求自动恢复、服务降级和生产级容错的系统。用户明确要求生产验证或备用路径时，以用户要求为准。

## Repository structure / 仓库结构

```text
dont-mess-around/
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

- `SKILL.md`: instructions loaded by Codex when the skill is triggered.
- `agents/openai.yaml`: display metadata and the default invocation prompt.
- `README.md`: human-facing explanation and installation guide.

## Important limitation / 重要限制

This skill reduces the likelihood of hidden transformations and invented fallback behavior, but it does not replace scientific judgment or human code review.

它能够减少隐藏转换和擅自容错，但不能代替研究判断，也不能代替人工代码审核。
