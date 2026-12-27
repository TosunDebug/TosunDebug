# Muhammed Tosun · [Webboss](https://www.webboss.com.tr)

I build **SaaS products with Laravel, PHP and JavaScript** at Webboss. My work in sports technology includes [SporlaKal](https://www.sporlakal.com), which uses measurements to guide sports choices, and [Spor Asistan](https://www.sporasistan.com), which helps clubs track athletes’ development.

I also publish open-source tools for developers. [Laravel ContractGuard](https://github.com/TosunDebug/laravel-contractguard) checks Blade forms against your routes. FlowProof and linelapse are two more tools you can try below.

[**Try the linelapse demo**](https://tosundebug.github.io/linelapse/) · [**FlowProof on npm**](https://www.npmjs.com/package/@tosundebug/flowproof) · [Türkçe](https://github.com/TosunDebug/TosunDebug/blob/main/README.tr.md)

## Did the save actually work?

[FlowProof](https://github.com/TosunDebug/flowproof) lets you require a successful response, a confirmation message and the saved value after a reload in **one Playwright test attempt**. A green toast alone won't satisfy that contract.

Start in a fresh Node.js 24 project. The demo creates a new `flowproof-demo` directory and needs port 4173 free by default.

```sh
npm install --save-dev @tosundebug/flowproof@0.5.0 @playwright/test@1.66.1
npm exec --no -- flowproof-contracts init --demo
npm exec --no -- playwright install chromium
npm --prefix flowproof-demo test
```

[Read the example](https://github.com/TosunDebug/flowproof#quick-start-an-isolated-synthetic-demo) · [Inspect the evidence](https://github.com/TosunDebug/flowproof#reports-and-ci)

## How did this file change?

[![linelapse replaying the history of a repository as a map of files](https://raw.githubusercontent.com/TosunDebug/linelapse/main/docs/demo.webp)](https://tosundebug.github.io/linelapse/)

[linelapse](https://github.com/TosunDebug/linelapse) replays a repository's history in your browser. [Open a single file](https://tosundebug.github.io/linelapse/file.html) to follow the changes line by line. To try it in a local repository you trust, run `npx github:TosunDebug/linelapse`.

## More tools

| When you want to… | Start here |
| --- | --- |
| Check which Git state produced a JUnit or TAP report | [Test Evidence](https://github.com/TosunDebug/test-evidence) |
| Catch invalid CSV values and duplicate keys before import | [Import Preflight](https://github.com/TosunDebug/import-preflight) |
| Find Blade forms with missing routes or the wrong HTTP method | [Laravel ContractGuard](https://github.com/TosunDebug/laravel-contractguard) |
| Measure video brightness, detail and frame cadence locally | [Vision Ready](https://github.com/TosunDebug/vision-ready) · alpha |
| Coordinate tasks across parallel workers | [Agent Continuity](https://github.com/TosunDebug/agent-continuity) |
| See how many copies of each MCP server are running | [MCP Carpool](https://github.com/TosunDebug/mcp-carpool) · source preview |

**Bilingual setup guides** · [Codex](https://github.com/TosunDebug/gpt-6-3-astra-6-2-sol-guide) · [Claude Code](https://github.com/TosunDebug/opus-5-6-sonnet-5-6-guide)

If something breaks, open an issue in the relevant repository with a small example, your versions and the expected result. Please remove any private data. I use AI assistance in this work.

[Webboss](https://www.webboss.com.tr) · [SporlaKal](https://www.sporlakal.com) · [Spor Asistan](https://www.sporasistan.com) · Instagram [@webboss](https://www.instagram.com/webboss/) / [@sporlakal_](https://www.instagram.com/sporlakal_/)
