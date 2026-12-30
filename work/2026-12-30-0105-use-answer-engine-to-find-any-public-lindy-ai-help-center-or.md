# Use Answer Engine to find any public Lindy AI help-center or docs page (docs.lindy.ai or lindy.ai) that describes whether a user can see the estimated or actual credit cost of a specific action before it runs, such as a confirmation prompt, cost preview, or per-step credit display in the workflow builder. Return cited raw findings only, quote the exact wording, flag anything not confirmed as NOT CONFIRMED, and do not publish, post, or send anything.

**Done**

2026-12-30 01:05 UTC, spent $0.01

Thought with claude-haiku-5-5, meta/muse-ember (3 calls): 27,977 tokens in (686 cached), 846 out. Known cost $0.0051; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0051.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/3367

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"- **Confirmed:** Lindy’s docs say users can estimate task cost before work runs: “**Estimate what a task might cost**” and “**These are published estimates**” on the **Credits and usage** page.[1]\\n- **Confirmed:** The same page says that if spending checks are enabled, Lindy can pause a task and ask the user to choose **Continue** or **Stop** before it keeps spending credits: “**Lindy asks to keep spending on a task**” and “**Choose Continue or Stop**.”[1]\\n- **Confirmed:** While a task is still running, Lindy can report “**the credits recorded so far**,” and after it finishes it can give “**the final amount**.”[1]\\n- **Confirmed:** In Slack, the prompt appears in the thread or DM where the task was delegated: “**look for the prompt in the channel thread or DM where you delegated it**.”[1]\\n- **Confirmed:** For testing workflows, the **Test Panel** lets users run workflows “**step-by-step**” before turning them on, and it says “**The first 500 credits per test run are free**.”[2]\\n- **NOT CONFIRMED:** I did not find a public Lindy docs page here that explicitly shows a **per-step credit display in the workflow builder** or a **pre-run credit preview for a specific action** inside the builder itself.[1][2]\\n\\n> Exact wording found:\\n> - “Estimate what a task might cost”[1]\\n> - “These are published estimates.”[1]\\n> - “Lindy asks to keep spending on a task”[1]\\n> - “Choose Continue or Stop.”[1]\\n> - “While the task is still running, Lindy can report the credits recorded so far.”[1]\\n> - “Ask again after it finishes for the final amount.”[1]\\n> - “run a workflow step-by-step”[2]\\n> - “The first 500 credits per test run are free!”[2]\",\"sources\":[{\"content\":\"- **Confirmed:** Lindy’s docs say users can estimate task cost before work runs: “**Estimate what a task might cost**” and “**These are published estimates**” on the **Credits and usage** page. - **Confirmed:** The same page says that if spending checks are enabled, Lindy can pause a task and ask the user to choose **Continue** or **Stop** before it keeps spending credits: “**Lindy asks to keep spending on a task**” and “**Choose Continue or Stop**.” - **Confirmed:** While a task is still running, Lindy can report “**the credits recorded so far**,” and after it finishes it can give “**the final amount**.” - **Confirmed:** In Slack, the prompt appears in the thread or DM where the task was delegated: “**look for the prompt in the channel thread or DM where you delegated it**.” - **NOT CONFIRMED:** I did not find a public Lindy docs page here that explicitly shows a **per-step credit display in the workflow builder** or a **pre-run credit preview for a specific action** inside the builder itself. > - “Estimate what a task might cost” > - “These are published estimates.” > - “Lindy asks to keep spending on a task” > - “Choose Continue or Stop.” > - “While the task is still running, Lindy can report the credits recorded so far.” > - “Ask again after it finishes for the final am",
  "outputs": []
}
```
