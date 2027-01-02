# Research Lindy AI's public help center and pricing docs for any stated credit cost difference between scheduled/interval routine runs and manual runs, and for any per-run credit cost stated for routines or triggers at all. Return cited raw findings only: quote exact wording, list the source URL for each quote, and flag anything not stated as NOT CONFIRMED. Do not publish, post, or send anything.

**Done**

2027-01-02 00:01 UTC, spent $0.00

Thought with claude-haiku-5-5, deepseek/deepseek-v4.1-flash (4 calls): tokens not reported. Known cost $0.0010; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0010.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3367

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"Scheduled and trigger-based routines do **not** have a publicly stated fixed per-run credit price in the sources found; Lindy says routines “use credits each time they run,” and the actual cost depends on how often they run and how much work each run does[1]. The public docs also say routine triggers can be schedules or events, including email, Slack, and calendar-based triggers[2][1].\\n\\n## Exact wording found\\n\\n- “**Routines use credits each time they run, so the cost depends on how often they run and how much work each run does.**”[1]\\n- “**Credits measure the work Lindy does. You only use them when Lindy is working.**”[3]\\n- “**Routines can spend credits each time they run.**”[4]\\n- “**Run a routine on a schedule** (daily, weekly, or monthly, the most common), or on an event: an email received or sent, a Slack message, a calendar event about to start, a meeting ending, and more.”[2]\\n\\n## Scheduled vs manual runs\\n\\n- The docs found do **not** state an explicit credit difference between scheduled/interval routine runs and manual runs. **NOT CONFIRMED**.\\n- The docs do say scheduled routines and triggered routines both count as routines and can spend credits when they run[4][2][1].\\n- A separate pricing page says “**You only use them when Lindy is working**,” but it does not break out manual vs scheduled routine pricing[3].\\n\\n## Per-run credit cost for routines or triggers\\n\\n- No fixed per-run credit cost for routines or triggers was stated in the docs found. **NOT CONFIRMED**[4][2][1].\\n- The closest public wording is that cost “depends on how often they run and how much work each run does”[1].\\n\\n## Public source URLs\\n- https://docs.lindy.ai/account-billing/usage\\n- https://docs.lindy.ai/teammate/routines\\n- https://www.lindy.ai/pricing\\n- https://www.lindy.ai/product/routines\",\"sources\":[{\"content\":\"Scheduled and trigger-based routines do **not** have a publicly stated fixed per-run credit price in the sources found; Lindy says routines “use credits each time they run,” and the actual cost depends on how often they run and how much work each run does. The public docs also say routine triggers can be schedules or events, including email, Slack, and calendar-based triggers. - “**Routines use credits each time they run, so the cost depends on how often they run and how much work each run does.**” - The docs do say scheduled routines and triggered routines both count as routines and can spend credits when they run. **NOT CONFIRMED**. - The closest public wording is that cost “depends on how often they run and how much work each run does”.\",\"metadata\":{\"title\":\"Routines: recurring work on autopilot | Lindy\",\"url\":\"https://www.lindy.ai/product/routines\",\"source\":\"web\",\"read\":false}},{\"content\":\"The public docs also say routine triggers can be schedules or events, including email, Slack, and calendar-based triggers. - “**Run a routine on a schedule** (daily, weekly, or monthly, the most common), or on an event: an email r",
  "outputs": []
}
```
