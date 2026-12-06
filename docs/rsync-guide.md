# 科大源同步方法与注意事项

## 总述

中科大开源镜像站允许下游站点使用 [rsync](https://www.samba.org/rsync/)
协议同步站点上绝大部分非反向代理或动态缓存的仓库中的文件内容。

因可能消耗大量服务器资源，我们不允许下游镜像站点或个人用户使用
HTTP / HTTPS 协议从站点大规模同步数据。
我们会采取技术措施对使用非 rsync
协议进行大量内容同步的用户进行限流或封禁。

## rsync 同步方式

如需使用 rsync 协议访问科大开源镜像站，请使用 rsync 专用的域名 `rsync.mirrors.ustc.edu.cn`，例如：

```shell title="获取完整的可同步仓库列表"
rsync rsync://rsync.mirrors.ustc.edu.cn/
```

```shell title="将 ustclug 仓库同步至本地"
rsync -avH rsync://rsync.mirrors.ustc.edu.cn/ustclug/ /srv/repo/ustclug/
```

请**务必**使用 Rsync 的 `-a` 参数（或者至少 `-rlt` 参数组合），以便利用 Rsync 的增量同步功能，减少重复同步时产生的数据传输量。

!!! tip

    我们强烈推荐用户在实际进行 rsync 同步之前先使用 `rsync`
    工具列出目录内容以实际观察目录结构。例如，用户可以使用如下命令列出
    `ubuntu` 仓库根目录的具体内容：

    ```shell
    rsync rsync://rsync.mirrors.ustc.edu.cn/ubuntu/
    ```

## 限制 {#limits}

### 同步方式限制 {#method-limit}

- Rsync 服务仅通过专用域名 `rsync.mirrors.ustc.edu.cn` 提供，我们不保证 Rsync 服务在其它域名上的可用性（例如主域名 `mirrors.ustc.edu.cn`）。
- 请使用 `rsync -a` 参数（或者至少 `rsync -rlt` 参数）进行**增量同步**。
- 请勿使用 `-c` / `--checksum` 参数。

### 同步频率限制 {#frequency-limit}

请使用 cron 等定时任务方式管理后台同步，且每个仓库的同步任务不宜超过**每天一次**（ubuntu 等热门仓库可接受的最高频率为每 6 小时一次）。

请勿编写类似于 `while true; rsync ...; done` 的脚本，我们会随时封禁超出必要频率的 rsync 请求。

!!! warning "关于 debmirror"

    如果使用 debmirror 部分同步 Ubuntu / Debian 仓库（例如只同步某个版本或某种架构的软件包），请增大 `--rsync-batch` 参数，并在调用 rsync 之前添加数秒的延迟，否则有可能会因为高频率访问被自动封禁。

    ```sh title="wrapper/rsync"
    #!/bin/sh
    sleep 5
    exec /usr/bin/rsync "$@"
    ```

    ```sh
    chmod +x wrapper/rsync
    PATH="$(pwd)/wrapper/:$PATH" debmirror ...
    ```

### 连接数限制 {#connection-limit}

为避免占用服务器过多资源，我们对 Rsync 连接数做出了限制。
目前的限制为：

- 单 IP 5 个并发连接；
- 每个后端服务器 30 至 60 个并发链接（不同的后端服务器承载能力不同）。

超出限制的连接将进入等待队列，按顺序依次获得 rsync 服务。
若等待队列过长，超出队列容量的连接将会被拒绝，请合理安排同步方式以达到最大的同步效率。

!!! tip

    我们建议用户在较好的网络环境下从科大镜像站进行同步。
    为了提升 Rsync 队列的效率，我们会限制单个 Rsync 连接的持续时间。
    单个连接运行超过 24 小时的 Rsync 请求可能会被中断，以将机会留给其它用户的 Rsync 请求。

    <!-- 2026-05-13: Initial setup; Actual setting is RuntimeMaxSec=48h -->

## 注意事项 {#notes}

如您需要从我站小规模进行初始同步或者增量同步文件，您无需告知我们即可开始同步，
但建议在北京时间凌晨（凌晨一点到早上八点）的时间段内进行内容同步。

如您需要进行大量初始同步，请预先通过电子邮件知会并告知我们您的同步计划。
如果您的同步计划会对本站点运行产生较大影响，我们将联系您并提出修改同步计划的建议。
我们保留使用技术手段或其它手段阻断恶意对本站使用 `rsync`
进行访问的权利。

!!! warning

    由于 rsync 协议实现的限制，原有的使用 `/repo/` 前缀同步的方式难以进行负载均衡。从 2022 年 4 月 2 日起，同步将不再需要添加 `/repo/` 前缀。从 2025 年 6 月 5 日起，原有的 `/repo/` 不再保留，请用户注意更换为新的路径。例如，`ubuntu` 仓库的实际路径即为 `rsync://rsync.mirrors.ustc.edu.cn/ubuntu`。

!!! tip

    使用 `rsync` 访问站点的用户将在日志输出中看到我站的
    [MOTD](https://en.wikipedia.org/wiki/Motd_(Unix)) 信息，
    请在首次使用前认真阅读提示信息并按提示进行操作。

## 相关链接

rsync 中文维基百科介绍

:   <https://zh.wikipedia.org/zh-cn/rsync>

rsync 项目官网

:   <https://www.samba.org/rsync/>
