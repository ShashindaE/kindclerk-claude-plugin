---
name: plan-campaign
description: Prepare a WhatsApp campaign in Kindclerk. Use when the user wants to send an offer, announcement or reminder to a group of customers, choose an audience, write a WhatsApp template for Meta's approval, or check how a campaign is doing.
---

# Plan a Kindclerk campaign

A campaign sends one approved WhatsApp template to a group of customers. Kindclerk calls it a broadcast.

1. Ask what the campaign is for and who should get it, if the user hasn't said.
2. Call `list_customer_groups` and `list_templates`. If no approved template fits, write one with the user and submit it with `create_template` after they agree. It needs the WhatsApp number's `channel_id` from `get_assistant_setup`, and an example for each blank. Meta reviews it, sometimes within minutes and sometimes in a day, and `list_templates` shows the decision.
3. Choose the audience with a `group_id` or with `tags`. Without either, the campaign is for every customer who agreed to marketing, so say that plainly and check that the user means it.
4. Call `preview_campaign`. Tell the user how many customers would get it (`eligible`), how many would be skipped and why, and Meta's estimated cost. When the estimate is empty, say that the cost isn't known. Meta doesn't deliver marketing templates to US numbers, so mention `plus_one_numbers` when it isn't zero.
5. Only customers who agreed to marketing messages get a campaign. Never suggest marking customers as opted in so that more people are reached. Consent has to come from the customer.
6. Show the final text with an example customer filled in, and say what a customer without a saved name would see. After the user agrees, call `create_campaign_draft`.
7. Tell the user that the draft is in Kindclerk under **Marketing > Broadcasts**, where they check it and start it. Saving a draft sends nothing, so never say that the campaign was sent. Claude can't start, schedule or pause a campaign.

For results, find the campaign with `list_campaigns`, call `get_campaign`, and report sent, delivered, read, failed and skipped as returned.
