# RXSEND 忠诚1服 · GMod 加载画面

## 目录结构
- index.html          加载页面（头像已内嵌，无需额外图片）
- music/              全部背景音乐（9 首，128kbps MP3，相对路径引用）

## 部署到 Cloudflare Pages（推荐，不用 GitHub）
1. Cloudflare 控制台 → Workers & Pages → Create → Pages → Upload assets
2. 把本文件夹里的 index.html 和 music 目录一起拖进去（构建命令、输出目录留空）
3. 获得永久地址 xxx.pages.dev
4. 服务器 server.cfg：
   sv_loadingurl "https://你的地址.pages.dev"

## 如果走 GitHub
1. 新建仓库 → 用网页上传 index.html + music 文件夹（单文件均 <5MB，已满足 25MB 限制）
2. Cloudflare Pages → Connect to Git → 选择该仓库 → 构建命令/输出目录留空 → 部署

## 说明
- 音乐为相对路径托管，不依赖第三方短链，不会过期
- 新增/删除歌曲：编辑 index.html 的 tracks 数组，把文件放进 music/
