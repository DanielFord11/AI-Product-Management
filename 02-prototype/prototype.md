# Prototype · Juno

## Prototype link

[Open the public Juno PM prototype](https://juno-triage-df17.contentlabel8.chatgpt.site)

## What it demonstrates

At 9:15 AM, RocketShip’s on-call PM has 20 reports to review. Eighteen concern a chart label in a sales demo. One says scheduled exports are blocked. The last says a production sync may have dropped rows. **Which issue deserves an engineer’s next ten minutes?**

Juno turns the reports into a ranked Slack draft. The PM can inspect the evidence and challenge the order before deciding whether to escalate.

### Try the decision

| In the demo | What to look for |
| --- | --- |
| Open **Competing signals** and select **Jira RS-481**. | Support sees 9,420 of 10,000 expected rows. Juno asks for immediate review while keeping data loss unconfirmed. |
| Increase **Sales messages** to 100. | The same demo request still ranks third. Another follow-up adds no evidence of harm. |
| Check **Add verified key comparison**. | Engineering accounts for every key. The export deadline moves to first place, and the sync drops to monitoring. |
| Open **Review Slack draft**. Edit the recommendation, then accept it or request changes. | **Review log** records the PM’s decision in this tab. No message goes out and no ticket changes. |

### The hypothesis

A PM can identify the right first investigation faster when the recommendation includes both the evidence and the check that could reverse it. A useful result should survive changes in message volume and change when the underlying risk changes.

### Prototype boundary

The demo uses fictional Slack, Jira and Notion records. A local rules engine groups linked messages, ranks risks and assembles the draft. **View AI prompt** packages the current evidence for an optional run in an LLM. Paste its answer into the private draft to review it against the same sources. The demo itself makes no model calls or live workplace connections.

[The agent tests](../04-agentic-workflows/agent-control-panel.md) cover conflicting reports and missing access. [The pilot plan](../06-impact/metrics-plan.md) tests the time-saving hypothesis.
