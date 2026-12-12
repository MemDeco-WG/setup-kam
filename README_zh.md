# Setup kam（中文）

<!-- readmeter:views -->
![README](https://github.com/LIghtJUNction/gh-readmeter/releases/download/portfolio-readmeters/repo-1111842200.gif)![README views (estimated)](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLIghtJUNction%2Fgh-readmeter%2Freleases%2Fassets%2F872143631&query=%24.download_count&label=README%20%E6%9F%A5%E7%9C%8B%E6%AC%A1%E6%95%B0%EF%BC%88%E4%BC%B0%E7%AE%97%EF%BC%89&style=flat-square&labelColor=24292f&color=087f70)
<!-- /readmeter:views -->

[![Release](https://img.shields.io/github/v/tag/MemDeco-WG/setup-kam?label=release)](https://github.com/MemDeco-WG/setup-kam/releases) [![License](https://img.shields.io/github/license/MemDeco-WG/setup-kam.svg)](LICENSE)

在 GitHub Actions 中安装 kam（Rust 工具），并支持 Rust stable、版本感知缓存、可选 Commitizen 安装、私钥导入与模板导入。

用法（最简）：

基本示例：
```yaml
name: CI with kam
on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
      - uses: MemDeco-WG/setup-kam@2a0e9193a7e84dc7da78e99af586f8a4bb823bcb
      - run: kam --version
```

带模板导入示例：
```yaml
- uses: MemDeco-WG/setup-kam@2a0e9193a7e84dc7da78e99af586f8a4bb823bcb
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}   # 可选
    enable-cache: 'true'                        # 可选（默认 true）
    cache-targets: 'cargo,kam'                  # 可选（默认 all）
    cache-version: 'v2'                         # 可选：缓存命名空间
    template-url: https://example.com/template.zip
    kam-version: '0.3.1'                        # 可选：固定 kam 版本
    install-commitizen: 'true'                  # 可选（默认 'true'）
    require-commitizen: 'false'                 # 可选（默认 'false'）
```

输入项（简要）：
- `github-token`：可选，默认 `${{ github.token }}`。
- `enable-cache`：可选，默认 `'true'`，设置为 `'false'` 可禁用缓存。
- `cache-targets`：可选，逗号分隔的缓存目标，或 `'all'` / `'none'`。支持 `cargo`、`pip`、`npm`、`yarn`、`pnpm`、`bun`、`kam`。会先标准化再精确匹配，因此 `pnpm` 不会误触发 `npm`。
- `cache-version`：可选，缓存命名空间版本，默认 `'v2'`。需要主动废弃旧缓存时修改它。
- `kam-version`：可选。用于固定要安装的 kam 版本（例如 `kam-version: '0.1.2'`）。设置后将跳过网络查询并使用该版本用于安装与缓存键。
- `template-url`：可选。请确保 URL 包含文件名和扩展名（例如 `.zip` / `.tgz` , `.tar.gz`），或传入已解压目录路径。
- `install-commitizen`：可选，默认 `'true'`。是否尝试通过 `uv` 安装 `python-commitizen`（Commitizen）。
- `require-commitizen`：可选，默认 `'false'`。设置为 `'true'` 时，如果安装后无法校验 commitizen，action 将失败。

输出：
- `latest-version`：解析到的 kam 版本（来自 crates.io/GitHub，或 `kam-version` 固定值）。
- `installed-version`：action 结束时 PATH 上的 kam 版本（如果存在）。
- `should-install`：如果 action 决定需要安装 kam 则为 `'true'`。

说明：
- 建议在 `uses:` 中固定经过检查的提交，以保持工作流行为可复现。
- Action 会通过 `dtolnay/rust-toolchain` 安装 Rust stable，并直接执行 `cargo install` 安装 `kam`，不再依赖已过时的 `actions-rs/cargo`。
- `kam-version` 可固定安装版本；留空时会优先从 crates.io 解析最新版本，失败后回退查询 GitHub Releases。
- `template-url` 下载文件时必须保留扩展名，否则 `kam tmpl import` 可能无法正确识别并拒绝导入。
- 本 Action 会尝试安装 `python-commitizen`（Commitizen）并校验其可用性（优先使用 `python -m commitizen`，无法时退回使用 PATH 中的 `cz`）。默认情况下这是一个非致命的警告；若要在校验失败时让 action 直接失败，请设置 `require-commitizen: 'true'`。
- 在运行前，Action 会对若干外部工具做预检（例如 `curl`，以及当 `template-url` 指向压缩包时需要的归档工具），如缺失则会失败并给出可复现的提示信息。
- 为避免在后续步骤失败导致需要重新编译的情况，Action 会在成功安装 `kam` 后尽快将编译产物保存到 GitHub Actions 缓存（当启用缓存时）。保存步骤会先确认 `kam` 二进制可用，并在 `always()` 风格的守护下执行（因此即使后续步骤失败也会尝试保存），从而减少下次运行时重新编译的概率。请保持 `enable-cache: 'true'` 并确保用于缓存键的文件（例如 `Cargo.lock`）存在，以便缓存能可靠地被恢复。

许可证：MIT
