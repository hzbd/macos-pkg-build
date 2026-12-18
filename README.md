# macOS 二进制发行包

为 macOS 构建并分发开源软件的**独立二进制包（tar.gz）**，不依赖官方 `.pkg` 安装包。

仓库会持续收录更多 macOS 适配软件；目前收录：**Hugo**。

## 为什么不用官方 pkg

- 官方 `.pkg` 会向系统目录写入文件、要求管理员权限，卸载不彻底。
- 本仓库的包是纯二进制 + 许可证 + 说明文件，**解压即用**，可放在任意目录、用 `PATH` 引用，不改动系统。
- 所有包均由上游源码在 GitHub Actions 中编译，不打补丁，可核对来源与哈希。

## 当前收录

| 软件 | 版本 | 架构 | 构建源码 |
| --- | --- | --- | --- |
| Hugo | v0.172.3 | arm64、amd64 | [gohugoio/hugo](https://github.com/gohugoio/hugo) |

## 产物

每次发布为每个架构生成一个压缩包和一个校验文件，上传到该版本的 GitHub Release：

```
hugo_<version>_darwin-<arch>.tar.gz    # 二进制包
sha256sums_<arch>.txt                  # SHA-256 校验
```

例如 `hugo_0.172.3_darwin-arm64.tar.gz`。压缩包内容：

```
hugo          # 可执行文件
LICENSE       # 上游许可证
README.md     # 上游说明
```

校验方式：

```sh
shasum -a 256 -c sha256sums_arm64.txt
```

## 构建与发布流程

每个软件对应一个 workflow，位于 `.github/workflows/build-<software>-macos.yml`。以 Hugo 为例：

1. **触发**：在 Actions 页面手动运行（可填写版本号），或推送 `v*` 标签。
2. **编译**：两个 runner 并行构建，`macos-latest`（arm64）与 `macos-15-intel`（amd64），`fail-fast: false`。
3. **打包**：各自生成 tar.gz 与校验文件，上传为 workflow artifact。
4. **发布**：汇总所有 artifact，创建/更新以版本号为 tag 的 Release 并上传产物。

手动触发只产出 artifact 并发 Release；标签触发时会校验标签名与所填版本一致，防止发错版本。

## 后续如何新增软件

新增软件时沿用现有约定，保持仓库行为一致：

- **Workflow 命名**：`build-<software>-macos.yml`，每个软件一个文件。
- **版本参数**：`workflow_dispatch` 提供 `<software>_version` 字符串输入，并设默认值；顶层 `env` 用 `${{ inputs.<software>_version || '<默认版本>' }}` 兼容手动与标签触发。
- **架构矩阵**：复用 `macos-latest` / `macos-15-intel` 双架构并行结构。
- **打包格式**：`<software>_<version>_darwin-<arch>.tar.gz`，附带 `LICENSE` 与 `README.md`；校验文件按架构命名，避免多架构合并时互相覆盖。
- **发布**：独立的 `release` job，`needs: build`，汇总 artifact 后发布；显式指定 `tag_name`。

> 注意：当前 Release 的 tag 直接使用软件版本号（如 `v0.172.3`）。多软件共存时 tag 命名空间会共享，新增软件前需确定 tag 命名规则（例如加软件名前缀），避免不同软件的版本号互相冲突。

## 约束与注意事项

- **Runner 架构**：`macos-latest` 为 Apple Silicon（arm64）；Intel 仅剩 `macos-15-intel`，GitHub 已宣布该标签将在 2027 年 8 月后移除。
- **SHA-256 仓库**：本仓库使用 Git SHA-256 对象格式，`actions/checkout` 必须为 v6.0.3 及以上（当前用 v7），否则会报哈希算法不匹配。
- **Go 版本**：跟随上游 `go.mod` 要求（Hugo v0.172.3 需 Go 1.27+）。
- **Hugo 说明**：自 v0.170 起 Hugo 已取消 extended 构建，统一使用 `CGO_ENABLED=0`。

## 许可证

本仓库自身代码与配置见 [LICENSE](LICENSE)；各二进制包内附对应上游软件的许可证。
