# wonderfulCollections

Collect some wonderful front-end plugins and try to use them in Vue3.

Each use case is a self-contained HTML file: CSS and JS are inlined, images come from `https://picsum.photos/{width}/{height}`, dependencies are loaded from the free unpkg CDN, and Vue 3 is the only framework. No build step.

## 目录结构

```
wonderfulCollections/
├── index.html                  # 入口页，列出全部实践
├── robots.txt
├── sitemap.xml
├── README.md
└── collections/
    ├── cropper/index.html
    ├── echarts/index.html
    ├── gsap/index.html
    ├── lottie/index.html
    ├── masonry/index.html
    ├── sortablejs/index.html
    ├── swiper/index.html
    ├── three/index.html
    ├── tiptap/index.html
    └── worker/index.html
```

## 实践清单

Order By [A-Z,0-9] [create_time]

- cropper
  - 图片裁剪组件，裁剪框拖拽缩放、比例锁定、缩放与旋转控制，以及基于 CSS 的实时预览。
  - Cropper.js turns an image into a draggable, resizable crop box. It handles the handles, the aspect lock and the preview, so the only work left is reading the box out.
  - [Demo](./collections/cropper/) · [Official Site](https://fengyuanchen.github.io/cropperjs/)

- echarts
  - 可视化图表库，示例包含折线图的渐变面积、环形图的点击回调、响应式 resize 与实例释放。
  - Apache ECharts is a powerful interactive charting and visualization library. Every chart is described by one option object, so axes, tooltips and animations come without layout work.
  - [Demo](./collections/echarts/) · [Official Site](https://echarts.apache.org/)

- gsap
  - 动效与滚动联动，示例包含时间轴、错峰动画、交互动效，以及 ScrollTrigger 的进度条、段落入场、钉住横向滚动、视差与数字滚动。
  - GSAP is a framework-agnostic JavaScript animation library. It animates anything JavaScript can touch, and ScrollTrigger ties tweens to scroll position.
  - [Demo](./collections/gsap/) · [Official Site](https://gsap.com/)

- lottie
  - JSON 动画播放，示例包含内联动画数据加载、svg 渲染器、播放控制、变速与帧事件回调。
  - Lottie renders After Effects animations in real time, letting apps use animations as easily as they use static images.
  - [Demo](./collections/lottie/) · [Official Site](https://airbnb.io/lottie/)

- masonry
  - 瀑布流布局常用组件，示例支持动态加载，先预加载图片再重排，避免占位塌陷。
  - Masonry is a JavaScript grid layout library. It works by placing elements in optimal position based on available vertical space, sort of like a mason fitting stones in a wall. You’ve probably seen it in use all over the Internet.
  - [Demo](./collections/masonry/) · [Official Site](https://masonry.desandro.com/)

- sortablejs
  - 拖拽排序库，示例包含列表重排、带手柄的网格拖拽，并把结果同步回 Vue 的响应式数组。
  - Sortable is a JavaScript library for reorderable drag-and-drop lists, with no dependencies.
  - [Demo](./collections/sortablejs/) · [Official Site](https://sortablejs.github.io/Sortable/)

- swiper
  - 高性能前端触摸、滚动、轮播插件，示例包含循环、自动播放、可点击分页与响应式尺寸。
  - Swiper - is the free and most modern mobile touch slider with hardware accelerated transitions and amazing native behavior. It is intended to be used in mobile websites, mobile web apps, and mobile native/hybrid apps.
  - [Demo](./collections/swiper/) · [Official Site](https://swiperjs.com/)

- three
  - WebGL 三维库，示例包含场景/相机/渲染器搭建、光照与材质、几何体切换、拖拽旋转与滚轮缩放。
  - three.js is a lightweight 3D library built on WebGL, wrapping the low-level API in a scene graph.
  - [Demo](./collections/three/) · [Official Site](https://threejs.org/)

- tiptap
  - 富文本编辑器，示例包含工具栏与选区状态同步、命令链调用、HTML 输出与字数统计，并附 importmap 引入方式。
  - Tiptap is a headless rich-text editor built on ProseMirror, leaving the toolbar to your own components.
  - [Demo](./collections/tiptap/) · [Official Site](https://tiptap.dev/)

- worker
  - 浏览器多线程能力，示例把视频解封装、WebCodecs 解码、OffscreenCanvas 帧编码与 ZIP 打包都放进 Worker，主线程只更新 DOM；对 iOS Safari 做了能力检测、video seek 降级、下载手势与内存上限处理。
  - A Web Worker is a second thread with its own event loop, so a long decode-encode loop never blocks the page. Messages carry blobs back and forth, and the demo falls back to seeking a video element when WebCodecs is missing.
  - [Demo](./collections/worker/) · [Official Site](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)

## 运行

直接双击根目录的 `index.html` 即可浏览。若需要按线上路径（`/collections/<name>/`）访问，在根目录起一个静态服务：

```powershell
npx serve .
```

## 新增实践的约定

1. 新建 `collections/<插件名称>/index.html`，不新增其它文件。
2. 只使用 Vue 3 作为框架，依赖从 unpkg 加载，例如 `https://unpkg.com/vue@3/dist/vue.global.js`。
3. 示例图片使用 `https://picsum.photos/{宽}/{高}`。
4. 在入口页与本文档中各补一条记录，并保持 A-Z 排序。
