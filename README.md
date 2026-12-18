# GitHub Pages 固定内容播放器（带轻量门禁 + 素材后缀隐藏）

纯静态网页播放器：素材放进仓库、带访问参数打开网址即可播放，不需要后端、登录或数据库。

## 目录结构

```
github-pages-player/
├── index.html      # 播放器页面（门禁口令、清单都写在这个文件里）
├── assets/        # 你要展示的素材（后缀改成 .pri）
└── README.md       # 本说明
```

## 一、添加内容

1. 把真实素材后缀改成 `.pri`，放进 `assets/`：
   - `song.mp3` → `assets/song.pri`
   - `clip.mp4` → `assets/clip.pri`
   - `photo.jpg` → `assets/photo.pri`
2. 打开 `index.html`，在 `CONFIG.list` 里登记：

```js
list: [
  { type: "audio", title: "我的歌", file: "assets/song.pri", mime: "audio/mpeg", cover: "assets/cover.pri" },
  { type: "video", title: "片段",   file: "assets/clip.pri",  mime: "video/mp4" },
  { type: "image", title: "照片",  file: "assets/photo.pri", mime: "image/jpeg" },
]
```

- `type`：`audio` / `video` / `image`。
- `file`：改过后缀的素材路径，**相对路径**。
- `mime`：可选，不给时按 `type` 取默认值。
- `cover`：可选封面（同样可用 `.pri`）。

### MIME 对照表

| 类型 | 文件实际格式 | mime 填写 |
| --- | --- | --- |
| audio | mp3 | `audio/mpeg`（默认） |
| audio | wav | `audio/wav` |
| audio | ogg | `audio/ogg` |
| audio | m4a | `audio/mp4` |
| video | mp4 | `video/mp4`（默认） |
| video | webm | `video/webm` |
| image | jpg/jpeg | `image/jpeg`（默认） |
| image | png | `image/png` |
| image | gif | `image/gif` |
| image | webp | `image/webp` |

> 原理：浏览器是按文件内容解码的，后缀本身不影响播放。页面用 `fetch` 把 `.pri` 读成二进制 Blob，再手动指定上面的 MIME 类型交给播放器，从而绕过 GitHub 对未知后缀返回的 `application/octet-stream`。

## 二、设置门禁口令

访问网址必须带上参数：`https://<用户名>.github.io/<仓库名>/?key=口令`，参数缺失或错误时页面只显示锁页，不加载任何素材、不显示清单。

- `index.html` 里存的是口令散列 `accessHash`，不是明文。
- **换成自己的口令**：在浏览器页面按 F12 打开控制台（Console），执行：

```js
hashStr("你的口令")
```

把输出的十六进制串填到 `CONFIG.accessHash`。
- 内置示例口令是 `demo2026`（散列 `2a5b9454`），**上线前务必改掉**。
- 锁页上也有一个输入框，输入后会自动拼成带 `?key=` 的网址跳转，方便分享。

## 三、发布到 GitHub Pages

### 方式 A：网页上传（不用装 Git）

1. 新建仓库，**必须选 Public（公开）**（私有仓库开 Pages 需要 GitHub Pro）。
2. 上传 `index.html` 和 `assets/` 到仓库根目录并提交。
3. 仓库 → `Settings` → 左侧 `Pages` → `Source` 选 `Deploy from a branch` → 分支 `main`、目录 `/ (root)` → `Save`。
4. 等 1～2 分钟，网址形如 `https://<用户名>.github.io/<仓库名>/`，带上 `?key=口令` 分享即可。

### 方式 B：本地 Git 推送

```bash
cd github-pages-player
git init
git add .
git commit -m "init player"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

然后到 `Settings → Pages` 选 `main / root` 开启。

## 四、重要：安全边界（务必先读）

这是**纯前端静态方案，门禁和隐藏都不是真正的加密**，只防随手打开，不能防有心人：

- 页面 JS 是公开的：查看源码 / F12 就能读到清单条目、路径，散列也能被反推或直接在源码里绕过。
- 素材只要在 Public 仓库里，知道完整 URL 就能直接下载；改 `.pri` 后缀只是让人猜不到后缀，挡不住抓包或遍历。
- Blob 方式在播放时仍会把文件下载到浏览器内存，抓包可见。

如果素材需要真正保密，正确做法是：后端鉴权接口 + 私有对象存储，或用支持访问权限的图床/视频平台。本方案适合"轻度防随手翻看"的场景。

### 可选：再隐藏一层清单

想让源码里也看不到明文标题和文件名，可以把整个 `list` 数组 `JSON.stringify` 后做 Base64，门禁通过后 `JSON.parse(atob(...))` 还原。需要的话可以在此模板上再扩展。

## 五、注意事项

- **本地测试**：直接双击 `index.html`（`file://`）打开时，`fetch` 本地文件会被浏览器 CORS 拦截。请部署到 Pages 后测试，或在本目录起一个本地静态服务（如 `python3 -m http.server 8000`）再访问 `http://localhost:8000/?key=口令`。
- **大文件**：Blob 方式会把整个文件读进内存，视频不宜过大；单文件 GitHub 上限 100 MB，建议控制在 50 MB 内，仓库总量建议不超过 1 GB。大视频建议用 LFS 或外链到视频平台 / 对象存储。
- **路径大小写**：GitHub 对大小写敏感，`Assets/A.pri` 和 `assets/a.pri` 是两个路径，务必一致。
- **文件名**：尽量用英文、数字、下划线；少用空格和中文。
- **更新不生效**：改完记得 Commit，Pages 重新部署有 1～2 分钟延迟，强刷（Ctrl/Cmd+Shift+R）即可。
- **404 / 加载失败**：检查 `file` 路径、后缀、`mime` 是否与真实格式匹配；视频优先用 mp4（H.264 + AAC）。
