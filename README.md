# 百度网盘插件（`community.baidupan` · Protocol 2 / ABI 2）

面向 [Iris](https://github.com/Alpenl/iris)（`v0.0.3+`）的**独立百度网盘 Wasm 沙箱插件**，完全基于公开的 `iris-plugin-sdk` 构建，零主体代码侵入。

## 核心特性

1. **三通道安全登录（`secrets`）**：
   - 支持**百度网盘 App 扫码登录**、**Cookie（`BDUSS` / `STOKEN`）导入**与**开放平台 OAuth `access_token` 登录**，凭据加密保存在系统凭据库（macOS Keychain / Windows 凭据管理器），并实时展示账号配额使用情况。
2. **全盘目录与四大聚合媒体库（`media_source`）**：
   - 侧栏内置：`全部文件`（目录树层级浏览、剧集自然排序与全盘递归搜索）、`全部视频`、`全部照片`（广色域远程预览与缩略图）、`全部音频`（无损音频直连播放）。
3. **原画直链与云端转码双模播放**：
   - 支持 **PCS Locate v4 / OpenAPI 原画多线路直链**（自动携带合规鉴权头与多 CDN 容灾回退）与**云端转码 HLS**（`1080P` / `720P` / `480P` m3u8 清单清洗重写）一键切换。
4. **同目录外挂字幕自动挂载（`media_enhance`）**：
   - 起播云盘视频时自动扫描同级目录匹配的 `.srt` / `.ass` / `.ssa` / `.vtt` 外挂字幕文件并挂载至播放器。

## 安装方式

1. 前往本仓库 **Releases** 页面下载最新版的 `community.baidupan.irisplugin`（附 `SHA256SUMS` 校验）。
2. 打开 **Iris → 设置 → 插件 → 安装插件包**，选择 `community.baidupan.irisplugin` 并确认权限审查即可启用。

## 本地开发与可重现打包

```bash
# 1. 运行完整离线单元测试
cargo test --locked

# 2. 编译 Wasm 并执行双次可重现校验打包
rustup target add wasm32-unknown-unknown
python3 -B package.py --locked --verify-reproducible --versioned-copy
```

构建产物输出至 `dist/community.baidupan.irisplugin` 与 `dist/SHA256SUMS`。

## 许可证

采用 `MIT OR Apache-2.0` 双重许可发布。
