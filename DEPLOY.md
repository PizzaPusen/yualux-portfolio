# 静态网站部署说明

本文件夹可直接上传到任意静态托管：

- **Netlify Drop**：https://app.netlify.com/drop — 拖入整个 `site` 文件夹，立刻获得 https://xxx.netlify.app 链接
- **Cloudflare Pages**：上传文件夹或连接 Git
- **Vercel**：`npx vercel deploy site --prod`

本地预览：在项目根目录运行 `npm run serve:site`，浏览器打开提示的地址。

重新导出：在网站 DIY 页面点击「生成公开静态站」。
