# Kindclerk for Claude

Kindclerk is an AI salesperson that answers your customers on WhatsApp, Instagram, Messenger and other channels. This plugin lets you run it from a conversation with Claude.

## What you can do

- **Agents:** see how each agent is set up, create one, change its instructions, or switch it on or off.
- **Knowledge:** find what the assistant couldn't answer, add an answer or a web page, and delete what is out of date.
- **Messages:** find a customer chat, read it, send a reply or an approved WhatsApp template, and turn the assistant on or off in that chat.
- **Campaigns:** write a WhatsApp template for Meta's review, check who would get a campaign and what Meta may charge, then save it as a draft. You start it yourself in Kindclerk.

## Try it

- "What did customers ask this week that my assistant couldn't answer? Draft answers for me to check."
- "Make the sales agent mention free delivery over 5,000 rupees."
- "Has the customer who asked about the blue saree heard back? Draft a reply."
- "Prepare a weekend sale campaign for my returning customers and tell me who would be skipped."

## What you need

- A Kindclerk account on the Business plan or higher, or on the free trial.
- The admin or manager role in the business.
- For campaigns, a WhatsApp number connected to Kindclerk, a template that Meta has approved, and customers who agreed to receive offers.

In Claude Code, install it with `/plugin install kindclerk --marketplace ShashindaE/kindclerk-claude-plugin`.

After you install the plugin, connect Kindclerk from its connectors, sign in with your Kindclerk account, and press **Allow**. Then ask Claude to list your Kindclerk businesses.

## How sending is protected

- Claude is told to show you the exact message and who gets it, and to wait for your yes, before it sends anything.
- The tools that send a message, change an agent or delete knowledge are marked, so that Claude can ask for your approval before it uses one.
- Kindclerk refuses a free-text WhatsApp, Messenger or Instagram message when the customer hasn't written in the last 24 hours. On WhatsApp an approved template can be sent instead.
- One person can send up to 30 messages an hour, and one business up to 200 a day, through this connection.
- Campaigns and single marketing templates go only to customers who agreed to marketing messages. Everyone else is skipped or refused.

## Data

The plugin contains instructions and one connection, to `api.kindclerk.com`. It runs no code on your computer and stores nothing itself.

When you use it, Claude reads the parts of your Kindclerk account that your request needs. That can include customer names, phone numbers and chat messages. What you ask Claude to change or send goes to Kindclerk, and messages go on to your customers through the channel they use. Kindclerk keeps a record of the changes and messages made through the connection.

The connection never returns saved payment or bank details, passwords, channel access keys, or chats that you marked as personal. A chat or a knowledge item can still contain such details if someone wrote them there.

Read [how the plugin handles data](https://github.com/ShashindaE/kindclerk-claude-plugin/blob/main/PRIVACY.md) and Kindclerk's [privacy policy](https://kindclerk.com/privacy). To stop access, disconnect Kindclerk in Claude.

## Help

Guides are in the [help center](https://kindclerk.com/docs). For support, write to support@kindclerk.com.
