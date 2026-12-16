# Nodestitch

Nodestitch 是一个 Windows 桌面时间线原型。按 `Enter` 记下计划，拖动节点调整先后，用绿、蓝、红三色做标记。计划和归档历史都保存在本机。

[从源码运行](#本地运行) · [使用方法](#使用方法) · [界面预览](#界面预览)

可在 Windows x64 上从源码运行或自行构建 NSIS 安装包。[Releases](https://github.com/wp-i/nodestitch/releases) 暂无公开安装包。

## 界面预览

| 主时间线 | 历史节点 |
| --- | --- |
| ![Nodestitch 主时间线](artifacts/readme-timeline.png) | ![Nodestitch 历史节点](artifacts/readme-history.png) |

## 使用方法

打开应用时，视图会滚动到时间线末尾。节点按你排定的顺序显示，调整顺序不会改变创建时间。

| 操作 | 方法 |
| --- | --- |
| 添加计划 | 在底部输入文字，按 `Enter` 或点加号添加。按 `Shift + Enter` 换行。 |
| 调整顺序 | 拖动节点右侧把手，或聚焦把手后按 `Alt + ↑/↓`。 |
| 编辑文字 | 双击文字，或聚焦把手后按 `Enter`。编辑时按 `Enter` 保存、`Esc` 取消、`Shift + Enter` 换行。 |
| 标记颜色 | 添加前可选颜色，默认为绿色。点击已有节点的圆点，可在绿、蓝、红之间切换。每种颜色的含义由你决定。 |
| 归档与查看 | 点击垃圾桶将节点移入只读历史。点击右上角的时钟查看历史，再点一次返回。 |

当天的节点显示时分，更早的节点显示月日和时分。**归档后只能查看，暂不支持恢复或彻底删除。**

## Windows 兼容性

| 环境 | 当前验证状态 |
| --- | --- |
| Windows 10 x64 | 已完成原生窗口、缩放、滚动、交互、持久化、安装包、桌面快捷方式和无控制台冷启动验证 |
| Windows 11 x64 | 尚未完成完整验收，不作正式兼容性声明 |
| Windows 11 ARM64 | 暂无原生安装包，也未完成验证 |

当前验证环境为 Windows 10 22H2（内部版本 19045），显示缩放为 200%。未签名的安装包可能触发 Windows 来源提示。

## 技术栈

- Tauri 2 / Rust：Windows 窗口行为、SQLite 边界与原生安装包
- React 19 / TypeScript / Vite：界面与交互
- SQLite / rusqlite：本地持久化的唯一数据源

窗口控制、领域状态和持久化分别维护边界。React 组件只消费已经提交的快照并发送操作命令，不作为第二份数据源。

## 本地运行

建议使用与 CI 一致的 Node.js 22（最新补丁版）。另需 npm、Rust 稳定版、Microsoft C++ 生成工具和 WebView2。已下载源码可直接在仓库根目录从 `npm ci` 开始。

```powershell
git clone https://github.com/wp-i/nodestitch.git
Set-Location nodestitch
npm ci
npm run tauri dev
```

请使用 `npm run tauri dev` 打开桌面窗口。单独运行 `npm run dev` 只会启动前端，浏览器无法调用本地数据库，加载时间线时会报错。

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

Nodestitch 不需要注册账号，也不会主动联网同步计划。Windows 下的数据库通常位于 `%APPDATA%\app.nodestitch.desktop\nodestitch.sqlite3`。WebView2 缺失时，Windows 安装流程可能需要联网获取运行环境。

## 参与贡献

欢迎提交缺陷、Windows 真实环境验证记录和聚焦于现有产品边界的改进。开始前请阅读 [贡献指南](CONTRIBUTING.md) 和 [安全政策](SECURITY.md)。涉及窗口、焦点、拖动、缩放或动画的修改，请附真实 Windows 截图或录屏。

所有修改都必须遵循 [项目规则](AGENTS.md) 与 [交付记录](PROJECT_HANDOFF.md) 中已经确认的产品边界。

## 许可证与第三方说明

源代码和仓库内原创视觉资产以 [MIT 许可证](LICENSE) 发布。直接依赖、参考实现与相应许可证见 [第三方说明](THIRD_PARTY_NOTICES.md)。
