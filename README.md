# Nodestitch

一款 Windows 本地时间线工具。打开就能看到最近的计划，在底部输入文字、按回车添加，再用颜色和拖动顺序整理。节点与只读历史保存在本机 SQLite。

[从源码运行](#本地运行) · [使用方法](#使用方法) · [界面预览](#界面预览)

GitHub Releases 暂无公开安装包。可在 Windows x64 从源码启动或构建 NSIS 安装包。

## 界面预览

| 主时间线 | 历史节点 |
| --- | --- |
| ![Nodestitch 主时间线](artifacts/readme-timeline.png) | ![Nodestitch 历史节点](artifacts/readme-history.png) |

## 使用方法

1. 打开时间线时会定位到最新节点。在底部输入计划后，按 `Enter` 或点加号添加，按 `Shift + Enter` 换行。
2. 双击节点文字进入原位编辑，按 `Enter` 保存，按 `Esc` 取消，按 `Shift + Enter` 换行。
3. 拖动节点右侧把手调整顺序；聚焦把手后也可使用 `Alt + ↑/↓` 排序。
4. 点击节点圆点可依次切换三种颜色，颜色含义完全由使用者决定。
5. 点击垃圾桶按钮把节点移入只读历史；点击右上角时钟按钮查看历史，再次点击返回时间线。
6. 创建时间只用于展示：当天节点显示时分，较早节点显示月日与时分。

## Windows 兼容性

| 环境 | 当前验证状态 |
| --- | --- |
| Windows 10 x64 | 已完成原生窗口、缩放、滚动、交互、持久化、安装包、桌面快捷方式和无控制台冷启动验证 |
| Windows 11 x64 | 尚未完成完整验收，不作正式兼容性声明 |
| Windows 11 ARM64 | 暂无原生安装包，也未完成验证 |

当前验证环境为 Windows 10 22H2（内部版本 19045），显示缩放为 200%。安装包尚未购买代码签名证书，Windows 可能显示来源提示；正式发布后请只从本仓库发布页下载安装包。

## 技术栈

- Tauri 2 / Rust：Windows 窗口行为、SQLite 边界与原生安装包
- React 19 / TypeScript / Vite：界面与交互
- SQLite / rusqlite：本地持久化的唯一数据源

窗口控制、领域状态和持久化分别维护边界。React 组件只消费已经提交的快照并发送操作命令，不作为第二份数据源。

## 本地运行

需要 Node.js、npm、Rust 稳定版、Microsoft C++ 生成工具和 WebView2。

```powershell
npm ci
npm run tauri dev
```

常用检查：

```powershell
npm test
npm run build
cargo test --manifest-path src-tauri/Cargo.toml
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
```

构建 Windows NSIS 安装包：

```powershell
npm run tauri build
```

安装包生成在 `src-tauri/target/release/bundle/nsis/`。默认窗口尺寸为 `520 × 760` 个逻辑像素，最小可缩放到 `320 × 500`。

生产环境的状态所有者是 `TimelineController`。Rust 边界会校验时间线文档，并通过事务把一个带版本的数据快照原子写入 SQLite；写入失败时，不会发布与磁盘不一致的内存状态。

## 隐私

Nodestitch 不需要注册账号，也不会主动联网同步计划。应用数据保存在 Tauri 为 `app.nodestitch.desktop` 分配的本地应用数据目录中。WebView2 缺失时，Windows 安装流程可能需要联网获取运行环境。

## 参与贡献

欢迎提交缺陷、Windows 真实环境验证记录和聚焦于现有产品边界的改进。开始前请阅读 [贡献指南](CONTRIBUTING.md) 和 [安全政策](SECURITY.md)。涉及窗口、焦点、拖动、缩放或动画的修改，请附真实 Windows 截图或录屏。

所有修改都必须遵循 [项目规则](AGENTS.md) 与 [交付记录](PROJECT_HANDOFF.md) 中已经确认的产品边界。

## 许可证与第三方说明

源代码和仓库内原创视觉资产以 [MIT 许可证](LICENSE) 发布。直接依赖、参考实现与相应许可证见 [第三方说明](THIRD_PARTY_NOTICES.md)。
