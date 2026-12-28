# TeX Live 编译镜像部署

下文的部署目录指 [Ayakaleaf-toolkit](https://github.com/adm-cube-infra/Ayakaleaf-toolkit/blob/master/Deploy.md) 所在目录。

这是可选编译环境。先按 [Toolkit 指南](https://github.com/adm-cube-infra/Ayakaleaf-toolkit/blob/master/Deploy.md) 启动站点，登录认证不依赖此镜像。下列命令只在编译用 Docker 守护进程所在主机执行。拉取或构建任选一种。

## 1. 准备镜像

直接拉取并设置本地标签。

```bash
docker pull ghcr.io/ayaka-notes/texlive-full:2026.1
docker tag ghcr.io/ayaka-notes/texlive-full:2026.1 local/texlive-full:2026.1
```

从源码构建时，需要足够的磁盘空间、Docker BuildKit 及访问 Dockerfile 所列 GHCR 基础层和镜像源的网络。Git 仓库不含完整的 TeX Live 包归档。

```bash
git clone --recurse-submodules https://github.com/adm-cube-infra/Ayakaleaf-texlive-full.git
cd Ayakaleaf-texlive-full
git submodule update --init --recursive
export REGISTRY_AND_USER=local
docker build -t local/texlive-full:2026.1 -f texlive/2026/Dockerfile texlive/2026
```

## 2. 离线试编译与接入

```bash
docker run --rm --network none --entrypoint sh local/texlive-full:2026.1 -ec '
  cd /tmp
  printf "%s\n" "\documentclass{article}\begin{document}Cube\end{document}" >check.tex
  pdflatex -halt-on-error check.tex
  test -s check.pdf'
```

回到 Toolkit 目录。启用前确认该主机允许编译服务使用 Docker socket，此权限能控制宿主机容器。修改 `config/overleaf.rc` 的 `SIBLING_CONTAINERS_ENABLED=true` 和 `DOCKER_SOCKET_PATH=/var/run/docker.sock`。在 `config/variables.env` 配置 `ALL_TEX_LIVE_DOCKER_IMAGES` 和 `TEX_LIVE_DOCKER_IMAGE`。默认版本必须在列表内。Toolkit 如自动拉取镜像，请使用能从仓库拉取的完整标签，并确保与本地测试的镜像摘要相同。

```ini
ALL_TEX_LIVE_DOCKER_IMAGES=ghcr.io/ayaka-notes/texlive-full:2026.1
TEX_LIVE_DOCKER_IMAGE=ghcr.io/ayaka-notes/texlive-full:2026.1
```

执行 `bin/up -d`，新建最小项目并检查编译日志中的版本。新增年份时先单独验证镜像，再用逗号分隔加入列表。回滚时恢复原默认版本和列表，保留老项目使用的镜像。
