# ADaM Analysis — webR（浏览器里跑 R 的 Quarto 文档）

把 [`ryjohnson09/adam_analysis`](https://github.com/ryjohnson09/adam_analysis)（ADaM
临床分析 Quarto 文档）复刻成 **纯本地 / 离线、中国网络可访问** 的 webR 文档。
R 直接在浏览器里跑（Emscripten 编译的 R 4.6.0 wasm），不需要装 R、不需要
quarto-live 官方那个已经 403 的 CDN。

## 为什么这么搭

| 官方方案的问题 | 本项目的对策 |
|---|---|
| `quarto-live` 硬编码从 `webr.r-wasm.org/v0.6.0/` 拉引擎 —— 该 CDN 在中国返回 **403（已死）** | 补丁 `live-runtime.js`：把 `m0`（引擎基址）从那个死 CDN 改成 **`./`（本地项目根）**，并在 `web/`… 见下。引擎（`R.wasm`+`webr-worker.js`+`vfs/`）整个放在**渲染 HTML 的同一目录**，随文档一起分发。 |
| `repo.r-wasm.org` 的完整 GET（无 range）在中国 403 | **R 侧** `webr::install()` 走的是 webR worker 内部的 XHR（`downloadFileContent`），它发的是 range 请求，在中国**能通**（实测 haven/dplyr/ggplot2/scales 全部装成）。所以 R 包仍从 `repo.r-wasm.org` 在线拉，**不必**预打包进镜像。 |
| npm 版 webR（`@r-universe/webr` 2026.10.16）的 `installPackages` 默认走 r-universe，依赖闭包在 tidyverse/r-lib 里缺 `S7`/`farver`/`viridisLite` | 用 **官方 webr 0.6.0**（和 `live-runtime.js` 内联的 client 同版本，协议天然一致），R 侧 install 直接指 `repo.r-wasm.org`，闭包齐全。 |
| webR worker 把 VFS 相对 **页面所在目录** 解析，不认 `baseUrl` | 引擎**必须**放在渲染 HTML 的**同级目录**（项目根）。放 `web/` 子目录会 404 卡死 —— 这是本项目踩出的唯一真正的坑。 |

> 一句话：引擎本地化（绕死 CDN）+ R 包仍从 `repo.r-wasm.org` 在线装（range 请求在中国通）+ 引擎放在 HTML 同级目录。

## 目录结构

```
adam_webr/
├─ adam_analysis.qmd        # 源文档（{webr} 块在浏览器里跑；{r} 块只展示不执行）
├─ adam_analysis.html       # quarto render 生成的成品（下面生成）
├─ adsl.xpt                 # 数据（SAS transport），运行时被 fetch 进浏览器 FS
├─ images/                  # 文档配图
├─ _extensions/live/        # quarto-live 扩展（已补丁：m0 → ./）
│   └─ resources/live-runtime.js   # ★ 唯一改动的扩展文件
├─ R.js  R.wasm  libRblas.so  libRlapack.so   # webR 0.6.0 引擎（本地，无 CDN）
├─ webr-worker.js  webr.js                    # webR worker / client
└─ vfs/                                   # R 基础库的 lazy-FS 镜像（47 个 .data.gz + .js.metadata）
```

## 压缩 / 分发（wasm-delivery 审计过）

| 资源 | 仓库大小 | Pages 实际传输 | 说明 |
|---|---|---|---|
| `R.wasm` | 18.06 MB | **12.35 MB**（CDN gzip） | 原始未压缩；GitHub Pages 边缘自动 gzip（`Content-Encoding: gzip` + `Vary: Accept-Encoding`，已实测） |
| `libRlapack.so` / `libRblas.so` | 1.77 / 0.20 MB | ~0.7 / 0.06 MB | 同上 |
| `vfs/` | **26.7 MB** | 按 block 惰性拉取 | 47 个 `.data.gz` **本身已是 gzip**（webR lazy-FS 格式），worker 只拉打开过的 block，实际传输远小于 26.7 |
| 其余 js/js.metadata/图 | ~0.5 MB | gzip | — |

- **GitHub Pages 不需要 `.gz`/`.br` sidecar**（那是 nginx/Cloudflare 手动协商才用）：Pages CDN 对 `Accept-Encoding: gzip, br` 自动压缩，已用 `wasm-delivery audit` 对 `https://alitrack.github.io/adam-webr/R.wasm` 实测：identity 18062845 → gzip **12347948** 字节，`Vary: Accept-Encoding` 正确。
- `wasm-delivery pack`（http 模式）对本 `R.wasm` 的产出：gzip(level6) 12.34MB / brotli(q9) **11.97MB** / 原件 18.06MB + SHA256 manifest；`verify` 逐字节复现通过。若部署到 nginx/CF 类主机，用 `pack` 产 sidecar + 配置 `Content-Encoding` 协商即可（br 比 gzip 再省 ~3%）。
- **真正的大头是 `vfs/`（26.7MB）**：它是 webR 引擎自带的 R 基础库镜像（help/doc/grDevices 等）。其中 help/doc 块只有 R 里调 `help()`/浏览文档时才惰性拉取；跑分析只拉被 touch 的 block。若要进一步瘦身（比如 <10MB 的静态宿主），可以按 wasm-delivery 的 `--static` 分片模式把 R.wasm 切成带 loader 的 part（`wasm-delivery pack --static --max-bytes N`）——但 Pages 无此限制，当前无需。

## 构建

```bash
# Windows：Quarto 1.8+（本目录已验证 Quarto 1.8.26 / R 4.5.2 可构建）
quarto render adam_analysis.qmd
# 产出 adam_analysis.html
```
构建机只需 Quarto + R（knitr/rmarkdown 装过即可）；**R 代码本身不在构建时执行**
（`{webr}` 块是 passthrough，`{r}` 块是 `eval: false` 只展示代码），所以构建机
不需要 haven/dplyr/ggplot2 等运行包。

## 运行（关键：HTTP，不能 file://）

webR worker 要 `fetch` 引擎 + `adsl.xpt` + 在线拉 R 包，所以**必须经 HTTP 服务**，
不能直接双击打开 `file://`：

```bash
# 任意静态服务器，指向本目录
python -m http.server 8900
# 然后浏览器打开
http://127.0.0.1:8900/adam_analysis.html
```

页面加载顺序（实测）：
1. 启动本地 webR 引擎 —— **约 0.7s**（无 CDN）
2. 从 `repo.r-wasm.org` 装 haven/dplyr/ggplot2/scales —— **约 15–30s**（range 请求，中国可达）
3. 两个 `{webr}` 块：`haven::read_xpt` + `dplyr::glimpse`（**真执行**）；
   Shiny `boxplot` 代码块（**只展示**，`eval:false`，因为 shiny 不在 r-wasm 仓库）

## 复刻 vs 原仓库

| 原 `adam_analysis` | 本项目 |
|---|---|
| 需要在本机装 R + haven/dplyr/ggplot2/shiny + Quarto | 浏览器里跑，零安装 |
| `adsl.xpt` 本地读取 | 运行时 `fetch('adsl.xpt')` 写进 webR 的虚拟文件系统再 `read_xpt` |
| Shiny `boxplot` 交互块（需要 shiny 运行时） | 改为**展示型**代码块（shiny 不在 r-wasm 仓库，无法在浏览器里起 Shiny）；R 计算/画图逻辑完整保留 |
| `glimpse` 块 | `{webr}` 块，浏览器里真实执行并渲染 |

> 说明：Shiny 交互块无法在纯 webR 里复刻（Shiny 需要服务端，webR 是纯浏览器
> wasm）。这里忠实保留了**代码**供读者阅读，但执行的是非交互的 ggplot2 输出。
> 如果确实要 Shiny 交互，得另起一个服务端（那就不是 webR 了）。

## 已验证（真实浏览器）

- 引擎 0.7s 启动，R 4.6.0
- `haven::read_xpt` → `nrow:254 ncol:48`（CDISC 样例数据，与原仓库一致）
- `dplyr::glimpse` 输出 STUDYID/USUBJID/SUBJID/SITEID/ARM/TRT01P/TRT01A…（与原文档一致）
- ggplot2 `TRT01A` boxplot 渲染成功

## 进一步

- 想加更多包：改 `adam_analysis.qmd` 的 `webr: packages:` 列表即可，页面加载时自动装。
- 想完全离线（连 R 包也不走网络）：需要把 r-wasm 的 `.tgz` 预下载、改成本地 CRAN 式
  镜像 + `options(webr_pkg_repos)` 指本地 —— 但 r-wasm 的包是**源码** tarball，Emscripten
  里 `untar`→`system()` 被禁，装不上；只有 r-universe 的 VFS 镜像 `.tgz` 可直接挂载。
  本项目的选择（在线装自 `repo.r-wasm.org`）是**已验证可用**的折中。
