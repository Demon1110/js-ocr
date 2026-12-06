# 纯 JS + HTML 实现图片 OCR 的可行性调研

> 调研时间：2026-12-06　|　结论口径：浏览器端（无后端）图像文字识别

## 一、结论先行

**可行，而且已经是可以直接上线的工程方案，不是实验室玩具。**

但“纯 JS + HTML”这句话有三种理解，可行性差别极大，先把它拆开：

| 口径 | 含义 | 可行性 | 说明 |
| --- | --- | --- | --- |
| A. 纯前端 | 图片不上传，全部在浏览器里算完，服务端只做静态托管 | **完全可行** | 主流做法，WASM + WebGPU，中文准确率已可商用 |
| B. 纯 JS、禁用 WASM | 只用 JavaScript 逐像素运算，不加载任何二进制 | **基本不可行** | 中文字符集大、模型重，纯 JS 解释执行速度差两个数量级；只剩 OCRAD.js 这类英文专用老库 |
| C. 无构建工具 | 一个 `.html` 文件，`<script type="module">` 直接跑 | **可行** | 走 CDN 的 ESM 包即可，不需要 npm/Vite；代价是首屏依赖公网 CDN |

真正值得讨论的是 A 和 C。如果项目名字里的“js-ocr”指的是“不写后端、打开网页就能识别”，那答案是**能做，且中文效果比很多人印象里的 Tesseract 好得多**——前提是选对引擎。

一句话选型：**中文/中英混排走 `@paddleocr/paddleocr-js`（PP-OCRv6），多语种兜底走 `tesseract.js`。** 前者是 PaddleOCR 官方 2025 年底放出的浏览器 SDK，后者是唯一成熟的“100+ 语言”方案。

---

## 二、可选的四种技术路线

### 1. PaddleOCR.js（推荐主力）

官方包 `@paddleocr/paddleocr-js`，Apache-2.0，内部封装了 ONNX Runtime Web 和 OpenCV.js，浏览器里跑“检测 → 方向分类 → 识别”的完整流水线，不是单模型硬猜。

- 模型：PP-OCRv6 有 tiny / small / medium 三档。浏览器 SDK 的 `ocrVersion: "PP-OCRv6"` 对应 **small** 档（检测 9.6 MB + 识别 20.4 MB），tiny 档需显式指定模型名（检测 1.9 MB + 识别 4.4 MB）。
- 语言：单模型覆盖简体中文、繁体中文、英文、日文 + 46 种拉丁语系，共 50 种，不用为语种切换模型。
- 精度：官方在多场景评测集上，PP-OCRv6_small 印刷中文识别准确率 90.5%、印刷英文 93.3%，印刷中文检测 Hmean 94.2%；medium 档识别准确率 83.2%（加权），已超过 PP-OCRv5_server。
- 速度：small 档在 WebGPU 下约 0.2–1.4 秒/图，纯 CPU 约 1–9 秒（图越大、字越多越慢）；官方宣称 tiny 档在纯前端低算力环境可到单图 97 ms 量级（实验室数据，实际以自己场景为准）。
- 首屏成本：约 30–35 MB 模型 + 数 MB 运行时，缓存后可离线。

### 2. Tesseract.js（多语种兜底）

`tesseract.js` v7.0.0（2025-12 发布），把 Tesseract 5 编译成 WASM，100+ 语言，Apache-2.0。

- 优势：语种覆盖最全（韩、泰、越、阿拉伯、印地等 PP-OCRv6 不支持的），语言包按需加载，英文约 3–4 MB，中文约 10–15 MB，比 Paddle 轻。
- 短板：**中文是它的弱项**。第三方实测里，清晰印刷段落错字率 0–2.5%，但票据照片 8.4%、路牌照片 5.3%、App 截图 17%、竖排文字几乎全错（97%）；另一份 2026 年 9 月的固定样本测试中，简体中文 CER 高达 0.668。它的 LSTM 架构对倾斜、模糊、多字号混排的鲁棒性明显不如 PP-OCR。
- 另外：不支持 PDF（需先用 pdf.js 渲染成 canvas），不改进识别模型，只做预处理增强。大图 300 DPI 单页约 2–5 秒。

### 3. Transformers.js + TrOCR / PaddleOCR-VL（不推荐现在上）

TrOCR 印刷体 CER 很低（0.4–0.8%），WebGPU 下 base 模型 80–120 ms，但模型体积在数百 MB 级、以英文/拉丁为主，中文要换模型且体积更大。PaddleOCR-VL 是 0.9B 的视觉语言模型，能力最强（版面、表格、公式），但**浏览器端跑不动**，只能服务端。这两条都不符合“纯前端 + 轻量”的目标，列为观察项即可。

### 4. 云 OCR API（不满足“纯前端”）

百度/腾讯/阿里的通用 OCR 准确率高、支持表格和手写，但图片必须上传，有密钥泄露、按次计费、断网不可用三个硬伤。只有在“识别精度压倒一切、且允许上传”时才考虑；可以设计成“本地先跑、置信度低的图再由用户手动选择上传”的混合模式。

### 横向对比

| 维度 | PaddleOCR.js (v6 small) | Tesseract.js v7 | TrOCR (transformers.js) | 云 API |
| --- | --- | --- | --- | --- |
| 中文印刷体 | ★★★★★ | ★★☆ | ★★★（需中文模型） | ★★★★★ |
| 倾斜/拍照件 | ★★★★ | ★★ | ★★★ | ★★★★★ |
| 手写体 | ★★ | ★ | ★★（需微调） | ★★★★ |
| 语种数量 | 50 | 100+ | 以英文为主 | 多 |
| 首次下载 | ~35 MB | 3–15 MB | 数百 MB | 0 |
| 单图耗时（WebGPU） | 0.2–1.4 s | 0.2–1.5 s（清晰小图） | 0.1–0.3 s | 0.3–1 s（含网络） |
| 离线可用 | 缓存后可 | 缓存后可 | 缓存后可 | 否 |
| 隐私 | 不出设备 | 不出设备 | 不出设备 | 上传 |
| 许可 | Apache-2.0 | Apache-2.0 | 模型各异 | 商用条款 |

---

## 三、浏览器能力基线（2026 年底）

这一条决定了“能不能放心做成产品”，比模型选型更关键。

- **WebGPU 已经全平台可用**：Chrome/Edge 113+、Firefox 141+（Windows）/145+（macOS ARM）、Safari 26+（macOS/iOS/iPadOS 26，2025 年 9 月）。W3C 状态为候选推荐草案。也就是说 2026 年新装的浏览器基本都能吃到 GPU 加速；Firefox Linux/Android 仍是预发布状态，需要兜底。
- **WASM 是必备兜底**：任何环境都能跑，只是慢 3–10 倍。判断不能只看 `navigator.gpu` 是否存在，要真的 `requestAdapter()` 成功才算。
- **多线程 WASM 需要跨源隔离**：`SharedArrayBuffer` 要求响应头 `Cross-Origin-Opener-Policy: same-origin` + `Cross-Origin-Embedder-Policy: require-corp`。GitHub Pages 不能自定义响应头，所以托管在 Pages 上只能跑单线程 WASM（WebGPU 不受影响，它不需要 SAB）。要开多线程就换 Netlify / Cloudflare Pages / 自己的 Nginx。
- **内存天花板**：浏览器单个 ArrayBuffer 约 2 GB 上限，移动端更紧。超大图（>4000 px 长边）必须先缩，否则 iOS Safari 容易直接崩标签页。
- **必须 HTTPS**（或 localhost），WebGPU、模型缓存、Service Worker 都要求安全上下文。

---

## 四、推荐架构（单页应用即可）

```
用户选图 / 拍照 / 粘贴
        ↓
  <canvas> 预处理：等比缩放（长边 1280–1600）、灰度、可选二值化、EXIF 纠正
        ↓
  Web Worker（独立线程，避免卡 UI）
        ↓
  PaddleOCR.js pipeline：det（DB）→ cls（0/180°）→ rec（CTC）
        ↓
  结果：每行 poly + text + score，按坐标重排阅读顺序
        ↓
  渲染：原文高亮框选 / 纯文本 / JSON 导出
```

几个工程要点，都是踩过才知道的：

1. **模型自托管**。把 det/rec 的 `.tar`、ORT 的 `.wasm/.mjs`、OpenCV.js 放到同源 `/models` `/ort` 目录，用 `textDetectionModelAsset.url` 和 `ortOptions.wasmPaths` 指过去。依赖公网 CDN 在国内网络下是最大不确定性，且版本可能被动升级。
2. **缓存**。模型走 Cache API 或 IndexedDB，第二次打开应当秒开；配 Service Worker 可做到完全离线。
3. **并发**。Worker 里串行处理，多图用队列；不要每张图新建 worker（会重复加载 30 MB 模型）。
4. **降级链**：WebGPU → 单线程 WASM → 提示“当前浏览器较旧，识别较慢”。语种不在 PP-OCRv6 的 50 种内 → 动态加载 Tesseract.js。
5. **交互**：首屏先给 300 ms 内的“载入中 + 进度”，模型下载给百分比；识别中允许取消。
6. **版本锁定**：CDN 引用写死版本号（如 `@paddleocr/paddleocr-js@0.4.2`），不要用 `latest`。

最小可运行示例（单个 HTML，无构建）：

```html
<!doctype html>
<meta charset="utf-8" />
<input type="file" accept="image/*" id="f" />
<pre id="out"></pre>
<script type="module">
  import { PaddleOCR } from "https://cdn.jsdelivr.net/npm/@paddleocr/paddleocr-js@0.4.2/+esm";

  const ocr = await PaddleOCR.create({
    lang: "ch",
    ocrVersion: "PP-OCRv6",          // 对应 small 档；tiny 用显式 model 名
    ortOptions: { backend: "auto" }  // webgpu 可用则用，否则 wasm
  });

  document.getElementById("f").onchange = async (e) => {
    const [res] = await ocr.predict(e.target.files[0]);
    document.getElementById("out").textContent =
      res.items.map(i => i.text).join("\n");
    console.log(res.metrics); // detMs / recMs / totalMs
  };
</script>
```

注意：`predict` 返回的是数组（每张图一个元素），单图也要解构。`worker: true` 需要打包器能产出 module worker，纯 `<script type=module>` 场景下建议先不用。

---

## 五、风险与边界（哪些做不了）

| 场景 | 现实预期 | 应对 |
| --- | --- | --- |
| 清晰印刷体 / 截图 / 扫描件 | 95%+，可直接商用 | 无需特别处理 |
| 手机拍的文档（倾斜、阴影） | 80–92%，取决于拍摄质量 | 预处理（灰度、去阴影、透视校正）+ 检测模型本身就抗倾斜 |
| 手写体 | 40–70%，中文潦草基本不可用 | 明确不支持，或引导用户改用云 API |
| 竖排 / 古籍 | PP-OCRv6 有专门能力，但浏览器小模型会掉点 | 降低预期，必要时上 medium（体积翻倍） |
| 表格结构 | 能出文字，**结构会丢** | 只做文本提取，不做表格还原；要结构得用 PP-Structure（服务端） |
| 长文档（几十页） | 单页 1–5 秒，串行排队 | 分批 + 进度条，别指望秒级 |
| 首次打开 | 30–35 MB 下载 | 骨架屏 + 进度 + 缓存；移动端提供 tiny 档 |
| 低端安卓 / 老 iOS | 单线程 WASM 可能 10 秒+/页 | 检测设备内存与 GPU，主动降档或提示 |

另外两个非技术风险：

- **模型许可**：PaddleOCR 与 Tesseract 均为 Apache-2.0，商用没问题，但要在产品里保留版权声明；模型权重同样受该许可约束。
- **“纯前端”不等于“零成本”**：省掉的是服务器 OCR 算力和带宽，换来的是用户首屏 35 MB 流量。做 C 端工具要算清这笔账，做企业内部工具则完全划算。

---

## 六、实施建议

分三步走，投入可控：

1. **PoC（0.5–1 人日）**：上面那段 HTML 直接跑通，拿 20 张真实业务图片（截图、拍照件、票据各若干）跑一遍，记录准确率和耗时。这一步就能判定“够不够用”，不用先搭工程。
2. **产品化（3–5 人日）**：Worker 化、模型自托管、缓存与离线、进度与取消、结果高亮与导出、移动端适配、WebGPU 探测与降级。
3. **调优（按场景 1–2 周）**：针对自己的图片分布做预处理（裁剪、纠偏、对比度）、调 `textDetLimitSideLen` / `textRecScoreThresh`、必要时换 small/medium 档；如果手写占比高，再评估“本地识别 + 可选云端复核”的混合链路。

**最终判断**：如果需求是“网页里选张图，几秒内出可编辑文字，图片不出本地”，现在就能做，且中文效果足以支撑大多数办公/工具类场景；如果需求包含手写、复杂表格还原、超高精度票据结构化，纯前端做不到生产级，需要预留服务端能力。

---

## 参考资料

- PaddleOCR 官方文档 · PP-OCRv6 介绍与指标：https://www.paddleocr.ai/main/version3.x/algorithm/PP-OCRv6/PP-OCRv6.html
- PaddleOCR.js SDK（npm）：https://www.npmjs.com/package/@paddleocr/paddleocr-js
- Tesseract.js（npm / GitHub）：https://www.npmjs.com/package/tesseract.js
- ONNX Runtime Web 部署说明（WASM/WebGPU/线程/CSP）：https://onnxruntime.ai/docs/tutorials/web/deploy.html
- WebGPU 实现状态（各浏览器版本）：https://webgpu.io
- MDN · WebGPU 浏览器兼容性：https://developer.mozilla.org/en-US/docs/Web/API/GPUSupportedFeatures
- 浏览器端 OCR 引擎实测对比（Tesseract vs PP-OCRv6）：https://miniwebtool.com/zh-cn/ocr-图片文字识别/
- 纯静态站点上的模型部署与跨源隔离限制：https://webai.show/architecture/