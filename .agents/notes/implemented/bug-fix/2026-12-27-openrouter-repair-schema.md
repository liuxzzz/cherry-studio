# Agent Note: Validate OpenRouter tool repair keys locally

Status: implemented

English | [中文](2026-12-27-openrouter-repair-schema.zh.md)

## Problem

OpenRouter can route a tool repair to NVIDIA. Its grammar compiler rejects `propertyNames` in the structured response schema with HTTP 400 before the model can correct the arguments ([#30450](https://github.com/CherryHQ/cherry-studio/issues/30450)).

## Decision

For OpenRouter, `createAiRepair` omits the keyword from the schema sent to `Output.object`. It visits only schema positions, preserving fields named `propertyNames` and literal values. Local validation still uses the original tool schema.

## Alternatives considered

The model ID cannot reliably identify the upstream selected by OpenRouter. Changing tool declarations would leave the separate repair response schema untouched.

## Consequences

All OpenRouter repairs lose this generation constraint, even on routes that support it. An invalid key still fails local validation. Other providers keep the original response schema.

## Verification

- Regression — `pnpm test:main src/main/ai/tools/adapters/aiSdk/__tests__/repair.test.ts` covers nested keywords, literal values, provider isolation and invalid keys. Restoring the original request breaks two assertions. Bypassing validation lets an invalid key through.
