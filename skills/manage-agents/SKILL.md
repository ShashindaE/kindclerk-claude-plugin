---
name: manage-agents
description: Set up or change Kindclerk agents. Use when the user wants to create an agent, change what an agent says or how it behaves, switch an agent on or off, choose the default agent, or find out why their Kindclerk assistant answers the way it does.
---

# Manage Kindclerk agents

An agent is one of the assistant's roles, such as sales, booking or support. Team members are people, not agents.

1. Call `list_businesses`. If the user has more than one business, ask which one, unless they said, and pass its `business_id` to every other tool.
2. Call `get_assistant_setup` and `list_agents` before suggesting a change. What a customer is told comes from business facts, rules and agent instructions together, so look at all three. The business facts and rules can only be changed in Kindclerk.
3. Before you change an agent, call `list_agents` with its `agent_id`. The list shows only the start of the instructions, and this returns the whole text and the agent's `version`.
4. Keep the user's wording and change only what they asked for. `instructions` replaces the whole text, so send the complete new version, up to 15,000 characters. Show the current text beside the new text.
5. After the user agrees, call `create_agent` or `update_agent` once. `update_agent` needs the `version` you just read. If it says that the agent was changed in the meantime, read the agent again and show the user the difference.
6. Prices, delivery terms and similar facts belong in the knowledge base, not in an agent's instructions.
7. Say what changed, and suggest testing it in a Kindclerk practice chat.

If a plan limit stops a new agent, pass on the message the tool returned. To take an agent out of use, call `update_agent` with `is_active` set to false. Deleting an agent, and restoring earlier instructions, is done in Kindclerk.
