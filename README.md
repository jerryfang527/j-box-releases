# J-Box Releases

J-Box 路由器端（Linux x86_64 / Docker）公开发布仓：**仅存放发布产物、安装脚本与部署用的 compose 文件**。
源码仓库为私有仓 `jerryfang527/j-box`。使用请直接按下面命令操作。

## Linux 一键安装 / 升级（Debian / Ubuntu x86_64，root 运行）

```sh
curl -fsSL https://raw.githubusercontent.com/jerryfang527/j-box-releases/main/install.sh | sh
```

指定版本（例如 v2.2.12）：

```sh
curl -fsSL https://raw.githubusercontent.com/jerryfang527/j-box-releases/main/install.sh | JBOX_VERSION=v2.2.12 sh
```

指定面板端口：

```sh
curl -fsSL https://raw.githubusercontent.com/jerryfang527/j-box-releases/main/install.sh | sh -s -- --port 3080
```

- 重复执行即自动获取本仓最新 `v*` Release 并升级；也可在机器上运行 `jbox` 菜单选 5 升级。
- 默认安装到 `/opt/jbox`，面板端口 7777。
- 国内加速：在链接前加代理前缀，或 `GH_PROXY=https://ghfast.top/`。

## Docker 一键部署 / 升级

```sh
mkdir -p jbox && cd jbox
curl -fsSLO https://raw.githubusercontent.com/jerryfang527/j-box-releases/main/docker-compose.yml
docker compose up -d
```

升级到最新镜像：

```sh
docker compose pull && docker compose up -d
```

镜像：`ghcr.io/jerryfang527/j-box:latest`（或指定 `:vX.Y.Z` 标签），默认 `network_mode: host`，面板端口 7777。

## 发布产物

每个 `v*` Release 附件：

- `jbox-<tag>-linux-amd64.tar.gz` — Linux 发布包
- `SHA256SUMS.txt` — 校验值

校验示例：

```sh
curl -fsSLO https://github.com/jerryfang527/j-box-releases/releases/download/v2.2.12/jbox-v2.2.12-linux-amd64.tar.gz
curl -fsSLO https://github.com/jerryfang527/j-box-releases/releases/download/v2.2.12/SHA256SUMS.txt
sha256sum -c SHA256SUMS.txt
```
