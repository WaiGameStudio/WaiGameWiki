# WaiGame Wiki

面向中国玩家的 WaiGame 与 Minecraft 入门指南项目。

## 项目目的

教玩家怎么玩 WaiGame，也帮助第一次接触 Minecraft 的玩家顺利入坑。按照适合“中国宝宝”体质的思维来组织说明：从零开始、中文直说、先讲要做什么，再讲为什么；遇到术语先解释，不默认读者已有游戏经验。

## 当前范围

当前只搭建前端工程框架，不编写玩法说明、入门教程或示例文章。页面仅显示项目名称，后续内容尚未开始。

采用 Node.js + Vue 3 + Vite。Node.js 仅用于本地开发与编译，产物为纯静态 HTML、CSS 和 JavaScript，不需要 Node.js 后端。Vue 和编译工具随项目依赖安装，页面不使用远程 CDN、外部字体或在线编译服务。

## 本地开发

使用 Node.js 20.19+（20.x）或 22.12+，以及随 Node.js 安装的 npm。建议使用 Node.js 24 LTS。

```sh
npm ci
npm run dev
```

访问终端输出的本地地址。开发服务器默认仅监听 `127.0.0.1`。

## 本地编译与预览

```sh
npm run build
npm run preview
```

构建产物位于 `dist/`，可部署到静态文件服务器。预览时访问终端输出的 HTTP 地址，不要直接双击 HTML。资源使用相对路径，可部署在站点根目录或子目录中。

首次安装依赖需要网络；依赖安装完成后，开发、编译和页面运行不需要在线编译服务。`node_modules/` 和 `dist/` 不提交到 Git，依赖版本由 `package-lock.json` 锁定。

## 目录

```text
docs/README.md   项目说明与运行方式
src/App.vue     页面入口，仅保留项目名称
src/main.js     Vue 启动入口
src/style.css   基础样式
index.html      HTML 入口
vite.config.js  本地编译配置
```

文档统一放在 `docs/`，源码使用 UTF-8 无 BOM 编码和 LF 换行。
