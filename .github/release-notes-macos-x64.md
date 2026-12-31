macOS x86_64（Intel）构建，基于 [sinkol/exhentai-manga-manager](https://github.com/sinkol/exhentai-manga-manager) 的 macOS 适配分支（`feature/macos-support`），由 GitHub Actions 从本仓库源码构建。上游项目：[SchneeHertz/exhentai-manga-manager](https://github.com/SchneeHertz/exhentai-manga-manager)（MIT License）。

## 包含内容

- macOS 适配：PDF 漫画导入、压缩包按需解压（不一次性解压整包）、随包通用版 `7zz`（支持 zip / rar / 7z）
- Intel x64 构建（Electron 26.6.10，ad-hoc 签名）
- 修复：延迟解压阅读时，等每批缩略图全部生成完再清理临时解压目录，避免嵌套目录条目的缩略图偶发丢失
- 修复：切换书籍或关闭阅读器后，旧的后台缩略图任务立即停止；缓存目录清理遇 `ENOTEMPTY` 自动重试，避免不同阅读会话互相干扰
- 检查更新在未配置 GitHub token 时不再发送空 `Authorization` 头

## 下载

| 文件 | 说明 |
| --- | --- |
| `exhentai-manga-manager-*-x64.dmg` | 推荐，拖入「应用程序」安装 |
| `exhentai-manga-manager-*-x64-mac.zip` | 免安装压缩包 |

## 安装

1. 下载并打开 DMG，把 `exhentai-manga-manager.app` 拖入「应用程序」
2. 本构建未做 Apple 公证，首次打开前在终端执行：
   ```bash
   xattr -dr com.apple.quarantine /Applications/exhentai-manga-manager.app
   ```
   或在「应用程序」里右键应用 → 打开 → 仍要打开
3. 启动后在设置中选择漫画库目录并扫描

适用于 Intel Mac；Apple Silicon 需通过 Rosetta 2 运行。如需原生 arm64 版，可按 [BUILD-MACOS-x64.md](https://github.com/ArthurMohegan/exhentai-manga-manager/blob/master/BUILD-MACOS-x64.md) 将 `--x64` 换成 `--arm64` 自行打包。

## 已验证

- 文件夹漫画 146 页（约 935MB）：146/146 图片与缩略图，无缺失文件
- zip 漫画 113 页（约 171MB）：113/113 图片与缩略图，按需解压访问首页/中间页/末页均正常
- 阅读中立即切换书籍：无缩略图缺失或目录清理冲突
- 书库扫描：文件夹 + zip 混合共 36 本，全部生成封面，0 失败

构建与改动说明见 [BUILD-MACOS-x64.md](https://github.com/ArthurMohegan/exhentai-manga-manager/blob/master/BUILD-MACOS-x64.md)。

> 本仓库为上游项目的个人 fork，代码采用 MIT License；请遵守所在地法律法规及上游项目的使用条款。
