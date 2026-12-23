# bf · 前端技术博客与进阶笔记

[在线阅读](https://bft2249228496.github.io/vitepress-building-blog/) · 用 VitePress 整理前端开发、工程实践与面试笔记。

## 首页预览

默认配色为 **薄荷绿**。点击导航栏的彩色圆点切换配色，使用旁边的明暗开关切换浅色和深色。点击截图可查看原图。

### 薄荷绿

<table>
<tr>
<td align="center" width="50%"><a href="screenshots/mint-light.webp"><img src="screenshots/mint-light.webp" alt="薄荷绿首页 · 浅色" width="100%"></a><br>浅色</td>
<td align="center" width="50%"><a href="screenshots/mint-dark.webp"><img src="screenshots/mint-dark.webp" alt="薄荷绿首页 · 深色" width="100%"></a><br>深色</td>
</tr>
</table>

<details>
<summary>展开其他六种配色的明暗对照</summary>

### 清凉海洋

<table>
<tr>
<td align="center" width="50%"><a href="screenshots/ocean-light.webp"><img src="screenshots/ocean-light.webp" alt="清凉海洋首页 · 浅色" width="100%"></a><br>浅色</td>
<td align="center" width="50%"><a href="screenshots/ocean-dark.webp"><img src="screenshots/ocean-dark.webp" alt="清凉海洋首页 · 深色" width="100%"></a><br>深色</td>
</tr>
</table>

### 靛蓝专业

<table>
<tr>
<td align="center" width="50%"><a href="screenshots/indigo-light.webp"><img src="screenshots/indigo-light.webp" alt="靛蓝专业首页 · 浅色" width="100%"></a><br>浅色</td>
<td align="center" width="50%"><a href="screenshots/indigo-dark.webp"><img src="screenshots/indigo-dark.webp" alt="靛蓝专业首页 · 深色" width="100%"></a><br>深色</td>
</tr>
</table>

### 森林绿

<table>
<tr>
<td align="center" width="50%"><a href="screenshots/forest-light.webp"><img src="screenshots/forest-light.webp" alt="森林绿首页 · 浅色" width="100%"></a><br>浅色</td>
<td align="center" width="50%"><a href="screenshots/forest-dark.webp"><img src="screenshots/forest-dark.webp" alt="森林绿首页 · 深色" width="100%"></a><br>深色</td>
</tr>
</table>

### 日落橙

<table>
<tr>
<td align="center" width="50%"><a href="screenshots/sunset-light.webp"><img src="screenshots/sunset-light.webp" alt="日落橙首页 · 浅色" width="100%"></a><br>浅色</td>
<td align="center" width="50%"><a href="screenshots/sunset-dark.webp"><img src="screenshots/sunset-dark.webp" alt="日落橙首页 · 深色" width="100%"></a><br>深色</td>
</tr>
</table>

### 暗夜紫

<table>
<tr>
<td align="center" width="50%"><a href="screenshots/violet-light.webp"><img src="screenshots/violet-light.webp" alt="暗夜紫首页 · 浅色" width="100%"></a><br>浅色</td>
<td align="center" width="50%"><a href="screenshots/violet-dark.webp"><img src="screenshots/violet-dark.webp" alt="暗夜紫首页 · 深色" width="100%"></a><br>深色</td>
</tr>
</table>

### 极简灰

<table>
<tr>
<td align="center" width="50%"><a href="screenshots/mono-light.webp"><img src="screenshots/mono-light.webp" alt="极简灰首页 · 浅色" width="100%"></a><br>浅色</td>
<td align="center" width="50%"><a href="screenshots/mono-dark.webp"><img src="screenshots/mono-dark.webp" alt="极简灰首页 · 深色" width="100%"></a><br>深色</td>
</tr>
</table>

</details>

## 本地阅读与构建

在源码仓库 `vitepress-blog` 中使用 Node.js 22 和项目指定的 pnpm 版本运行以下命令。

```sh
pnpm install --frozen-lockfile
pnpm docs:dev
```

运行 `pnpm docs:build` 生成静态站点，运行 `pnpm docs:preview` 预览构建结果。主分支更新后，GitHub Actions 会将静态文件发布至 [vitepress-building-blog](https://github.com/bft2249228496/vitepress-building-blog) 的 `gh-pages` 分支。

维护预览时，请在源码仓库同步更新根目录和 `docs/public/` 下的说明及 `screenshots/` 图片。构建仓库会在下次发布时自动同步。

[![Security Status](https://www.murphysec.com/platform3/v31/badge/1671876662920298496.svg)](https://www.murphysec.com/console/report/1671876662865772544/1671876662920298496)
