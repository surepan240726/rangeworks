# RangeWorks 静态部署

源码与入口均为根目录 index.html。无包管理器、构建依赖、后端或环境变量。打包命令为 `mkdir -p dist && cp index.html dist/index.html`，发布目录为 dist，根或子路径均可。请只上传 dist。页面内已包含 Three.js r170 及 MIT 授权、程序化场景、样式和游戏脚本；保留原文件及其署名。

## GitHub 自动化

.github/workflows/pages.yml 在 PR 及 main 更新时打包，Action 均固定到提交 SHA。构建产物只包含入口。发布步骤需要仓库变量 RANGEWORKS_PAGES_ENABLED=true、Pages 来源为 GitHub Actions，且运行分支为 main。确认原站和域名归属后，由所有者决定是否启用；未启用时合并只打包。首次启用后可在 main 手动运行。成功运行的 github-pages environment 会给出实际网址。撤回时将变量关闭；回滚已发布版本可通过恢复上一版 index.html 后重新部署。不要只依赖过期的 Actions 临时产物。

## 免费候选

Render 可选 Static Site，链接本仓库，分支 main，使用上面的命令和 dist。无需自购域名，平台生成 HTTPS 的 onrender.com 地址，Git 更新可自动发布。静态站使用 CDN；免费 Web Service 的闲置休眠规则属于另一个产品。免费额度包括带宽和构建分钟，启用前核对账号额度与消费限制。账户注册和 GitHub 授权由所有者完成。https://render.com/docs/static-sites

Cloudflare Pages 可沿用已经授权的现有项目；发布目录同上。先确认真实生产 URL 和最近成功部署记录。不要为测试更改 DNS、Access 或共享设置。平台子域及 Git 集成见 https://developers.cloudflare.com/pages/configuration/git-integration/ 。

EdgeOne Makers 的默认项目和部署域名在大陆须使用 3 小时预览链接，过期返回 401，不满足长期入口要求。https://pages.edgeone.ai/zh/document/domain-overview

## 访问、缓存与复验

HTML 同时承载代码与内容，保留托管平台默认的重新验证及 Brotli/gzip 压缩，不对固定名 index.html 设置长期 immutable。发布后从实际 URL 核对 HTTPS 证书、状态码、页面标题、启动后 canvas 与 playing 状态、控制台错误及网络请求。记录缓存冷启动和二次访问。用大陆无代理手机流量和家庭宽带分别测试，隔日再测，记录运营商、设备、时间与实际可玩性。

当前云端测试使用本地临时 HTTPS、自签证书、Chromium 软件 WebGL。桌面 1280×720 点击开始和模拟触屏 844×390 点按开始均进入 playing，无页面脚本异常，每种环境仅请求一个 HTML。本地结果未覆盖公网证书、真手机 GPU、实际帧率或大陆网络。上线后需要重新验证。
