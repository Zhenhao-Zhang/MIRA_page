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

- `index.html`：论文标题、作者、摘要、方法说明及场景示例。
- `style.css`：配色、布局和移动端样式。
- `main.js`：章节导航和图片查看器。
- `public/assets/`：仅保留页面使用的 WebP 图片及网站图标，包括图片查看器使用的高清原图。

页面内容对应所提供论文的 `main.tex`、`sec/` 和 `fig/`。首页已添加核实后的论文链接：https://arxiv.org/abs/2611.39679 。未添加未经确认的发表状态或代码链接；后续资源入口可在 `index.html` 的 `hero-actions` 中维护。