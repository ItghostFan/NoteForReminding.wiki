## 只打印日志comment
git log --pretty=format:"%s" commitIdBegin commitIdEnd

## patch使用

打patch。

git format-patch -commitCount commitId

检查lastPatch.patch是否文件正常。

git apply --stat lastPatch.patch

检查lastPatch.patch是否会有冲突等。

git apply --check lastPatch.patch

patch到当前目录下的git仓库。

git apply lastPatch.patch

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

