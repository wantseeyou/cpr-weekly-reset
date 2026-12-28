# CPR · 全员周额度重置

[插件合集](https://github.com/Bodada798/cpr-plugins) · `community.weekly-reset` · v1.0.3 · [MIT](LICENSE)

[直接安装](#直接安装) · [源码构建](#从源码安装)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/preview-dark.png">
  <img src="docs/images/preview-light.png" width="100%" alt="全员周额度重置与二次确认">
</picture>

<sub>截图来自插件管理页，使用模拟数据，不代表真实运行记录。</sub>

统一所有客户端 Key 的周额度起点。有写权限，操作不可撤销。

> [!WARNING]
> **全量操作，不可撤销。** 包括停用和不限额的 Key，不支持只重置选中的用户。仅授权可信管理员使用；先在隔离环境试用，并在生产操作前备份。

1. 启用管理与维护回调。打开页面，刷新并核对 Key 总数，操作期间暂停编辑 Key 和额度规则。
2. 点击「全员重置」，再次核对影响范围，选择「确认重置周额度」。如果已有 Key 使用显式周窗口，本次批次不会启动。
3. 查看最近一次操作的成功、跳过数及起止时间（北京时间）。结果未确认时先刷新，不要重复提交。

按同一起点逐个设置 7 天周窗口，再恢复滚动模式。保留累计使用量、日用量、历史明细和额度上限。不会改变 Key 启用状态，也不会定期发起新重置。

批次并非原子事务。插件在宿主私有状态中暂存待处理的 Key ID 和版本，供中断后续做，页面只返回汇总。执行中请勿删除插件状态。若 Key 被删除、额度配置发生变化或处理超时，部分项目可能跳过。大批量操作受宿主回调预算和状态大小限制。

## 直接安装

本分支请使用[从源码安装](#从源码安装)生成的安装包。上游预编译包不包含本分支的修改。

适用基线：CPR v3.70.0 / RPC v9，Linux GNU。在 CPR 所在机器运行 `uname -m` 查看架构：Intel / AMD 64 位选 `x86_64`，ARM64 选 `aarch64`。

下载对应的 `.tar.gz` 和同名 `.sha256` 到同一空目录，执行 `sha256sum -c *.tar.gz.sha256`。核对通过后，直接将 **插件压缩包** 导入 CPR 插件管理，确认权限并启用。不要解压，也不要选 GitHub 自动生成的 Source code。

## 从源码安装

以下命令适用于与目标宿主同架构的 Linux 构建机。使用 Rust 1.99.1+、Git 和 [CPR v3.70.0 的 cpr-plugin CLI](https://github.com/zyycn/codex-proxy-rs/tree/v3.70.0/backend/apps/plugin-cli)。SDK 锁定到该版本，使用 RPC v9。管理页已在 `web/` 中，无需 Node.js。

```sh
git clone https://github.com/wantseeyou/cpr-weekly-reset.git
cd cpr-weekly-reset
cargo test --manifest-path backend/Cargo.toml --locked
cargo build --manifest-path backend/Cargo.toml --release --locked
cpr-plugin package --manifest plugin.json \
  --binary backend/target/release/weekly-reset \
  --target "$(rustc -vV | sed -n 's/^host: //p')" \
  --output-dir dist
```

将 `dist/` 中的包导入 CPR 插件管理，创建实例、核对权限后启用。从宿主内打开页面，不要直接打开 HTML。插件以可信进程运行，请仅安装审阅过的构建，并限制管理页访问。

## 维护者发布

同步更新清单、Cargo 包和锁文件中的版本。推送与版本一致的 `v主.次.补丁` 标签后，GitHub Actions 在两个原生 Linux 环境分别测试、构建和校验。两边都通过才会创建 Release。手动运行 **Linux packages** 只生成 Actions 构建产物，不发布。
