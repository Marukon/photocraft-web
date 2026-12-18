# PhotoCraft Web 交接文档

## 1. 仓库来源与基线
- **上游项目**：`storytold/photocraft`（基线版本 `v0.24.6`，来源包 `photocraft-web-0.24.6.zip`）
- **目标仓库**：`https://github.com/Marukon/photocraft-web`（分支：`main`）
- **站点性质**：纯静态 WebAssembly 应用（Rust + egui + wgpu），无后端服务依赖。

## 2. 相对上游发布包的全部改动

### 2.1 分片结构确认（上游已预拆分）
- `photocraft-web-0.24.6.zip` 上游自身已对主应用 Wasm 做过 gzip 压缩并按 20 MiB 拆分为：
  - `app/photocraft-web-546203b0e836c332.part-aa`（`20,971,520` 字节）
  - `app/photocraft-web-546203b0e836c332.part-ab`（`13,874,604` 字节）
- 引导模块 `photocraft-web-boot-a84ceaca6ab37a7e_bg.wasm` 仅 `116,526` 字节，由 `index.html` 加载引导器后按 `app/parts.txt` 拉取并拼接 `app/` 下的分片。
- 全仓库所有文件均小于 25 MB，无需额外切分或启用 Git LFS。

### 2.2 修复 404 资源路径问题
1. **`inline0.js` 导入路径修正**：
   - 上游打包将 `photocraft-web.js` 置于 `app/` 子目录，但其第 1–3 行仍使用 `./snippets/eframe-d31a8450ea12dfc1/inline0.js`，导致浏览器请求 `/app/snippets/...` 时返回 404（实际文件位于 `/snippets/eframe-d31a8450ea12dfc1/inline0.js`）。
   - 已将 `app/photocraft-web.js` 第 1–3 行导入路径修改为 `../snippets/eframe-d31a8450ea12dfc1/inline0.js`，复用 `index.html` 的 `<link rel="modulepreload">` 预加载缓存。
   - 第 3349–3350 行传递给 Wasm 的 import 对象键名 `"./snippets/eframe-d31a8450ea12dfc1/inline0.js"` 保持原样不变，确保与编译好的 Wasm 导入表匹配。
2. **消除 `/favicon.ico` 404**：
   - 在 `index.html` `<head>` 添加 `<link rel="icon" href="data:," />`。

### 2.3 EdgeOne Pages 配置与分片缓存规则
- 根目录新增 `edgeone.json`，在通用静态站点响应头与缓存策略基础上，结合 `_headers` 规则补充了 `photocraft-web` 专用缓存条目：
  - `/*.part-*` 与 `/app/*.part-*`（覆盖 `part-aa`、`part-ab`、`part-bb` 等所有带内容哈希的分片）：
    - `Cache-Control: public, max-age=31536000, immutable`
    - `caches` 中 `cacheTtl: 31536000`
  - `/app/photocraft-web.js` 与 `/app/parts.txt`（跨版本沿用固定文件名）：
    - `Cache-Control: no-cache, no-store, must-revalidate`
    - `caches` 中 `cacheTtl: 0`（置于 `/*.js` 长缓存规则之后，避免后续发版时命中旧版清单或旧版加载脚本）

## 3. 关键文件清单
| 文件 | 说明 |
|---|---|
| `index.html` | 页面入口与引导器初始化，含 `data:,` icon 声明 |
| `photocraft-web-boot-a84ceaca6ab37a7e.*` | 启动引导器 JS 与 Wasm（约 114 KB） |
| `app/photocraft-web.js` | 主应用 wasm-bindgen 胶水脚本（第 1–3 行已修正 `../snippets/...`） |
| `app/parts.txt` | 当前版本分片列表 |
| `app/photocraft-web-546203b0e836c332.part-aa` / `.part-ab` | 主应用 gzip 压缩 Wasm 分片 |
| `snippets/eframe-d31a8450ea12dfc1/inline0.js` | eframe 运行时辅助模块 |
| `edgeone.json` | EdgeOne Pages 响应头与分片缓存配置 |
| `HOSTING.md` / `_headers` / `.htaccess` | 上游托管说明与参考配置（原样保留） |

## 4. 已知情况与升级维护注意事项
1. **社区 / Discord 链接未隐藏**：经核对上游 `storytold/photocraft` `v0.24.6` 源码（`apps/photocraft-web/src/main.rs`、`apps/photocraft-web/src/web.rs`、`crates/ui-egui/src/canvas/start_screen.rs`、`crates/ui-egui/src/dialogs/credits.rs`），`photocraft` 无 `?embedded` 开关；其开始页左侧栏底部的 `网站` / `Discord` / `GitHub`、`帮助` 菜单项与 `关于` 弹窗链接均编译在 `app/photocraft-web-546203b0e836c332.part-*` 内。若后续需要移除这些链接，需拉取 `storytold/photocraft` 源码修改对应 UI 后使用 `trunk build --release` 重新构建。
2. **可选 `/fonts/manifest.txt` 404**：本仓库未包含可选的 `fonts/` 字体目录，页面加载时浏览器会请求一次 `/fonts/manifest.txt` 并得到 404；按 `HOSTING.md` 说明，`fonts/` 为按需字体扩展目录，缺失不影响应用启动与核心功能。
3. **升级新版本**：若后续覆盖更新上游新版 `app/photocraft-web.js`，请检查第 1–3 行的 `snippets/...` 相对路径是否仍需维持为 `../snippets/...`；并同步核对 `index.html` 中引导器脚本与 `inline0.js` 的哈希文件名和 `integrity` 属性。

## 5. 验证记录
- **配置文件校验**：`edgeone.json` 已通过 PowerShell `ConvertFrom-Json` 语法校验。
- **单文件体积**：仓内所有追踪文件均小于 25 MB（最大为 `20,971,520` 字节）。
- **本地浏览器实测**：通过本地 HTTP 服务访问，核心脚本、`inline0.js`、`app/parts.txt` 与两个 `.part-*` 分片均返回 HTTP 200，无 `favicon.ico` 请求与控制台报错，Dark 主题工作台界面正常渲染（仅可选的 `/fonts/manifest.txt` 返回 404）。
