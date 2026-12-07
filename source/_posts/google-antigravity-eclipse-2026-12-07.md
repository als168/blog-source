---
title: "谷歌把 Antigravity 编程智能体带进 Eclipse：老牌 IDE 也能用上自主 AI 助手"
date: 2026-12-07
updated: 2026-12-07
tags:
  - 谷歌
  - Antigravity
  - Eclipse
  - AI编程助手
categories:
  - AI资讯
cover: https://xiaa.dpdns.org/file/1796605448259_google-antigravity-eclipse-2026-12-07.png
description: "谷歌 12 月 3 日宣布 Antigravity 扩展登陆 Eclipse Marketplace，Gemini 驱动的自主编程智能体正式进入这款老牌企业 IDE，安装三步就能用。"
---
Eclipse 的用户等到这一天了。12 月 3 日，谷歌开发者博客宣布，Antigravity 扩展正式上架 Eclipse Marketplace。装上之后，Gemini 驱动的自主编程智能体就直接住进了 Eclipse，不用再为了用 AI 换编辑器。

先说一句，Antigravity 不是代码补全那种小助手。谷歌的定位是自主智能体：你交代一个任务，它自己拆步骤、改代码、跑验证，中间遇到问题自己想办法。8 月份那一波，它先上了 VS Code、JetBrains 全家、Visual Studio、Xcode 和 Zed，Eclipse 是这次补上的一块——至少在主流 IDE 里，版图基本铺完了。

## Eclipse 这一版做了哪些贴合

最实在的是改代码的流程贴进了 Eclipse 自己的 Compare 编辑器。智能体给出的修改可以并排对照着看，接受、拒绝都能在行内点，改错了还能单步撤销，不用在聊天框和编辑器之间来回跳。

其次是终端。很多 Eclipse 用户是常驻终端的人，Antigravity 在聊天里敲 `@terminal`，就能把最近的命令、退出码、构建失败拉进来，出了错直接在原地修。

再有就是信任控制。扩展从第一天起就绑在 Eclipse 的工作区和文件夹信任机制上，面板会跟着 IDE 主题走，打开后默认停在编辑器右边。呼出也有现成的快捷键：macOS 是 Cmd+Option+E，Windows 和 Linux 是 Ctrl+Alt+K。

## 装起来就三步

Eclipse 里打开 Help > Eclipse Marketplace，搜 "Google Antigravity"，点安装、重启。登录用个人 Google 账号，或者用企业账号连公司的 Google Cloud 项目。谷歌在公告里点名了适用场景：Java、C/C++，还有云后端——基本就是 Eclipse 的老本行，企业里那些跑了很多年的项目。

有几件事公告里没提，也得说清楚。定价没说，支持哪些 Eclipse 版本没说，具体用的是哪个 Gemini 模型也没说，数据保留条款同样没提。这些要以官方文档和 Marketplace 页面实时显示为准，装之前先看一眼。

## 对 Eclipse 用户来说，意义不在多一个插件

企业里守着 Eclipse 的团队，项目、构建路径、快捷键都调了好几年，换编辑器的成本比装插件大得多。Antigravity 这次是直接住进来，而不是在门口喊你出去。

往大里看，AI 编程助手的竞争也在变。去年大家比的是谁的模型更聪明，今年比的是谁能钻进开发者已经在用的工具里。VS Code、JetBrains、Xcode、Zed、Eclipse——谷歌这张 IDE 的网，基本铺完了。

## 它到底能替你干多少活

公告里提了三个能力，值得展开说说。自主智能体编排，意思是你交代的目标不用拆成一步步的操作，智能体自己排计划、自己执行。交互式实施计划，是说它动手之前会先把计划亮出来，你看一眼，觉得方向不对可以先改，不用等它跑偏了再返工。后台子智能体沙箱，是让一些耗时的子任务在后台跑，主流程不被堵住。

这三个加在一起，指向的用法就不是"帮我补全这行代码"，而是"帮我把这个需求做完"。当然，公告是厂商自己的说法，实际效果还得装上之后自己试。我的建议是先拿一个不关键的小需求练手，比如给一个工具类补单元测试，或者把一段旧代码重构成新写法，看看它给出的计划靠不靠谱，再决定要不要交给它更重要的活。

## 谁最适合现在装

三类人可以优先试。第一类，企业里守着 Eclipse 老项目的 Java 开发者，项目本身离不开 Eclipse，AI 助手直接住进来是最省事的路。第二类，团队里已经在用 Antigravity 其他 IDE 版本的人，Eclipse 版补上之后，跨 IDE 的体验就齐了。第三类，对 AI 编程助手还在观望的人——装个扩展的成本比换编辑器低得多，试错成本小。

来源：Google Developers Blog《Bringing Google Antigravity to Your Eclipse IDE!》，2026 年 12 月 3 日，https://developers.googleblog.com/bringing-google-antigravity-to-your-eclipse-ide/