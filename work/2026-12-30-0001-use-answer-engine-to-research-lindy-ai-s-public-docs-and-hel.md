# Use Answer Engine to research Lindy AI's public docs and help center for whether credit usage is shown per action in the product (usage dashboard, credit history, or per-run logs), and what a user can see before a task runs. Return cited raw findings only, flag anything not confirmed as NOT CONFIRMED, and do not publish, post, or send anything.

**Done**

2026-12-30 00:01 UTC, cost not known

Thought with claude-haiku-5-5 (3 calls): 31,649 tokens in (686 cached), 523 out. Known cost $0.0000; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0000.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else. What it cost could not be read.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3367

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"- Lindy’s public docs **do confirm** a workspace-level usage view: owners/admins can open **Settings → Usage** to see a credit breakdown, choose a billing period or custom date range, and break usage down **by agent, by member, or by model**.[1][2]\\n- Lindy’s public docs **do confirm** that users can inspect credit usage **after a task/thread runs**: the docs say to open a thread’s menu to see the credits charged to you, and Lindy can explain the recorded charges for a task.[3][4]\\n- Lindy’s public docs **do confirm** that while a task is still running, Lindy can report the credits recorded so far, and after it finishes you can ask again for the final amount.[1]\\n- Lindy’s public docs **do confirm** a preview before adding a routine: you can click a routine card to preview its **trigger, scope, and prompt** before adding it, and you can dry-run the routine on your own data before turning it on.[5]\\n- Lindy’s public docs **do confirm** the Test Panel lets you test a workflow run in real time before turning it on.[6]\\n\\n- **NOT CONFIRMED:** a per-action / per-step credit history, a dedicated credit history page, or a full per-run log view showing each action’s credit cost is **not confirmed** in the public docs found here.\\n- **NOT CONFIRMED:** any public docs/help-center page explicitly stating a pre-run view of exact credit cost for a specific task/run before execution is **not confirmed**.\\n- **NOT CONFIRMED:** any public docs/help-center page explicitly stating a general usage dashboard that shows every action in a run with itemized credit charges is **not confirmed**.\",\"sources\":[{\"content\":\"- Lindy’s public docs **do confirm** a workspace-level usage view: owners/admins can open **Settings → Usage** to see a credit breakdown, choose a billing period or custom date range, and break usage down **by agent, by member, or by model**. - Lindy’s public docs **do confirm** that while a task is still running, Lindy can report the credits recorded so far, and after it finishes you can ask again for the final amount.\",\"metadata\":{\"title\":\"Credits and usage - Lindy Documentation\",\"url\":\"https://docs.lindy.ai/account-billing/usage\",\"source\":\"web\",\"read\":false}},{\"content\":\"- Lindy’s public docs **do confirm** a workspace-level usage view: owners/admins can open **Settings → Usage** to see a credit breakdown, choose a billing period or custom date range, and break usage down **by agent, by member, or by model**.\",\"metadata\":{\"title\":\"Lindy Documentation\",\"url\":\"https://docs.lindy.ai/llms-full.txt\",\"source\":\"web\",\"read\":false}},{\"content\":\"- Lindy’s public docs **do confirm** that users can inspect credit usage **after a task/thread runs**: the docs say to open a thread’s menu to see the credits charged to you, and Lindy can explain the recorded charges for a task.\",\"metadata\":{\"title\":\"www.lindy.ai\",\"url\":\"https://www.lindy.ai/changelog.md\",\"source\":\"web\",\"read\":false}},{\"content\":\"- Lindy’s public docs **do confirm** that users can i",
  "outputs": []
}
```
