# 个人网站（课程设计）

## 目录结构

```
mywebsite/
├── index.html            # 主页（入口）
├── css/
│   └── style.css         # 共享样式
├── images/               # 图片素材（放置 logo.jpg、ban.swf、mao.jpg 等）
└── pages/
    ├── jianjie.html      # 个人简介（含命名锚记）
    ├── donghua.html      # 动画作品
    ├── donghua2.html     # 动画作品（二）
    ├── xiangce.html      # 我的相册
    ├── xiangce2.html     # 我的相册（二）
    ├── xuexi.html        # 学习心得
    └── letter.html       # 写信给我（mailto 链接）
```

## 说明

- 页面之间全部使用**相对路径**链接，图片、样式均通过相对路径引用。
- 主页文件名为 `index.html`，包含指向其余各分页的导航链接。
- 将 `images/` 目录中替换为自己的图片/动画素材即可。

## 本地预览

直接用浏览器打开 `index.html` 即可预览；如需发布到 GitHub Pages，将整个文件夹推送到仓库后开启 Pages 服务。
