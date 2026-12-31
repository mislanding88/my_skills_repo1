---
name: codebase-100x-refactor
description: 用激进目标逼出代码库的性能、体积、测试与不变量改进，并盘点隐式状态机。当用户说“100x 提速”“删一半代码”“把修过的 bug 都变成测试”“找隐式不变量/状态机”，或要求对现有代码库做大胆重构审计时使用。
---

# 代码库 100x 重构审计

来源：LINUX DO《年底了，盘点一下今年个人收藏的“神级”开发相关的提示词》https://linux.do/t/topic/3454118 第 1 条（poteto）、第 3 条（Voxyz_ai），原文链接见文末。短句是触发器，不是字面指标：目标是逼模型跳出“小修小补”，先找结构性机会，再用证据收敛到可落地的改动。

## 1. 四个触发句（按需单用，不要一次全跑）

```text
make this 100x faster
delete half the codebase without breaking anything
turn every bug we've ever fixed into a property test
find all implicit invariants, formally prove them or find counterexamples
```

执行口径：
- **100x 提速**：先 profile 找热点与算法/IO/缓存层面的结构性浪费，给出数量级估算与验证方法；没有基准数据不许声称提速倍数。
- **删一半代码**：先盘点死代码、重复实现、可被标准库/框架替代的自研逻辑；每处删除都要有“无消费者”的证据（引用搜索 + 测试通过），删完跑全量相关测试。
- **bug 转 property test**：从 git 历史/issue 里找已修复 bug，提炼成性质（不变量）而非单个用例，补 property-based test 并确认它能复现旧 bug（在修复前代码上失败）。
- **隐式不变量**：列出代码默认假设（排序、非空、状态互斥、金额非负等），逐条给证明思路或构造反例；反例成立的，补断言/校验/测试。

## 2. 隐式状态机盘点

```text
Find all of the implicit state machines in my app. Make the best decision that will elevate all three: the user experience (UX), developer experience (DX), and agent experience (AX) always, without breaking anything.
```

1. 找散落在布尔标志、状态字符串、条件分支里的隐式状态机，画出状态与转移（含非法转移现在靠什么拦住）。
2. 每台状态机给出显式化方案（枚举/状态类型/转移表），评估对 UX、DX、AX 三者的影响，不只看代码整洁。
3. 改动以不破坏现有行为为界：先补刻画测试（characterization test）锁住现状，再迁移。

## 3. 交付与边界

- 先出审计清单（机会、证据、预估收益、风险），大改动等用户拍板；小而确定的删除/补测可直接做。
- 不为凑“删一半/100x”的字面数字牺牲可读性或引入新依赖；达不到就如实说结构上限在哪。
- 汇报附验证结果：基准前后数据、删除行数与无消费者证据、新增测试及通过情况。

## 出处

- poteto：https://x.com/poteto/status/2126754224843473374
- Voxyz_ai：https://x.com/Voxyz_ai/status/2119444845890617507
- 汇总帖：https://linux.do/t/topic/3454118
