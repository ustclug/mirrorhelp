# PyPI

## 地址

<https://mirrors.ustc.edu.cn/pypi/>

## 说明

PyPI 软件源

## 使用说明

### Python `pip`

**临时使用**：

```shell
pip install -i https://mirrors.ustc.edu.cn/pypi/simple <package>
```

**设为默认**：

```shell
pip config set global.index-url https://mirrors.ustc.edu.cn/pypi/simple
```

### Astral uv

**临时使用**：

```shell
uv add --default-index https://mirrors.ustc.edu.cn/pypi/simple <package>
# 或者
uv pip install --default-index https://mirrors.ustc.edu.cn/pypi/simple <package>
```

**项目配置**：修改项目根目录下的 `uv.toml` 或 `pyproject.toml`：

=== "uv.toml (>= v0.13.10)"

    ```toml
    [[index]]
    name = "pypi"
    url = "https://pypi.org/simple"
    default = true

    [[proxy-index]]
    name = "ustc"
    url = "https://mirrors.ustc.edu.cn/pypi/simple"
    artifact-base-url = "https://mirrors.ustc.edu.cn/pypi/packages"
    proxy-for = "pypi"
    ```

=== "pyproject.toml (>= v0.13.10)"

    ```toml
    [[tool.uv.index]]
    name = "pypi"
    url = "https://pypi.org/simple"
    default = true

    [[tool.uv.proxy-index]]
    name = "ustc"
    url = "https://mirrors.ustc.edu.cn/pypi/simple"
    artifact-base-url = "https://mirrors.ustc.edu.cn/pypi/packages"
    proxy-for = "pypi"
    ```

=== "uv.toml (< v0.13.10)"

    ```toml
    [[index]]
    name = "ustc"
    url = "https://mirrors.ustc.edu.cn/pypi/simple"
    default = true
    ```

    !!! warning "设置 index 会改变 `uv.lock` 的内容"

        详见 <https://github.com/astral-sh/uv/issues/9056> 与 <https://github.com/astral-sh/uv/issues/6349>。

        一个临时的绕过方法是，在需要将 `uv.lock` commit 到版本管理工具之前执行 `UV_INDEX=https://pypi.org/simple uv lock --refresh`，来还原 `uv.lock` 中的信息。

=== "pyproject.toml (< v0.13.10)"

    ```toml
    [[tool.uv.index]]
    name = "ustc"
    url = "https://mirrors.ustc.edu.cn/pypi/simple"
    default = true
    ```

    !!! warning "设置 index 会改变 `uv.lock` 的内容"

        详见 <https://github.com/astral-sh/uv/issues/9056> 与 <https://github.com/astral-sh/uv/issues/6349>。

        一个临时的绕过方法是，在需要将 `uv.lock` commit 到版本管理工具之前执行 `UV_INDEX=https://pypi.org/simple uv lock --refresh`，来还原 `uv.lock` 中的信息。

**全局配置**：修改全局配置文件 `~/.config/uv/uv.toml`（Linux/macOS）或 `%AppData%\uv\uv.toml`（Windows），内容同上。

详情可参考 [uv 官方文档](https://docs.astral.sh/uv/concepts/configuration-files/)。

!!! info "python-build-standalone 镜像"

    我们提供了 python-build-standalone 的镜像，详情请见 [github-release 帮助](./github-release.md#python-build-standalone)。

## 同步方式

- 软件包元数据使用 shadowmire 从 TUNA 同步
- 软件包根据访问情况进行动态缓存，未命中的包重定向到 TUNA

## 相关链接

pip

:   <https://pip.pypa.io/>

shadowmire

:   <https://github.com/taoky/shadowmire/>

uv

:  <https://docs.astral.sh/uv/>
