# GitHub 建仓与 AI 编程应用协作手册

适用于 Codex、Google Antigravity，以及其他能够打开本地项目的 AI 编程应用。本文从创建 GitHub 仓库开始，说明如何把项目放到电脑上、交给 AI 修改、检查结果，再通过 Git 提交并同步回 GitHub。

文档核对日期：2026-12-03。应用界面的名称和位置可能随版本调整；Git 命令部分可在应用内终端或系统终端执行。

## 目录

1. [先理解项目如何流转](#1-先理解项目如何流转)
2. [安装工具与配置身份](#2-安装工具与配置身份)
3. [路线 A：先在 GitHub 建仓库，再克隆到电脑](#3-路线-a先在-github-建仓库再克隆到电脑)
4. [路线 B：把已有本地项目上传到空仓库](#4-路线-b把已有本地项目上传到空仓库)
5. [一个可交接的完整仓库应有什么](#5-一个可交接的完整仓库应有什么)
6. [在 Codex 或 Antigravity 中打开项目](#6-在-codex-或-antigravity-中打开项目)
7. [一次完整的修改、检查、提交与推送](#7-一次完整的修改检查提交与推送)
8. [用功能分支与 Pull Request 合并改动](#8-用功能分支与-pull-request-合并改动)
9. [在不同应用或不同电脑之间接力](#9-在不同应用或不同电脑之间接力)
10. [推送失败与冲突处理](#10-推送失败与冲突处理)
11. [撤销操作与忽略文件](#11-撤销操作与忽略文件)
12. [常用命令速查与完成检查](#12-常用命令速查与完成检查)
13. [官方参考资料](#13-官方参考资料)

## 1. 先理解项目如何流转

```text
GitHub 远程仓库
    │
    │ git clone：第一次取得项目
    │ git pull：以后取得并整合远程更新
    ▼
电脑上的项目目录 ← Codex / Antigravity 打开这个目录并修改文件
    │
    │ git add：挑选本次提交的内容
    ▼
暂存区
    │ git commit：把暂存内容保存为本地版本
    ▼
本地 Git 仓库
    │ git push：把本地提交同步到远程分支
    ▼
GitHub 远程仓库
```

| 名词 | 意思 |
| --- | --- |
| Repository / repo / 仓库 | 项目文件及其 Git 版本历史 |
| 工作区 | 你和 AI 正在编辑的文件 |
| 暂存区 / staging area | 已用 `git add` 选中，准备放进下一次提交的内容 |
| Commit / 提交 | 一个可追踪的本地版本，有提交 ID 和说明 |
| Branch / 分支 | 一条开发线路；`main` 常作为主分支 |
| `origin` | 远程仓库的常用本地别名，可用 `git remote -v` 查看实际地址 |
| Upstream / 上游分支 | 当前本地分支默认对应的远程分支 |
| Pull Request / PR | 请求将一个分支的改动审查并合并到另一个分支 |
| Worktree / 工作树 | 同一 Git 仓库的另一份独立检出目录，便于并行开发 |

**保存文件、commit 和 push 是三个不同动作。** 保存只更新文件；commit 创建本地版本；push 才把提交传到 GitHub。新文件没有被 `git add` 并提交，也不会随着 push 上传。

本地项目交给 AI 应用时，通常只需要让应用打开项目根目录。只把 GitHub 网页链接贴进聊天，并不能证明 AI 已经取得本地文件或写入权限。是否能读取、修改和推送，应通过实际路径、Git 状态和操作结果确认。

## 2. 安装工具与配置身份

### 2.1 准备工具

- 一个可登录的 [GitHub 账号](https://github.com/)。
- [Git](https://git-scm.com/install/)：负责本地版本控制。
- [GitHub CLI（`gh`）](https://cli.github.com/)：本文用它完成 GitHub 登录；Git 本身也可使用其他认证方式。
- 已安装并登录的 Codex 或 [Google Antigravity](https://antigravity.google/)。

macOS 可使用“终端”；Windows 建议使用 Git for Windows 附带的 Git Bash。本文的 `mkdir -p`、`~/Projects` 等示例按 macOS / Linux / Git Bash 写法提供；使用 PowerShell 时，请换成对应的本地目录和建目录方式。

安装后重新打开终端，检查：

```bash
git --version
gh --version
```

能看到版本号即可；若提示找不到命令，先完成安装或修正 PATH。

### 2.2 设置提交署名

把引号中的内容替换成自己的名字与邮箱：

```bash
git config --global user.name "Your Name"
git config --global user.email "YOUR_GITHUB_EMAIL"
git config --global init.defaultBranch main
```

邮箱可使用 GitHub 账号中已验证的邮箱，或在 GitHub **Settings → Emails** 中查看的私密提交邮箱。不要自行猜测 `noreply` 地址。详见 [GitHub 提交邮箱设置](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address)。

`--global` 表示对当前电脑用户的仓库生效。需要为单个项目使用不同署名时，在项目目录执行同样的 `user.name` / `user.email` 命令并去掉 `--global`。

**署名配置不是 GitHub 登录，也不会自动获得仓库写入权限。**

### 2.3 登录 GitHub

本文统一使用 HTTPS 仓库地址。运行：

```bash
gh auth login
```

按提示选择 GitHub.com、HTTPS、浏览器登录；如果询问是否用 GitHub 凭据认证 Git，选择 Yes。根据终端提示在浏览器完成授权，然后检查：

```bash
gh auth status
```

若 CLI 已登录，但 Git 仍未使用这套凭据，可运行：

```bash
gh auth setup-git
```

应用账号登录与 GitHub 的 Git 认证是不同环节。登录 Codex 或 Antigravity，并不代表 `git push` 已认证。以上登录流程见 [GitHub CLI 官方说明](https://cli.github.com/manual/gh_auth_login)。

不使用 `gh` 时，可按 [GitHub 凭据认证说明](https://docs.github.com/en/get-started/git-basics/caching-your-github-credentials-in-git) 配置凭据管理器，或使用 SSH。GitHub 的 HTTPS Git 操作不能用账号密码代替访问令牌；不要把令牌写进仓库 URL、README 或聊天记录。

### 2.4 示例中的占位符

| 示例值 | 替换成什么 |
| --- | --- |
| `YOUR_USERNAME` | GitHub 用户名；组织仓库则填组织名 |
| `CodeCraft` | 你自己的仓库名 |
| `~/Projects/CodeCraft` | 实际本地项目目录 |
| `main` | 仓库真实的主分支名；有些项目仍用 `master` |
| `src/app.py` | 实际修改的文件路径；没有此文件就不要照抄 |

命令逐段执行，先看上一步是否成功。本文各路线和故障示例是不同情境，不要把所有代码块连成一个脚本运行。

## 3. 路线 A：先在 GitHub 建仓库，再克隆到电脑

**适合从零开始，推荐初学者选这条路线。** 已有本地代码、想保留本地历史的情况见路线 B。两条路线选一条即可。

### 3.1 在 GitHub 创建仓库

1. 登录 GitHub，打开右上角的 **+ → New repository**。
2. 选择 Owner，填写 Repository name，例如 `CodeCraft`。
3. 填写 Description，说明项目用途。
4. 根据需要选择 Public 或 Private。Public 的代码对外可见。
5. 添加 README；按项目语言选择 `.gitignore` 模板。需要开源时再选择合适的 License。
6. 点击 **Create repository**。

这条路线允许 GitHub 初始化 README 等文件，因为下一步会直接克隆这份历史。参考：[GitHub 创建仓库说明](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)。

### 3.2 把仓库克隆到电脑

仓库页面选择 **Code → HTTPS**，复制克隆地址，然后执行：

```bash
mkdir -p ~/Projects
cd ~/Projects
git clone https://github.com/YOUR_USERNAME/CodeCraft.git
cd CodeCraft
```

如果已经有名为 `CodeCraft` 的目录，先确认它是什么，不要直接覆盖。`git clone` 会创建项目目录并配置 `origin`。

检查结果：

```bash
git rev-parse --show-toplevel
git status
git remote -v
git branch --show-current
```

应看到正确的项目路径、远程地址和当前分支。新克隆的项目通常显示工作区干净。

**已经 clone 的仓库，不需要再执行 `git init` 或 `git remote add origin`。** “Download ZIP”得到的文件包不包含正常克隆的 Git 历史与远程配置；要持续 push / pull，请使用 clone。参考：[GitHub 克隆仓库说明](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)。

完成后跳到第 5 节补齐项目内容，再按第 6 节打开应用。

## 4. 路线 B：把已有本地项目上传到空仓库

**适合代码已经在电脑上的情况。**

### 4.1 在 GitHub 创建空仓库

按路线 A 的网页步骤创建仓库，但这次**不要添加 README、`.gitignore` 或 License**，让远程保持空仓库。这样本地首次提交不会与远程各自产生一套独立历史。参考：[GitHub 上传已有本地代码说明](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)。

### 4.2 进入本地项目并确认状态

把路径替换成实际项目路径；路径有空格时保留引号：

```bash
cd "/actual/path/to/CodeCraft"
git status
```

- 若提示 `not a git repository`，可继续初始化。
- 若已经是 Git 仓库，先运行 `git rev-parse --show-toplevel`、`git branch --show-current` 和 `git remote -v`，确认它属于哪个项目。保留已有历史，不要机械重建或改名分支。
- 若显示的仓库根目录是父目录，先停下来确认是否误入了另一个仓库。例如输出是用户主目录，而你只打算上传一个项目时，应先厘清仓库范围，避免把个人文件加入提交。

### 4.3 初始化尚未使用 Git 的项目

以下仅适用于没有 Git 仓库的目录：

```bash
git init -b main
```

先在编辑器中创建 `readme.md` 和适合项目的 `.gitignore`，检查不应上传的文件已被排除。再提交：

```bash
git status
git add readme.md .gitignore
```

按实际情况继续添加源码、配置和测试文件。例如确实有 `src` 与 `tests` 目录时：

```bash
git add src tests
```

检查本次提交包含哪些内容，再创建首个版本：

```bash
git diff --cached --stat
git diff --cached
git commit -m "Initial commit"
```

`git add .` 会暂存当前目录及子目录中未被忽略的改动，包括删除；确认文件清单和 `.gitignore` 后也可以使用。首次上传时建议先按路径添加，便于发现误选文件。

### 4.4 连接远程并首次推送

```bash
git remote add origin https://github.com/YOUR_USERNAME/CodeCraft.git
git remote -v
git push -u origin main
```

`-u` 为本地 `main` 设置上游 `origin/main`。之后在这个分支通常可以直接 `git push`。

如果已有 `origin`，先核对地址，不要重复添加。只有确认需要更换目标时才执行：

```bash
git remote set-url origin https://github.com/YOUR_USERNAME/CodeCraft.git
```

如果本地分支叫别的名字，应使用实际分支名；不要在不了解已有协作约定时强行改成 `main`。

**远程已经有 README 等提交时：**初学者可先把远程 clone 到另一个新目录，再复制所需源码进去，检查、提交、push。保留原目录作为备份，不要把原来的 `.git` 复制覆盖过去。若需要保留两边历史，应另行规划合并，不要用强制推送解决。

## 5. 一个可交接的完整仓库应有什么

完整程度取决于项目用途。至少应让别人知道它做什么、怎样安装、怎样运行，以及怎样验证修改。下面是结构示例，不要求为了凑目录而创建空文件：

```text
CodeCraft/
├── readme.md           # 用途、安装、配置、运行、测试说明
├── .gitignore         # 不纳入版本管理的文件规则
├── .env.example       # 如需环境变量，提供无真实密钥的配置示例
├── src/               # 源码；也可能是 app/、lib/ 等
├── tests/             # 有实际验证价值的测试
├── docs/              # 设计与使用说明，按需要添加
├── 依赖声明与锁文件     # 按语言选择，例如 package.json + package-lock.json
├── LICENSE            # 按项目发布方式决定是否添加
└── .github/
    └── workflows/     # 可选：真正能够运行的自动检查
```

项目自己的 README 建议说明：

- 项目目标、主要功能，以及必要的截图或演示。
- 运行环境版本、依赖安装命令。
- 如何从 `.env.example` 配置本地环境；只列变量名和用途。
- 启动命令、访问地址、使用示例。
- 测试、格式检查、构建命令，以及哪些验证需要外部服务。
- 目录说明、已知限制、贡献方式。

**本文件是一份 Git 与 AI 应用操作手册。** 若仓库最终用于真实软件项目，应把软件本身的安装与运行说明补入 README，或把本手册移到 `docs/` 后从 README 链接。

不要凭空写“测试通过”或编造启动命令。让 AI 先查看依赖文件和现有脚本，再执行适合项目的验证；纯文档仓库可以只检查内容、链接和 Markdown 格式。

## 6. 在 Codex 或 Antigravity 中打开项目

### 6.1 共同步骤

1. 找到已经 clone 或初始化的项目根目录。
2. 在应用中打开这个目录，并按应用提示授予所需访问权限。
3. 确认 AI 当前操作的路径、分支和远程仓库。
4. 让 AI 阅读项目说明，再开始修改。

项目根目录通常就是 `git rev-parse --show-toplevel` 输出的位置。不要只上传几份源码，也不要删除 `.git`；完整 Git 元数据应由 clone 或 worktree 保留。Git worktree 的 `.git` 可能是文件，这是正常情况。

### 6.2 Codex

在 Codex 中创建或选择本地项目，将仓库根目录加入项目的源文件夹；只有一个仓库时，把它作为主要文件夹。可参考 [本地项目练习](https://learn.chatgpt.com/training/codex-lab/index.html?step=project) 和 [项目与聊天说明](https://learn.chatgpt.com/docs/projects)。

第一次练习可在本地检出目录中工作。先让 Codex 确认路径与 Git 状态；完成修改后，在差异面板检查文件，可使用内置暂存、commit、push、PR 控件，也可在终端执行本手册命令。参考：[Codex 本地环境与 Git 工具](https://learn.chatgpt.com/docs/environments/local-environment)。

若选择 **Worktree**，改动会位于另一份检出目录，原项目文件夹未必立刻变化。应在实际工作树中检查、提交，再通过分支与 PR 或应用的交接功能整合。Codex 管理的工作树可能处于 detached HEAD 状态；若 `git branch --show-current` 输出为空，先在该工作树创建具名分支，例如 `git switch -c codex/update-docs`，再按常规流程推送。参考：[Codex 工作树说明](https://learn.chatgpt.com/docs/environments/git-worktrees)。

### 6.3 Google Antigravity

在 Antigravity 中打开或添加本地项目，选择同一个仓库根目录，并确认任务实际使用的是哪个目录或工作树。应用版本和界面布局可能不同，项目入口以当前界面为准。参考：[Antigravity 入门文档](https://antigravity.google/docs/getting-started)。

当前官方文档介绍了 **Review** 面板：可以查看未提交改动、分支改动与 Agent Edits，并进行文件暂存、取消暂存、commit 和 push。先核对具体差异，再执行提交与推送；丢弃改动会影响本地文件。也可在集成终端使用 Git 命令。参考：[Antigravity 功能说明](https://antigravity.google/docs/features?app=antigravity)。

### 6.4 给 AI 的第一条提示词

可直接复制：

```text
请先阅读当前项目，暂时不要修改文件。
1. 确认当前工作目录、Git 仓库根目录、分支和 origin 地址。
2. 查看 git status，告诉我是否已有未提交改动。
3. 阅读 README、项目内适用的指令和依赖配置。
4. 说明项目结构、安装方式、启动方式和可执行的验证命令。
5. 如果当前在工作树或 detached HEAD 中，请明确说明。
```

具体修改请求可这样写：

```text
请在当前仓库实现：[具体需求]。
完成标准：[用户能观察到的行为，例如点击保存后显示成功提示]。
请先检查已有改动，保留与本任务无关的内容；完成修改并运行适合的验证，
然后说明修改文件、验证结果与仍存在的问题。此次先做到可审查的本地修改。
```

需要 AI 提交或推送时，可明确补充：“请只提交本任务相关文件，使用说明清楚的 commit message，并推送到分支 `codex/功能名称`。”最终仍以 Git 输出和 GitHub 页面确认实际结果。

## 7. 一次完整的修改、检查、提交与推送

以下示范个人仓库在 `main` 上直接修改。多人协作、主分支受保护或改动较大时，使用第 8 节的功能分支流程。

### 7.1 开始前同步

```bash
cd ~/Projects/CodeCraft
git status
git branch --show-current
```

确认没有需要保留的未提交工作，再切换并更新：

```bash
git switch main
git pull --ff-only
```

`--ff-only` 只接受快进更新；本地与远程历史分叉时会停止，供你明确处理。若已有未提交改动，先检查归属、提交合适的改动或按第 11 节暂存工作，不要盲目切分支。参考：[Git pull 文档](https://git-scm.com/docs/git-pull)。

### 7.2 在应用中修改并验证

让 AI 完成一个明确任务，或自己编辑文件并保存。然后查看：

```bash
git status
git diff
```

`git diff` 默认查看已跟踪文件中尚未暂存的差异；新文件内容需在编辑器中检查，已经暂存的内容要用 `git diff --cached` 查看。

检查是否出现无关文件、误删、真实密钥或不必要的生成文件，再运行项目实际提供的测试或构建。不要把其他技术栈的测试命令直接套进当前项目。

### 7.3 暂存并检查提交内容

假设这次只修改了 `readme.md`：

```bash
git add readme.md
git diff --cached --stat
git diff --cached
```

如果还修改了其他文件，按真实路径追加到 `git add`。文件暂存后又编辑过，需要重新 `git add` 才会把最新改动纳入提交。

### 7.4 创建本地提交

```bash
git commit -m "docs: improve setup instructions"
git log -1 --oneline
```

说明应描述实际改动，例如 `fix: handle empty search input`，避免每次都写 `update`。`docs:`、`fix:`、`feat:` 是常用约定，不是 Git 的强制语法。

### 7.5 推送并确认 GitHub 已更新

已设置上游时：

```bash
git push
```

首次推送该分支、尚无上游时：

```bash
git push -u origin main
```

推送成功后，打开 GitHub 仓库，选择正确分支，确认最新提交说明、提交 ID 与文件内容。必要时运行 `gh repo view --web` 打开仓库页面。

### 7.6 验证本地与远程分支一致

```bash
git fetch origin
git status -sb
git rev-list --left-right --count HEAD...@{upstream}
```

最后一条要求当前分支已有上游。结果为 `0 0` 表示双方没有各自独有的提交；`git status` 还应确认没有遗漏的未提交文件。工作区干净本身不能证明已经 push。

## 8. 用功能分支与 Pull Request 合并改动

PR 流程便于审查，也适合 Codex 与 Antigravity 分别处理不同任务。每个任务使用一个独立分支。

### 8.1 从最新主分支创建功能分支

先确保工作区干净：

```bash
git switch main
git pull --ff-only
git switch -c codex/update-readme
```

分支名也可用 `feature/login`、`fix/search-error` 等；本文示例用 `codex/` 前缀。

### 8.2 修改、验证、提交、推送

示例仍假设只改了 `readme.md`：

```bash
git diff
git add readme.md
git diff --cached
git commit -m "docs: add project workflow guide"
git push -u origin codex/update-readme
```

### 8.3 在 GitHub 创建并合并 PR

1. 打开仓库，选择 **Compare & pull request**，或进入 **Pull requests → New pull request**。
2. 确认 base 是 `main`，compare 是 `codex/update-readme`。
3. 写明改了什么、为什么改、如何验证，以及仍存在的限制。
4. 查看 Files changed，等待需要的检查和审查通过。
5. 按仓库规则合并；需要他人审批时交给相应维护者。

也可在安装并登录 `gh` 后，从功能分支运行 `gh pr create --base main`，按提示填写 PR。

**推送功能分支不会自动更新 `main`。** PR 合并后，才会把相应结果纳入主分支。参考：[GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)。

### 8.4 合并后更新本地

确认没有未提交工作，再执行：

```bash
git switch main
git pull --ff-only
```

以后开始新任务，从更新后的 `main` 创建新分支。已经合并的旧分支可以稍后清理；若使用 squash merge，Git 可能无法仅凭提交祖先关系认定旧分支已合并，应先核对 PR 和文件内容，不要直接强删。

## 9. 在不同应用或不同电脑之间接力

### 9.1 同一台电脑：Codex 改完，换 Antigravity

- 两个应用打开同一个本地目录时，看到的是同一组文件，不需要中间上传下载。
- 切换前保存文件、查看 `git status`，最好为完成的改动建立提交。
- 在接手应用中确认路径与分支；如果用的是不同 worktree，两边文件不会自动同步。
- 避免让多个 AI 任务同时改同一目录中的相同文件；并行任务使用独立分支和工作树，再通过 Git 合并。

### 9.2 换一台电脑：通过 GitHub 同步

电脑 A：检查、提交并 push。电脑 B 第一次使用时，安装工具、配置身份与认证，然后 clone：

```bash
git clone https://github.com/YOUR_USERNAME/CodeCraft.git
cd CodeCraft
```

电脑 B 已经克隆过时，在正确分支、工作区干净的前提下运行 `git pull --ff-only`。要继续功能分支，可先 `git fetch origin`，再切换已有本地分支；如果本地没有而远程已有：

```bash
git switch --track origin/codex/update-readme
```

打开项目后，按项目文档重新安装依赖并配置本地环境。被 `.gitignore` 排除的 `.env`、依赖目录等不会通过普通 push / clone 同步。

### 9.3 本地、工作树与云端任务

本手册主线是“本地仓库 + 本地应用”。如果选择云端任务或远程开发环境，先确认那里实际检出的仓库、分支和提交；云端修改可能需要通过提交、推送和 PR 才能进入 GitHub，再由本地 pull 取得。

聊天记录同步不代表代码目录同步。不要仅根据另一台设备出现了同一个聊天，就认定代码已经更新。Codex 的项目文件与会话关系见 [官方项目说明](https://learn.chatgpt.com/docs/projects)。

## 10. 推送失败与冲突处理

### 10.1 `not a git repository`

通常是终端不在仓库目录。进入正确目录，执行 `git rev-parse --show-toplevel`。如果来自 ZIP 包且尚未初始化，应根据第 3、4 节选择 clone 或初始化，不要在任意父目录运行 `git init`。

### 10.2 `remote origin already exists`

```bash
git remote -v
```

正确就继续使用；确认目标错误时才用 `git remote set-url origin 正确地址` 修正。

### 10.3 `src refspec main does not match any`

查看 `git branch --show-current` 和 `git log -1`。常见原因是还没有首个提交，或真实分支名不是 `main`。先创建提交，或推送实际分支名。

### 10.4 `Authentication failed`、403 或 `Repository not found`

检查 `gh auth status`、`git remote -v` 与目标仓库的写入权限。私有仓库无访问权限也可能显示找不到仓库。组织仓库还可能要求组织授权；按组织要求处理。

### 10.5 `non-fast-forward`、`fetch first` 或无法快进

远程可能有本地尚未包含的提交，例如你在 GitHub 网页改过 README，或另一台电脑已经 push。先确认自己正在同步哪个分支。以下只示范**当前分支是 `main`，对应远程 `origin/main`** 的情形：

```bash
git status
git branch --show-current
git fetch origin
git log --oneline --graph --decorate -12
```

如果有未提交改动，先检查并妥善保存，使工作区干净。随后合并远程分支：

```bash
git merge origin/main
```

- 没有冲突时，Git 会快进或完成合并提交；若弹出提交说明编辑器，按提示保存并退出。
- 如果已自动完成，不必再无条件执行一次 `git commit`。
- 有冲突时，按下一节处理，完成后再 push。

无冲突且合并完成后，运行必要验证，再执行 `git push`。如果这期间远程又有更新导致推送被拒绝，重新 fetch、检查并整合更新。

功能分支被拒绝时，合并的是它对应的远程分支，例如 `origin/codex/update-readme`。不要把处理“远程同名分支更新”与“主动合并 main”混为一谈。参考：[GitHub 非快进错误说明](https://docs.github.com/en/get-started/using-git/dealing-with-non-fast-forward-errors)。

### 10.6 合并冲突怎么处理

运行 `git status` 查看冲突文件，在应用中逐一检查。文本冲突可能呈现为：

```text
<<<<<<< HEAD
当前本地内容
=======
远程分支的内容
>>>>>>> origin/main
```

根据目标功能决定最终内容，删除冲突标记，再保存文件。不要机械选择“全部采用当前”或“全部采用传入”；两边可能各有需要保留的修改。二进制文件或删除/修改冲突需结合 `git status` 另行判断。

例如冲突文件是 `readme.md`：

```bash
git add readme.md
git status
git diff --cached
```

确认所有冲突已解决，运行必要验证，再完成合并并推送：

```bash
git commit -m "Merge remote updates and resolve conflicts"
git push
```

如果还没完成本次 merge，想取消合并，可执行 `git merge --abort`。这是 merge 流程；如果实际正在 rebase，不要混用继续或取消命令。本文日常流程不要求使用 rebase。

不要用 `git push --force` 处理普通同步失败；它可能覆盖远程历史。若报“无共同历史”，回到第 4 节检查是否同时在远程和本地独立初始化。

### 10.7 主分支受保护或检查未通过

将改动提交到功能分支并创建 PR，按仓库规定完成检查或审查。不要通过修改保护规则来绕过正常协作流程。

## 11. 撤销操作与忽略文件

### 11.1 取消暂存，保留本地编辑

在已有至少一个提交的仓库中：

```bash
git restore --staged readme.md
```

这只是把文件移出本次提交的选择范围。参考：[Git restore 文档](https://git-scm.com/docs/git-restore)。

### 11.2 丢弃某个文件尚未暂存的修改

**下面的命令会丢弃该文件相对于暂存区的未暂存修改。先检查差异并确认确实不要这些内容：**

```bash
git diff -- readme.md
git restore -- readme.md
```

若文件已部分暂存，这不会清除暂存区里的改动。不要用批量恢复或 `reset --hard` 来试探性解决问题。

### 11.3 撤销已经提交的普通改动

已 push 或有人可能已基于该提交工作时，可用新提交撤销原改动：

```bash
git log --oneline -10
```

找到目标提交后，将下面的 `COMMIT_ID` 替换为真实 ID：

```bash
git revert COMMIT_ID
git push
```

这适用于普通提交。撤销合并提交需要额外判断；若出现冲突，先解决再继续，不要直接执行后续 push。参考：[Git revert 文档](https://git-scm.com/docs/git-revert)。

### 11.4 临时收起尚未完成的工作

需要切换任务、但当前改动尚不适合提交时：

```bash
git stash push -u -m "WIP before switching tasks"
git stash list
```

`-u` 包含未跟踪文件，但不包含被忽略的文件。切回原来工作的合适分支后，用以下命令恢复并检查：

```bash
git stash apply
git status
```

`apply` 会保留 stash 记录；恢复可能发生冲突。确认内容完整、无须再保留该备份后，才删除对应 stash。Stash 只保存在本地，不会被普通 push 上传。参考：[Git stash 文档](https://git-scm.com/docs/git-stash)。

### 11.5 `.gitignore` 示例

按项目实际技术栈保留或调整：

```gitignore
# 本地环境配置；共享无真实秘密的示例
.env
.env.*
!.env.example

# Node.js
node_modules/

# Python
.venv/
__pycache__/
*.py[cod]
.pytest_cache/

# 常见生成文件
dist/
build/
coverage/
*.log
.DS_Store
```

依赖声明、通常应共享的锁文件、源码与必要配置应提交。不要把 `.gitignore` 当成所有项目通用的固定模板，也不要一概忽略全部配置文件。规则语法见 [Git ignore 文档](https://git-scm.com/docs/gitignore)。

`.gitignore` 不会让已经跟踪的文件自动停止跟踪。若 `.env` 已被跟踪，在确认文件用途后可执行：

```bash
git rm --cached -- .env
git add .gitignore
git diff --cached
git commit -m "chore: stop tracking local environment file"
git push
```

`--cached` 使本地文件保留，只停止后续版本跟踪；这**不会清除 Git 历史中的内容**。真实密钥已经泄露时，先撤销或轮换密钥，再按 [GitHub 敏感数据移除指南](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) 处理历史。

## 12. 常用命令速查与完成检查

| 目的 | 命令 | 说明 |
| --- | --- | --- |
| 第一次取得仓库 | `git clone 仓库地址` | 创建本地目录，带上 Git 历史与远程配置 |
| 确认根目录 | `git rev-parse --show-toplevel` | 防止在错误项目执行命令 |
| 查看状态 | `git status` | 查看分支、暂存与未暂存文件 |
| 查看当前分支 | `git branch --show-current` | 输出为空时可能是 detached HEAD |
| 查看远程 | `git remote -v` | 确认 push / fetch 的目标 |
| 查看未暂存差异 | `git diff` | 默认不显示未跟踪新文件的内容 |
| 暂存指定文件 | `git add 文件路径` | 选择下一次提交内容 |
| 查看暂存差异 | `git diff --cached` | 确认真正会提交的内容 |
| 创建提交 | `git commit -m "改动说明"` | 只创建本地版本 |
| 第一次推送分支 | `git push -u origin 分支名` | 同时建立上游关联 |
| 后续推送 | `git push` | 要求上游等配置正确 |
| 取得远程信息 | `git fetch origin` | 更新远程跟踪引用，不直接合并工作区 |
| 更新当前分支 | `git pull --ff-only` | 需上游配置正确，且能快进更新 |
| 创建并切换分支 | `git switch -c 分支名` | 从当前提交创建新分支 |
| 切换已有分支 | `git switch 分支名` | 先妥善保存当前工作 |
| 查看最近提交 | `git log --oneline -10` | 核对提交与历史 |

日常顺序：

```text
确认目录和分支 → 查看状态 → 同步远程 → 修改并保存
→ 检查差异 → 验证 → add → 检查暂存差异 → commit → push
→ GitHub 核对；若使用功能分支，再创建并合并 PR
```

完成一次交付时检查：

- [ ] AI 应用和终端操作的是预期目录或工作树。
- [ ] `origin` 地址与当前分支正确。
- [ ] 本次提交只包含需要的文件，没有遗漏新文件。
- [ ] 没有把真实密钥、本地依赖或无关生成文件提交进去。
- [ ] 已执行适合项目的验证，未执行或失败的部分有明确说明。
- [ ] push 实际成功，GitHub 正确分支显示预期提交和内容。
- [ ] 如果目标是更新 `main`，功能分支的 PR 已按要求合并。
- [ ] 接手电脑或应用已取得对应版本，知道如何配置和运行项目。

## 13. 官方参考资料

- [GitHub：创建仓库](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository)
- [GitHub：克隆仓库](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
- [GitHub：上传已有本地项目](https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github)
- [GitHub CLI：登录](https://cli.github.com/manual/gh_auth_login)
- [GitHub：GitHub flow 与 PR 协作](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub：非快进错误](https://docs.github.com/en/get-started/using-git/dealing-with-non-fast-forward-errors)
- [Git：命令参考](https://git-scm.com/docs)
- [Codex：项目与聊天](https://learn.chatgpt.com/docs/projects)
- [Codex：本地环境](https://learn.chatgpt.com/docs/environments/local-environment)
- [Codex：工作树](https://learn.chatgpt.com/docs/environments/git-worktrees)
- [Google Antigravity：入门](https://antigravity.google/docs/getting-started)
- [Google Antigravity：功能说明](https://antigravity.google/docs/features?app=antigravity)
