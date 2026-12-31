---
name: codebase-security-audit
description: 按 14 类常见漏洞清单审计代码库：暴露的管理路由、IDOR、前端 API 密钥、客户端价格信任、负数数量、未验签支付回调、优惠券复用、注册提权、登录/OTP 限流缺失、提示注入、XSS、不安全文件上传、暴露的 .env/.git、SQL 注入。当用户要求安全检查、上线前自查或排查上述任一类问题时使用。
---

# 代码库安全审计（14 类漏洞清单）

来源：LINUX DO 汇总帖 https://linux.do/t/topic/3454118 第 5 条（suraj_sharma14）。只审用户自己的代码库；每类都要给“在代码哪里、怎么修”，没有证据不下结论。

```text
audit this codebase for these 14 vulnerabilities: exposed admin routes, IDOR, API keys in frontend code, client-side price trust, negative quantities, unverified payment webhooks, coupon reuse, role escalation at signup, missing rate limits on login and OTP, prompt injection, XSS in user fields, unsafe file uploads, exposed .env or .git and SQL injection. for each one, show me where it exists in my code and how to fix it.
```

## 逐类查法

1. **暴露的管理路由**：枚举 admin/管理端点，确认服务端鉴权与角色校验，不只靠前端藏入口。
2. **IDOR**：凡按 id 取资源的接口，确认校验了资源归属/权限，而非只校验登录。
3. **前端 API 密钥**：搜前端代码与构建产物里的 key/token/secret；只允许公开的 publishable key，私钥一律移服务端。
4. **客户端价格信任**：下单金额、折扣、运费必须服务端按商品与规则重算，不信请求体里的价格。
5. **负数数量**：数量、金额、积分等数值字段服务端校验下限与类型，防负数下单/退款套利。
6. **未验签支付回调**：webhook 必须验签（且用原始请求体）、校验金额与订单状态、防重放。
7. **优惠券复用**：核销要原子化（状态流转加锁/唯一约束），查并发下同一券多次使用。
8. **注册提权**：注册接口不许客户端传 role/is_admin 等字段并落库，白名单字段赋值。
9. **登录/OTP 限流**：登录、验证码发送与校验都要限流与锁定策略，防爆破与短信轰炸。
10. **提示注入**：用户输入进 LLM 提示时做隔离与权限收敛，模型输出不直接当命令/查询执行，工具调用要白名单与参数校验。
11. **XSS**：用户字段输出默认转义，富文本走白名单清洗；查 dangerouslySetInnerHTML / v-html 等直出点。
12. **不安全文件上传**：校验类型（内容嗅探不只看扩展名）、大小、存储位置与访问权限，防可执行文件与路径穿越。
13. **暴露的 .env/.git**：确认部署产物与静态目录不含 .env、.git、备份文件，Web 服务器拒绝访问隐藏文件。
14. **SQL 注入**：全部查询参数化，查字符串拼接 SQL 与动态排序字段白名单。

## 交付口径

- 按类给结论：命中（文件:行号、利用条件、修复改法）、未命中（查了什么）、不适用（为什么）。
- 修复优先给最小改动；涉及鉴权/支付的改动先说明影响面再动手，改完跑相关测试。
- 发现真实泄露的密钥：只报告位置与轮换建议，不把密钥值抄进报告或聊天。

## 出处

- suraj_sharma14：https://x.com/suraj_sharma14/status/2131313038560989213
- 汇总帖：https://linux.do/t/topic/3454118
