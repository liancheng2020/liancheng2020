# 你好，我是 liancheng

上海 · 7 年前端开发经验 · 现在做 AI 应用与研发自动化 · [个人网站](https://liancheng2020.github.io/)

我用 Vue 和 TypeScript 做界面，用 Node.js 和 Python 写服务，也把真机上踩过的坑整理成 AI 编程助手能复用的 Skill。

> **没等到结果，就算失败了吗？**<br>
> 同样是超时，在手机上可能把用户带错地方，在消息队列里可能让他收到两份日报。

### [微信小程序拉起 App](https://github.com/liancheng2020/wechat-mini-program-app-launch-skill) · 用户还没点「打开」，别急着跳应用宝

把 iOS 和 Android 真机调试经验写成 Skill。Android 浏览器弹出系统确认框时，监听 `blur` 暂停兜底；页面进入后台就取消跳转，重试前清理旧定时器。[查看 8 个真机验收场景](https://github.com/liancheng2020/wechat-mini-program-app-launch-skill/blob/main/wechat-mini-program-app-launch/references/reliability.md)

### [FeedRelay](https://github.com/liancheng2020/feedrelay) · 一份日报，别发两遍

采集 YouTube、RSS 和邮件，生成 AI 摘要后推送到微信或飞书。**没收到回执**，先核查，不盲目补发；**微信明确拒绝**，按整点重试，同一通道当天连续三次明确失败就暂停到次日。

### 两款 DeepSeek Harness 插件

- [余额哨兵](https://github.com/liancheng2020/dsh-balance-sentinel)：按 DeepSeek API 余额分两级预警，风险解除后发一条恢复通知。
- [AIHOT 雷达](https://github.com/liancheng2020/dsh-aihot-radar)：给 Agent 提供 AI 资讯查询工具，跟踪 Codex、Claude 等工具的额度重置事件。

---

**技术笔记** · [用大白话读懂 learn-claude-code 的 17 章教学源码](https://liancheng2020.github.io/learn-claude-code-notes-zh/) · [消息发出后没收到回执，应该重试吗？](https://liancheng2020.github.io/delivery.html)
