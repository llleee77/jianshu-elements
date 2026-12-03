# 网页元素设计（简书选题）

- 课程：高级网页设计 I · 实验：网页元素设计
- 学号：24001011008　姓名：万超然
- 技术类型：HTML5 + CSS3（flex / grid 布局），纯静态显示效果，不含 JavaScript，未使用任何框架与表格布局

## 项目介绍

依据实验指导书要求，从简书 APP 选题中选取三个典型网页元素完成显示效果的设计与还原：

1. 导航栏（顶栏 + Tab）：`elements/navigation.html`
2. 上图下文（文章卡片）：`elements/image-top-text-bottom.html`
3. 列表（推荐作者）：`elements/article-list.html`

另附预习任务的两个基础元素：`preview/basic-one-left-right.html`（一左一右）、`preview/basic-image-top-text.html`（上图下文）。

## 目录结构

```
jianshu-elements/
├── index.html                          入口页
├── elements/                           三个典型网页元素
│   ├── navigation.html                 导航栏
│   ├── image-top-text-bottom.html      上图下文文章卡片
│   └── article-list.html               推荐作者列表
├── preview/                            预习任务基础元素
│   ├── basic-one-left-right.html       一左一右
│   └── basic-image-top-text.html       上图下文
├── css/                                样式表（公共 + 各元素）
│   ├── global.css                      全局公共样式
│   ├── navigation.css / card.css / list.css / preview.css
├── images/                             本地图片素材（SVG）
└── README.md
```

## 运行方法

直接双击 `index.html` 用浏览器打开即可；或在 VS Code 中安装 Live Server 插件后右键 "Open with Live Server"。所有资源均为本地资源，离线可运行。

## 规范说明

- 布局选择器统一以姓氏拼音前缀命名：`wan_`（如 wan_topbar、wan_card、wan_follow_btn）
- 每个页面 `<title>` 与源码注释中均含完整学号（24001011008）与姓名（万超然）
- 图片素材为独立目录 `images/`，无中文目录名与中文文件名
