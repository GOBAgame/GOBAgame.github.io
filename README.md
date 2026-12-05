# GOBAgame 官网

公司官网，纯静态单文件站点，零外部依赖（无 CDN、无字体、无图片外链）。

- 配色：黄 `#FFC83D` + 蓝 `#1D5BFF` + 白
- 双主题：右上角按钮切换深色 / 浅色，记忆在 `localStorage['goba-theme']`，首次访问跟随系统
- 两个区域：文章区（当前空态）+ 游戏区

## 目录

```
index.html                     首页（CSS/JS 全部内联）
assets/img/gobagame-white.png  游戏加载页用到的 logo
games/<id>/index.html          本站托管的 HTML5 小游戏
```

## 加一个本站托管的游戏

1. 把单文件游戏放到 `games/<id>/index.html`
2. 打开 `index.html`，在 `var GAMES = [` 数组里加一项：

```js
{ title:'名字', en:'EN NAME', url:'games/<id>/index.html', desc:'一句话介绍', tag:'HTML5' }
```

外站的大体积游戏（Godot 导出）在数组里加 `ext:true`，卡片会自动标注「外站 ↗」并新窗口打开。

## 加一篇文章

文章区目前是空态占位，位置在 `<section id="articles">`。后续可以写成静态页 `articles/<slug>.html`，或接 Markdown 渲染。
