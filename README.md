<div align="center">
  <img src="./Logo.gif" alt="Seb4Ez" width="540" />
</div>

<p align="center">
  Building deterministic AI tooling, MCP servers, and reliable open-source software.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-111111?style=flat-square&logo=python&logoColor=F3E5C8" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-111111?style=flat-square&logo=typescript&logoColor=F3E5C8" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-111111?style=flat-square&logo=nodedotjs&logoColor=F3E5C8" alt="Node.js" />
  <img src="https://img.shields.io/badge/SQLite-111111?style=flat-square&logo=sqlite&logoColor=F3E5C8" alt="SQLite" />
  <img src="https://img.shields.io/badge/Docker-111111?style=flat-square&logo=docker&logoColor=F3E5C8" alt="Docker" />
</p>

---

Hey, I'm **Seb4Ez**. I mostly work in Python and TypeScript, building lightweight guardrails for LLM workflows and contributing bug fixes to open-source agent and backend projects.

### Projects

- **[astgate](https://github.com/seb4ez/astgate)** — Zero-dependency structural diff gate for Python and TS/JS repos ([PyPI](https://pypi.org/project/astgate/)). Flags weakened tests, swallowed exceptions, and hook bypasses in agent edits. Full AST checks are Python-only; TS/JS support covers a structural subset.
- **[rattlegate](https://github.com/seb4ez/rattlegate)** — Zero-dependency C11 static auditor, contract-diff gate, and stdio MCP server for Anthropic Rattle repos. Exports SARIF 2.1.0 and SHA-256 manifests read-only (POSIX).
- **[jevguard](https://github.com/seb4ez/jevguard)** — Zero-dependency Python runtime for deterministic decision caching (SHA-256 + SQLite) and uncertainty calibration.
- **[jevguard-mcp](https://github.com/seb4ez/jevguard-mcp)** — Stdio MCP server wrapping JevGuard for Claude Desktop, Cursor, and LibreChat.

### Open Source

Some recent merged work upstream:

- **[elizaOS/eliza](https://github.com/elizaOS/eliza)** — Fixed unrendered i18n template literals in account settings ([#30677](https://github.com/elizaOS/eliza/pull/30677)) and hardened CI cleanup scripts ([#30219](https://github.com/elizaOS/eliza/pull/30219)).
- **[Lilly-Protocol/lily-sdk](https://github.com/Lilly-Protocol/lily-sdk)** — Wired `validateResponses` into `SystemClient.health` ([#510](https://github.com/Lilly-Protocol/lily-sdk/pull/510)) and expanded validation test coverage ([#430](https://github.com/Lilly-Protocol/lily-sdk/pull/430)).
- **[cobanov/awesome-jev](https://github.com/cobanov/awesome-jev)** — Added `jevguard-mcp` to the ecosystem list ([#97](https://github.com/cobanov/awesome-jev/pull/97)).
