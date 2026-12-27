# Agent Note: 在本地校验 OpenRouter 修复后的工具参数键名

Status: implemented

[English](2026-12-27-openrouter-repair-schema.md) | 中文

## Problem

OpenRouter 可能将工具参数修复请求转发给 NVIDIA。其语法编译器遇到结构化响应 Schema 中的 `propertyNames` 就会返回 HTTP 400，模型无法修正参数（[#30450](https://github.com/CherryHQ/cherry-studio/issues/30450)）。

## Decision

使用 OpenRouter 时，`createAiRepair` 从传给 `Output.object` 的 Schema 中移除该关键字。遍历仅限于 Schema 节点，因此名为 `propertyNames` 的业务字段和字面量得以保留。本地校验仍使用工具的原始 Schema。

## Alternatives considered

仅凭模型 ID 无法可靠判断 OpenRouter 选择的上游。修改工具声明也无法影响单独生成的修复响应 Schema。

## Consequences

所有 OpenRouter 修复请求在生成阶段都失去这项约束，即使上游支持它。非法键名仍会被本地校验拒绝。其他供应商继续使用原始响应 Schema。

## Verification

- Regression — `pnpm test:main src/main/ai/tools/adapters/aiSdk/__tests__/repair.test.ts` 覆盖嵌套关键字、字面量、供应商隔离和非法键名。恢复原始请求会使两项断言失败。绕过本地校验会放过非法键名。
