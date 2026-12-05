---
title: "仪表盘卡片可以以 ZIP 文件形式发布"
description: 从 Home Assistant 2026.12 开始，Marketplace 可以从一个 ZIP 文件安装仪表盘卡片。本文介绍如何发布这样的文件，以及为什么目前还要保留一份回退方案。
date: 2026-11-24
authors:
  - Wendelin Peleska
areas:
  - marketplace
  - frontend
---

较大的卡片已经很难再放进一个 JavaScript 文件里了。它们会把代码拆分成按需加载的分块，还会带上翻译或图片。作为发布资产，这些文件都必须平铺在一起，用户需要逐个下载。

从 Home Assistant 2026.12 开始，Marketplace 可以从一个 ZIP 文件安装你的整张卡片。

## 工作原理

在你的发布中附加一个 ZIP 文件，名称与你的 JavaScript 文件相同，只是扩展名从 `.js` 换成 `.zip`。这通常就是你的仓库名称：对于 `awesome-card`，就是 `awesome-card.zip`。如果 `hacs.json` 中设置了 `filename`，则使用该名称。把 JavaScript 文件放在它的根目录，或放在根目录下的单个文件夹中，例如 `dist`。`hacs.json` 中的内容无需任何改动。

```text title="awesome-card.zip"
awesome-card.js
chunks/
  editor-a1b2c3.js
  translations/
    en-d4e5f6.js
```

Marketplace 会把它解压到你的卡片所在的文件夹中（包括其中的子文件夹），并像以往一样把 JavaScript 文件添加为仪表盘资源。详细信息请参阅[以 ZIP 文件形式发布](/marketplace/guides/dashboard/#ship-it-as-a-zip-file)。

已经在发布中附加了与卡片同名的 ZIP 文件？那么从 2026.12 开始，只要 `hacs.json` 中的 `content_in_root` 未设置为 `true`，你的用户就能用上它。如果已设置为 `true`，请删除该设置或将其改为 `false`，以便 Marketplace 查看发布资产。

## 目前请保留单文件构建

较早版本的 Home Assistant 不认识 ZIP 文件，只会查找 JavaScript 文件。因此目前我们建议你在每次发布中都同时附加两者：

- `awesome-card.zip`：包含分块的卡片，由 2026.12 及更高版本安装。
- `awesome-card.js`：单文件构建，由较早版本安装。

两者都会安装为 `awesome-card.js`，因此无论哪种方式，仪表盘资源都是相同的。当 Marketplace 无法使用你的 ZIP 文件时（例如文件已损坏），单文件构建也是回退方案。

何时放弃单文件构建由你决定。这取决于你希望支持的最旧 Home Assistant 版本，以及额外构建需要你付出多少维护成本。作为起点，我们建议保留大约六个月。放弃之后，请在 `hacs.json` 中设置 `"homeassistant": "2026.12.0"`，以免向较早版本提供它们无法安装的发布。请参阅[要求 Home Assistant 版本](/marketplace/guides/releases/#require-a-home-assistant-version)。

## 查看示例

[cheese-card-svelte](https://github.com/wendevlin/cheese-card-svelte) 是一个包含两张卡片的小型仓库，以 ZIP 文件形式发布。它的构建过程会把卡片、卡片编辑器和翻译拆分为分块，因此仪表盘只会加载它显示的那些卡片的代码，以及它需要的翻译。对于每一次发布，GitHub Actions 工作流都会构建 ZIP 文件，在浏览器中按 Marketplace 的安装方式进行测试，并将其附加到该发布中。它跳过了单文件构建，因此其 `hacs.json` 中设置了 `"homeassistant": "2026.12.0"`。
