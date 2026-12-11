# Contributing to `codin.gg`

Thanks for taking an interest in `codin.gg`. Before opening an issue or pull request, keep our core engineering constraints in mind—we optimize aggressively for **longevity, auditability, and zero overhead**.

## Core Engineering Rules

1. **Zero Runtime Dependencies:** Production code relies strictly on native Web Platform APIs (Cloudflare Workers / Browser ESM / WebCrypto / Web Streams) or native Node.js built-ins (`node:test`, `node:assert/strict`, `node:fs`, `node:stream`, global `fetch`). PRs introducing third-party runtime packages or TypeScript build steps will be declined.
2. **Native ESM & `neostandard` Style:**
   - Pure ECMAScript Modules (`"type": "module"` / `.mjs` / `.js`).
   - Enforced [`neostandard`](https://github.com/neostandard/neostandard) formatting via ESLint flat config (`eslint.config.js`): 2-space indentation, single quotes, no semicolons, space before function parentheses (`function foo (bar)`).
3. **Deterministic Unit Tests:**
   - Every behavioral change or bug fix must include tests using native `node:test` and `node:assert/strict`.
   - Unit tests must run offline in milliseconds with mocked network/env bindings—never hit live external APIs during `node --test`.
4. **Small & Direct:** Prefer 50 lines of clear, protocol-level code over premature abstractions, wrapper classes, or configuration layers.

## Commits

We use **atomic, single-concern commits**; each commit must pass tests independently.

Start commit messages with **`adds`**, **`updates`**, **`changes`**, **`fixes`**, or **`removes`**, and reference open issues directly when applicable.

## Local Verification

```bash
node --test
npx eslint
```