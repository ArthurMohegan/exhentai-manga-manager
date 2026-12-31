# macOS x86_64 构建与修复说明

本仓库基于 [`sinkol/exhentai-manga-manager`](https://github.com/sinkol/exhentai-manga-manager) 的 `feature/macos-support` 分支（commit `7b4e75b`，在上游 1.6.16 基础上增加 macOS 适配与 PDF 导入），并补充了 Intel x64 构建说明和阅读器稳定性修复。上游项目为 [SchneeHertz/exhentai-manga-manager](https://github.com/SchneeHertz/exhentai-manga-manager)（MIT License）。

## 相对 sinkol 分支的改动

1. `secret_key.json` 为上游 `.gitignore` 中的 GitHub token 文件，仅用于检查更新时提高 API 限额；本地填了空字符串。
2. `src/components/Setting.vue`：token 为空时不发送 `Authorization` 头，避免空 Bearer 导致检查更新 401。
3. `index.js`：
   - 延迟解压阅读时，等每批缩略图全部生成完再删除临时解压目录，修复嵌套目录条目的缩略图偶发丢失（`thumbnail ... unable to open for read`）。
   - 增加 `viewerSession` 会话号：切换书籍或关闭阅读器后，旧的后台缩略图任务立即停止；新会话的 `clearFolder` 遇到 ENOTEMPTY 自动重试，避免上一本的异步任务污染新会话的缩略图和临时文件。

## 构建步骤（macOS x86_64）

环境：Node.js 18+（实测 Node 22.22.0）、npm、Xcode Command Line Tools。

```bash
git clone https://github.com/ArthurMohegan/exhentai-manga-manager.git
cd exhentai-manga-manager
printf '{\n  "gh_token": ""\n}\n' > secret_key.json
npm install --no-audit --no-fund
npx vite build
CSC_IDENTITY_AUTO_DISCOVERY=false npx electron-builder --mac --x64 --publish never
codesign --force --deep --sign - out/mac/exhentai-manga-manager.app
```

## 打包 zip 与 dmg

```bash
# zip
(cd out/mac && ditto -c -k --sequesterRsrc --keepParent exhentai-manga-manager.app ../exhentai-manga-manager-1.6.17-x64-mac.zip)

# dmg（带 Applications 快捷方式，支持拖拽安装）
mkdir -p /tmp/emm-dmg-stage && cp -R out/mac/exhentai-manga-manager.app /tmp/emm-dmg-stage/
ln -s /Applications /tmp/emm-dmg-stage/Applications
hdiutil create -volname "exhentai-manga-manager 1.6.17" -srcfolder /tmp/emm-dmg-stage -ov -format UDZO out/exhentai-manga-manager-1.6.17-x64.dmg
```

## 安装说明

- 构建产物为 Intel x64，未公证（ad-hoc 签名）。从浏览器下载后首次打开如被 Gatekeeper 拦截：
  `xattr -dr com.apple.quarantine /Applications/exhentai-manga-manager.app`，或右键应用 → 打开 → 仍要打开。
- 用户数据目录：`~/Library/Application Support/exhentai-manga-manager/`（`setting.json`、`database.sqlite`、`cover/`、`viewer/`）。
- Apple Silicon 机器需通过 Rosetta 2 运行 x64 版本，或自行使用 `--arm64` 打包。

## 已验证

- 扫描含文件夹、zip、rar/7z、PDF 的书库，生成封面与分页统计。
- 文件夹漫画（146 页，约 935MB）完整阅读：146/146 页与缩略图生成成功，无缺失文件。
- 压缩包漫画（113 页 zip）：113/113 页与缩略图生成成功，按需解压协议访问首页/中间页/末页均返回图片。
- 阅读一本后立即切换另一本的并发场景：旧任务正确终止，无缩略图缺失或目录清理冲突。
