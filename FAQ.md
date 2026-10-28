# 常见问题

## 网站、Wiki 和仓库分别看什么？

[网站](https://testgeigei.github.io/engineering-notes/)适合阅读文章和使用工具；Wiki 提供阅读顺序、工具说明及路线图；[仓库](https://github.com/testgeigei/engineering-notes)保存源文件、修改历史和贡献记录。文章的完整正文以网站及其源数据为准。

## 怎样接收新内容？

把 [RSS 地址](https://testgeigei.github.io/engineering-notes/feed.xml)添加到阅读器。想关注版本发行或讨论，可在仓库右上角的 Watch 中选择对应通知。Star 方便收藏，不代表订阅所有更新。

## 怎样找文章？

[笔记目录](https://testgeigei.github.io/engineering-notes/notes/)支持关键词搜索和专题筛选。也可以从[阅读路线](https://github.com/testgeigei/engineering-notes/wiki/Reading-Guide)按顺序阅读。文章地址保持稳定，适合直接收藏或分享。

## 工具会保存我粘贴的内容吗？

当前工具不上传输入、不写入浏览器本地持久化存储，也没有第三方分析脚本。托管服务仍可能记录正常访问日志。请用经过脱敏的示例讨论问题。

## 内容能转载吗？

原创文章使用 CC BY 4.0，转载时标明来源、提供原文链接并注明修改。原创程序使用 MIT；第三方资料仍遵守原权利人的许可。完整约定见 [LICENSE](https://github.com/testgeigei/engineering-notes/blob/main/LICENSE)。

## 可以自己部署吗？

下载[发行版源码](https://github.com/testgeigei/engineering-notes/releases)，安装 Python 3.11 或以上，然后运行：

```sh
python3 -m unittest -v
python3 site.py build
```

生成目录是 `dist/`。部署到自己的地址时，用 `python3 site.py build --base https://example.com/notes` 指定站点地址。开发者说明见 [README](https://github.com/testgeigei/engineering-notes#自己运行)。

## 如何建议下一篇或报告错误？

选题和学习交流放在 [Discussions](https://github.com/testgeigei/engineering-notes/discussions)，明确的错误放在 [Issues](https://github.com/testgeigei/engineering-notes/issues/new/choose)。提供场景、步骤、预期、实际结果和相关文档，有助于更快定位。
