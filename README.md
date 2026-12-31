# ADaM Analysis — webR (R in the browser, Quarto)

A pure-local / offline, **China-network-reachable** webR remake of
[`ryjohnson09/adam_analysis`](https://github.com/ryjohnson09/adam_analysis)
(a clinical ADaM-analysis Quarto document). R runs directly in the browser
(Emscripten-compiled R 4.6.0 wasm) — no local R install and no reliance on the
`quarto-live` official CDN, which returns **403** in mainland China.

> 把 `ryjohnson09/adam_analysis`（ADaM 临床分析 Quarto 文档）复刻为
> **纯本地 / 离线、中国网络可访问** 的 webR 文档。R 直接在浏览器里跑
> （Emscripten 编译的 R 4.6.0 wasm），无需本机装 R，也不依赖
> `quarto-live` 官方那个在中国返回 **403** 的 CDN。

---

## Why this particular setup / 为什么这么搭

| Problem with the stock setup / 官方方案的问题 | What this project does / 本项目的对策 |
|---|---|
| `quarto-live` hard-codes its engine from `webr.r-wasm.org/v0.6.0/` — that CDN returns **403 in China (dead)** / 硬编码从该 CDN 拉引擎，在中国 403（已死） | Patches `live-runtime.js`: re-points `m0` (the engine base URL) from the dead CDN to **`./` (the project root)** and bundles the engine (`R.wasm` + `webr-worker.js` + `vfs/`) in the **same directory as the rendered HTML**, shipped with the doc. / 补丁 `live-runtime.js`：把 `m0`（引擎基址）从死 CDN 改到 **`./`（本地项目根）**，引擎整份放在渲染 HTML 的同级目录，随文档分发。 |
| A full (no-range) GET to `repo.r-wasm.org` returns **403 in China** / 完整 GET（无 range）在中国 403 | `webr::install()` on the **R side** uses the webR worker's internal XHR (`downloadFileContent`), which issues **range requests** that **do work in China** (verified: haven / dplyr / ggplot2 / scales all install). So R packages still come online from `repo.r-wasm.org` — no need to pre-package them. / R 侧 `webr::install()` 走 worker 内部 XHR，发的是 range 请求，在中国**能通**（实测 4 包全装成）。R 包仍在线拉，**不必**预打包。 |
| The npm webR (`@r-universe/webr` 2026.10.16) `installPackages` defaults to r-universe, whose dependency closure is missing `S7` / `farver` / `viridisLite` | Uses **official webr 0.6.0** (same version as the client inlined in `live-runtime.js`, so the protocol matches by construction); R-side install points straight at `repo.r-wasm.org`, whose closure is complete. / 用**官方 webr 0.6.0**（与 `live-runtime.js` 内联 client 同版本，协议天然一致），R 侧 install 直接指 `repo.r-wasm.org`，闭包齐全。 |
| The webR worker resolves its VFS relative to the **page's own directory**, ignoring `baseUrl` / worker 把 VFS 相对**页面所在目录**解析，不认 `baseUrl` | The engine **must** live in the **same directory** as the rendered HTML (project root). Putting it in a `web/` subdir 404s and hangs `init()` — the one real gotcha this project hit. / 引擎**必须**放渲染 HTML 的同级目录（项目根）。放 `web/` 子目录会 404 卡死——本项目踩出的唯一真正的坑。 |

> One-liner / 一句话: localize the engine (avoid the dead CDN) + still install
> R packages online from `repo.r-wasm.org` (range requests work in China) + keep
> the engine in the HTML's own directory.
> 引擎本地化（绕死 CDN）+ R 包仍从 `repo.r-wasm.org` 在线装（range 在中国通）+ 引擎放 HTML 同级目录。

---

## Directory layout / 目录结构

```
adam_webr/
├─ adam_analysis.qmd        # source doc ({webr} blocks run in-browser; {r} blocks display-only)
├─ adam_analysis.html       # built output (quarto render)
├─ adsl.xpt                 # data (SAS transport), fetched into the browser FS at runtime
├─ images/                  # doc figures
├─ _extensions/live/        # quarto-live extension (patched: m0 -> ./)
│   └─ resources/live-runtime.js   # ★ the only modified extension file
├─ R.js  R.wasm  libRblas.so  libRlapack.so   # webr 0.6.0 engine (local, no CDN)
├─ webr-worker.js  webr.js                    # webR worker / client
└─ vfs/                                   # R base-library lazy-FS image (47 .data.gz + .js.metadata)

# 中文
├─ adam_analysis.qmd        # 源文档（{webr} 块在浏览器里跑；{r} 块只展示不执行）
├─ adam_analysis.html       # quarto render 生成的成品
├─ adsl.xpt                 # 数据（SAS transport），运行时被 fetch 进浏览器 FS
├─ images/                  # 文档配图
├─ _extensions/live/        # quarto-live 扩展（已补丁：m0 -> ./）
│   └─ resources/live-runtime.js   # ★ 唯一改动的扩展文件
├─ R.js  R.wasm  libRblas.so  libRlapack.so   # webR 0.6.0 引擎（本地，无 CDN）
├─ webr-worker.js  webr.js                    # webR worker / client
└─ vfs/                                   # R 基础库的 lazy-FS 镜像（47 个 .data.gz + .js.metadata）
```

---

## Compression / distribution (audited with `wasm-delivery`) / 压缩 / 分发（wasm-delivery 审计过）

| Asset | Size in repo | Actual transfer on Pages | Note |
|---|---|---|---|
| `R.wasm` | 18.06 MB | **12.35 MB** (CDN gzip) | raw, uncompressed; the GitHub Pages edge auto-gzips (`Content-Encoding: gzip` + `Vary: Accept-Encoding`, measured) |
| `libRlapack.so` / `libRblas.so` | 1.77 / 0.20 MB | ~0.7 / 0.06 MB | same |
| `vfs/` | **26.7 MB** | lazy, per-block | the 47 `.data.gz` files are **already gzip** (webR's lazy-FS format); the worker only fetches the blocks it opens, so real transfer ≪ 26.7 |
| other js / `.js.metadata` / images | ~0.5 MB | gzip | — |

- **GitHub Pages needs no `.gz`/`.br` sidecar files** (those are for manual `Content-Encoding`
  negotiation on nginx / Cloudflare). The Pages CDN auto-compresses for
  `Accept-Encoding: gzip, br`; confirmed with `wasm-delivery audit` against
  `https://alitrack.github.io/adam-webr/R.wasm`: identity **18,062,845** bytes →
  gzip **12,347,948** bytes, with the correct `Vary: Accept-Encoding`.
- `wasm-delivery pack` (http mode) on this `R.wasm` emits: gzip(level 6) 12.34 MB /
  brotli(q 9) **11.97 MB** / original 18.06 MB + a SHA-256 manifest; `verify`
  reproduces it byte-for-byte. For an nginx/CF-style host, `pack` the sidecars and
  configure `Content-Encoding` negotiation (brotli saves ~3% over gzip).
- **The real weight is `vfs/` (26.7 MB)** — the R base-library image that ships with
  the webR engine (help / doc / grDevices / …). The help/doc blocks are only fetched
  lazily when R calls `help()` or browses docs; running the analysis only pulls the
  blocks it touches. If you later need to shrink it further (e.g. a <10 MB static
  host), use `wasm-delivery pack --static --max-bytes N` to slice `R.wasm` into a
  loader + parts. Pages has no such limit, so it isn't needed here.

> 中文：GitHub Pages **不需要** `.gz`/`.br` sidecar（那是 nginx/CF 手动协商才用）：
> Pages CDN 对 `Accept-Encoding: gzip, br` 自动压缩——已用 `wasm-delivery audit`
> 对 `https://alitrack.github.io/adam-webr/R.wasm` 实测：identity 18062845 →
> gzip **12347948** 字节，`Vary: Accept-Encoding` 正确。`wasm-delivery pack`
> （http 模式）对本 `R.wasm` 的产出：gzip 12.34MB / brotli **11.97MB** / 原件
> 18.06MB + SHA256 manifest；`verify` 逐字节复现通过。**真正的大头是 `vfs/`
> （26.7MB）**：webR 引擎自带的 R 基础库镜像；`.data.gz` 本身已 gzip、按 block
> 惰性拉取，跑分析只拉被 touch 的，Pages 无体积限制当前无需 `--static` 分片。

---

## Build / 构建

```bash
# Windows: Quarto 1.8+ (this tree verified with Quarto 1.8.26 / R 4.5.2)
# Windows: Quarto 1.8+（本目录已验证 Quarto 1.8.26 / R 4.5.2 可构建）
quarto render adam_analysis.qmd
# -> produces adam_analysis.html
# -> 产出 adam_analysis.html
```
The build machine only needs Quarto + R (knitr / rmarkdown installed). The R code
itself is **not executed at build time** (`{webr}` blocks are passthrough and
`{r}` blocks are `eval: false`, display-only), so the build machine does **not**
need haven / dplyr / ggplot2 or any other runtime package.

> 构建机只需 Quarto + R（knitr/rmarkdown 装过即可）；**R 代码本身不在构建时执行**
> （`{webr}` 块是 passthrough，`{r}` 块是 `eval: false` 只展示代码），所以构建机
> 不需要 haven/dplyr/ggplot2 等运行包。

---

## Run (key: serve over HTTP, not `file://`) / 运行（关键：必须经 HTTP）

The webR worker `fetch`es the engine, `adsl.xpt`, and the online R packages, so it
**must** be served over HTTP — you can't just double-click `file://`:

```bash
# any static server pointed at this directory
# 任意静态服务器，指向本目录
python -m http.server 8900
# then in a browser:
# 然后浏览器打开
http://127.0.0.1:8900/adam_analysis.html
```

Load order (measured):
1. boot the local webR engine — **~0.7 s** (no CDN)
2. install haven / dplyr / ggplot2 / scales from `repo.r-wasm.org` — **~15–30 s**
   (range requests, reachable from China)
3. the two `{webr}` blocks: `haven::read_xpt` + `dplyr::glimpse` (**really
   executed**); the Shiny `boxplot` block (**display-only**, `eval: false`,
   because shiny is not in the r-wasm repo)

> 页面加载顺序（实测）：① 启动本地 webR 引擎 **约 0.7s**（无 CDN）；
> ② 从 `repo.r-wasm.org` 装 haven/dplyr/ggplot2/scales **约 15–30s**
> （range 请求，中国可达）；③ 两个 `{webr}` 块真执行；Shiny `boxplot`
> 代码块只展示（shiny 不在 r-wasm 仓库）。

---

## This remake vs the original repo / 复刻 vs 原仓库

| Original `adam_analysis` | This project |
|---|---|
| Requires local R + haven/dplyr/ggplot2/shiny + Quarto | Runs in the browser, zero install |
| Reads `adsl.xpt` locally | `fetch('adsl.xpt')` at runtime, writes it into webR's virtual FS, then `read_xpt` |
| Shiny `boxplot` interactive block (needs a shiny runtime) | Display-only code block (shiny isn't in the r-wasm repo, can't boot Shiny in a pure-browser wasm); the R compute / plot logic is fully preserved |
| `glimpse` block | A `{webr}` block, really executed and rendered in the browser |

> 说明：Shiny 交互块无法在纯 webR 里复刻（Shiny 需要服务端，webR 是纯浏览器
> wasm）。这里忠实保留了**代码**供读者阅读，但执行的是非交互的 ggplot2 输出。
> 如果确实要 Shiny 交互，得另起一个服务端（那就不是 webR 了）。

---

## Verified (real browser) / 已验证（真实浏览器）

- Engine boots in 0.7 s; R 4.6.0
- `haven::read_xpt` → `nrow:254 ncol:48` (CDISC sample data, matches the original)
- `dplyr::glimpse` prints STUDYID / USUBJID / SUBJID / SITEID / ARM / TRT01P /
  TRT01A / … (matches the original doc)
- ggplot2 `TRT01A` boxplot renders successfully

> 中文：引擎 0.7s 启动，R 4.6.0；`haven::read_xpt` → 254×48；`glimpse` 输出
> 与原文档一致；ggplot2 `TRT01A` boxplot 渲染成功。

---

## Going further / 进一步

- To add more packages: edit the `webr: packages:` list in `adam_analysis.qmd`
  — they install automatically when the page loads.
- To go fully offline (even R packages off the network): you'd need to pre-download
  the r-wasm `.tgz` files into a local CRAN-style mirror and point
  `options(webr_pkg_repos)` at it — but r-wasm's packages are **source** tarballs
  and Emscripten's `untar` → `system()` is banned, so they can't be installed;
  only r-universe's VFS-image `.tgz` files can be mounted directly. This project's
  choice (install online from `repo.r-wasm.org`) is the verified-working compromise.

> 中文：想加更多包：改 `adam_analysis.qmd` 的 `webr: packages:` 列表，页面加载时
> 自动装。想完全离线（连 R 包也不走网）：需把 r-wasm 的 `.tgz` 预下载成本地
> CRAN 式镜像 + `options(webr_pkg_repos)` 指本地——但 r-wasm 的包是**源码**
> tarball，Emscripten 里 `untar`→`system()` 被禁装不上；只有 r-universe 的
> VFS 镜像 `.tgz` 可直接挂载。本项目选择（在线装自 `repo.r-wasm.org`）是
> **已验证可用**的折中。
