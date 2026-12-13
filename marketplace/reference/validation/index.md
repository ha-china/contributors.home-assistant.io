# 验证检查

> 每次推送时检查你的仓库的 HACS action，以及 Marketplace 在判定安装完成之前运行的检查。

Source: https://www.hasscn.top/contributors/marketplace/reference/validation/

有两种检查会审视你的工作。HACS action 在你自己的仓库中运行，目录审查（catalog review）运行的也是它。Marketplace 在用户安装时会运行自己的检查，并拒绝未通过检查的安装。两者都在下面介绍。

## HACS action

[hacs/action](https://github.com/hacs/action) 以 GitHub Action 的形式运行与 HACS 相同的验证。将它添加到你的仓库中，放在 `.github/workflows/validate.yaml`：

```yaml title=".github/workflows/validate.yaml"
name: Validate

on:
  push:
  pull_request:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

permissions: {}

jobs:
  validate-hacs:
    runs-on: "ubuntu-latest"
    steps:
      - name: HACS validation
        uses: "hacs/action@main"
        with:
          category: "integration"
```

将 `category` 设置为你的仓库类型：`integration`、用于仪表盘插件的 `plugin`、`theme` 或 `template`。该 action 还接受 `appdaemon` 和 `python_script`，这些类型 Marketplace 不会安装。

它会在每次推送和拉取请求（pull request）时运行，每晚运行，并且当你从 **Actions** 标签页手动启动时也会运行。要固定某个版本而不是 `main`，请在 `@` 后面使用标签，并让 Dependabot 保持其更新。

### 输入

| 输入 | |
| --- | --- |
| `category` | 必填。仓库的类型。 |
| `ignore` | 要跳过的检查，以空格分隔。仅用于你自己的运行：目录不接受被忽略的检查。 |
| `repository` | 要检查的仓库的完整名称（如果不是本仓库）。 |
| `comment` | 将结果作为评论发布到拉取请求上。默认为 `true`。 |
| `github_token` | 要使用的令牌。默认为工作流的令牌。 |

### 可以跳过的检查

| 检查 | 检查内容 |
| --- | --- |
| `archived` | 仓库未被归档。 |
| `brands` | 集成（integration）拥有品牌图片：一个包含 `icon.png` 的 `brand` 文件夹，或 [brands 仓库](https://github.com/home-assistant/brands) 中的图片。 |
| `description` | 仓库有描述。 |
| `hacsjson` | `hacs.json` 存在。 |
| `images` | README 中有图片。 |
| `information` | 仓库有信息文件，例如 README。 |
| `integration_categories` | 集成清单（manifest）中的 `categories` 有效：是已知的[集成类别](https://www.hasscn.top/contributors/core/integrations/categories/)，一到三个，且无重复。没有 `categories` 的清单只会收到警告。 |
| `integration_connectivity` | 集成清单中的 `connectivity` 有效：是已知的[连接性取值](https://www.hasscn.top/contributors/core/integrations/connectivity/)，至少一个，且无重复。没有 `connectivity` 的清单可以通过。 |
| `issues` | Issue 功能已开启。 |
| `topics` | 仓库有主题（topics）。 |

[目录审查](https://www.hasscn.top/contributors/marketplace/guides/catalog/#what-the-review-checks)运行的检查比这些更多。

## hassfest

对于集成，还要运行 [hassfest](https://github.com/home-assistant/actions#hassfest)，即核心（core）中的集成所接受的相同验证。目录要求进行此验证。

```yaml title=".github/workflows/hassfest.yaml"
name: Validate with hassfest

on:
  push:
  pull_request:
  schedule:
    - cron: "0 0 * * *"

jobs:
  validate:
    runs-on: "ubuntu-latest"
    steps:
      - uses: "actions/checkout@v4"
      - uses: "home-assistant/actions/hassfest@master"
```

## Marketplace 检查的内容

Marketplace 在安装之前进行检查，并在写入文件之后再次检查。当写入后的检查失败时，文件会被恢复为安装之前的状态。

| 检查 | 类型 | 失败原因 |
| --- | --- | --- |
| 根目录中的 `hacs.json` | 全部 | 没有该文件的仓库无法安装或更新。 |
| 未归档、未被移除 | 全部 | 已归档的仓库无法安装，目录移除的大多数仓库同样无法安装。 |
| 文件位于正确的位置 | 全部 | 在[仓库结构](https://www.hasscn.top/contributors/marketplace/reference/repository-structure/)规定的位置没有找到文件。 |
| 最低 Home Assistant 版本 | 全部（有发布版本的） | 该发布版本需要比用户所拥有的更新的 Home Assistant。此时会向用户提供较旧的版本。 |
| 域名（domain） | 集成 | `manifest.json` 中的 `domain` 包含了小写字母、数字、下划线和连字符以外的字符。 |
| 域名的所有者 | 集成 | 另一个已安装的仓库使用了相同的域名。 |
| 替换内置集成 | 集成 | 该域名属于核心（core），且用户未确认。 |
| 可加载的清单 | 集成 | 写入后：`manifest.json` 的域名不同，或没有加载器可接受的 `version`。 |
| 文件夹的所有者 | 仪表盘、主题 | 另一个已安装的仓库使用了相同的文件夹。 |
| 模块存在 | 仪表盘 | 写入后：JavaScript 文件缺失。 |
| 模块的 ZIP 文件 | 仪表盘 | 一个以 JavaScript 文件命名、以 `.zip` 结尾的发布资源损坏、过大、包含卡片文件夹之外的文件，或其根目录或根目录下的单个文件夹中没有 JavaScript 文件。此时 Marketplace 会改为安装该发布版本的其他资源，如果 JavaScript 文件不在其中则失败。 |
| 主题 YAML | 主题 | 写入后：一个带有标签（tags）的 YAML 文件，或未通过主题验证的文件。 |
| 模板文件 | 模板 | `filename` 不是根目录中的 `.jinja` 文件、设置了 `zip_release`，或另一个仓库有同名文件。写入后：文件不是 UTF-8 编码，或大于 5 MiB。 |
| 下载大小 | 全部 | 下载内容或解压后的 ZIP 文件超过 100 MiB，或文件数超过 50,000 个。 |

这些检查位于核心的 `marketplace` 集成中：[`homeassistant/components/marketplace/repositories/`](https://github.com/home-assistant/core/tree/dev/homeassistant/components/marketplace/repositories)。
