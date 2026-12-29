# GOBAgame 官网

公司官网，纯静态站点，零外部依赖（无 CDN、无字体、无图片外链），托管在 GitHub Pages：
https://gobagame.github.io/

- 配色：黄 `#FFC83D` + 蓝 `#1D5BFF` + 白
- 双主题：右上角按钮切换深色 / 浅色，记忆在 `localStorage['goba-theme']`，首次访问跟随系统
- 两个区域：文章区（当前空态）+ 游戏区

## 目录（就这些，别的地方都是多余的）

```
index.html                       首页（CSS/JS 全部内联）
assets/img/                      站点图标 / 封面
dl/index.html                    下载页（Windows / 安卓 / 网页版 / iOS）
dl/windows/乐子大乱斗.exe         Windows 客户端（双击即玩，不用解压）
dl/android/mojin-android.apk     安卓安装包
games/lezi/index.html            乐子大乱斗 · 入口页（直接玩 / 下载）
games/rogue/index.html           深渊之底（+ pc.html）
games/pixel-puzzle/index.html    暗室
games/orbital/index.html         ORBITAL
games/neon-drift/index.html      NEON DRIFT
games/lumen/index.html           LUMEN
```

> 「乐子大乱斗 · 摸金」的游戏本体、账号、存档都在自己的服务器上
> （http://175.178.163.62），官网这里只放**入口页 + 安装包**，所以游戏更新不用重新上传官网。
> Windows 客户端打开的就是线上最新版，以后更新也不用重新下载。

## 加一个本站托管的游戏

1. 把单文件游戏放到 `games/<id>/index.html`
2. 打开 `index.html`，在 `var GAMES = [` 数组里加一项：

```js
{ title:'名字', en:'EN NAME', url:'games/<id>/index.html', desc:'一句话介绍', tag:'HTML5' }
```

## 发版注意

- 不要往仓库里塞 `*.bak_*` 备份文件、旧版页面、重复目录。
- 单个文件不要超过 100MB（GitHub 硬限制），整个仓库保持轻量。
