# SafeToCall

Contracts can change after you approve them. Before an AI agent or a wallet sends, SafeToCall reads a smart contract or token: was the code replaced in the last 7 days, who can change it, and is a change waiting. For tokens it also reads what the owner can do, such as minting or pausing. You give it a chain and an address. It answers `no_flags_found`, `caution` or `stop`, with the reason and a `not_checked` list.

It is read-only. The service never receives your wallet key and never sends a transaction. A `stop` is advice that your wallet or your code has to enforce. It is not an audit, and `no_flags_found` means that no warning sign was found in the checks that ran.

## What it reads

- **Any contract:** recent code upgrades, changes queued in a timelock and when they can execute, and who can change it.
- **Tokens:** owner powers (mint, pause, blacklist) and liquidity. On Ethereum, Base and Arbitrum One it also simulates a small buy and sell on the main WETH pool. A token without a WETH pool gets no simulation.

## Where to find SafeToCall

| Networks we read | Wallets and agent wallets | Agent frameworks |
|---|---|---|
| **Ethereum**<br>**Base**<br>**Arbitrum One**<br>**Optimism**<br>**Polygon**<br>**BNB Smart Chain**<br>**Robinhood Chain** | [**MetaMask** `mm` CLI plugin](https://www.npmjs.com/package/safetocall-mm-plugin)<br>[**Tether WDK**](https://www.npmjs.com/package/safetocall-wdk-middleware)<br>[**Dynamic**](https://www.npmjs.com/package/safetocall-dynamic-review)<br>[**Turnkey**](https://www.npmjs.com/package/safetocall-turnkey-coapprover)<br>[**Coinbase AgentKit**](https://www.npmjs.com/package/safetocall-agentkit) | [**LangChain**](https://pypi.org/project/langchain-safetocall/)<br>[**CrewAI**](https://pypi.org/project/crewai-safetocall/)<br>[**OpenAI Agents SDK**](https://pypi.org/project/openai-agents-safetocall/)<br>[**Pydantic AI**](https://pypi.org/project/pydantic-ai-safetocall/)<br>[**Microsoft Agent Framework**](https://pypi.org/project/agent-framework-safetocall/)<br>[**n8n**](https://www.npmjs.com/package/n8n-nodes-safetocall)<br>[**ElizaOS**](https://www.npmjs.com/package/@safetocall/plugin-safetocall) |

**Listed in:** [Claude connector directory](https://claude.ai/directory/connectors/safetocall) · [ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b19a72006048191ac1bdd18d87375ec) · [MCP Registry](https://registry.modelcontextprotocol.io/?q=safetocall) · [Glama](https://glama.ai/mcp/connectors/xyz.safetocall/safetocall) · [x402scan](https://www.x402scan.com/server/3b506087-3921-48cb-b52d-ba10ce2b9920) · [8004scan](https://8004scan.io/agents/base/1235490) · [ClawHub](https://clawhub.ai/safetocall) · [CrewAI community tools](https://github.com/crewAIInc/crewai-community-tools/tree/main/community_tools/safetocall)

**Follow us:** [X](https://x.com/SafeToCall) · [dev.to](https://dev.to/safetocall)

These are our own packages and listings. The companies named here did not make or endorse SafeToCall. Some of the lists review an entry before they add it; that is not a check of our answers. The wallet packages are early versions.

## Try it

Remote MCP server, free with daily limits, no account:

```json
{"mcpServers": {"safetocall": {"url": "https://safetocall.xyz/mcp"}}}
```

The tool is `check_contract_before_send(chain_id, address)`.

To see a full answer, ask for one of the free demo addresses. This one is a known honeypot token on Ethereum (you can buy it but not sell it):

```sh
curl -s https://safetocall.xyz/v1/sample/1/0x348BB716bc4378560cD269F4A039aba957E24d1B
```

`https://safetocall.xyz/v1/sample` lists the other demo addresses.

For the full signed answer over HTTP, use a free developer key or pay per call over x402. The key gives 100 checks a day; an answer we already hold uses 1, and a fresh one uses 2.5. The [docs](https://safetocall.xyz/docs) cover both.

## Code

| Where | What it is for |
|---|---|
| npm [`safetocall`](https://www.npmjs.com/package/safetocall) | TypeScript client, with guards for viem and ethers |
| PyPI [`safetocall`](https://pypi.org/project/safetocall/) | Python, with a guard for web3.py |
| [safetocall-integrations](https://github.com/AvrahamAdvisory/safetocall-integrations) | LangChain, CrewAI, OpenAI Agents SDK, Pydantic AI, Microsoft Agent Framework, n8n, ElizaOS |
| [wallet-connectors](https://github.com/safetocall/wallet-connectors) | Tether WDK, Dynamic and Turnkey. Early version, not yet tested on live Dynamic or Turnkey accounts |
| npm [`safetocall-mm-plugin`](https://www.npmjs.com/package/safetocall-mm-plugin) | Read-only check and verify commands for the MetaMask `mm` CLI |
| [recipes](https://github.com/safetocall/recipes) | Hooks for Alchemy Gas Manager, thirdweb, Privy and Pimlico |
| [pr-contract-check](https://github.com/safetocall/pr-contract-check) | GitHub Action that checks contract addresses added in a pull request |
| [embed-kit](https://github.com/safetocall/embed-kit) | Show an answer in your own confirm screen |
| [skills](https://github.com/safetocall/skills) | Agent skill: when to run the check and how to read the answer |
| [pre-send-check-spec](https://github.com/safetocall/pre-send-check-spec) | Draft open spec (0.1) for a check that runs before a transaction is signed, with test cases |

What happens after an answer depends on your own setup: where you put the check, your wallet policy, and who else can sign. Read the limits in each README before you rely on it.

The wallet connectors, the recipes and the MetaMask plugin are our own work.

## Our record

- [Accuracy](https://safetocall.xyz/accuracy), with the misses
- [Our own bugs](https://safetocall.xyz/improvements): what we found in our own service, when it was fixed, and what is still open
- [Verify](https://safetocall.xyz/verify): check a signed answer without asking us

Got an answer you think is wrong? Send the chain, the address and the time to hello@safetocall.xyz. For security reports, use security@safetocall.xyz and see the [security policy](https://safetocall.xyz/security-policy).
