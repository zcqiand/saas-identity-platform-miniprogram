# 更新日志

格式照 `v<MAJOR>.<MINOR>.<PATCH>-<YYYYMMDD>`（tag 即放行：全量回归绿后打 tag）。

尚无 tag。

## [Unreleased]

- chore(tree): knife1-4 批 GA 翻转 59 行（2026-12-07 人裁批，mirror 免批类③ GA 翻转）——
  REQ-2026-003/004 验收节补记「人工验收通过」（凭 2026-10-20 live 探针收口记录，家族档案
  saas.md 在案）+ 回溯补建 REQ-2026-005-knife2-login-chain.md（M01 行验收锚）。
  翻 47 I 行 + 11 F 行 + M01 模块行 开发中→已上线；M04.F04.I03 菜单详情不翻
  （getSysMenu 本仓零消费，UI 走列表数据编辑）；M00.F02.I07 保持规划随 shared。
  机器证据：trace 46/48 I 行全锚（trace_cmd 产出）+ 登录页在 src/pages/login/。
  门 L0-L5 全绿 exit 0（软告警 95 条=GA 翻转预期形状，维护约定「警告不阻断」）。
  兄弟仓注记：双家族 miniprogram 的 lab 侧（lab-management-system-miniprogram）树仅
  3 行立项态，不在本批范围。

- chore(rename): 系统显示名统一（suite 全家族批）——「实验室管理系统」→「建筑工程实验室管理系统」；「身份平台」名称位（标题/品牌/包描述/UI 标签）→「SaaS 多租户多应用身份平台」，行文短称保留。同批兄弟仓同节奏提交。
