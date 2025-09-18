# 老祖母香鸡 · H5 推荐购买 MVP（Vercel + Stripe）

这是一个最小可运行的裂变推荐单页示例：
- H5 单页部署在 **Vercel**
- 支付用 **Stripe Checkout**
- 将 `?ref=推荐码` 透传到 Stripe `metadata`，再由 **Webhook** 读取并记账

> 适合先快速跑起来验证裂变效果。后续可接入 Supabase/Airtable 存储订单与奖励。

---

## 一、快速开始

### 1) 准备
- GitHub 账号（托管代码）
- Vercel 账号（托管前端与 Serverless）
- Stripe 账号（创建产品价格与收款）

### 2) 配置 Stripe
1. 在 Stripe Dashboard 创建一个商品价格，拿到 `price_xxx`
2. 安全页面创建 Secret Key，得到 `sk_live_xxx`（或测试环境 `sk_test_xxx`）
3. 配置 Webhook（事件：`checkout.session.completed`），拿到 `whsec_xxx`

### 3) 配置环境变量
在 Vercel 项目的「Settings -> Environment Variables」里添加：

- `STRIPE_SECRET_KEY`
- `STRIPE_PRICE_ID`
- `STRIPE_WEBHOOK_SECRET`
- `PUBLIC_SITE_ORIGIN`（你的站点域名，如 `https://yourname.vercel.app`）

### 4) 部署
1. 将本项目推到 GitHub
2. 在 Vercel 点击「New Project」导入仓库
3. 自动部署完成后，访问站点域名测试

---

## 二、使用方式

- 推广者分享链接：`https://你的域名/?ref=R8K3ZQ&camp=midautumn`
- 访问单页点击【立即购买】
- 服务器创建 Stripe Checkout Session，并将 `ref/camp` 写入 `metadata`
- 支付成功后，**/api/webhook** 收到事件，读取 `metadata`，进行奖励计算与记账（当前示例仅 `console.log`）

---

## 三、推荐与奖励（示例逻辑）
- 默认：返 5%，上限 $3/单
- 实操建议：
  - 仅记 **被推荐人首单**
  - 订单金额需 ≥ $10
  - 设置 **7 天冷静期** 后再入账可提现（退款将自动回收）
- 记账存储建议：接入 **Supabase**（Postgres）或 **Airtable**，建表：`users、orders、rewards、payouts`

---

## 四、本地开发（可选）
- `npm init -y && npm install stripe raw-body`
- 使用 `vercel dev` 或任意 Node 服务器工具本地调试
- Stripe Webhook 本地调试：`stripe listen --forward-to localhost:3000/api/webhook`

---

## 五、下一步扩展
- 绑定独立域名（Vercel -> Domains）
- 生成推广者专属二维码（内容为带 `?ref=` 的链接）
- 接入 Supabase 存储与后台报表
- 增加「我的奖励」页面与提现流程（先人工，后自动化）

---

## 目录结构
```
.
├─ index.html               # H5 单页（读取 ?ref，点击购买）
├─ api/
│  ├─ create-checkout.js    # 创建 Stripe Checkout Session（带 metadata）
│  └─ webhook.js            # 接收 Stripe Webhook，读取 ref 与金额
└─ vercel.json              # Vercel 路由与构建设置
```

祝上线顺利！
