---

**你的第一次翻译**  
**描述：** 加入一个翻译项目，选择你的语言，然后翻译你的第一批字符串。整个过程大约需要十五分钟。  
**顺序：** 1  
**侧边栏标签：** 你的第一次贡献  

本指南将指导你从零开始完成你的第一批翻译任务。整个过程都在浏览器中完成。  

## 1. 选择一个项目  
Home Assistant 的界面文本分布在五个 Lokalise 项目中。点击下面的链接即可加入相应的项目：  
- [前端](https://app.lokalise.com/public/3420425759f6d6d241f598.13594006/)：Home Assistant 的界面文本。如果你还不确定从哪里开始，可以从这里开始。  
- [后端](https://app.lokalise.com/public/130246255a974bd3b5e8a1.51616605/)：来自各种集成组件的文本，如设置步骤、实体名称和错误信息。  
- [iOS](https://app.lokalise.com/public/834452985a05254348aee2.46389241/)：适用于 iPhone、iPad、Mac 和 Apple Watch 的配套应用程序。  
- [Android](https://app.lokalise.com/public/145814835dd655bc5ab0d0.36753359/)：适用于 Android 手机、平板电脑和 Wear OS 的配套应用程序。  
- [安装程序](https://app.lokalise.com/public/728517586af2f8cbe880d7.28566566/)：用于在 Raspberry Pi、迷你电脑或虚拟机上安装 Home Assistant 的桌面应用程序。  

## 2. 创建账户并加入项目  
Lokalise 需要你创建一个免费账户。创建账户后，加入项目并选择你的语言。你以后还可以加入更多项目和语言。如果你不熟悉编辑器，Lokalise 在 [“翻译与协作”](https://docs.lokalise.com/en/collections/2909016-translate-and-collaborate) 部分提供了详细说明。  

## 3. 找到需要翻译的内容  
打开你选择的语言，查找尚未被翻译的字符串。如果你的语言已经全部翻译完毕，那也很棒，但仍然有很多工作可以完成：仔细阅读现有的翻译内容，改进那些你觉得不合适的部分。新的视角往往能发现很多问题。  
可以先从翻译几个简短的字符串开始练习。  

> **[提示！]**  
> 不确定某个字符串的含义？查看它的键（key）。例如，`component::wled::config::step::user::description` 这样的键表示它是 WLED 集成组件的第一个设置步骤的描述。还是不确定？请在字符串上留下评论，而不是凭猜测进行翻译。  

## 4. 注意占位符  
有些字符串包含花括号（`{}`）或方括号（`[]`）中的内容。这些内容不需要翻译，因为 Home Assistant 会在运行时自动填充它们。例外情况是复数或选择形式，例如 `{count, plural, one {#device} other {#devices}`：请保留关键字，只翻译括号内的文本。[关于占位符的更多信息](/translate/guides/placeholders/)会解释它们的使用规则。  

## 5. 在 Home Assistant 中查看你的翻译成果  
Home Assistant 在构建过程中会从 Lokalise 下载翻译内容。整个过程不需要单独的审批步骤或拉取请求（pull request）：你在 Lokalise 中保存的翻译内容会直接应用于 Home Assistant 的构建过程中。你何时能看到翻译结果取决于项目类型：  
- **后端（Backend）**：每次 Home Assistant Core 的构建都会下载这些翻译内容，因此你的翻译会出现在下一个夜间版本（nightly build）、测试版（beta）和正式版本（release）中。  
- **前端（Frontend）**：前端会单独构建和发布，每天都会生成一个新的夜间版本，所有夜间版本的 Home Assistant 都会使用这些翻译内容。测试版或正式版本的 Home Assistant 会包含最新的前端翻译。  
- **安装程序（Installer）**：安装程序会在构建新版本时下载翻译内容，因此你的翻译会出现在新版本的安装程序中。  

[翻译内容的更新流程](/translate/how-it-works/#how-translations-get-back)中有详细说明。  

配套应用程序的更新机制略有不同：Android 应用会在构建过程中下载翻译内容，而 iOS 应用则会通过其代码仓库中的每日拉取请求来获取翻译结果。  

## 接下来该做什么？  
- 阅读[翻译规则](/translate/reference/rules/)。这些规则非常简单易懂。  
- 查看是否有针对你所选语言的额外指南（例如，是否需要使用正式或非正式的表述方式）。  
- 尝试加入另一个项目。后端项目通常包含大量的翻译内容，可能需要更多帮助。
