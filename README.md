# Job Apply Assistant — Claude Code 版

一个面向招聘网站半自动投递流程的 **Claude Code skill**。当前版本优先解决"高回复率的精投"而不是海投。

> 📌 **分支说明**
> - `main` —— 原 Codex skill 版本（按 `~/.codex/skills/` 安装）
> - `claude-code` ← **你正在看的分支**：Claude Code 版本，做了反风控加固、问候语流程改造、移除 Codex 专用文件

## 与 main (Codex 版) 的关键差异

| 维度 | main (Codex) | claude-code (本分支) |
|---|---|---|
| 安装路径 | `~/.codex/skills/job-apply-assistant/` | 项目级 `.claude/skills/job-apply-assistant/` 或用户级 `~/.claude/skills/` |
| 问候语生成 | Python 脚本拼接模板 | 脚本不生成，由 Claude 现场为每个岗位独立撰写（防 HR 一眼识别批量） |
| 反风控 | sleep + jitter | 新增 selenium-stealth、CDP webdriver 隐藏、逐字符打字、鼠标路点轨迹、HTTP 头补齐、greeting 相似度拦截 |
| Codex 专用文件 | `agents/openai.yaml`、`scripts/install_skill.py` | 已移除 |

## 安装

### 1. 把 skill 放到 Claude Code 能识别的位置

**项目级（推荐）**：clone 后把 `job-apply-assistant/` 放到你的项目的 `.claude/skills/` 下：

```powershell
cd <你的工作目录>
mkdir -p .claude\skills
git clone -b claude-code https://github.com/m15383013399-commits/boss.git temp-boss
Copy-Item -Recurse temp-boss\job-apply-assistant .claude\skills\
Remove-Item -Recurse temp-boss
```

**用户级**（所有项目都能用）：

```powershell
git clone -b claude-code https://github.com/m15383013399-commits/boss.git temp-boss
Copy-Item -Recurse temp-boss\job-apply-assistant $env:USERPROFILE\.claude\skills\
Remove-Item -Recurse temp-boss
```

### 2. 安装 Python 依赖

```powershell
python -m pip install -r .claude\skills\job-apply-assistant\requirements.txt
```

依赖：`beautifulsoup4`、`pypdf`、`requests`、`selenium`、`selenium-stealth`

### 3. 放简历

把简历 PDF 放到工作目录根，文件名默认 `resume.pdf`。或者改 `.claude/skills/job-apply-assistant/scripts/default_config.json` 里的 `resume_source`。

### 4. ChromeDriver

不用手动下载。**Selenium 4.6+ 内置 Selenium Manager 会自动匹配**你本机 Chrome 版本拉对应 chromedriver。所以原 README 里的 `--driver-path` 参数现在可以省略。

如果你**已经**有 chromedriver 文件想用，照旧传 `--driver-path` 即可。

## 运行

### Phase 1：评估 + 起草

**用样例先跑通**：

```powershell
python .claude\skills\job-apply-assistant\scripts\run_phase1.py `
  --jobs .claude\skills\job-apply-assistant\scripts\sample_jobs.json `
  --config .claude\skills\job-apply-assistant\scripts\default_config.json
```

**采集真实 Boss 岗位**：先启动一个可见 Chrome（开启远程调试端口）：

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222
```

在浏览器里登录 Boss，打开搜索结果页。然后：

```powershell
python .claude\skills\job-apply-assistant\scripts\collect_jobs.py `
  --platform boss `
  --mode browser `
  --live-extract `
  --browser chrome `
  --debugger-address "127.0.0.1:9222" `
  --max-jobs 10 `
  --output .\output\boss-jobs.json
```

接着评估：

```powershell
python .claude\skills\job-apply-assistant\scripts\run_phase1.py `
  --jobs .\output\boss-jobs.json `
  --output-json .\output\assessments.json `
  --output-text .\output\assessments.txt
```

### Phase 1.5：让 Claude 为每个岗位独立写问候语

打开 Claude Code，让它读 `output/assessments.json`，对每个 delivery task 用其 `greeting_context` 字段写一条独立问候语，回填到 `final_greeting_text`。

⚠️ 跟以前不同：**脚本不会再帮你拼模板问候语**，`recruiter_greeting` 默认 `null`。这是为了避免每条投递长得一样，HR 一眼识破批量。

### Phase 2：投递

```powershell
# 草稿模式（最稳）：只填 1 条，不发送，自己确认
python .claude\skills\job-apply-assistant\scripts\execute_delivery_tasks.py `
  --tasks .\output\assessments.json `
  --debugger-address "127.0.0.1:9222" `
  --send-mode draft

# 确认模式：自动填好等你点发送
python .claude\skills\job-apply-assistant\scripts\execute_delivery_tasks.py `
  --tasks .\output\assessments.json `
  --debugger-address "127.0.0.1:9222" `
  --send-mode confirm `
  --max-tasks 5

# 全自动发送（注意风控！每天 ≤10 条）
python .claude\skills\job-apply-assistant\scripts\execute_delivery_tasks.py `
  --tasks .\output\assessments.json `
  --debugger-address "127.0.0.1:9222" `
  --send-mode send `
  --max-tasks 5
```

执行前脚本会校验：
- 每条 task 的 `final_greeting_text` 非空
- 任意两条 greeting 的 SequenceMatcher 相似度 < 0.70

任意一条不满足就拒绝执行，要求重写。

## 关于风控的现实预期

加固只是让脚本"不那么明显"，不能保证不被风控。Boss 还会看：
- TLS / JA3 指纹（requests 库无法仿真）
- 投递行为模式（连续投 N 条没有正常浏览）
- 账号信号（新号、回复率低、IP 异常）
- 平台 ML 模型（投递语义聚类）

**实操建议**：
- 每天 ≤ 10 条自动投递，**不要连续多天高频**
- 优先用 `confirm` 模式，让自己点发送
- 跑几条自动的，**穿插一些手动浏览**（看看不投的岗位、首页动态）
- 一旦页面跳到 `browser-check` / `_security_check`，**立刻停 24 小时**

## 不要提交到仓库的内容

`.gitignore` 已经覆盖：

- `resume.pdf` / `base简历.pdf` 等本地简历
- `output/` 评估和投递记录
- `job-apply-assistant/browser-profile/` Chrome 用户数据
- `chromedriver-win64/` driver 文件
- `__pycache__/`

## 后续方向

- 完善 Boss 薪资字体反混淆
- 调优猎聘真实页面解析
- 在投递间插入混淆性浏览动作
- 考虑用 `curl_cffi` 替代 requests 以仿真 TLS 指纹
