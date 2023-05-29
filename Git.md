## 只打印日志comment
git log --pretty=format:"%s" commitIdBegin commitIdEnd

## diff使用

打diff。

git diff commitId commitId > diffFilePath

检查diffFilePath是否会有冲突等。

git apply --check diffFilePath

diff到当前目录下的git仓库。

git apply diffFilePath

优先合并，然后解决*.rej冲突。

git  apply --reject diffFilePath

回退合并。

git am --abort

## patch使用

打patch。

git format-patch -commitCount commitId

检查patchFilePath是否文件正常。

git apply --stat patchFilePath

检查patchFilePath是否会有冲突等。

git apply --check patchFilePath

patch到当前目录下的git仓库。

git apply patchFilePath

优先合并，然后解决*.rej冲突。

git  apply --reject patchFilePath

回退合并。

git am --abort

## 切换git仓库

直接切换

git remote set-url origin newGitUrl

删除后再重置

git remote rm origin

git remote add origin newGitURL

## 检出特定commit创建分支

git checkout -b newBranchName commitId

git commit -a

git push --set-upstream origin newBranchName

