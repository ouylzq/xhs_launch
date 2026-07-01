# xhs-publish

小红书图文发帖 skill，面向本地 Qclaw/命令行 Agent，通过本地已登录浏览器辅助打开创作平台、学习点击流程、获取下游内容、询问定时时间并执行发布。

## 文件

- `SKILL.md`：skill 主定义和执行规范。
- `references/locator-architecture.md`：定位架构，定义多候选定位、操作校验和失败降级。
- `references/ui-automation-spec.md`：给 OpenClaw/Qclaw 的 UI 自动化规格，包含 DOM/视觉定位、等待条件和人工接管点。
- `references/learned-flow.md`：人工页面流程学习笔记，记录截图观察到的页面结构。
- `examples/locator-registry.json`：机器可读的元素定位注册表示例。
- `examples/content-payload.json`：下游助手内容协议示例。

## 注意

遇到登录、验证码、人机校验、风控或账号安全提示时，Agent 只暂停并请求用户手动处理，不做绕过。
