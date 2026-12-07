# REQ-2026-005：knife2 登录链（回溯性记档）

> 2026-10-20 刀2 批次（登录链落地日）未建 REQ 文档；本文 2026-12-07 GA 翻转批
> 回溯补建，内容凭家族档案 saas.md 在案记录与仓内交付物回写。

## 1. 范围与交付物

刀2 交付登录链（消费本家族 saas IdP）：

| 功能面 | 交付物 |
|---|---|
| M01.F04.I01 密码登录 | `src/corekit/use-auth.ts`（`/auth/login`，clientId=`saas-console` 家族 IdP） |
| M01.F04.I03 密码登录 UI | `src/pages/login/`（刀2 T4 交付；页面无测试义务，逻辑在 hook） |
| M01.F04.I06 登出 | `use-auth` logout（本地清理强制 + 服务端尽力而为） |
| M01.F03.I01/I02 我的租户成员/切换 | `src/corekit/use-tenants.ts`（切租户换发新 token） |
| M01.F01.I01 whoami | `src/corekit/api-client.ts` 会话态 + MeApi 消费 |

端点/DTO 只认 shared 契约生成物（`src/generated/`）；页面禁直调 `Taro.request`。

## 2. 验收

- **人工验收通过**（2026-10-20 刀2 收口：登录链 live 验收过——密码登录/会话/
  切租户 live 链路走通，消费本家族 saas IdP；家族档案 saas.md 在案记录；
  本句为 2026-12-07 GA 翻转批验收补记）。
- `python scripts/gate.py -p saas-identity-platform-miniprogram` exit 0
  （L5 不报 M01 段悬空）。
- `npx vitest run` 全绿（hook fnTest 挂 M01.F01/F03/F04 各锚）。
