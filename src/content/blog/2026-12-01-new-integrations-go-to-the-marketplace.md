---
title: 新集成现在将进入 Home Assistant Marketplace
description: Home Assistant Core 不再接受新集成。新集成将进入 Marketplace，而新的 Core 集成则通过甄选引入。
date: 2026-12-01
authors:
  - Franck Nijhof
areas:
  - announcements
  - core
  - marketplace
---

从今天起，我们不再接受将新集成（integration）加入 Home Assistant Core。新集成只能通过我们自己的甄选进入 Core。正在开发新集成？请改为发布到 [Home Assistant Marketplace](/marketplace/)。

这只针对_新_集成。如果你的集成已经在 Core 中，那么对你来说没有任何变化。修复、改进和新功能一如既往地受欢迎。

## 为什么？

很简单，我们跟不上了。

Core 中大多数打开的拉取请求（pull request）都是添加新集成。每一个都需要仔细审查，而提交的数量远远超出了我们的处理能力。于是人们要等待数周甚至数月，经历一轮又一轮的审查。而我们的维护者也把大部分时间花在了这上面，而不是 Home Assistant 本身。

这对你们不公平，我们也不能再这样下去了。

与此同时，情况发生了变化。自 [Home Assistant 2026.11](https://www.home-assistant.io/blog/2026/11/04/release-202611/) 起，Marketplace 已内置于 Home Assistant 中。每个人都拥有它，无需额外安装。这为集成提供了 Core 之外的一个家。你拥有自己的集成，想什么时候发布就什么时候发布。一个修复可以在你编写完成的当天就到达用户手中，无需等待下一个 Home Assistant 版本。

## Marketplace 为此准备好了吗？

还没有完全准备好，我们也不会假装它已经准备好了。Core 中的集成仍然拥有一些 Marketplace 集成所没有的东西。最明显的就是发现功能：当 Home Assistant 在你的网络上发现匹配的设备（device）时，它可以建议安装某个 Core 集成。我们正在努力弥补这类差距。我们还希望改进发布体验：提供更好的工具来测试你的集成并检查其质量，并提供一种登录后直接提交集成的方式，就像其他应用商店一样。

为什么是现在？因为 Marketplace 已经足够好，可以作为起点，而让它变得更好需要时间。目前，这些时间都花在了为 Core 审查新集成上。通过停止这项工作，我们腾出时间来改进 Marketplace，让其中的每一个集成都受益，而不只是一个。

## 那么现在新集成如何进入 Core？

通过甄选。我们会挑选我们认为属于 Core 的集成，并邀请它们加入。例如，我们社区大量使用的集成、我们希望开箱即用地支持的品牌，或者合作伙伴。也可能是先在 Marketplace 上发展壮大的集成。

这种甄选由我们来进行。你无法申请，而这是有意为之。一份申请列表只会让我们重新陷入我们正试图摆脱的等待队列。如果我们认为你的集成属于 Core，我们会主动联系你。

你是想与 Home Assistant 合作的品牌吗？请查看我们的 [Works with Home Assistant](https://works-with.home-assistant.io) 合作伙伴计划，或发送电子邮件至 [partner@home-assistant.io](mailto:partner@home-assistant.io)。我们随时乐于探讨如何让你的产品与 Home Assistant 完美协作。

## 我打开的拉取请求会怎样？

我们会逐一审查每一个添加新集成的打开中的拉取请求。我们可能会邀请其中少数几个加入。其余的我们将予以关闭，并附上指向 Marketplace 的指引。

我们知道你们中有些人已经等待了很长时间，有些人已经经历了多轮审查。感谢你们的耐心，也很抱歉让你们等了这么久。关闭你的拉取请求并不是对你工作的否定。你收到的反馈让你的集成变得更好，请带着它们前往 Marketplace。

## 现有的集成会移出 Core 吗？

也许有一天会。我们正在研究允许代码所有者将其集成迁移到 Marketplace，让他们享有与那里所有人同样的自由。目前还没有任何决定。如果真的发生，代码所有者将参与相关讨论。而且我们会确保切换过程平稳顺利，并提前充分告知，确保更新后不会给任何人带来问题。

感谢这些年来为 Home Assistant 贡献过集成的每一个人。你们共同创造了了不起的东西，我们迫不及待想看到你们接下来在 Marketplace 上发布的内容。准备好开始了吗？[在 Marketplace 中发布集成的指南](/marketplace/guides/integrations/) 包含你需要的一切。有问题？来 Discord 上的 **#developers** 频道找我们。

../Frenck
