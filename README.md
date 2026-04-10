# 戴佐.skills

一个用于聊天场景的 Skill：从 QQ 聊天上文中提取核心关键词，并仅输出一个英文单词。

## 功能概述

- 从多轮 QQ 聊天文本中识别最重要的话题关键词
- 结合频次、语义相关性、最近上下文进行排序
- 最终输出严格为一个英文单词（小写）

## 项目结构

- [.github/skills/daizuo-skills/SKILL.md](.github/skills/daizuo-skills/SKILL.md)
- [.github/skills/daizuo-skills/references/output-contract.md](.github/skills/daizuo-skills/references/output-contract.md)

## 使用方式

1. 在 VS Code Copilot Chat 中触发该 skill（/daizuo-skills）。
2. 粘贴 QQ 聊天上文（可多行、中英混合）。
3. 获取输出结果：一个英文单词。

## 输出约束

- 仅一个英文单词
- 仅小写字母
- 不允许标点、空格、解释文本
- 推荐格式匹配：^[a-z]+$

当上下文无法稳定提取关键词时，兜底输出：chat

## 示例

输入：

明天产品评审，PPT 还没改完，下午继续对需求。

输出：

review

---

输入：

这个 bug 一直复现，先看日志再回滚。

输出：

debugging

## 适用场景

- 聊天消息快速打标签
- 上下文主题压缩
- 轻量意图归类入口

## 说明

当前版本聚焦于“单词级主题抽取”，不返回解释文本和多词短语，以保证输出稳定、可机读和便于下游流程接入。
