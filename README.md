# Git 学习记录



[Git 官网文档](https://git-scm.com/docs)



## 安装 Git

1. 访问 【 [Git 官网下载 windows 版本](https://git-scm.com/install/windows) 】

2. 点击 `Click here to download`

3. 双击 `Git-2.53.0-64-bit.exe` 进行安装

4. 验证安装

   ```sh
   # 查看版本
   git --version
   
   # 输出结果，证明安装成功
   git version 2.53.0.windows.1
   ```

   

5. 首次配置

   桌面右击 ——> `Open Git Bash here`

   ```sh
   # 配置用户名
   git config --global user.name "yourname"
   
   # 配置用户邮箱
   git config --global user.email "youremail@xxx.com"
   
   ```

   注意：配置成功后，会在用户目录下生成一个 `.gitconfig` 的配置文件

   

6. 查看配置信息

   ```sh
   # 查看全局配置
   git config --global --list
   
   # 查看某一个配置
   git config <key> 	# 例如：git config user.name
   
   # 查看所有配置
   git config --list
   
   # 查看所有配置以及所在的文件
   git config --list --show-origin
   ```

   

## 常用命令

### git init ：初始化仓库

```sh
# 在指定目录创建一个空的 Git 仓库
git init <directory>

# 在当前目录创建一个空的 Git 仓库
git init
```



### git clone ：克隆仓库

```sh
# 克隆远程仓库到本地
git clone <git-url>

# 克隆远程仓库到本地，并同时切换到指定分支 例如：branch1
git clone <git-url> -b branch1

# 克隆远程仓库到本地，并指定本地仓库的文件夹名称 例如：my-project
git clone <git-url> my-project
```



### git add ：添加到暂存区

将工作区的内容添加到暂存区 （staged）（.git/index）

```sh
# 将所有修改的内容，全部添加到暂存区
git add .

# 将指定修改的内容，添加到暂存区（可指定多个文件） 例如：a.txt b.txt 文件
git add a.txt b.txt
```



### git commit ：提交到本地仓库

将暂存区的内容提交到本地仓库

```sh
# 提交描述说明
git commit -m "your commit message"

# 对上一次 commit 记录进行覆盖
git commit -m "new message" --amend

# 跳过 commit 的信息填写，也就是修改后提交，不改变提交消息
git commit --amend --no-edit

# 一次性从暂存区提交到本地仓库，相当于 git add . 和 git commit -m
git commit -am "commit message"

# 跳过校验直接提交，很多项目配置 git hooks 验证代码是否符合 eslint、husky 等规则，校验不通过无法提交
##通过 --no-verify 可以跳过校验（为了保证代码质量不建议此操作）
git commit --no-verify -m "commit message"
```



### git status ：查看状态

```sh
# 查看当前工作区、暂存区状态
git status

# 以简洁的形式查看
git status -s
#	左边是暂存区状态		右边是工作区状态
#		??					未修改
#		M					已修改
#		T					文件类型已更改（普通文件、符号链接或子模块）
#		A					已添加
#		D					已删除
#		R					已重命名
#		C					已复制 ( status.renames 设置为 "copies")
#		U					已更新但未合并

# 查看工作区是否有 stash 缓存
git status --show-stash

```



### git diff ：对比差异

用于对比工作区、缓存区、本地仓库以及分支之间的差异

```sh
# 查看（暂存区）和（工作区）的差异
git diff <file>

# 查看（暂存区）和上一次提交 （commit） 的差异
git diff --cached <file> 或者 git diff --staged <file>

# 查看两次（commit-id）之间的代码区别
git diff <commid-id1> <commid-id2>

# 查看（两个分支）之间的代码区别
git diff <branch1> <branch2>
```



### git log ：查看提交日志

```sh
# 查看 commit 日志
git log

# 以简洁的形式查看 commit 日志
git log --oneline

# 查看最近 n 次的 commit 日志
git log -n

# 查看 commit 的分支树
git log --graph --decorate
```



### git reflog ：命令历史日志

```sh
# 查看所有 commit 历史日志
git reflog
```



### git switch ：切换分支（推荐）

```sh
# 切换分支
git switch <branch-name> 或者 git checkout <branch-name>
##注意：如果切换到一个不存在的分支，git报错：fatal: invalid reference: a

# 创建并切换到新分支
git switch -c <new-branch-name> 或者 git checkout -b <new-branch-name>
##注意：如果分支已存在，git报错：fatal: a branch named '<branch-name>' already exists

# 以一个提交来创建分支
git switch -c <new-branch-name> <commit-id>
## 例如：git switch -c test1 add89bf

# 以一个标签来创建分支
git switch -c <new-branch-name> <tag-name>
## 例如：git switch -c test2 test2

# 切换到某一个提交，但是不创建新的分支，可以查看这个记录是否修改
git switch --detach <commit-id>
## 例如：git switch --detach 3d45185

# 远程有而本地没有的分支，拉取远程分支到本地，并建立远程分支和本地分支的关联
git switch <branch-name>
## 例如：git switch dev

# 切换到上一个分支
git switch - 或者 git checkout -
##注意：如果上一个切换的分支被删除了，git报错：fatal: invalid reference: @{-1}

# 创建一个没有任何提交记录的分支，删除所有跟踪的文件
git swithc --orphan <branch-name>
```



### git branch ：分支管理

常用于查看、删除、重命名分支

```sh
# 查看分支
git branch
git branch -r 	# 查看远程分支
git branch -a 	# 查看所有本地和远程分支

# 创建分支
git branch <branch-name>

# 删除分支
git branch -d <branch-name>
git branch -D <branch-name>  			# 强制删除未合并的分支
git push origin --delete <branch-name> 	# 删除远程分支

# 重命名分支
git branch -M <old-branch-name> <new-branch-name>

# 将本地分支与远程分支关联
git branch --set-upstream-to=origin/<remote-branch-name>

# 取消本地分支与远程分支的关联
git branch --unset-upstream-to=origin/<remote-branch-name>
```



### git fetch ：获取更新

用于本地仓库获取远程仓库的更新，不会 `merge` 到工作区。

```sh
# 获取远程仓库特定分支的更新
git fetch <远程主机名> <分支名>

# 获取远程仓库所有分支的更新
git fetch --all
```



### git merge ：合并分支

```sh
# 将本地某分支合并至当前分支
git merge <branch-name> # 默认用 Fast forward 模式（快进模式合并，看不出来曾经做过合并）
git merge --no-ff -m "message" <branch-name> # --no-ff是禁用 Fast forward 模式（普通模式合并，可以看出曾经做过合并）

# 将远程某分支合并至当前分支
git merge <远程主机名> <分支名>

# 取消当前的合并操作，并恢复到合并开始前的状态
git merge --abort
```



### git tag ：标签管理

常用于创建、查看、删除标签

```sh
# 查看标签
git tag

# 创建标签
git tag <tag-name>				# 轻量标签，只需要提供标签名
git tag <tag-name> <commit-id> 	# 后期标签，指定历史标签
git tag -a <tag-name> -m "message" <commit-id> # 附注标签，创建带有说明的标签
## -a 指定标签名
## -m 指定标签说明

# 将本地标签推送到远程仓库
git push origin <tag-name>		# 推送一个本地标签
git push origin --tags			# 推送全部本地标签

# 删除标签
git tag -d <tag-name>			# 删除本地标签
git push origin :refs/tags/<tag-name> 	# 删除远程标签
git push origin --delete <tag-name> 	# 删除远程标签
```



### git remote ：关联远程仓库

将本地仓库与远程仓库关联

```sh
# 添加远程仓库
git remote add origin <git-url>

# 查看远程仓库
git remote 		# 显示名字
git remote -v	# 显示详细信息

# 更改远程仓库地址
git remote set-url origin <git-url>	# 将远程地址从 SSH 更换到 HTTPS

# 重命名远程主机名
git remote rename <现在远程主机名> <新的远程主机名>
## 例如：git remote rename origin destination

# 删除远程仓库
git remote rm <远程主机名>
```



### git push ：推送到远程仓库

将本地仓库的内容推送到远程仓库

```sh
# 如果（本地分支名）与（远程分支名)一致，则可以省略冒号
git push <远程主机名> <本地分支名>:<远程分支名>

# 推送到远程仓库
git push origin main # 相当于 git push origin main:main

# 如果当前本地分支（main） 没有对应的远程分支（origin/main），需要推送当前分支并将远程分支设置为上游分支
git push --set-upstream origin main

# 如果本地版本与远程版本有差异，但又要强制推送可以使用 --force参数 ，简写 -f
##例如：用在代码回滚后的内容
git push -f origin main

# 删除远程分支
git push origin --delete main
##注意：如果拒绝删除当前分支，需要修改默认分支。操作如下：
##1.登录你的 github 中，进入 Repository 页面；
##2.找到对应的远程仓库；
##3.点击 Setting 页面； 
##4.选择 Branchs，找到 Default branch 项，就能查看和修改默认分支了；
##5.修改完毕之后，不要忘记点击旁边的 Update 按钮。
```



### git pull ： 拉取到本地仓库

将远程仓库拉取到本地仓库，相当于执行 `git fetch` + `git merge` 命令

```sh
# 命令书写格式
git pull <远程仓库名> <分支名>

# 将远程仓库拉取到本地仓库
git pull origin main

# 使用 rebase 模式进行合并，git 永远只有一条线性历史
git pull --rebase origin main
```





### git restore ：恢复工作树

作用范围：工作区/暂存区

使用场景：未提交的修改

是否改写历史：否

危险程度：低（仅影响未提交的内容）



**恢复到工作区，没有`git add`**

```sh
# 恢复单个文件到工作区
git restore <file> 或者 git checkout -- <file>

# 恢复所有文件到工作区
git restore .
```



**恢复到暂存区（index），已经 `git add`**

```sh
# 恢复单个文件到暂存区
git restore --staged <file>

# 恢复所有文件到暂存区
git restore --staged .
```



### git reset ：版本重置

作用范围：本地仓库

使用场景：本地已提交但未推送

是否改写历史：是

危险程度：中-高（--hard 很危险）



重置已提交的更改（回退到指定的提交版本）

```sh
# 混合回退（--mixed，默认）
git reset --mixed HEAD^	# 提交的内容被撤销，回到工作区（撤销 commit 和 add 操作，不改变文件内容）

# 软回退（--soft）
git reset --soft HEAD^	# 提交的内容被撤销，回到暂存区（撤销 commit 操作，不撤销 add 操作，不改变文件内容）

# 硬回退（--hard）
git reset --hard HEAD^	# 提交的内容被撤销，回到上一个版本的提交状态（撤销 commit 和 add 操作，改变文件内容）

# 以上三种操作都是回退到本地仓库的 commit，没有改变远程仓库的 commit。以下是覆盖远程仓库的 commit
git push -f origin <branch-name>

```



### git revert ：还原提交

作用范围：远程仓库（已推送）

使用场景：已推送的提交，需要撤销

是否改写历史：否（新增提交）

危险程度：低（协作安全）



`git revert` 相比于 `git reset` ，会取消某次 commit 更改的内容，但是不会取消掉 commit 记录，而是进行一次新的 commit 去覆盖要取消的那次 commit 。

```sh
# 取消某次 commit 内容，但是保留 commit 记录，而且会生成新的提交记录
git revert <commit_id>
```

> [!NOTE]
>
> 总结：
>
> `git reset` 命令会失去后面的提交，而 `git revert` 命令是通过反做的方式重新创建一个新的提交，而保留原有的提交。
>
> **在企业里，应尽量使用 `git revert` 命令，能不用 `git reset` 命令尽量不用**。



## 场景命令

### git rebase：简洁 commit 记录

`git rebase` 命令主要是针对 commit 的，目的是令 commit 记录变得更加简洁清晰。



#### **多次 commit 合并为一次**

可以通过 `git rebase -i` 合并多次 commit 为一次。**注意：此操作会修改 commit_id，因此只能在自己的分支上操作，不能在公共分支操作，不然会引起他人的合并冲突**

```sh
# 进行 git rebase 可交互命令变基，end-commit-sha 可选，不填则默认为 HEAD
## start 和 end commit-sha 左开右闭原则
git rebase -i <start commit-sha> <end commit-sha>

# 若是中间毫无冲突，变基则一步到位，否则需要逐步调整

# 上次变基为完成，继续上一次的变基操作
git rebase --continue

# 变基有冲突时丢弃有冲突的 commit
git rebase --skip

# 若是变基中途操作错误但是未彻底完成，可以回滚到变基之前的状态
git rebase --abort
```

执行后，会出现可交互命令，界面如下：

- pick: 是保留该 commit(采用)
- edit: 一般你提交的东西多了,可以用这个把东西拿回工作区拆分更细的 commit
- reword: 这个可以重新修改你的 commit msg
- squash: 内容保留，把提交信息往上一个 commit 合并进去
- fixup: 保留变动内容，但是抛弃 commit msg



#### 使用 rebase 代替 merge

前面说到过 `git pull` = `git fetch` + `git merge`，通过加 --rebase 参数可以启用 rebase 模式， 实际上 `git pull --rebase` = `git fetch` + `git rebase`。

`git rebase` 代替 `git merge` 是现在许多公司和团队要求使用的一种合并方式。相比于 `git merge`，`git rebase` 可以让分支合并后只显示 master 一条线，并且按照 commit 和时间去排序，使得 git 记录简洁和清晰了许多。

```
# 将本地某分支合并至当前分支
git rebase <分支名>

# 将远程某分支合并至当前分支
git rebase <远程主机名> <分支名>
```



### git cherry-pick: 合并指定 commit

`git cherry-pick` 可以选择某次 commit 的内容合并到当前分支。

```sh
# 将 commit-sha1 的变动合并至当前分支
git cherry-pick commit-sha1

# 将多次 commit 变动合并至当前分支
git cherry-pick commit-sha1 commit-sha2

# 将 commit-sha1 到 commit-sha5 中间所有变动合并至当前分支，中间使用..
git cherry-pick commit-sha1..commit-sha5

# pick 时解决冲突后继续 pick
git cherry-pick --continue：
# 多次 pick 时跳过本次 commit 的 pick 进入下一个 commit 的 pick
git cherry-pick --skip
# 完全放弃 pick，恢复 pick 之前的状态
git cherry-pick --abort
# 未冲突的 commit 自动变更，冲突的不要，退出这次 pick
git cherry-pick --quit
```



### git stash：缓存代码

`git stash` 用于将当前的代码缓存起来，而不必提交，便于下次取出。

```sh
# 把本地的改动缓存起来
git stash

# 缓存代码时添加备注，便于查找。强烈推荐
git stash save "message"

# 查看缓存记录
## eg: stash@{0}: On feat-1.1: 活动功能
git stash list

# 取出上一次缓存的代码，并删除这次缓存
git stash pop
# 取出 index 为2缓存代码，并删除这次缓存，index 为对应 git stash list 所列出来的
git stash pop stash@{2}

# 取出上一次缓存的代码，但不删除这次缓存
stash apply
# 取出 index 为2缓存代码，但不删除缓存
git stash apply stash@{2}

# 清除某次的缓存
git stash drop stash@{n}

# 清除所有缓存
git stash clear
```

