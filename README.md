# Christmas Tree · v17.6

一棵会旋转的粒子圣诞树，纯前端、单文件、零依赖。



![preview](./preview-desktop.png)

## 特性



* Canvas 3D 粒子树冠（约 9000 个粒子，随视角旋转产生景深）

* 螺旋彩灯、发光挂饰、顶部五角星，全部程序化绘制

* 星空、极光、飘雪、雪地反光

* 点击 / 按钮撒星光，鼠标可拖动旋转，带惯性

* WebAudio 合成《铃儿响叮当》，无需任何音频文件

* 自适应桌面与手机，支持全屏

## 本地打开

双击 `index.html` 即可，不需要起服务、不联网也能跑。

## 改成自己的文案

打开 `index.html`，找到脚本开头的 `CONFIG`：



```
const CONFIG = {
  headline: "Merry Christmas",              // 主标题（最后一个词自动斜体）
  message: "小青青，愿你所念之人平安喜乐",   // 副文案
  year: "2026",                             // 年份
  autoRotate: true                          // 是否自动旋转
};
```

## 部署到 GitHub Pages

### 方式一：网页上传（不用装 Git）



1. 打开 [https://github.com/new](https://github.com/new) ，Repository name 填 `christmas-tree`，Public，点 **Create repository**。

2. 在仓库页点 **Add file → Upload files**，把 `index.html`、`README.md`、`preview-desktop.png` 拖进去，**Commit changes**。

3. 进入 **Settings → Pages**：Source 选 **Deploy from a branch**，Branch 选 `main` + `/ (root)`，**Save**。

4. 等 1 分钟左右，访问：



```
https://<你的用户名>.github.io/christmas-tree/
```

### 方式二：命令行



```
git init
git add .
git commit -m "Christmas tree v17.6"
git branch -M main
git remote add origin https://github.com/<你的用户名>/christmas-tree.git
git push -u origin main
```

推送后同样在 **Settings → Pages** 里把 Branch 设为 `main` / `root`。

## 说明



* 文件名必须是 `index.html`，Pages 才会把它当作首页。

* 音乐按钮需要用户点击后才会响（浏览器自动播放策略）。

* 全部逻辑内联在一个 HTML 里，没有 CDN、没有外部字体、没有图片资源。