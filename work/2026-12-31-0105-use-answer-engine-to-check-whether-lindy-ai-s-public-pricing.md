# Use Answer Engine to check whether Lindy AI's public pricing page or help center states any credit cost for connecting integrations, creating agents, or inviting team members (seats). Return cited raw findings only, quote the exact wording, flag anything not confirmed as NOT CONFIRMED, and do not publish, post, or send anything.

**Done**

2026-12-31 01:05 UTC, spent $0.00

Thought with claude-haiku-5-5, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0010; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0010.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3367

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"Yes—Lindy’s public pricing page and docs do state credit costs for **creating agents/workflows** in the sense that credits are used to measure work, but I did not find wording that explicitly says a separate credit fee is charged just for “creating agents” or for “connecting integrations.” The pages do clearly state that seats are billed per active user and that each seat adds monthly credits to a shared pool.[1][2][3]\\n\\n## What is confirmed\\n\\n- The pricing page says, “**Credits measure the work Lindy does**,” and “**Every active user in your workspace is billed, from $49.99 a month for 5,000 credits each**.”[1]\\n- The pricing page also says, “**Every seat adds its credits to a shared pool, so anyone can draw on it when they need more**” and “**Admins can set credit allocations per seat**.”[1]\\n- The docs say, “**Every paid seat adds monthly credits to your team’s shared pool**” and “**You pay for each active user as a seat on one workspace bill**.”[2]\\n- The usage docs say, “**Credits measure the work Lindy does**,” with examples of estimated credit usage for tasks such as summaries, lookups, and larger builds.[3]\\n\\n## NOT CONFIRMED\\n\\n- **Connecting integrations**: NOT CONFIRMED as having any separate credit cost. The public pages mention “**3,000+ integrations**” and “**MCP support, connect any tool**,” but I did not find wording that says connecting an integration itself consumes credits or has a standalone credit charge.[1]\\n- **Creating agents**: NOT CONFIRMED as having any separate, explicit credit cost on the public pricing page or help center. The found wording discusses credits for work and examples of task complexity, but not a specific “create agent” fee.[1][3]\\n- **Inviting team members / seats**: NOT CONFIRMED as having a separate credit cost beyond the seat billing model. The docs say invites can add a paid seat to the workspace bill, but they do not state a distinct credit charge for the invitation itself.[1][2]\\n\\n## Exact wording found\\n\\n- “**Credits measure the work Lindy does.**”[1]\\n- “**Every active user in your workspace is billed, from $49.99 a month for 5,000 credits each.**”[1]\\n- “**Every seat adds its credits to a shared pool, so anyone can draw on it when they need more.**”[1]\\n- “**Every paid seat adds monthly credits to your team’s shared pool.**”[2]\\n- “**You pay for each active user as a seat on one workspace bill.**”[2]\\n- “**3,000+ integrations**”[1]\\n- “**MCP support, connect any tool**”[1]\",\"sources\":[{\"content\":\"Yes—Lindy’s public pricing page and docs do state credit costs for **creating agents/workflows** in the sense that credits are used to measure work, but I did not find wording that explicitly says a separate credit fee is charged just for “creating agents” or for “connecting integrations.” The pages do clearly state that seats are billed per active user and that each seat adds monthly credits to a shared pool. - The pricing page says, “**Credits measure the work Lindy does**,",
  "outputs": []
}
```
