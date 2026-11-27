# Distribution for TOS

Distribution stores OCI container images on your NAS. Install the package for your NAS architecture on TOS 7 with Docker Engine. The Registry v2 HTTP API listens on `127.0.0.1:19171` on the NAS.

Run these commands from the NAS with Docker access. Replace `your-local-image:tag` with an image already on that NAS.

```sh
curl --fail http://127.0.0.1:19171/v2/
docker tag your-local-image:tag 127.0.0.1:19171/examples/local:demo
docker push 127.0.0.1:19171/examples/local:demo
docker pull 127.0.0.1:19171/examples/local:demo
```

The default listener is intended for clients on the NAS. Configure authenticated TLS access before serving network clients. The Registry runs and initializes its data as UID/GID `65534:65534`.

Images and tags live in the TOS application data directory, mounted at `/var/lib/registry` in the container. Back up that directory and review the TOS data-removal choices before uninstalling or reinstalling.

## TOS 使用说明

Distribution 用于在 NAS 上存储 OCI 容器镜像。在装有 Docker Engine 的 TOS 7 上安装对应架构的包。Registry v2 HTTP API 监听 NAS 的 `127.0.0.1:19171`。在 NAS 上运行上方命令，将 `your-local-image:tag` 替换成 NAS 上已有的镜像，即可测试镜像推送和拉取。

默认端口用于 NAS 本机客户端。对网络客户端提供服务前，请配置带身份验证的 TLS 访问。Registry 使用 UID/GID `65534:65534` 初始化数据并提供服务。

镜像和标签保存在 TOS 应用数据目录，挂载到容器内的 `/var/lib/registry`。卸载或重装前请备份该目录并核对 TOS 的数据清理选项。

[Upstream / 上游项目](https://github.com/distribution/distribution) · [Deployment / 部署文档](https://distribution.github.io/distribution/about/deploying/) · [Apache-2.0](https://github.com/distribution/distribution/blob/v3.1.2/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
