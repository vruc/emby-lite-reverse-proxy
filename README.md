# emby-lite-reverse-proxy

Cuvee / Emby / Jellyfin 的轻量反向代理，本仓库是**发布仓库**：存放各平台安装包与使用说明。

- 源码仓库为私有仓库 `vruc/emby-lite`，代码不在此同步。
- Docker 镜像发布在 [`vruc/emby-proxy-lite`](https://hub.docker.com/r/vruc/emby-proxy-lite)。
- 安装包由源码仓库的 GitHub Actions 在推送 `v*` 标签时自动构建并上传到本仓库的 Release。
- 图文介绍与快速开始：**https://vruc.github.io/emby-lite-reverse-proxy/**

> ⚠️ 管理端口 `8923` 只应在可信局域网可达。**不要把它映射到公网**，首次设置密码前尤其重要。

---

## 一、Docker 快速开始

### 1.1 docker compose（推荐）

新建目录，写入 `compose.yaml`：

```yaml
services:
  emby-proxy-lite:
    image: vruc/emby-proxy-lite:latest
    container_name: emby-proxy-lite
    restart: unless-stopped
    environment:
      TZ: Asia/Shanghai
    ports:
      - "8922:8922"   # 播放器连接端口
      - "8923:8923"   # 管理面：确认只在可信局域网开放
    volumes:
      - emby_proxy_lite_data:/data

volumes:
  emby_proxy_lite_data:
```

启动：

```bash
docker compose up -d
docker compose logs -f
```

### 1.2 docker run

```bash
docker run -d \
  --name emby-proxy-lite \
  --restart unless-stopped \
  -e TZ=Asia/Shanghai \
  -p 8922:8922 \
  -p 8923:8923 \
  -v emby_proxy_lite_data:/data \
  vruc/emby-proxy-lite:latest
```

查看日志：

```bash
docker logs -f emby-proxy-lite
```

### 1.3 首次设置管理密码

1. 在**本机或同一局域网**的浏览器打开 `http://<主机IP>:8923/`
2. 输入管理密码（至少 6 个字符）并确认
3. 保存后跳转到登录页，用刚设置的密码登录

首次设置只接受来自**回环、私有网段或链路本地地址**的请求，公网来源会被拒绝。设置成功后立即要求登录，该入口不会再次开放。

---

## 二、端口说明

| 端口 | 用途 | 说明 |
|---|---|---|
| `8922` | 数据面 | 播放器连接这里，路径为 `http://<主机IP>:8922/<站点名>/` |
| `8923` | 管理面 | 站点增删改、出站线路、流量统计、日志 |

数据面根路径 `/` 返回 404 属正常现象——必须带上站点名，例如 `http://192.168.1.10:8922/emby/`。

如果只想让管理面在本机可见，把端口映射改成：

```yaml
ports:
  - "8922:8922"
  - "127.0.0.1:8923:8923"
```

远程管理请走 SSH 隧道或 VPN，不要直接暴露端口：

```bash
ssh -L 8923:127.0.0.1:8923 user@<主机IP>
# 然后本地打开 http://127.0.0.1:8923/
```

---

## 三、数据持久化

容器内所有可变数据都在 **`/data`**，必须挂载，否则容器重建后配置和统计会丢失：

| 路径 | 内容 |
|---|---|
| `/data/config.json` | 主配置（站点、出站线路、管理密码摘要） |
| `/data/data/imgcache/` | 图片磁盘缓存 |
| `/data/data/traffic/` | 流量统计（按天一个 JSON） |
| `/data/logs/` | `app.log` / `access.log` |

### 具名卷（推荐）

`-v emby_proxy_lite_data:/data`，Docker 会自动以镜像内用户的身份初始化目录，无需处理权限。

### 绑定宿主机目录

```yaml
volumes:
  - ./data:/data
```

容器以非 root 用户运行，**UID 100 / GID 101**（用户 `emby`）。

- **Docker Desktop / OrbStack（macOS、Windows）**：文件属主会自动映射，通常无需处理。
- **Linux 宿主机**：目录必须可被 UID 100 写入，否则容器会因无法创建 `config.json` 而反复重启。

```bash
mkdir -p ./data
sudo chown -R 100:101 ./data
```

---

## 四、配置

首次启动时 `/data/config.json` 不存在，程序会自动生成一份最小配置，包含：

- `listen: ":8922"` — 数据面端口
- `admin_listen: "0.0.0.0:8923"` — 管理面，允许局域网访问
- 一个名为 `emby` 的站点，回源到 `http://127.0.0.1:8096`
- 七条内置测速靶子

### 修改回源地址

生成后需要把回源地址改成你的 Emby 服务器。两种方式：

**方式一：管理面**（推荐）登录 `http://<主机IP>:8923/`，在站点卡片里点「编辑」，保存后自动热重载。

**方式二：直接编辑配置文件**

```bash
docker exec -it emby-proxy-lite vi /data/config.json
docker restart emby-proxy-lite
```

> 容器内没有安装 `vi` 时，可在宿主机编辑（绑定目录）或用 `docker cp` 取出改完再放回。

一个典型的站点配置：

```json
"upstreams": [
  {
    "name": "emby",
    "backend": "http://192.168.1.20:8096",
    "port": 8931
  }
]
```

- `name` 决定访问路径：`http://<主机IP>:8922/emby/`
- `port` 可选，给不接受「带路径服务器地址」的 App 开一个根路径入口
- 配置文件支持 `//` 与 `/* */` 注释

---

## 五、镜像标签与架构

| 标签 | 含义 |
|---|---|
| `latest` | 最新稳定版 |
| `0.8.2` | 固定版本，生产环境建议用它 |
| `0.8` | 该次版本的最新补丁 |

镜像同时提供 `linux/amd64` 与 `linux/arm64`，Docker 会按宿主架构自动选择：

```bash
# 指定架构（例如在 amd64 上准备 arm64 镜像）
docker pull --platform linux/arm64 vruc/emby-proxy-lite:0.8.2

# 查看镜像包含哪些架构
docker buildx imagetools inspect vruc/emby-proxy-lite:0.8.2
```

生产环境请固定版本，避免 `latest` 变动带来意外升级：

```yaml
image: vruc/emby-proxy-lite:0.8.2
```

---

## 六、升级

```bash
docker compose pull
docker compose up -d
```

配置与数据都在 `/data` 卷中，升级不会丢失。升级前建议备份：

```bash
docker run --rm -v emby_proxy_lite_data:/data -v "$PWD":/backup \
  alpine tar czf /backup/emby-lite-backup-$(date +%F).tar.gz -C /data .
```

---

## 七、平台安装包

不使用 Docker 时，可在 [Releases](https://github.com/vruc/emby-lite-reverse-proxy/releases) 下载对应平台的压缩包，安卓取 APK（Android 7.0+）：

| 平台 | 文件 |
|---|---|
| macOS | `emby-proxy-lite_<版本>_darwin_amd64.tar.gz` / `_arm64` |
| Linux | `emby-proxy-lite_<版本>_linux_amd64.tar.gz` / `_arm64`，另有 `.run` 自解压安装包 |
| Windows | `emby-proxy-lite_<版本>_windows_amd64.zip` / `_arm64` |
| Android | `emby-proxy-lite_<版本>_android_universal.apk`（4 ABI 通用）；或 `_android_arm64.apk`（arm64-v8a）、`_android_armeabi-v7a.apk`、`_android_x86_64.apk`、`_android_x86.apk` |

下载后校验完整性：

```bash
shasum -a 256 -c SHA256SUMS
```

Linux 自解压包可直接安装：

```bash
chmod +x emby-proxy-lite_<版本>_linux_amd64.run
sudo ./emby-proxy-lite_<版本>_linux_amd64.run
```

安装脚本会创建系统用户、安装到 `/opt/emby-proxy-lite` 并启用 systemd 服务。

---

## 八、常见问题

**管理面打不开 / 403**

首次设置只允许回环与私有网段。如果前面加了反向代理，容器看到的来源会变成代理的地址，可能被判定为非私有网段。请直接访问容器端口，或在可信网络内完成首次设置。

**数据面 404**

访问路径必须带站点名，例如 `http://<主机IP>:8922/emby/`。

**容器启动即退出**

查看日志定位：

```bash
docker logs emby-proxy-lite
```

常见原因是端口被占用或 `/data` 不可写。

**忘记管理密码**

在宿主机生成新的密码摘要，写进配置后重启：

```bash
docker run --rm -it --entrypoint /usr/local/bin/emby-proxy-lite \
  vruc/emby-proxy-lite:latest -hash-password
```

把输出的 `pbkdf2-sha256$...` 填到 `/data/config.json` 的 `admin_password_hash`，然后 `docker restart emby-proxy-lite`。
