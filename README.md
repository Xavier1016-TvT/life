# Life — 个人管理系统

单页应用：周历/日程、随手记、归物+记账。HTML + Tailwind CSS + 原生 JavaScript + CloudBase。

## CloudBase 环境

- 环境 ID：`life-d8gzn3qc19a023018`

## 本地运行

```bash
npx serve . -p 8766
```

## 部署到 CloudBase 静态托管

```bash
npx @cloudbase/cli login
npx @cloudbase/cli framework deploy
```

## 数据库集合

请在 CloudBase 控制台创建以下集合（如未自动创建）：

| 集合 | 说明 |
|------|------|
| `pm_items` | 归物本 |
| `pm_schedule_days` | 日程（按天） |
| `pm_notes` | 随手记 |
| `pm_expenses` | 记账 |

并开启**匿名登录**（Authentication → 匿名登录）。
