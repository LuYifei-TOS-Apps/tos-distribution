# Distribution for TOS

Distribution stores OCI container images on your NAS. Install the package for your NAS architecture on TOS 7 with Docker Engine. The Registry v2 HTTP API listens on `127.0.0.1:19171` on the NAS.

Run these commands from the NAS with Docker access. Replace `your-local-image:tag` with an image already on that NAS.

```sh
curl --fail http://127.0.0.1:19171/v2/
docker tag your-local-image:tag 127.0.0.1:19171/examples/local:demo
docker push 127.0.0.1:19171/examples/local:demo
docker pull 127.0.0.1:19171/examples/local:demo
```

The default listener is intended for clients on the NAS. Configure authenticated TLS access before serving network clients. The Registry process runs as UID/GID `65534:65534`. An initialization container sets ownership on the app data volume before the service starts.

Images and tags live in the Docker volume mounted at `/var/lib/registry`. Back up that volume and review the TOS data-removal choices before uninstalling or reinstalling. Image deletion and remote caching are disabled by default.

## TOS 使用说明

Distribution 用于在 NAS 上存储 OCI 容器镜像。在装有 Docker Engine 的 TOS 7 上安装对应架构的包。Registry v2 HTTP API 监听 NAS 的 `127.0.0.1:19171`。在 NAS 上运行上方命令，将 `your-local-image:tag` 替换成 NAS 上已有的镜像，即可测试镜像推送和拉取。

默认端口用于 NAS 本机客户端。对网络客户端提供服务前，请配置带身份验证的 TLS 访问。首次启动时，初始化容器会设置应用数据卷的所有者，常驻 Registry 进程使用 UID/GID `65534:65534`。

镜像和标签保存在挂载到 `/var/lib/registry` 的 Docker 卷。卸载或重装前请备份该卷并核对 TOS 的数据清理选项。镜像删除和远程缓存默认关闭。

[Upstream / 上游项目](https://github.com/distribution/distribution) · [Deployment / 部署文档](https://distribution.github.io/distribution/about/deploying/) · [Apache-2.0](https://github.com/distribution/distribution/blob/v3.1.2/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
