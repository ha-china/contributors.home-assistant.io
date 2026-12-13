# 测试自定义集成

> 使用 pytest-homeassistant 包，以与核心相同的 fixtures 和辅助函数来测试你的自定义集成。

Source: https://www.hasscn.top/contributors/marketplace/guides/testing/

核心中的集成使用一组 pytest fixtures 和辅助函数进行测试：启动 Home Assistant 的 `hass` fixture、`MockConfigEntry`、fixture 文件加载器、快照辅助函数等等。核心将这些发布为一个单独的包 `pytest-homeassistant`，这样你就可以在自己的仓库中，以同样的方式测试你的[自定义集成](https://www.hasscn.top/contributors/glossary/custom-integration/)。

如何编写好的测试（使用 fixtures、mock 和快照），与核心中相同。请参阅[编写测试](https://www.hasscn.top/contributors/core/development/tests/)。本页介绍在核心之外进行设置所需的内容。

## 安装该包

将 `pytest-homeassistant` 添加到你的仓库的测试依赖中。在虚拟环境中：

```shell
uv pip install pytest-homeassistant
```

该包的版本号与 Home Assistant 相同，并且它的每个发行版都精确依赖该版本的 Home Assistant。因此，请选择与你想要测试的 Home Assistant 版本相匹配的 `pytest-homeassistant` 版本，并将它们一起升级：

```text title="requirements_test.txt"
pytest-homeassistant==2026.11.1
```

安装该包后，pytest 插件会自动加载。你无需在 `conftest.py` 中添加任何内容。

某些辅助函数需要额外的包。当你使用这些辅助函数时，请安装 `bluetooth`、`infrared` 或 `radio-frequency` extra，例如 `pytest-homeassistant[bluetooth]`。你自己的集成所使用的库不包含在内：请自行安装它们。

> [!WARNING]
> 不要将 `pytest-homeassistant` 与 `pytest-homeassistant-custom-component` 一起安装。两者提供相同的 fixtures。如果你以前使用过那个包，请参阅[从 pytest-homeassistant-custom-component 迁移](https://www.hasscn.top/contributors/marketplace/guides/testing/#migrate-from-pytest-homeassistant-custom-component)。

## 配置 pytest

将以下 pytest 配置添加到你的仓库的 `pyproject.toml` 中：

```toml title="pyproject.toml"
[tool.pytest.ini_options]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
# Let Home Assistant install its httpx alias before respx is imported.
addopts = "-p no:respx"
pythonpath = ["."]
testpaths = ["tests"]
```

- `asyncio_mode` 和 `asyncio_default_fixture_loop_scope` 让你的测试无需标记即可成为 `async` 函数。
- `-p no:respx` 仅关闭 respx 的 pytest 插件。该包的 HTTP mock 仍然使用 respx。
- `pythonpath = ["."]` 使你的仓库根目录中的 `custom_components` 文件夹可被导入。

这样，一个仓库看起来像这样：

```text
custom_components/my_integration/__init__.py
custom_components/my_integration/manifest.json
tests/__init__.py
tests/conftest.py
tests/test_init.py
tests/fixtures/status.json
pyproject.toml
```

## 编写测试

测试按名称请求诸如 `hass` 之类的 fixtures，并从 `pytest_homeassistant` 导入辅助函数。`hass` fixture 默认加载自定义集成，因此 Home Assistant 会在 `custom_components/` 中找到你的集成。

此测试设置一个配置条目，检查它是否已加载，然后再次卸载它：

```python title="tests/test_init.py"
"""Test the setup of My integration."""

from pytest_homeassistant.common import MockConfigEntry

from custom_components.my_integration.const import DOMAIN
from homeassistant.config_entries import ConfigEntryState
from homeassistant.const import CONF_HOST
from homeassistant.core import HomeAssistant


async def test_load_unload(hass: HomeAssistant) -> None:
    """Test loading and unloading a config entry."""
    entry = MockConfigEntry(
        domain=DOMAIN,
        data={CONF_HOST: "192.168.1.2"},
    )
    entry.add_to_hass(hass)

    assert await hass.config_entries.async_setup(entry.entry_id)
    assert entry.state is ConfigEntryState.LOADED

    assert await hass.config_entries.async_unload(entry.entry_id)
    assert entry.state is ConfigEntryState.NOT_LOADED
```

在真实的测试中，你还会 mock 你的集成所使用的库，这样测试就不会与设备通信。请参阅 [fixtures 和 mock](https://www.hasscn.top/contributors/core/development/tests/#fixtures-and-mocking)。

使用 `pytest` 运行你的测试。

## Fixture 文件和快照

使用 `pytest_homeassistant.common` 中的辅助函数加载示例数据，例如 `load_fixture`、`load_json_object_fixture` 及其 `async_` 版本。它们默认从 `tests/fixtures/` 读取：

```python
data = await async_load_json_object_fixture(hass, "status.json", DOMAIN)
```

当你像上面那样传入 domain 时，如果 `tests/components/<domain>/fixtures/` 文件夹存在，辅助函数会在其中查找；如果不存在，则在 `tests/fixtures/` 中查找。因此，核心的布局和扁平的 `tests/` 文件夹都可以使用。

有两个设置会改变该包的查找位置。在同一个 `[tool.pytest.ini_options]` 部分中设置它们，相对于你的项目根目录：

- `ha_test_root`：包含你的测试的文件夹，默认为 `tests`。
- `ha_test_config_dir`：`hass` fixture 使用的配置文件夹。

需要自己可写配置文件夹的测试会覆盖 `hass_config_dir` fixture，并返回 `hass_tmp_config_dir`。如果有共享配置，它会复制该配置；否则会提供一个空的临时文件夹：

```python title="tests/conftest.py"
import pytest


@pytest.fixture
def hass_config_dir(hass_tmp_config_dir: str) -> str:
    """Use a temporary configuration folder."""
    return hass_tmp_config_dir
```

快照的工作方式与核心中相同：它们存储在生成它们的测试旁边的 `snapshots/` 文件夹中。运行 `pytest --snapshot-update` 来创建或更新它们。

## 该包包含的内容

你最可能使用的模块：

- `pytest_homeassistant.common`：诸如 `MockConfigEntry`、fixture 文件加载器、`async_fire_time_changed`、`async_mock_service` 和 `snapshot_platform` 之类的辅助函数。
- `pytest_homeassistant.components.common`：针对实体、平台和集成行为的共享检查。
- `pytest_homeassistant.components.diagnostics`：请求你的集成或设备的[诊断](https://www.hasscn.top/contributors/core/integrations/diagnostics/)。
- `pytest_homeassistant.components.repairs`：列出修复问题，以及启动和完成修复流程。
- `pytest_homeassistant.test_util.aiohttp`：mock HTTP 响应和客户端会话。
- `pytest_homeassistant.typing`：fixtures 的类型，例如 `ClientSessionGenerator` 和 `WebSocketGenerator`。

还有用于 Bluetooth、MQTT、recorder、infrared 和 radio frequency 的模块。fixtures 本身，例如 `hass`、`entity_registry`、`device_registry` 和 `hass_ws_client`，来自插件，因此你永远不需要导入它们。[该包的 README](https://github.com/home-assistant/core/tree/dev/packages/pytest-homeassistant) 列出了每个模块。

## 从 pytest-homeassistant-custom-component 迁移

在核心发布自己的包之前，许多自定义集成使用社区包 `pytest-homeassistant-custom-component`。要迁移：

1. 在你的测试依赖中，将 `pytest-homeassistant-custom-component` 替换为 `pytest-homeassistant`。
2. 将导入从 `pytest_homeassistant_custom_component` 改为 `pytest_homeassistant`。
3. 如果你有请求 `enable_custom_integrations` 的 autouse fixture，请将其移除。现在 `hass` fixture 默认加载自定义集成。

你已经在使用的 fixtures，例如 `hass`、`enable_custom_integrations`、registry、HTTP、recorder 和快照 fixtures，都保留其名称。
