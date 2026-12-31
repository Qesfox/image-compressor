# image-compressor

浏览器本地图片压缩工具：拖拽或选择图片（可多张），可调质量、最大宽度和输出格式（JPEG / WebP / PNG），显示压缩前后大小，下载结果。

所有处理都在浏览器本地完成（Canvas API），图片不上传任何服务器。

## 本地预览

直接打开 `index.html`，或：

```bash
npx serve .
```

## 部署到 Vercel

Import 本仓库，Framework Preset 选 **Other**，默认设置部署。
