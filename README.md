# 技术随记

博客：https://oksd11.github.io/
仓库：https://github.com/oksd11/oksd11.github.io

记录后端开发、AI Agent 与学习过程中的思考。使用 Jekyll 和 Minima，通过 GitHub Pages 从 main 分支自动构建。

## 新增文章

在仓库中选择 Add file → Create new file，文件名填写 `_posts/YYYY-MM-DD-slug.md`，例如 `_posts/2026-12-15-my-note.md`。日期格式必须为年-月-日，slug 可用英文和连字符。

复制下面的模板，修改标题、日期和正文后提交到 main。日期不要设在未来；时区示例为北京时间。构建完成后，文章会自动出现在首页和归档，无需修改首页。

````markdown
---
layout: post
title: "文章标题"
date: 2026-12-15 20:00:00 +0800
---

这里写文章的引言。

## 小标题

- 第一条笔记
- 第二条笔记

[链接文字](https://example.com)

```python
print("Hello, blog!")
```
````

## 修改文章

打开 `_posts` 中的文章文件，点击铅笔图标编辑，修改后选择 Commit changes 提交到 main。Pages 会自动重新构建；可在仓库 Actions 中查看构建状态。修改文件名或日期可能改变文章网址。
