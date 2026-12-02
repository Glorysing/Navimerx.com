# Navimerx.com

**[navimerx.com](https://navimerx.com)** is the official website of Navimerx (纳远), a one-stop cosmetic packaging and private label manufacturer in Foshan, China.

This repository is a project showcase only. It describes how the site was built and what it does. **The source code is private and is not published here.**

[中文说明](#中文说明) · [English](#english)

![Navimerx home page](screenshots/home-en.jpg)

---

## English

### At a glance

| | |
|---|---|
| Live site | https://navimerx.com |
| Languages | 10: English, 中文, Español, Français, Deutsch, Português, العربية (RTL), Русский, 日本語, 한국어 |
| Catalog | ~370 products: cosmetic packaging and private label finished products |
| Audience | Beauty brands worldwide, from start-ups to established brands |
| Built | November – December 2026 |

### Tech stack

- **Framework:** Next.js 15 (App Router) with React 19 and TypeScript
- **Database:** MySQL, with schema migrations that run automatically on start-up
- **Hosting:** Hostinger Node.js web hosting, auto-deployed from GitHub on every merge
- **DNS & edge:** Cloudflare DNS, Cloudflare Web Analytics, Cloudflare Turnstile (anti-spam)
- **Email:** business mailbox on the company domain, transactional mail over SMTP
- **Documents:** server-side PDF generation (catalogs, proforma invoices, quotations)
- **Images:** automatic WebP conversion and cache-busting file names
- **Typography:** Sora for Latin text; system fonts for Chinese, Japanese and Korean (fast, no large font downloads)

### Public website features

- **Apple-style layout:** generous white space, light grey cards and a full-width mega menu (Packaging, Private label, Solutions, About, Resources)
- **Product catalog:** packaging grouped into 6 families (bottles & jars, pumps & droppers, sprayers, tubes & pouches, makeup packaging, boxes & labels) and private label products grouped into 5 product lines; each product has its own page
- **Site search** across products in every language
- **10 languages**, including full right-to-left layout for Arabic (built with logical CSS properties). Visitors are never redirected automatically; a small card suggests their language instead
- **Dark theme:** follows the system setting, with a manual sun/moon toggle
- **Contact & inquiries:** contact page with form, Google Map, WhatsApp and WeCom (WeChat) buttons; a dedicated free-sample request page; a thank-you page after every submission
- **Downloadable PDF catalogs** for packaging and private label
- **News & guides:** 30+ news articles and 9 buyer guides, translated
- **Responsive** from phone to large desktop, with scroll reveal animations

### Customer order tracking

- Customers track an order **without an account**, using the order number from their proforma invoice plus their email
- Registered customers can sign in to see all past and current orders
- Clear stage timeline (sample confirmed → quoted → ordered → shipping → completed), available in all 10 languages and in dark mode

### Back office (internal, Chinese UI)

Everything the team needs to change is editable in the back office, without touching code:

- **Orders:** manual order entry, one stage bar from sample to delivery, production milestones, shipments and payments
- **Documents:** proforma invoice, commercial invoice and packing list generated as PDF
- **Quotations:** branded quotation PDFs in Chinese, English or bilingual, with product images, for each of the group's company brands
- **Multi-currency:** 160+ currencies with daily exchange rates, locked on each quotation
- **Catalog management:** packaging products, formulas, suppliers and customers
- **Site images:** upload and replace website photos; map location editable
- **Recycle bin:** deleted orders, products, formulas, suppliers and customers can be restored; only administrators can delete permanently
- **Staff & roles,** optional activity log, daily delay digest email
- Customer accounts require email verification plus administrator approval

### SEO and AI-agent readiness

- Per-language XML sitemaps and `hreflang` links
- Lowercase URLs with trailing slashes, single-hop 301 redirects for old links
- Structured data: organization, breadcrumbs, FAQ, news and guide articles
- [`/llms.txt`](https://navimerx.com/llms.txt): a plain-language summary of the company and site for AI assistants
- Every page is also available as **Markdown** (`Accept: text/markdown`, or add `index.md` to a page URL)
- A small **read-only MCP server** so AI agents can search the public catalog and look up company contact details
- `robots.txt` open to search engines and AI crawlers

### Screenshots

| | |
|---|---|
| ![Mega menu](screenshots/mega-menu.jpg) Mega menu | ![Packaging catalog in dark theme](screenshots/dark-theme.jpg) Dark theme |
| ![Chinese home page](screenshots/home-zh.jpg) 中文 | ![Arabic RTL home page](screenshots/home-ar-rtl.jpg) Arabic (right-to-left) |
| ![Packaging catalog](screenshots/packaging-catalog.jpg) Packaging catalog | ![Order tracking](screenshots/order-tracking.jpg) Order tracking |

<p align="center"><img src="screenshots/mobile-home.jpg" alt="Mobile home page" width="300"></p>

---

## 中文说明

**[navimerx.com](https://navimerx.com)** 是广东纳远国际有限公司（Navimerx）的官方网站。纳远位于广东佛山，提供化妆品包材和成品贴牌代工（OEM/ODM）一站式服务。

本仓库只做项目展示，介绍网站怎么搭建、实现了哪些功能。**源代码是私有的，不在这里公开。**

### 概览

| | |
|---|---|
| 网址 | https://navimerx.com |
| 语言 | 10 种：英、中、西、法、德、葡、阿拉伯（从右到左）、俄、日、韩 |
| 产品 | 约 370 款，包括化妆品包材和贴牌成品 |
| 搭建时间 | 2026 年 11 月至 12 月 |

### 技术栈

- **框架：** Next.js 15（App Router）、React 19、TypeScript
- **数据库：** MySQL，启动时自动迁移表结构
- **主机：** Hostinger Node.js 主机，GitHub 合并后自动部署
- **域名与边缘：** Cloudflare DNS、Cloudflare 网站分析、Cloudflare Turnstile 防垃圾验证
- **邮件：** 公司域名企业邮箱，SMTP 发送通知
- **单据：** 服务器端生成 PDF（产品目录、形式发票、报价单）
- **图片：** 自动转 WebP，换图自动换文件名防缓存
- **字体：** 英文用 Sora，中日韩用系统字体，加载快

### 官网功能

- **苹果风格版式：** 大留白、浅灰卡片、全宽下拉导航（包材、贴牌代工、解决方案、关于、资源）
- **产品目录：** 包材归为 6 大类，成品归为 5 条产品线，每款产品有独立页面
- **站内搜索**，各语言通用
- **10 种语言**，阿拉伯语完整从右到左排版；不按浏览器语言自动跳转，只用小卡片提示
- **深色主题：** 默认跟随系统，也可手动切换
- **联系与询盘：** 联系页表单、谷歌地图、WhatsApp 和企业微信按钮；免费样品申请页；提交后跳感谢页
- **可下载 PDF 目录**（包材、贴牌成品各一份）
- **新闻与指南：** 30 多篇新闻、9 篇采购指南，多语言
- **响应式**，手机到大屏都适配

### 客户订单追踪

- 客户**无需注册**，用形式发票上的订单号加邮箱即可查询
- 注册客户登录后可查看全部历史和进行中的订单
- 阶段进度清楚（样品确认 → 已报价 → 已下单 → 寄送中 → 已完成），支持 10 种语言和深色模式

### 后台（内部使用，中文界面）

凡是需要改的内容都能在后台改，不用动代码：

- **订单：** 手动录入，一条阶段条从样品走到交付，生产节点、出货、收款
- **单据：** 形式发票、商业发票、装箱单一键生成 PDF
- **报价单：** 集团各公司各自品牌的报价单 PDF，中文、英文或双语，带产品图片
- **多币种：** 160 多种货币，每日汇率，报价时锁定
- **资料管理：** 包材产品、配方、供应商、客户
- **网站图片：** 后台上传替换网站照片，地图位置可改
- **回收站：** 删除的订单、产品、配方、供应商、客户都能恢复，仅管理员可永久删除
- **员工和角色**、可选操作记录、每日延误汇总邮件
- 客户注册需邮箱验证加管理员审批

### SEO 与 AI 助手友好

- 每种语言独立 XML 网站地图和 `hreflang`
- 网址统一小写带斜杠，旧链接一步 301 跳转
- 结构化数据：公司、面包屑、常见问题、新闻和指南文章
- [`/llms.txt`](https://navimerx.com/llms.txt)：给 AI 助手看的公司与网站简介
- 每个页面都有 **Markdown** 版本（请求头 `Accept: text/markdown`，或网址加 `index.md`）
- 只读 **MCP 服务**，AI 助手可以搜索公开产品目录、查询公司联系方式
- `robots.txt` 对搜索引擎和 AI 爬虫开放

### 截图

见上方英文部分的截图。

---

© 2026 广东纳远国际有限公司 Navimerx. All rights reserved. Screenshots and text in this repository may not be reused without permission.
