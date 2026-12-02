# Bug Fix Reference: Sibling Sweep & Delivery Template

## 1. High-Frequency Bug Families (Root Cause + Sibling Sweep)

| 缺陷家族 | 常见表象 | 重点核查根因 | 同源横扫点 |
|---|---|---|---|
| **空值 / 不可变集合崩溃** | 特定字段为空时接口 500 / NPE | `Set.of(...)` / `List.of(...)` / `Map.of(...)` 传入 `null`，或未判空 `.get()` / `.trim()` | 同 Service 下其他状态/枚举判断、批量导入/批量处理入口 |
| **筛选与字典枚举错位** | 下拉选择条件后返回 `0` 条或忽略参数 | 前端传显示名（如中文状态）vs 后端查短码；表单字段 `tags` vs 读取 `tagId`；URL 查询参数未接入 `onMounted` | 列表顶部搜索、高级筛选抽屉、KPI 下钻、跳转传参目标页 |
| **假保存 / 仅改前端态** | 弹「成功」但 `F5` 刷新还原；批量操作发 0 请求 | 只 `push` 本地数组或弹 mock toast，未调后端 API；编辑抽屉回显/保存映射漏字段 | 星标收藏、快捷打标、批量操作、个人资料编辑、预览占位按钮 |
| **统计口径与同步计数漂移** | KPI 与下钻条数不一致；重复同步报 `补齐 2N` | `forStats` 与分页查询条件不同；前端按日期覆盖真实 `status`；`ON DUPLICATE KEY UPDATE` affected rows 被误算 | 顶部 KPI、Tab 角标、H5 分段计数、Web vs 移动端看板与导出 |
| **跨端身份割裂与半同步** | 端 A 完成操作后端 B 看不到，或 `portal-sso` 建空白号 | 两张独立主档未按实名/证件/手机号关联；桥接建单后缺反向回写 | Web 管理端 ↔ 移动端 H5 ↔ 客户端/小程序 状态流转、消息提醒、未读/已读计数 |
| **级联失效/删除与孤儿数据** | 主档删除/失效后下游显示默认值（如 `0` / `—`）仍可操作 | 删除/失效未级联终止或过滤下游任务、计划、预警、推送及门户绑定 | 所有引用主实体 ID 的子表、列表查询、H5 首页卡片 |
| **SQL 方言与干净库阻塞** | MySQL 8.0 迁移报错 `1064`；干净库缺字典无法建单 | 使用 MariaDB 语法（`ADD COLUMN IF NOT EXISTS`）；工作台硬编码地区而表单读空配置表 | 全部 `db/*.sql` 迁移脚本、干净库 `clean` 初始化与基础配置入口 |
| **表单回车重载与未捕获取消** | 日期框按回车页面重载；点确认框「取消」控制台报红 | `<el-form>` 缺 `@submit.prevent`；`await ElMessageBox.confirm(...)` 未 `.catch(() => {})` | 所有抽屉/弹窗表单、所有删除/下架/审批确认框 |

---

## 2. Concise Fix Delivery Table

Return this compact 5-column table in chat after applying and verifying fixes. For batch/QA-draft fixes or when archival is requested, save it under `{project-root}/business-docs/修复记录/{topic}-修复记录.md`:

```markdown
| 修复项 / 缺陷号 | 根因定位 | 改动文件 | 验证方式与结果 | 迁移 / 注意事项 |
|---|---|---|---|---|
| #1 <简述>（Txx） | <一句话根因> | [ServiceImpl.java#L10-L25](path/to/ServiceImpl.java#L10-L25) | 新增/运行 `<测试命令>` 通过；`npm run build` / `mvn test` 通过 | 无 / 需执行增量迁移 SQL；可交 `/business-logic-qa` 复测 `Txx` |
```
