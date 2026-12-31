---
name: clash-antigravity-node-probe
description: 在不改动用户正在运行的 Clash Verge 主配置、当前节点与订阅源的前提下，通过启动隔离双端口的 verge-mihomo 副实例，结合有效 Antigravity 登录态实测推理接口，精准筛选可用代理节点名单。当需要排查 Clash 节点能否实际调用 Antigravity 模型或更新可用节点清单时激活。
---

# Clash 节点 Antigravity 可用性隔离探测规范

Google 对 Antigravity 模型的地区与 IP 信誉拦截独立于常规网页连通性，不能按出口国家名或 `generate_204` 测速代替真实模型探测。

## 1. 强制安全与零干扰边界
- **严禁修改生产环境**：绝不改动用户正在运行的 Clash Verge 主配置文件、当前选中节点、TUN 状态或远程订阅源。
- **凭据绝对不落盘**：读取本机 Antigravity 登录态仅限在探测脚本内存中使用，严禁将任何 Access Token、Refresh Token、Cookie 或节点密码写入 JSON 结果、日志或控制台输出。
- **探测结束清理现场**：无论探测成功或异常退出（使用 `try...finally`），必须终止临时启动的副 `verge-mihomo` 进程，确认仅剩原有主进程。

## 2. 隔离 `verge-mihomo` 探测环境搭建
1. 复制用户现有运行时配置（如 `%APPDATA%\io.github.clash-verge-rev.clash-verge-rev\clash-verge.yaml`）及 `geoip.dat`、`geosite.dat`、`Country.mmdb` 到独立工作目录（如 `D:\MuseWorkspace\clash-test\`）。
2. 用正则修改副本配置使其与主 Verge 完全隔离：
   - 代理端口改用备用端口（如 `mixed-port: 17890`）；
   - 控制端口改用备用端口（如 `external-controller: 127.0.0.1:19090`，清空 `external-controller-pipe` 与 `secret`）；
   - 强制 `mode: global` 且关闭 `tun`（`enable: false`）。
3. 启动独立进程：`verge-mihomo.exe -d <独立目录>`，轮询 `http://127.0.0.1:19090/version` 就绪。

## 3. 可靠判据与基准校验（关键防坑）
- **为什么常规接口全部不可靠**：实测表明，在出口 IP 已被标记拒绝（如部分日本、香港、新加坡节点）的情况下：
  - `https://www.gstatic.com/generate_204` 正常通；
  - `antigravity.google` / `gemini.google.com` 页面返回 `200`；
  - 甚至带登录态请求 `loadCodeAssist` 和 `fetchAvailableModels` 也会返回 `200`。
- **唯一可靠判据（真实推理探测）**：
  - 通过 `PUT http://127.0.0.1:19090/proxies/GLOBAL`（`{"name": "<节点名>"}`）切换出口节点；
  - 走 `http://127.0.0.1:17890` 代理，携带内存中的有效登录态请求最小推理调用：  
    `POST https://daily-cloudcode-pa.googleapis.com/v1internal:streamGenerateContent?alt=sse`（轻量模型 + `maxOutputTokens: 1`）。
  - **可用**：`HTTP 200` 且返回包含 `candidates` / `response`。
  - **不可用**：`HTTP 400 FAILED_PRECONDITION`（`User location is not supported for the API use.`）或连接/认证超时拒绝。
- **先过基准再跑全量**：先实测已知好节点（如 `美国 02`、`GCP-India-Reality`）与已知坏节点（如 `日本 01`、`日本 02`）；**基准校验未全部吻合前禁止批量跑全量节点**。

## 4. 批量测试与结果输出
1. 先用 `/proxies/<节点>/delay` 对 `generate_204` 做初筛，直接剔除基础网络不通的节点以节省耗时。
2. 对连通节点逐一在独立副实例切换 `GLOBAL` 并执行推理探针，记录可用/不可用名单与延迟排序。
3. 将脱敏结果写入目标 JSON（如 `agy-nodes.json`，仅含测试时间、判据说明、`agy_ok`、`agy_bad`），清理临时进程后汇报。

## 5. 验收清单
- [ ] 已知好/坏基准节点在测试中 100% 符合预期判据。
- [ ] 全部 Google 连通节点完成覆盖（`agy_ok + agy_bad == 连通总数`）。
- [ ] 探测结果文件与输出日志中无任何 Token、Cookie 或节点敏感配置泄露。
- [ ] 临时 `verge-mihomo` 副进程已彻底关闭，主 Clash Verge 节点与运行状态未受任何影响。
