# n8n Telegram FAQ bot (OpenAI)

A ready-to-import n8n workflow: a Telegram bot that answers questions **only from your own Q&A list**, also when users rephrase or write in another language. Questions outside the list get a fixed fallback text, and an OpenAI outage never leaves users without a reply.


Import `telegram_qa_bot.json` into n8n: **Workflows > Import from file**.

## How it works
1. **Telegram Trigger:** receives each message (n8n registers the webhook when you activate the workflow)
2. **Is text message?:** ignores photos and stickers
3. **Build prompt:** holds your **Q&A list** and builds the request, so the AI may answer only from that list
4. **OpenAI:** finds the matching entry, even if the question is paraphrased or in another language. If nothing fits, it sends your fallback text and never makes something up
5. **Log + pick reply:** writes question and answer into the execution log (n8n > Executions)
6. **Send answer.** If OpenAI fails (key wrong, outage), **Send fallback (error)** answers instead, so users never get silence

## Add or edit questions
Open the **Build prompt** node and edit the `QA` list at the top:
```js
{ q: "How much does shipping cost?", a: "Shipping is free from 50 EUR, otherwise 4.90 EUR." },
```
Save and you're done, with no other changes needed. `FALLBACK` is the text for questions outside the list.

## Credentials (5 minutes)
- **Telegram:** in Telegram, message `@BotFather`, send `/newbot`, copy the token. In n8n: Credentials > New > *Telegram API*, paste the token. Select it in the 3 Telegram nodes.
- **OpenAI:** https://platform.openai.com/api-keys > *Create new secret key*. In n8n: Credentials > New > *OpenAI API*, paste the key. Select it in the **OpenAI** node.
- Your n8n must be reachable over HTTPS (n8n Cloud, or self-hosted with a domain) so Telegram can deliver messages.

## Cost
`gpt-4o-mini` with a short Q&A list costs well under 1 cent per answer. You can change the model in **Build prompt** (`model:`).

## Need it set up for you?
I set this up on your n8n (Cloud or self-hosted), fill in your Q&A list and test it with you, usually within a day. Contact: [github.com/NevioCore](https://github.com/NevioCore).

## License
MIT
