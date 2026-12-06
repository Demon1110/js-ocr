# js-ocr

纯 JS + HTML 的浏览器端图片文字识别（OCR）。不依赖后端，图片不上传，打开网页即可用。

[调研报告](docs/纯前端OCR可行性调研.md) · [界面预览](docs/preview.png)

![界面预览](docs/preview.png)

## 特性

- **纯前端**：推理全部在浏览器内完成，图片不离开设备，服务端只托管静态文件
- **中文优先**：默认使用 PaddleOCR PP-OCRv6（small 档），中英混排、截图、拍照件均可识别
- **双引擎**：可在 PP-OCRv6 与 Tesseract.js 之间切换，后者覆盖韩、日、繁体等更多语种
- **结果可用**：文本可编辑，支持分行结果、置信度、检测框高亮、JSON 导出、一键复制
- **本地缓存**：模型下载后由浏览器缓存，二次打开无需联网，实测第二次识别约 2–3 秒
- **单文件实现**：全部代码在 `index.html`，无构建、无依赖安装（运行时按需从 CDN 加载）

## 快速开始

项目是纯静态文件，用任意静态服务器打开即可（不要直接双击 `index.html`，`file://` 下浏览器会限制模型加载与缓存）：

```bash
# 任选一种
python -m http.server 8080
npx serve .
```

然后访问 <http://localhost:8080>。

页面上可以拖入图片、点击选择、或直接 `Ctrl+V` 粘贴截图；没有素材时点「载入示例图」即可跑通全流程。

## 部署

仓库内置了 GitHub Pages 自动部署：`.github/workflows/pages.yml`，推送到 `main` 即构建发布，也可在 Actions 页手动触发。

首次使用需要在仓库里做一次设置：**Settings → Pages → Build and deployment → Source 选 `GitHub Actions`**。之后访问 `https://<用户名>.github.io/js-ocr/` 即可。

`configure-pages` 的自动开启能力需要额外提供 Personal Access Token，默认的 `GITHUB_TOKEN` 不具备该权限，所以这一步保留为手动。

注意 GitHub Pages 无法下发 COOP/COEP 响应头，站点上的 PaddleOCR 只能跑单线程 WASM（WebGPU 不受影响）；如果想开多线程，可换 Netlify / Cloudflare Pages 并配置这两个响应头。

## 使用说明

| 控件 | 说明 |
| --- | --- |
| 引擎 | `PP-OCRv6` 中文效果更好；`Tesseract` 语种更多、体积更小 |
| 档位 | `均衡` 为 small 档（约 30 MB，精度高）；`轻量` 为 tiny 档（约 6 MB，适合移动端/低配设备） |
| 语言 | 仅 Tesseract 引擎有效，可识别简体、繁体、英文、日文、韩文 |
| 结果页签 | 文本（可编辑）/ 分行（含置信度）/ JSON（含坐标） |

URL 参数 `?backend=webgpu` 可开启 GPU 推理（实验能力，见下文说明）；不加参数默认走 CPU。

## 实现要点

```
选图 / 拖拽 / 粘贴
   ↓  createImageBitmap（自动纠正 EXIF 方向），长边缩放到 1600 px
Canvas 预处理（白底铺底，避免透明 PNG 干扰检测）
   ↓
PaddleOCR.js：文本检测（DB）→ 方向分类 → 文本识别（CTC）
   ↓  按行聚类 + 从左到右排序，恢复阅读顺序
渲染：原文检测框（SVG 坐标与图像同尺度，天然对齐）、分行列表、纯文本
```

几个细节：

- **坐标对齐**：检测框直接画在 `viewBox` 等于处理图尺寸的 SVG 上，缩放窗口时框不会错位
- **阅读顺序**：不是简单按 y 排序，而是先按行高聚类，再在行内按 x 排序，避免同一行被拆散
- **后端策略**：默认 CPU（WASM），稳定优先；GPU 需通过 `?backend=webgpu` 显式开启
- **不跨后端重试**：ORT 的 WASM 运行时在每个页面只能 `initWasm()` 一次，WebGPU 初始化失败后再建 WASM 会话会报 `multiple calls to 'initWasm()' detected`，并把两条路一起堵死。因此一个页面只选定一个后端，失败时提示刷新或改参数，而不是静默切换
- **WebGPU 会话串行化**：ORT 的 WebGPU 后端在设备注册期间不允许并发建会话，而 PaddleOCR.js 用 `Promise.all` 同时创建检测/识别两个会话，必然报 `another WebGPU EP inference session is being created`。启动前给 `InferenceSession.create` 套一层队列，只对 WebGPU 请求排队，CPU 后端不受影响
- **中文空格**：Tesseract 会在汉字之间插空格，输出前统一清理，保留中英文之间的正常间隔

## 实测数据

本机（i7-13700KF，Edge 无头模式，WASM 单线程、无跨源隔离）识别 1000×560 示例图：

| 场景 | 总耗时 | 检测 | 识别 | 结果 |
| --- | --- | --- | --- | --- |
| 首次（含 30 MB 模型下载） | 约 42 s | 0.43 s | 1.40 s | 7 行，平均置信度 98.9% |
| 二次打开（模型已缓存） | 约 2.9 s | — | — | 同上 |

同一张图换 Tesseract.js（chi_sim+eng，首次含语言包下载）约 51 s，能识别全部 7 行，但会把「PaddleOCR」错成「PaddleocR」，金额与日期之间的空格也丢失。中文场景建议默认用 PP-OCRv6。

开启 `?backend=webgpu` 时（无头环境是 SwiftShader 软件渲染，不代表真实显卡）推理 0.57 s，默认 CPU 路径为 2.16 s，同一张图结果一致。

## 已知限制

- **手写体**：识别率低，不建议用于手写表单
- **表格结构**：只能取到单元格文字，无法还原行列关系
- **竖排 / 古籍**：小模型效果有限
- **首次加载**：需要下载 6–30 MB 模型，网络差时可能超过 1 分钟
- **跨源隔离**：GitHub Pages 无法下发 COOP/COEP 响应头，多线程 WASM 不可用；需要更快的 CPU 推理可部署到 Netlify / Cloudflare Pages 并配置这两个响应头
- **WebGPU 兼容性**：默认不启用 GPU。部分环境（远程桌面、禁用硬件加速、驱动异常、Firefox 等）能拿到 adapter 但建会话失败，此时页面会提示，需刷新或改用默认 CPU；这是刻意的取舍，避免一次 GPU 失败连带 CPU 不可用

## 目录

```
index.html                    单文件应用（UI + 识别流程）
docs/纯前端OCR可行性调研.md    技术选型与可行性分析
docs/preview.png              界面截图
```

## 依赖与许可

- [PaddleOCR.js](https://www.npmjs.com/package/@paddleocr/paddleocr-js)（Apache-2.0）：PP-OCRv6 模型，检测 + 识别流水线
- [ONNX Runtime Web](https://onnxruntime.ai/docs/get-started/with-javascript/web.html)（MIT）：WASM / WebGPU 推理运行时
- [Tesseract.js](https://github.com/naptha/tesseract.js)（Apache-2.0）：多语种 OCR 兜底

模型与运行时通过 jsDelivr、百度模型仓库按需加载，版本已在 `index.html` 的 import map 与常量中锁定。正式部署建议将模型与 ORT 的 wasm 文件下载到同源目录，避免公网 CDN 波动。