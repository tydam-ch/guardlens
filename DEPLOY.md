# 部署说明

本目录是可直接部署的静态站点（纯 HTML，无后端依赖）。

## 一、免费托管（三选一，均无需备案）

### A. GitHub Pages（推荐，配合发布通道）
1. 新建仓库 `guardlens-site`，勾选 Public。
2. 把本目录内容推到仓库根目录。
3. Settings → Pages → Source 选 `main` 分支 `/ (root)`。
4. 得到 `https://<用户名>.github.io/guardlens-site/`。
5. 把该地址填回 `config/config.json` 的 `site_base_url`。

### B. Cloudflare Pages
1. dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets。
2. 直接上传本目录。
3. 得到 `https://<项目名>.pages.dev`。

### C. Surge.sh（一条命令）
```bash
npx surge ./site <你的邮箱>
```
首次会要求设置密码，之后再部署只需 `npx surge ./site`。

## 二、试检功能需要后端

静态站只有页面，试检接口（`/api/free-scan`）需要本机服务：
```bash
python run.py serve
```
如需公网试检，把 `guardlens/web.py` 部署到任意 Python 主机（Railway / Render / 阿里云轻量 / 腾讯云轻量），
并把静态站的 `scan.html` 中的 `API` 常量指向它。

## 三、发布通道状态

已配置：github_pages
未配置：devto、hashnode、mastodon、telegram、wecom、email

未配置的通道不会发布，内容会落盘到 `out/pending/`，可手动复制发布。
配置方式见项目根目录 `README.md` 的「获客通道配置」一节。

## 四、注意事项

- 静态站不含任何收款信息；收款码由后端 `/pay/<订单号>` 页面托管，不进版本库。
- `robots.txt` 已禁止抓取 `/pay/` 与 `/deliver/`，避免订单页被索引。
- 落地页不得出现「保证过审」「稳赚」等表述（广告法与平台规则风险）。
