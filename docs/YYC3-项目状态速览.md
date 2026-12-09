# YYC³ 项目状态速览（一图看懂）

> 更新于 2026-12-10　|　用途：记不起来项目状态时，打开这页 30 秒找回全貌
> 前版（2026-10-29 三线拓扑）已随分仓合流过时，本版为单线终态；历史版可在 git 历史中找回
> 详细论证：《[YYC3-真实测试报告-20261112](./YYC3-真实测试报告-20261112.md)》（含 23 轮补记）· 《[YYC3-AI-PAI-深度审核总结与建议-20261029](./YYC3-AI-PAI-深度审核总结与建议-20261029.md)》（历史）

---

## 30 秒版（三句话）

1. **单仓单主线**：`YYC-Cube/YYC3-PAI-AI` ＝ React 应用仓（pai.yyc3.vip），**main 即生产**；Python 平台 ＝ `YYC3-Pai-Platform` 独立仓（pai-ai.yyc3.vip），互不共享 CI。
2. **终态基准（2026-12-10）**：main@`0665242e` ＝ **v1.0.0 已发版**——4370 测试 / coverage 81.79/70.64/80.16/83.20（阈值 80/70/80/80）/ audit 0C·0H / 双站 200 / MIT。
3. **日常风险集中在依赖 bot**：大版本 bump 一律先审导出面再合（先例：react-resizable-panels 4.x 炸穿 CI 后回 pin）；overrides 双声明（package.json + pnpm-workspace.yaml 两处同改）。

---

## 当前终态卡（2026-12-10）

| 维度 | 值 |
|---|---|
| main | `0665242e` ＝ tag `v1.0.0`（2026-12-10 发版） |
| CI | push 全形态 **6/6**（Lint/Unit/Build/Audit/E2E/Deploy）＋ Release job 于 v1.0.0 首跑 ✅ |
| 测试 | **4370 用例 / 211 文件**（含 3 CI 环境跳过） |
| 覆盖率 | **81.79 / 70.64 / 80.16 / 83.20**（阈值 80/70/80/80） |
| 安全 | audit **0 critical / 0 high**（2 moderate 未阻断）；open alerts 2（moderate） |
| 线上 | pai.yyc3.vip 200 · pai-ai.yyc3.vip 200 |
| 治理 | MIT · 20 topics · 描述已修正（原 Next.js 表述失实） |

---

## 本日双修（2026-12-10，PR #34/#35）

1. **react-resizable-panels** 被 Dependabot 升 4.21.0（API 全重写）炸穿 CI tsc → **回 pin 2.1.7**（勿适配 v4）。
2. **12 月 advisory 波**：cross-spawn `7.1.2` / tar `8.1.6` / ws `8.23.1` overrides ＋ dompurify `^3.5.1` 双声明升级，audit 1C/26H → **0/0**。

---

## 随时自查（复制即用）

```bash
git fetch origin && git log --oneline -1 origin/main      # 远程主线位置
gh run list --repo YYC-Cube/YYC3-PAI-AI --workflow=ci.yml --limit 3   # 判绿必须 --workflow 过滤（Dependabot 定时任务会混入）
gh pr list --state open                                    # 依赖 bot 队列
curl -s -o /dev/null -w '%{http_code}' https://pai.yyc3.vip/
gh api "repos/YYC-Cube/YYC3-PAI-AI/dependabot/alerts?state=open" --jq 'length'
```

---

## FAQ（新会话最容易懵的五个问题）

**Q1：找不到旧仓 `YYC3-PAI`？**
2026-10-15 已删除（无重定向）。一切内容都在 `YYC-Cube/YYC3-PAI-AI`。

**Q2：Python 平台在哪？**
独立仓 `YYC-Cube/YYC3-Pai-Platform`（pai-ai.yyc3.vip），与本品无共享 CI。历史拓扑（三线合流论证）见深度审核报告 20261029。

**Q3：`ai-pai.yyc3.vip` 为什么不是本品的域名？**
被个人账号 Pages 占用的历史遗留；解绑步骤在旧版速览（git 历史可找回）。

**Q4：Dependabot 大版本 bump 怎么处理？**
先查导出面（`npm pack` 解开看 `export` 列表）；shadcn 包装层按旧 API 命名空间访问是惯用形态。安全收口类走 overrides；破坏性重写类**回 pin 是正解**（先例：resizable-panels），适配留给专项。

**Q5：commit/push 被本地钩子拦？**
Mimosa：commit 信息勿含源码文件名（依赖名安全）；低危提示不阻断但须向用户转达。workflow 改动若 OAuth scope 受限走 SSH push。
