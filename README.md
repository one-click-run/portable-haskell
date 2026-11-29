# portable-haskell

在当前目录生成完整、便携的 Windows Haskell 开发环境。

所谓便携，是指 GHC、GHCi、Cabal、Haskell Language Server、Stack 及其配置和缓存都位于一个可移动目录中。它不会永久修改系统 `PATH`，可以复制、改名或直接删除。

发布包承诺的工具、标准库、语言服务器和示例在下载完成后均可离线使用。启动器不检查更新，也不会自动下载任何内容。

目前仅支持 Windows x86-64。

## 这个压缩包从哪里来

发布包不是人工整理后上传的黑盒。它由本仓库的
[`scripts/build-toolchain.ps1`](scripts/build-toolchain.ps1) 在干净的 Windows
GitHub Actions 运行器中生成：记录 GHCup 的 SHA-256，按明确版本取得
GHC、Cabal、HLS 和 Stack，组装便携目录，运行离线编译测试，最后生成 ZIP、
校验文件、来源清单和 SBOM。

现行发布包所用的精确版本、GHCup 哈希、构建提交和复现命令都列在
[`REPRODUCING.md`](REPRODUCING.md)。完整自动构建过程可直接查看
[`Publish toolchain` 工作流](.github/workflows/release-toolchain.yml)，没有未公开的
本地打包步骤。

## 使用

在希望创建环境的目录中打开 PowerShell，执行：

```powershell
irm "https://raw.githubusercontent.com/one-click-run/portable-haskell/main/init.ps1" | iex
```

安装完成后，双击生成的 `OCR-portable-haskell-<版本>.cmd`。
如果已经安装 VS Code，还可以双击相邻的 `OCR-portable-haskell-<版本>-VSCode.cmd`：
它会用便携工具链打开包内 Hello World 工程，并让 Haskell 扩展通过自包含包装器
启动包内原生 HLS 入口，不需要修改系统环境变量。这个入口的可复现 C 源码位于
`native/Launch-Haskell-LSP.c`。发布包同时内置固定版本的 `haskell.haskell` 与其
`haskell.language-haskell` 依赖；入口会校验 VSIX 后离线安装到包内独立扩展目录，
不会访问 Marketplace，也不会读写用户的全局扩展目录。专用设置只写入包内隔离的
VS Code 用户数据目录（`data\vscode-user-data\User\settings.json`），直接打开示例工程目录，不会修改 VS Code
用户设置或示例目录的 `.vscode/settings.json`。自定义 VS Code 位置可通过
`ONE_CLICK_RUN_VSCODE` 指向 `code.cmd` 或 `Code.exe`。

VS Code 入口会在窗口中显示隔离配置的位置。首次启动时，它会在
`data\vscode-user-data\User\settings.json` 创建默认设置；以后的启动不会覆盖用户在该
配置中所做的主题、字体、快捷键等修改。若要恢复到首次启动状态，请先关闭由此入口
打开的 VS Code 窗口，再删除整个 `data\vscode-user-data` 目录并重新运行入口。

完全离线的目标机器可以先从 Release 复制 ZIP 和相邻的 `.sha256` 文件，再运行：

```powershell
.\init.ps1 -Archive .\portable-haskell-ghc-9.10.3-windows-x86_64.zip
```

也可以无交互指定 Release 资产和安装名称：

```powershell
$env:ONE_CLICK_RUN_PORTABLE_HASKELL_SELECTED_ASSET = "portable-haskell-ghc-9.12.4-windows-x86_64.zip"
$env:ONE_CLICK_RUN_PORTABLE_HASKELL_INSTALL_NAME = "work"
irm "https://raw.githubusercontent.com/one-click-run/portable-haskell/main/init.ps1" | iex
```

## 特性

- 单脚本安装，普通用户不需要预装 GHCup、GHC 或 Cabal。
- 工具链 ZIP 和 SHA-256 校验文件托管在本组织的 GitHub Release。
- 安装器在解压前强制校验 SHA-256。
- 所有配置、包缓存和 Stack 数据均保存在便携目录的 `data` 中。
- 启动器根据自身位置动态寻找工具链，不写死绝对路径。
- 工具链由 GitHub Actions 从 GHCup 校验过的上游二进制构建，过程可审计、可复现。
- 每个发布包内含精确版本来源清单 `SOURCE-MANIFEST.json`、SPDX SBOM 和离线能力说明。

## 环境内容

- GHC / GHCi
- cabal-install
- Haskell Language Server
- Stack
- GHC 附带的 MinGW 工具链
- `examples/hello/Main.hs` 示例

为控制下载体积，发布包只保留与包内 GHC 精确匹配的 HLS 服务器，不携带其他 GHC 版本的 HLS 二进制文件。

进入环境后可以运行：

```console
ghc --version
ghci
ghc examples\hello\Main.hs -o hello.exe
```

`cabal update`、安装发布包之外的依赖，以及 Stack 获取未缓存 snapshot，属于用户明确发起的联网操作；它们不在离线承诺范围内，也绝不会由启动器自动执行。完整边界见 [OFFLINE-GUARANTEE.md](OFFLINE-GUARANTEE.md)。

## 维护者发布工具链

1. 打开仓库的 **Actions** 页面。
2. 选择 **Publish toolchain**。
3. 输入版本，或保留 `recommended`。
4. 运行工作流。

工作流使用明确版本通过 GHCup 隔离安装各工具，生成来源清单和 SBOM，执行本地归档离线安装与编译测试，再生成 ZIP 与 SHA-256 并上传到固定的 `toolchain` Release。上传后还会从公开 Release 重新运行一行安装器。构建原理见 [BUILDING.md](BUILDING.md)，现行版本的精确来源与复现命令见 [REPRODUCING.md](REPRODUCING.md)。

## 安全与来源

在线模式下，安装器只从 `one-click-run/portable-haskell` Release 下载工具链，并要求相邻的 SHA-256 文件存在且匹配；离线模式接受本地 ZIP 和校验文件。工具链构建来源和第三方许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。本项目承诺“可审计、可重建”，暂不宣称不同机器生成的 ZIP 能逐字节一致。

## 许可证

本仓库中的安装、启动和构建脚本采用 MIT 许可证。打包的第三方工具继续使用各自的上游许可证。
