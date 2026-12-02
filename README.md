# Business Logic Fix

面向 Codex / Agent 的根因定位与安全修 Bug 技能。既可**完全独立使用**（直接贴报错堆栈、现象描述、截图或控制台日志即可排查修复），也可衔接 `business-logic-qa` 产出的 7 列测试底稿与 `business-logic-review` 产出的 `{topic}业务梳理.md` / `{topic}测试矩阵.md`，自动同源横扫多端相同缺陷模式、拦截业务规则歧义、补充回归测试并验证构建后交付。

同系列闭环技能：
- [`business-logic-review`](https://github.com/VipMason/business-logic-review)：业务梳理 + 离线流程图 + 启动部署说明 + `{topic}测试矩阵.md`
- [`business-logic-qa`](https://github.com/VipMason/business-logic-qa)：双轨 QA 验证、环境护栏、7 列底稿、复测模式与精准回写
- [`business-logic-fix`](https://github.com/VipMason/business-logic-fix)：独立或按底稿排查根因、多端同源横扫、规则歧义门禁、回归测试与构建验证

## 核心原则

- **独立优先，按需关联**：不强依赖上游文档；若目标项目 `{project-root}/business-docs/业务梳理/` 或 `business-docs/测试底稿/` 中已有 `{topic}业务梳理.md`、`{topic}测试矩阵.md` 或 7 列测试底稿，会自动读取对齐 `S/R/Q/T` 编号与已确认口径（兼容旧项目 `docs/` 回退读取）。
- **治根因 + 同源横扫**：不只在前端遮盖后端 500，修复一处同时排查 Web、H5、小程序或同 Service 兄弟入口的同类隐患。
- **业务规则歧义门禁**：技术缺陷（如 `Set.of(null)` 崩溃、过滤字段传错、SQL 方言 `1064`）直接修；遇到未拍板的产品规则、级联删除策略或权限边界冲突先停下给出选项确认。
- **验证与归档**：必须实际运行新增/相关回归测试与编译构建命令，不凭肉眼宣称「已修复」；批量或按底稿修复时默认归档 5 列修复记录到 `{project-root}/business-docs/修复记录/{topic}-修复记录.md`，并列出 `#N` / `Txx` 交回 `$business-logic-qa` 定向复测确认。

## 安装与使用

需要支持本地技能的 Codex（或兼容 Agent 工具）与 Git（本技能自身无需额外配置数据库、环境变量或 API 密钥）。

```powershell
# 方式 A：通过 skills CLI 安装
npx skills add VipMason/business-logic-fix

# 方式 B：克隆到 Codex 本地技能目录
git clone https://github.com/VipMason/business-logic-fix.git "$env:USERPROFILE/.codex/skills/business-logic-fix"
```

在目标项目聊天里直接调用 `$business-logic-fix`：

> 使用 $business-logic-fix 排查并修复订单批量结算报 500 的问题，顺便检查其他批量接口并补单元测试。

或按 QA 测试底稿分批修复：

> 使用 $business-logic-fix 按测试底稿修复 P0 缺陷，修完先运行测试和构建再告诉我复测项。

已有 Git 克隆可使用 `git pull --ff-only` 更新。

## 证据与隐私

技能按任务分析代码与测试输出；请勿在提交记录、迁移说明或对外交付的修复报告中暴露真实数据库密码、密钥或可识别的用户数据。

从 [SKILL.md](SKILL.md) 查看执行流程，从 [fix-checklist.md](references/fix-checklist.md) 查看高频缺陷家族与 5 列交付模板。

## 版本记录

- **v0.1.1** · 默认读取与归档路径统一对齐到 `{project-root}/business-docs/`（读取 `业务梳理/` 与 `测试底稿/`，批量或按需归档至 `修复记录/`）。
- **v0.1.0** · 首个公开发布版本：支持独立排查与测试底稿消费、同源横扫、业务规则歧义门禁、数据库方言与存量兼容检查、回归测试补全及构建验证。
