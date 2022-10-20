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
