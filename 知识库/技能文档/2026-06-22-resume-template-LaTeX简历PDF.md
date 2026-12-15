---
type: note
title: "resume-template：不会 LaTeX，也能整一份干净简历 PDF"
source: 微信公众号
author: Github开源项目
url: https://mp.weixin.qq.com/s/evm393974IRd-rBi3N872Q
date: 2026-06-22
tags: [简历, LaTeX, resume-template, 开源项目, ATS]
source_url: "https://mp.weixin.qq.com/s/evm393974IRd-rBi3N872Q"
related:
  - "[[技能文档/2026-12-15-career-ops-AI求职Agent-岗位打分与简历定制-开源github甄选]]"
---

# resume-template：不会 LaTeX，也能整一份干净简历 PDF

## 简介

GitHub 项目 **celiobjunior/resume-template**（1.3k star），用 LaTeX 做专业干净的简历模板，但不需要懂 LaTeX。

## 使用方式

搭配 OpenAI Prism 编辑器：把 `resumes/en/resume.tex` 代码复制到 Prism，让 AI 帮你改姓名、经历、项目描述，直接下载 PDF。

## 亮点

- `/prompts/` 文件夹：专门帮你把工作经历 bullet points 写成更像简历语言
- FAQ 提醒：不建议在技术和国际岗位简历里放照片（可能影响 ATS 自动筛选）
- LaTeX 排版比 Word 更规整：对齐不歪、分页不炸、PDF 字体不变形

## 实用建议

> 改完之后自己得能讲明白。项目里写了 API、数据库、部署，面试时至少得知道数据怎么流、接口怎么拆、失败了日志去哪看。

## 相关归档

- [[技能文档/2026-12-15-career-ops-AI求职Agent-岗位打分与简历定制-开源github甄选]]：career-ops 求职 Agent 归档，其 `latex` / `latex-tex` 模式可把定制简历导出为 LaTeX/Overleaf，与本篇 LaTeX 简历模板互补。
