--- 目录 ---  
title: 翻译的工作原理  
description: 字符串的来源、翻译过程，以及它们如何最终应用于 Home Assistant。  
order: 2  
sidebarLabel: 工作原理  

### 字符串的来源  
在 Home Assistant 的源代码中，每一段文本都以英文形式存在。开发人员会在代码旁边编写相应的英文文本：  
- **前端**（frontend）文本（如菜单和对话框）存储在 [frontend 仓库](https://github.com/home-assistant/frontend) 中。  
- **后端**（backend）文本属于各个集成（integration）；每个集成都有一个 `strings.json` 文件，其中包含设置步骤、实体名称、状态和错误信息。  
- **配套应用程序**（companion apps）的文本存储在 iOS 和 Android 仓库中。  
- **安装程序**（installer）的文本（用于安装 Home Assistant 的桌面应用程序）存储在 [installer 仓库](https://github.com/home-assistant/installer) 中。  

当有新的或更新的英文文本被合并到前端、[核心代码](https://github.com/home-assistant/core) 或安装程序仓库时，新的字符串会自动上传到 Lokalise。iOS 应用程序每天会上传一次其字符串数据。  

### 翻译的进行过程  
每个数据源都有对应的 Lokalise 项目。因此，需要参与翻译的项目共有五个：前端、后端、iOS、Android 和安装程序。在每个项目中，翻译工作由社区成员共同完成。任何人都可以参与翻译或改进现有的翻译内容，无需经过额外的审批流程；保存在 Lokalise 中的翻译版本就会直接用于实际应用。  

### 翻译结果的返回方式  
Home Assistant 本身的代码中并不存储翻译结果。翻译内容是在构建代码时从 Lokalise 下载的。只有被 Lokalise 标记为“未验证”的翻译才会被排除在外。由于前端和后端是分开构建的，因此它们会在不同时间获取翻译结果：  
- **后端**：每次 Home Assistant Core 的构建（夜间版本、测试版或正式版本）都会下载最新的后端翻译内容。  
- **前端**：前端在构建时会下载其翻译内容，每天更新一次；每次前端发布时也会重新下载翻译数据。Home Assistant 的夜间版本使用最新的夜间前端翻译，而正式版本则使用对应版本的前端翻译。  

Android 应用程序在构建时也会下载翻译内容。iOS 应用程序有所不同：它每天会从 Lokalise 获取翻译数据，并在 [iOS 仓库](https://github.com/home-assistant/iOS) 中提交包含这些翻译的 pull request。  

安装程序在构建时也会下载翻译内容，但会排除那些被 Lokalise 标记为“未验证”的翻译。如果翻译中的占位符与英文文本不匹配，该字符串会以英文形式显示，直到在 Lokalise 中得到修正。你保存的翻译内容会随第一个安装程序版本一起发布。  

这也意味着问题总能得到及时解决：如果你今天修正了某个翻译错误，它会在下一个后端版本或下一个前端版本中得到更新。  

### 不在本次文档中涵盖的内容  
- **文档**：[home-assistant.io](https://www.home-assistant.io/) 上的文档仅提供英文版本。  
- **语音命令**：Assist 能识别的语音指令由 GitHub 维护，而非存储在 Lokalise 中。详情请参阅 [语音功能](/translate/voice/)。
