<p align="center">
  <a href="https://www.uncoil.dev"><img src="https://raw.githubusercontent.com/Uncoil-dev/Uncoil/main/docs/images/readme-banner.png" alt="Uncoil: see where your AI agent went wrong" width="100%"></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@uncoil.dev/sdk"><img alt="npm" src="https://img.shields.io/npm/v/@uncoil.dev/sdk?label=%40uncoil.dev%2Fsdk"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-black"></a>
</p>

# Uncoil TypeScript SDK

Trace your AI agent from Node.js. Uncoil records each run as one trace: every model call, tool call, retry, failure and cost, and marks the step where a run went wrong.

The SDK source lives in the main repository at [`packages/ts-sdk`](https://github.com/Uncoil-dev/Uncoil/tree/main/packages/ts-sdk). This repository is its public home on GitHub and holds no code of its own.

## Install

```bash
npm install @uncoil.dev/sdk
```

Requires Node 20 or newer.

## Send your first trace

1. Get a free API key. No card needed.

   ```bash
   npx @uncoil.dev/sdk login
   ```

   This signs you in from the terminal and saves the key to `.env.local`. You can also copy a key from the [API keys page](https://eu.cloud.uncoil.dev/dashboard/api-keys) and set `UNCOIL_API_KEY`.

2. Call `init()` once at startup.

   ```typescript
   import OpenAI from "openai";
   import { init } from "@uncoil.dev/sdk";

   init(); // traces every OpenAI and Anthropic call, no client wrapping

   const openai = new OpenAI();
   await openai.chat.completions.create({
     model: "gpt-4o-mini",
     messages: [{ role: "user", content: "Hello" }],
   });
   ```

3. Run your agent once. The trace shows up in the dashboard in seconds.

No trace? Run `npx @uncoil.dev/sdk doctor` in your project folder. It checks your key, region and network, then sends a test trace.

If Uncoil is unreachable, the SDK logs a warning and your agent keeps running.

## Docs

- [TypeScript SDK guide](https://www.uncoil.dev/docs/typescript)
- [Quickstart](https://www.uncoil.dev/docs/quickstart)
- [Integrations](https://www.uncoil.dev/integrations): Vercel AI SDK, LangGraph, Mastra, OpenAI Agents and more
- [Full SDK reference](https://github.com/Uncoil-dev/Uncoil/blob/main/packages/ts-sdk/README.md)

## Contributing

Open issues and pull requests in [Uncoil-dev/Uncoil](https://github.com/Uncoil-dev/Uncoil). The SDK only needs its own folder: run `npm ci` and `npm test` in `packages/ts-sdk`. See [CONTRIBUTING.md](https://github.com/Uncoil-dev/Uncoil/blob/main/CONTRIBUTING.md).

## Links

[Website](https://www.uncoil.dev) · [Live demo](https://www.uncoil.dev/demo/project) · [Python SDK](https://github.com/Uncoil-dev/uncoil-python) · [LinkedIn](https://www.linkedin.com/company/uncoil-dev) · [X](https://x.com/uncoil_dev)

## License

[MIT](LICENSE)
