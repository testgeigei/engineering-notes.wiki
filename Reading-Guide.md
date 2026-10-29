# 阅读路线

每条路线都围绕一个可完成的目标。已有基础可以直接跳到遇到问题的那一篇。

## 路线一：安全地修改 Git 历史

先区分改动所在位置，再处理已经共享的提交。练习时使用单独的示例仓库。

1. [Git 撤销操作前，先分清改动在哪一层](https://testgeigei.github.io/engineering-notes/notes/git-undo-without-panic/)
2. [共享分支改错了，怎样用 revert 留下清楚的修复记录](https://testgeigei.github.io/engineering-notes/notes/git-revert-shared-history/)

完成标志：能说明工作区、暂存区、已共享提交分别应如何处理。

## 路线二：读懂 Web 请求

先拆解地址，再定位响应状态，最后理解缓存。

1. [别再用 split 手拆 URL 查询参数](https://testgeigei.github.io/engineering-notes/notes/url-parameters-without-string-split/)
2. [接口失败时，别只把状态码翻译成一句话](https://testgeigei.github.io/engineering-notes/notes/http-status-debugging/)
3. [理解 HTTP 缓存，先回答“能存吗”和“要问吗”](https://testgeigei.github.io/engineering-notes/notes/http-cache-two-questions/)

完成标志：能保留重复查询参数，并区分响应错误与缓存重新验证。

## 路线三：脚本与数据

从隔离依赖开始，继续处理输入数据、查询性能和外部命令调用。

1. [Python 虚拟环境：让依赖跟着项目走](https://testgeigei.github.io/engineering-notes/notes/python-venv-project-boundaries/)
2. [JSON 解析失败，怎样把问题缩小到一个字段](https://testgeigei.github.io/engineering-notes/notes/json-debugging-small-input/)
3. [SQL 变慢了，先看查询计划再加索引](https://testgeigei.github.io/engineering-notes/notes/sqlite-query-plan-first-step/)
4. [Python 调用外部命令：把参数、失败和超时说清楚](https://testgeigei.github.io/engineering-notes/notes/python-subprocess-command-contract/)

完成标志：能指出使用的解释器、出错字段，通过查询计划寻找优化方向，并分别处理外部命令的非零退出与超时。

## 路线四：让问题和文档更清楚

适合准备提问、写 Issue 或整理一个新项目时阅读。

1. [报错不好复现？先做一个最小例子](https://testgeigei.github.io/engineering-notes/notes/small-reproduction-debugging/)
2. [让 README 成为入口，而不是一堵文字墙](https://testgeigei.github.io/engineering-notes/notes/readme-as-entry-point/)

完成标志：能交付一份可重复的最小例子和一个清晰的项目入口。

遇到不清楚的步骤，可在[讨论区](https://github.com/testgeigei/engineering-notes/discussions)说明文章名称与卡住的位置。发现具体错误，请走[纠错表单](https://github.com/testgeigei/engineering-notes/issues/new/choose)。
