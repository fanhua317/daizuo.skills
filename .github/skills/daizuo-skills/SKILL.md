---
name: daizuo-skills
description: 'Extract the key topic from QQ chat context and output exactly one English word. Use when users ask to extract keywords from previous QQ messages, summarize recent chat context, or respond with a single-word topic.'
argument-hint: 'Paste QQ chat context or recent messages.'
user-invocable: true
---

# DaiZuo Skill (戴佐.skills)

## Purpose
- Extract the most important keyword from QQ chat context.
- Return exactly one English word as the final answer.

## When To Use
- The user asks to extract a keyword from previous QQ messages.
- The user asks for a one-word summary of chat context.
- The user needs a compact topic tag from conversation history.

## Input Expectations
- Input can be multi-line QQ chat text.
- Messages may include emojis, punctuation, or mixed Chinese/English.
- The latest messages should be weighted more than old context.

## Procedure
1. Read the full provided chat context and identify topic-bearing words.
2. Remove filler words, greetings, and pure emotional reactions.
3. Rank candidate topics by frequency, intent relevance, and recency.
4. Pick the single most salient topic and map it to one English word.
5. Enforce the final response format from [output contract](./references/output-contract.md).

## Selection Rules
- Prefer concrete nouns over vague adjectives.
- If there is a clear action-centered intent, a verb is allowed.
- If multiple topics tie, choose the one most related to the latest user intent.
- If context is too weak or fully ambiguous, output: chat

## Examples
- Context: "明天产品评审，PPT 还没改完，下午继续对需求" -> Output: review
- Context: "周末一起打球吗？球鞋我已经买好了" -> Output: sports
- Context: "这个 bug 一直复现，先看日志再回滚" -> Output: debugging

## Hard Constraints
- Output only one English word.
- Use lowercase letters only.
- Do not output punctuation, spaces, code fences, explanation, or extra text.
