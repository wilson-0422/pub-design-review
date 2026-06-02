# Design Review Hub

Design Review Hub 是一个面向策展设计、评审委员会和制作执行团队的合作管理平台，用来管理参评团队、提案方案、风险条款和评审记录。项目默认在容器中启动 PostgreSQL，同时保留测试切到 SQLite 的能力，方便继续沉淀复杂代码场景。

## 功能概览

- 登录认证与受保护页面跳转。
- 仪表盘集中展示合作状态、续签窗口和风险摘要。
- 列表页支持筛选、搜索和摘要面板。
- 详情页支持备注、状态流转和结构化信息查看。
- 新建页面带实时预览模块。
- JSON API 覆盖 dashboard、vendors、contracts、owners 等主要数据。
- 默认数据库：PostgreSQL。

## 默认账号

- 用户名：`clio`
- 密码：`design123`

## 目录结构

```text
app/
  routes/ or services/ 业务逻辑与路由层
  templates/           页面模板
  static/              前端样式与脚本模块
tests/                 测试目录
patch/                 rollout 导出的 patch 目录
```

## Docker 运行

```bash
docker build -t design-review-hub .
docker run --rm -p 8000:8000 -p 5432:5432 -p 2222:22 design-review-hub
```

## 说明

这个仓库使用中文 README，保留 `Dockerfile / repo / ssh_plugin` 外层结构。为了方便你后续直接上传表格，根目录额外提供 `prompts.csv`、`rule.md` 和 `repo.zip`。这一批 `wc-*` 项目没有预先初始化 `repo/.git`，但容器内仍然保留 `git` 依赖与后续 patch / diff 工作流所需的工程化能力；如果你后续需要正式采集依赖 git 现场的任务，可以再自行补充初始化。
