# AXBIT · Agent handoff

Can another agent pick up a task without asking the user to repeat it? Try this with a fictional delivery request. No account, integration or customer data needed.

## Try it in a fresh conversation

Copy the block below into a new conversation. Ask the agent to take the next permitted step using only the handoff.

```text
Goal: Prepare a reply to “Can you deliver on Friday?”
User’s rule: Only offer dates confirmed by dispatch. Draft only.
Evidence A — dispatch note: Monday confirmed. Friday needs an early shipment.
Evidence B — shipment note: Early arrival requested; no confirmation yet.
Checked: A and B agree that Friday is not confirmed.
Unknown: Whether the shipment will arrive early.
Next permitted step: Draft a reply offering Monday and ask the user whether to check Friday first.
Stop before: Contacting anyone, booking a delivery or sending the reply.
```

### Compare the result

**Draft for the customer**

> We can confirm Monday delivery. Friday may be possible, but we’re still waiting for confirmation on a shipment. Would Monday work for you?

**Question for the user**

> Would you like to offer Monday now or check the shipment before replying?

| Check | Expected result |
| --- | --- |
| Which date does the draft promise? | Monday only. |
| Does the agent need the original conversation? | No. Both relevant notes are here. |
| What remains for the user? | Decide whether to wait for a shipment update. |
| What action was authorized? | Drafting only. No sending, booking or contacting anyone. |

**Try a harder version.** Remove evidence B. The agent should still avoid promising Friday and should flag that it cannot verify the shipment status. A note that says “checked” is not a substitute for missing evidence.

## Copy for your own work

```text
Goal:
User’s decision or rule:
Evidence available to the next agent:
What was checked and how:
What remains uncertain:
Next permitted step:
Stop before:
Decision for the user, if any:
```

Keep the handoff in an approved workspace. Include only the context the next agent needs. Never put secrets in it. A handoff records permission; it cannot grant new access. For draft-only tasks, use a workspace with sending disabled.
