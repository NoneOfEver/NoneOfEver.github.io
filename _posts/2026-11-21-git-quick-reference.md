---
title: "Git 速查笔记"
description: "A quick reference for everyday Git commands and workflows."
lang: "zh-CN"
permalink: "/blog/git-quick-reference/"
---
## 1. 核心概念

Git 的三个主要区域

工作区（Working Tree） -> git add -> 暂存区（Index）-> git commit -> 本地仓库(Repository)

- Commit：一个版本快照。
    
- Branch：指向提交的可移动引用。
    
- HEAD：当前检出的提交位置。
    
- Remote：远程仓库，例如 GitHub。
    
- Merge：合并两条开发历史。
    
- Rebase：将提交重新应用到另一个基点。
    
- PR：请求将某分支的修改合入目标分支。
    

## 2. 基础命令

|命令|功能|
|---|---|
|`git status`|查看工作区状态|
|`git init`|初始化仓库|
|`git clone URL`|克隆仓库|
|`git add file`|暂存文件|
|`git add .`|暂存当前目录下的修改|
|`git commit -m "msg"`|创建提交|
|`git log --oneline --graph --all`|查看提交历史|
|`git diff`|查看未暂存修改|
|`git diff --staged`|查看已暂存修改|
|`git show`|查看提交详情|

## 3. 分支管理

|命令|功能|
|---|---|
|`git branch`|查看本地分支|
|`git switch branch`|切换分支|
|`git switch -c feature`|创建并切换分支|
|`git merge feature`|合并指定分支|
|`git fetch`|获取远程更新|
|`git pull`|获取并整合远程更新|
|`git push`|推送提交|
|`git push -u origin feature`|推送并设置上游分支|

## 4. 撤销与恢复

|命令|功能|
|---|---|
|`git restore file`|丢弃未暂存修改|
|`git restore --staged file`|取消暂存|
|`git commit --amend`|修改最近一次提交|
|`git revert HASH`|创建一个反向提交|
|`git stash`|临时保存工作区修改|
|`git stash pop`|恢复暂存的修改|

注意：`git restore file` 会丢弃对应文件的未暂存修改；`git reset --hard` 风险更高，使用前应确认数据不再需要。

## 5. GitHub 协作

典型工作流程：

```
git switch -c feature/navigation
# 修改代码
git add .
git commit -m "Improve navigation logic"
git push -u origin feature/navigation
```

之后在 GitHub 创建 PR，经过 Review 后合并。

关于 Contributors：提交最终进入仓库默认分支通常是重要条件；通过 `dev` 间接合入 `main` 也可能计入，但还受作者邮箱识别、合并方式和 GitHub 统计规则影响。

## 6. lazygit

在终端输入：

```
lazygit
```

它是 Git 的终端图形界面，适合查看差异、暂存修改块、提交、切换分支及推送。它与 Neovim 的 gitsigns 互补：gitsigns 关注编辑时的局部修改，lazygit 负责仓库级操作。

## 7. Git 配置（`git config`）

|命令|功能|
|---|---|
|`git config --global --list`|查看当前用户的全局配置|
|`git config --local --list`|在仓库目录下查看仓库配置|
|`git config --show-origin --get user.email`|查看生效的提交邮箱及其配置文件|

全局配置适用于当前用户的所有仓库。仓库级配置通过 `--local` 写入当前仓库，可覆盖同名的全局配置。

### 设置提交用户名和邮箱

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

这两项用于记录新提交的作者信息。如果某个仓库需要单独使用工作身份，在该仓库目录下设置：

```bash
git config --local user.name "Your Work Name"
git config --local user.email "you@company.example"
```

### 设置网络代理

下面以本机的 HTTP 代理为例。将地址和端口换成代理软件提供的值。`http.proxy` 同时适用于 Git 的 HTTP 和 HTTPS 远程地址。使用 SSH 远程地址（如 `git@github.com:owner/repo.git`）时，代理由 SSH 客户端配置。

```bash
git config --global http.proxy "http://127.0.0.1:7890"
git config --show-origin --get http.proxy
```

如果只需要为 GitHub 的 HTTPS 地址启用代理，可以单独写入对应的 URL 配置：

```bash
git config --global "http.https://github.com.proxy" "http://127.0.0.1:7890"
git config --get-urlmatch http.proxy https://github.com/owner/repo.git
```

如果之前设置了通用代理，切换到仅 GitHub 使用代理时，需要删除通用配置。使用下面与已设置的配置项对应的命令即可取消代理：

```bash
git config --global --unset http.proxy
git config --global --unset "http.https://github.com.proxy"
```
