# SafeToCall

Read-only pre-transaction checks for AI agents on EVM chains (Ethereum, Base, Arbitrum One, Optimism, Polygon, BNB Smart Chain).

- Tokens: honeypot and rug pull signals (simulated buy/sell, taxes, owner powers to mint, pause or blacklist).
- Any contract or spender: recent proxy upgrades, queued timelock changes with ETA, who can change it.
- Verdict no_flags_found / caution / stop, with not_checked[] on every answer. Signed answers (POST /v1/verify).

Free remote MCP: https://safetocall.xyz/mcp (tool check_contract_before_send) · Paid HTTP API over x402 · Docs: https://safetocall.xyz/docs
Packages: npm `safetocall`, `n8n-nodes-safetocall`; PyPI `langchain-safetocall`, `crewai-safetocall`, `openai-agents-safetocall`,
`pydantic-ai-safetocall`, `agent-framework-safetocall`, `safetocall-mcp`.

Not an audit. Not financial advice.
