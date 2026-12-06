# 番茄专注钟（Pomodoro Focus Timer）

一个零依赖、单文件的网页版番茄钟，帮助开发者按番茄工作法保持专注。

## 功能

- 25 分钟专注倒计时，结束后自动切换到 5 分钟休息
- 开始 / 暂停 / 重置按钮
- SVG 环形进度条，实时显示剩余时间占比
- 专注与休息两种配色，状态一眼可辨
- 统计已完成番茄数
- 浏览器标签页标题同步显示剩余时间

## 使用方式

直接用浏览器打开 `index.html` 即可，无需安装任何依赖，也无需构建。

## 技术说明

- 纯 HTML + CSS + 原生 JavaScript
- 计时基于 `setInterval`，每秒递减剩余秒数
- 进度环使用 SVG `stroke-dasharray` / `stroke-dashoffset` 实现

## License

MIT
