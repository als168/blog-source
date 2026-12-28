---
title: "GitHub 密钥扫描升级：Anthropic 的 OAuth 令牌，推送时就会被拦下"
date: 2026-12-28
updated: 2026-12-28
tags:
  - GitHub
  - Anthropic
  - 密钥安全
categories:
  - AI资讯
cover: https://xiaa.dpdns.org/file/1798419449315_github-secret-scanning-anthropic-oauth-2026-12-28.png
description: "GitHub 12 月 26 日更新密钥扫描，新增 Anthropic OAuth 三类令牌检测，开启推送保护的仓库会默认拦截，公开仓库免费。"
---
用 Claude 写代码的人，电脑里多半躺着几串登录令牌。平时没事，一旦误提交进仓库，麻烦就大了。GitHub 这次更新，堵的就是这个口子。

12 月 26 日，GitHub 在官方更新日志里宣布，密钥扫描新增几类检测：Anthropic 的 OAuth 令牌和客户端密钥、Baseten 的 API 密钥、LogicMonitor 的 SCIM 令牌，还有 Stone Pagamentos 的交易类 API 密钥。仓库里出现这些东西，扫描会发提醒。

关键在后半句。Anthropic 的三类——访问令牌、刷新令牌、客户端密钥——被列进了推送保护的默认名单。也就是说，仓库只要开着推送保护，提交里带了这类令牌，推送当场被拦，根本进不了远程仓库。这和事后提醒是两回事：提醒时密钥已经公开了，拦下时还没有。

费用方面，官方写得很清楚：公开仓库免费；组织名下的私有和内部仓库，需要 GitHub Secret Protection。没开推送保护的仓库，这次更新不会替你自动打开，这点别误会。

还有个细节：Baseten 的密钥如果出现在公开仓库，GitHub 会通过合作伙伴计划通知 Baseten，方便对方吊销或轮换。Anthropic 是否走同样的通知渠道，官方日志里没写，我就不替它下结论了。

我的建议很简单：今天花一分钟，去自己常推代码的仓库设置里看一眼，推送保护到底开没开。尤其是用 AI 工具登录过账号、又习惯把整个项目目录一把提交的人。工具越顺手，配置文件越容易被顺手带上。

也别拿真令牌去测试拦截效果。想验证，看设置状态就够了。真被拦下时，先把密钥从所有相关提交里清掉，再去对应平台轮换一遍，顺序别反。

顺带说一句，这次新增的不全是 AI 公司的。Baseten 是做模型推理托管的，LogicMonitor 和 Stone Pagamentos 跟 AI 没什么关系。GitHub 把它们放在同一次更新里，说明密钥扫描的覆盖面一直在往外扩，你用的服务越多，被覆盖到的概率越大。

对普通开发者来说，真正要改的习惯只有一个：令牌和代码分开放。登录工具生成的凭据文件，不要和项目放在同一个目录里随手提交。分开放，扫描只是最后一道保险；混在一起，再好的扫描也有漏网的时候。

来源：GitHub 官方更新日志《Secret scanning adds Anthropic and Baseten detectors》（2026-12-26 发布，2026-12-28 核对）。