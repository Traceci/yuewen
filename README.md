<h1 align="center">悦纹 YueWen</h1>

<p align="center">自托管的音乐库标签整理与去重工具，Docker 一键部署</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-0.1.0-orange">
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0-blue">
  <img alt="Docker" src="https://img.shields.io/badge/docker-traceci%2Fyuewen-2496ED?logo=docker&logoColor=white">
</p>

---

## 这是什么

悦纹是一个跑在 Docker 里的音乐库管理网页。它扫描你的曲库，补全标签、歌词和封面，修复乱码，并检测重复文件——所有操作都在浏览器里完成，不改动曲库以外的任何东西。

适合 NAS、家庭服务器，以及任何想把自己音乐库整理干净的场景。

## 主要功能

1. 曲库总览：曲目、专辑、歌手、容量与格式分布一眼看清。
2. 一键扫描曲库，支持全库与增量两种模式，大曲库也不卡界面。
3. 在线识别歌曲标签，接入网易云音乐、QQ 音乐、酷狗音乐补全歌词与封面。
4. 逐字歌词识别，可按内嵌、LRC 文件或两者共存保存。
5. 乱码文件名与标签一键修复，修复后可自动重命名。
6. 按歌手与专辑自动整理归档，目录结构和重名规则可自定义。
7. 重复文件检测与隔离，按勾选或按建议批量处理，文件可随时还原。
8. 去重与隔离区支持永久删除，勾选后二次确认并列出完整路径。
9. 操作日志实时中文显示，主题色与背景图可自定义。
10. 设置页提供数据源、识别、整理等行为的可配置开关。

## 快速开始

准备一个目录（例如 `/opt/yuewen`），在其中新建 `docker-compose.yml`：

```yaml
services:
  yuewen:
    image: traceci/yuewen:0.1.0
    container_name: yuewen
    ports:
      - "8686:8686"
    volumes:
      # 冒号前改成你自己的音乐库路径（容器需要有写权限）
      - /path/to/your/music:/music
      # 悦纹自身数据与配置，建议保留，升级不丢库
      - ./data:/data
      - ./config:/config
    environment:
      - TZ=Asia/Shanghai
      # 可选：声纹识别 Key（免费申请 https://acoustid.org/api-key）
      # - ACOUSTID_API_KEY=你的key
    restart: unless-stopped
```

然后启动：

```bash
cd /opt/yuewen
docker compose up -d
```

浏览器打开 `http://你的NAS地址:8686` 即可开始扫描曲库。

## 升级

有新版本时改 compose 里的镜像标签，再重新拉起：

```bash
docker compose pull
docker compose up -d
```

`data` 和 `config` 目录会原样保留，曲库和识别记录不会丢。

## 版本说明

各版本增加了什么、修复了什么，见 [Releases](https://github.com/Traceci/yuewen/releases)。

## 源码

按项目约定，源码不放在本仓库，仅归档在资料库。本仓库提供项目说明、部署方式与版本记录。

## 许可

[GPL-3.0](LICENSE)
