# 英文评测站 — 部署说明（零投入）

站点名（暂定）：Vertical SaaS Guides。纯静态 HTML，无框架、无数据库，任何免费静态托管都能跑。

## 文件清单
- `index.html` 首页 + 3 篇指南入口 + How we compare
- `articles/shift-scheduling-software.html` 排班：Parim vs Deputy vs Planday（占位 `data-affiliate="parim"`）
- `articles/receipt-capture-software.html` 票据：Dext vs Hubdoc vs Expensify（占位 `dext`）
- `articles/job-management-trades.html` 工单：Tradify vs Jobber vs ServiceM8（占位 `tradify`）
- `resources.html` 设计资源页，供 Envato 申请（占位 `envato-elements` / `envato-market`）
- `about.html` / `disclosure.html`（联盟披露，PartnerStack+Impact）/ `contact.html` / `privacy.html` / `404.html`
- `styles.css`、`sitemap.xml`、`robots.txt`（SEO 基础：title/description/canonical/OG/JSON-LD/内链）

合规已内置：每篇顶部披露、厂商宣称标注（如 Dext 99% 标注为厂商说法）、无编造评分/实测/价格、价格一律引导查官网、联盟链接 `rel="sponsored nofollow"`。

## 部署三选一（都免费，不要买域名先）
1. **GitHub Pages（推荐）**：用户已有 GitHub 账号 yangcundong。新建公开仓库（如 `vertical-saas-guides`）→ 把本目录全部文件传到仓库根目录 → Settings → Pages → Deploy from branch `main` / root → 得到 `https://yangcundong.github.io/vertical-saas-guides/`。
   - 注意：子路径部署时相对链接已用相对路径，正常；canonical/sitemap 里的 `yangcundong.github.io/vertical-saas-guides` 要换成真实地址（见下）。
2. **Cloudflare Pages**：需注册 Cloudflare 账号（免费），Direct Upload 拖入本目录 zip 即可，得到 `*.pages.dev` 地址。
3. **Netlify Drop**：需注册 Netlify 账号（免费），拖拽部署，得到 `*.netlify.app` 地址。

自有域名是加分项非必需（PartnerStack 官方：网站须自有、能打开、能看出如何带来流量）。先免费子域名跑起来、申请通过、有收入再考虑买域名（约 ¥50–100/年，需用户批准花钱）。

## 上线后必做替换（申请前）
1. 全站把 `yangcundong.github.io/vertical-saas-guides` 换成真实域名/地址（canonical、sitemap、robots、JSON-LD、contact 邮箱）。
   命令示例：`grep -rl yangcundong.github.io/vertical-saas-guides . | xargs sed -i 's|yangcundong.github.io/vertical-saas-guides|yangcundong.github.io/vertical-saas-guides|g'`
2. `contact.html` 占位邮箱换成真实能收信的邮箱（审核会看）。
3. 浏览器逐页打开确认无死链、手机端表格可横滑。

## 申请顺序
1. 先上线站点（本说明）→ 再注册 PartnerStack（dash.partnerstack.com），Network 申请填真实站点 URL、location=China、流量如实填新站小流量，description 用 04-partnerstack/01 文件模板（删掉尚不存在的邮件列表/社媒说法）。
2. Network 通过后逐个申请 Parim / Dext / Tradify；批准后把占位 `href="#" data-affiliate="xxx"` 换成后台复制的 referral link（不要用跳转后 URL，影响追踪）。
3. Envato：envato.com/affiliates → Join Now 跳 Impact，先过 Impact 审核（约72小时，连接本站为渠道），再分别申请 Market / Elements / Placeit；批准后替换 resources.html 两个占位。
4. 收款卡点（最大）：PartnerStack 与 Envato/Impact 都按 PayPal 准备。用户本人先开 PayPal 个人卖家账户，并向 PayPal 中国客服确认联盟佣金可收、跨境收款人民币结算、评测站 URL 可作店铺 URL（话术见 04-partnerstack/00 文件）。三句确认前不要投入更多内容。

## 卡点汇总（需用户本人）
- 托管账号：GitHub 已有（推荐路线无需新注册）；Cloudflare/Netlify 需新注册。
- 发布到用户 GitHub 属于对外发布，须用户点头后由主代理执行（本包未自动部署）。
- PayPal 实名 + 客服三句确认；PartnerStack/Impact 注册与税务信息本人填。
- 域名：暂不买；要买时先报价格等批准。
