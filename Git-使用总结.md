1、git中如何忽略指定类型的文件
在git工作区的根目录下创建一个特殊的.gitignore文件，然后把忽略的文件名填进去。比如：
*.py[cod]
*.so
2、git log的用法

git log 命令显示已提交的快照。你可以列出项目历史，筛选，以及搜索特定更改。git status 允许你查看工作目录和缓存区，而git log只作用于提交的项目历史。


用法

git log
使用默认格式显示完整地项目历史。如果输出超过一屏，你可以用空格键来滚动，按q退出。

git log -n <limit>
用<limit>限制提交的数量。比如git log -n 3只会显示3个提交。

git log --oneline
将每个提交压缩到一行。当你需要查看项目历史的上层情况时这会很有用。

git log --stat
除了git log信息之外，包含哪些文件被更改了，以及每个文件相对的增删行数。

git log -p
显示代表每个提交的一堆信息。显示每个提交全部的差异(diff)，这也是项目历史中最详细的视图。

git log --author="<pattern>"
搜索特定作者的提交。<pattern>可以是字符串或正则表达式。

git log --grep="<pattern>"
搜索提交信息匹配特定<pattern>的提交。<pattern>可以是字符串或正则表达式。

git log <since>..<until>
只显示发生在<since>和<until>之间的提交。两个参数可以是提交ID、分支名、HEAD或是任何一种引用。

git log <file>
只显示包含特定文件的提交。查找特定文件的历史这样做会很方便。

git log --graph --decorate --oneline
还有一些有用的选项。--graph标记会绘制一幅字符组成的图形，左边是提交，右边是提交信息。--decorate标记会加上提交所在的分支名称和标签。--oneline标记将提交信息显示在同一行，一目了然。