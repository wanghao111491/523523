# Git 分支与 Orca 工作树注意事项

整理自本次关于分支、`git worktree` 与 Orca 工作区的讨论。

## 1. 分支的基本概念

- Git 分支之间**没有真正的父子关系**，每个分支只是一个指向某个提交的指针。
- “基于 `master` 创建”只表示新分支从 `master` 当前指向的提交开始，并不表示它“属于” `master`。
- 创建分支的瞬间，新分支与基线分支指向同一份提交，所以文件内容相同；这不是复制文件。
- 之后两个分支各自独立：在一个分支上的提交不会自动出现在另一个分支，必须通过 merge、rebase 或 cherry-pick 汇合。
- “主分支 / 子分支”是人为约定，不是 Git 的强制结构；哪个是主分支由仓库设置或团队规范决定，任何分支都可以作为基线，也都可以删除。
- 分支只是指针，本身不是目录，也不会把仓库复制成多份。

## 2. 本仓库的分支情况

- 远端默认分支（`origin/HEAD`）是 `main`。
- 远端还存在 `master` 与 `test` 两个分支；`main` 与 `master` 是两个独立分支，提交不同，不要混用。
- `test` 分支是从 `master` 的某个提交创建的，并已建立对 `origin/test` 的跟踪关系。
- 当前工作区在 `test` 分支上时，提交后直接 `git push` 会更新远端 `origin/test`，不影响 `main` 或 `master`。

## 3. 本地分支与远端分支

- `git branch` 只列出本地分支。
- `git branch -a` 列出本地分支和远端跟踪分支（`origin/*`）。
- 远端新建的分支必须先 `git fetch`，本地才会出现对应的 `origin/分支名` 引用。
- `git fetch` 只更新远端跟踪引用，不会自动创建同名的本地分支。
- 本地已有 `origin/main` 时，直接 `git switch main` 可以自动创建并跟踪本地 `main`。
- 如果远端分支从没 fetch 过，本地不知道它，直接 `git switch main` 会失败（如 `invalid reference`）；需要先 fetch。
- 一步到位的做法：

```powershell
git fetch origin main
git switch main
```

或：

```powershell
git fetch origin
git switch -c main origin/main
```

## 4. worktree 的核心规则

- 一个仓库只有一个 `.git`，所有分支都在里面。
- worktree 是同一个仓库的多个“工作文件夹”，每个 worktree 检出（checkout）一个分支；它们共享提交、分支等仓库数据，但各自有独立的工作区和暂存区。
- **同一个分支同一时间只能被一个 worktree 检出**。让两个文件夹同时检出同一分支会报错：

```text
Branch "main" is already checked out at "..."
```

- 想同时使用多个分支，正确方式是一个分支配一个文件夹（一个 worktree），而不是为每个分支单独克隆仓库。
- 同一个分支想同时开两个文件夹，worktree 做不到；需要另外 `git clone` 一份独立仓库（两边提交不会自动同步）。
- 项目根目录本身也是一个 worktree。即使界面没有把它列出来，它仍然占用着某个分支。
- 界面上“没有打开某个分支”不等于该分支没有被检出；要看 `git worktree list` 的实际占用情况。

## 5. Orca 中的会话、工作区与分支

- 聊天会话本身没有独立分支；它跟着所在的工作区文件夹走。
- 在某个文件夹里开聊天，聊天就在该 worktree 当前的分支上工作，即使界面底部没有直接写出分支名。
- 打开或创建工作区文件夹后自动生成的会话，默认绑定这个文件夹当前的分支。
- 同一个文件夹里的所有聊天共享该文件夹的分支；在该文件夹里切换分支，会影响这个文件夹下的全部会话。
- 分支选择器里：
  - 打勾的分支表示当前文件夹所在分支；
  - 后面标注“打开工作区”的分支表示已经存在对应 worktree，点击通常是跳转过去，而不是新建第二个检出。
- “Reuse branch / 复用分支”表示让新工作区直接检出已有的那个分支。如果该分支已被任何文件夹占用，就会失败。
- 想基于某个分支开新的独立工作区，应关闭“Reuse branch”，让 Orca 新建一个分支（如 `main-2`）给新文件夹；或者先在别的文件夹上把目标分支让出来；或者新建一个未被占用的分支再复用。
- 创建 worktree 时如果目标分支已被占用，常见解决办法：
  1. 关闭“Reuse branch”，新建分支；
  2. 把占用该分支的文件夹切到其他分支；
  3. 换一个没有被占用的分支名。

## 6. 日常操作注意事项

- 不同 worktree 的文件改动互相隔离；在一个 worktree 的未提交改动不会出现在另一个 worktree。
- 切换分支前先提交或 stash 未提交改动；脏工作区切分支可能失败，或把改动带到新分支。
- 分支之间不会自动同步，改动汇合需要 merge、rebase、cherry-pick 或 Pull Request。
- 并发运行多个 Agent / 任务时，应各用独立的 worktree，避免在同一文件夹内改文件互相干扰。
- 删除工作区应使用 Orca 的删除功能，或 `git worktree remove <路径>`；不要直接删文件夹，否则会留下残留记录，需要用 `git worktree prune` 清理。
- 删除 worktree 不会删除分支本身。
- 删除分支前确认它没有被任何 worktree 检出；`git branch -d` 只删除已合并分支，`git branch -D` 会强制删除，需谨慎。
- `.orca-preparing` 下的 locked worktree 是 Orca 的临时准备区，应用运行中不要手动删除；如果异常残留，再视情况执行 `git worktree prune`。
- 创建分支前建议先 `git fetch`，避免看不到远端的新分支或基于过期提交创建。
- 首次推送分支使用 `git push -u origin <分支名>`，同时建立本地分支与远端的跟踪关系。

## 7. 常用命令速查

```powershell
# 查看本地分支 / 全部远端跟踪分支 / worktree 占用
git branch
git branch -a
git worktree list

# 拉取远端最新分支信息
git fetch origin
git fetch origin <分支名>

# 创建并切换到新分支（基于当前提交）
git switch -c <新分支名>

# 从指定基线创建新分支
git checkout -b <新分支名> <基线分支>

# 首次推送并建立跟踪
git push -u origin <分支名>

# 本地已有 origin/<分支名> 时切换到该分支
git switch <分支名>

# 安全删除 worktree 并清理失效记录
git worktree remove <路径>
git worktree prune
```

## 8. 一句话总结

- 分支是独立的提交指针，没有天然的“父子”关系。
- 一个 worktree 同一时间只能坐一个分支，一个分支也只能坐一个 worktree。
- 会话跟着文件夹走，文件夹跟着分支走，分支跟着提交走。
- 多分支并行靠“一个分支一个 worktree”，而不是“一个分支多次复用”或“每个分支单独克隆”。
