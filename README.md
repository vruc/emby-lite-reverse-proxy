# emby-lite-reverse-proxy

`emby-proxy-lite` 的发布仓库：只存放 GitHub Release 与各平台安装包。

- 源码仓库为私有仓库 `vruc/emby-lite`，不在此处同步代码。
- 安装包由源码仓库的 GitHub Actions 在推送 `v*` 标签时自动构建并上传到这里。
- Docker 镜像发布在 `vruc/emby-proxy-lite`。

下载后请校验 `SHA256SUMS`：

```bash
shasum -a 256 -c SHA256SUMS
```
