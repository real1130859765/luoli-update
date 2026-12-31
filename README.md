# 萝莉酱 · 更新仓库

这个仓库只放两样东西：

- `release/update.json` —— 版本清单，App 里「检查更新」读的就是它
- `release/p-x.y.z.js` —— 每次更新要发的主逻辑包

App 端的流程：读清单 → 比对版本 → 下载 js → 校验 → 存下 → 重载生效。
不用重装 APK，存档不动。

## 发布一版时改什么

1. 把新的 `p-版本号.js` 放到 `release/`
2. 改 `release/update.json`：
   - `ver` 写新版本号
   - `notes` 写这一版改了什么（每条一行，会显示在 App 里）
   - `pkg.js` 指向新文件
   - `pkg.sha256` 填文件的 sha256
   - `pkg.size` 填字节数
3. 提交，等 Pages 把新文件发出去（通常一两分钟）

## 通道

- raw: `https://raw.githubusercontent.com/real1130859765/luoli-update/main/`
- Pages: `https://real1130859765.github.io/luoli-update/`
- 镜像: `https://fastly.jsdelivr.net/gh/real1130859765/luoli-update@main/`
