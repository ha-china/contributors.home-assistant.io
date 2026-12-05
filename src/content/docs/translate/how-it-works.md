---
title: 翻译是如何工作的
description: 字符串从哪里来、在哪里被翻译，以及它们如何最终进入 Home Assistant。
order: 2
sidebarLabel: 工作原理
---

Home Assistant 中的每一段文本都以英文形式存在于源代码中。从那里，它通过 Lokalise 传递给翻译者，并在构建时回到 Home Assistant 中。

## 字符串从哪里来

开发者在代码旁边编写使用它的英文文本：

- **Frontend** text, like menus and dialogs, lives in the [frontend repository](https://github.com/home-assistant/frontend).
- **Backend** text belongs to integrations. Each integration has a `strings.json` file with its setup steps, entity names, states, and error messages.
- **Companion apps** have their own strings, in the iOS and Android repositories.
- **Installer** text, for the desktop app that installs Home Assistant, lives in the [installer repository](https://github.com/home-assistant/installer).

When a change with new or updated English text is merged into the frontend, [core](https://github.com/home-assistant/core), or installer repository, the new strings are uploaded to Lokalise automatically. The iOS app uploads its strings once a day.

## 翻译在哪里进行

Each of those sources has its own Lokalise project. That is why there are [five projects to join](/translate/first-contribution/#1-pick-a-project): frontend, backend, iOS, Android, and installer. Within a project, every language is translated by the community. Anyone who joins can translate strings and improve existing translations. There is no separate approval step: the translation saved in Lokalise is the one that ships.

## 翻译如何返回

对于 Home Assistant 本身，翻译并不存储在源代码中。它们是在构建代码时从 Lokalise 下载的。只有 Lokalise 标记为未验证的翻译才会被排除在外。前端和后端是分开构建的，因此它们在不同时刻获取翻译：

- **后端**：Home Assistant Core 的每次构建（nightly、beta 或正式发布）都会下载最新的后端翻译。该构建包含截至那一刻已翻译的所有内容。
- **前端**：前端在构建时下载其翻译，每晚一次，并且每次前端发布时也会下载。Home Assistant 的 nightly 构建使用最新的 nightly 前端。Home Assistant 的 beta 或正式发布包含特定的前端发布版本，以及该前端发布构建时的翻译。

Android 应用也在构建时下载翻译。iOS 应用是个例外：一个每日任务会从 Lokalise 拉取翻译，并在 [iOS 仓库](https://github.com/home-assistant/iOS)中打开一个包含这些翻译的 pull request。

The installer downloads its translations when it is built too, and leaves out the ones Lokalise marks as unverified. A translation whose placeholders do not match the English text is left out as well, so that string shows in English until it is fixed in Lokalise. Your strings arrive with the first installer release that is built after you saved them.

This also means that a fix is never far away. Correct a translation today, and it is in the next backend build, or the next frontend release.

## 哪些内容不在这里翻译

- **文档**：[home-assistant.io](https://www.home-assistant.io/) 上的文档仅提供英文。
- **语音命令**：Assist 能理解的句子在 GitHub 上维护，而不是在 Lokalise 中。参见[语音](/translate/voice/)。
