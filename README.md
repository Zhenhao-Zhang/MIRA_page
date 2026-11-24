# MIRA

论文 **MIRA: Multi-dimensional Reward Alignment for Hand-Object Interaction Video Generation** 的英文项目主页。使用原生 HTML、CSS、JavaScript 和 Vite，无运行时框架或外部字体依赖。

## 本地运行

需要 Node.js 22.12 或以上版本。

```sh
npm install
npm run dev
```

打开终端显示的本地地址，默认是 `http://127.0.0.1:4173`。

## 构建与发布

```sh
npm run build
npm run preview
```

构建产物位于 `dist/`，可发布到任意静态网站服务。使用相对资源路径，支持 GitHub Pages 子目录部署。发布时上传 `dist/` 中的全部内容，而不是直接发布源代码目录。

## 内容维护

- `index.html`：论文标题、作者、摘要、方法说明、视频播放器及场景示例。
- `style.css`：配色、布局和移动端样式。
- `main.js`：章节导航和图片查看器。
- `public/assets/`：论文原图导出的 WebP 图片，以及视频 `pipeline.mp4` 和封面 `pipeline-poster.jpg`。
- `pipeline.mov`：用户提供的原始视频，保持不变。网页副本无损封装为 H.264/AAC MP4，并前置索引以便在线播放；保留完整视频、旁白和章节。

页面内容对应所提供论文的 `main.tex`、`sec/` 和 `fig/`。没有添加未经确认的发表状态、arXiv 编号或代码链接。获得正式资源后，可在 `index.html` 的 `hero-actions` 中补充入口。