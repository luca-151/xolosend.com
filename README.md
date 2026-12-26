<h1 align="center">Xolosend</h1>

<p align="center">
  Cold email infrastructure, done for you. Sit. Stay. Inbox.<br>
  <a href="https://xolosend.com/"><strong>xolosend.com</strong></a>
</p>

---

[Xolosend](https://xolosend.com/) is cold email infrastructure and software. Add a domain and point its nameservers at Xolosend: it builds the mailboxes, sets up the DNS, warms everything up and fetches your replies, so your main domain never sends a cold email and never takes the hit.

- **Done-for-you setup:** each domain gets 3 sending subdomains and 15 mailboxes named after the real sender, with MX, SPF, DKIM, DMARC and matching reverse DNS published and re-checked every day. See the [FAQ](https://xolosend.com/faq/).
- **Warm-up that never stops:** at least 14 days of warm-up before a domain goes active, then each mailbox keeps sending 10 warm-up emails a day so it never cools down.
- **Deliverability guardrails:** dedicated IPs watched against blacklists every four hours, with listed IPs swapped automatically, plus unlimited email verification so dead addresses are held back before they bounce.
- **Sequencer and master inbox:** send up to 100 cold emails a day per domain, with follow-ups in the same thread, or export SMTP and IMAP to use Instantly, Smartlead or your own tools. Replies from every mailbox land in one inbox, sorted into positive, neutral and negative.
- **Free deliverability tools:** a domain health checker, blacklist checker, email verifier, spam checker and SPF/DMARC generator, with no sign-up, at [xolosend.com/tools](https://xolosend.com/tools/).
- **Simple pricing:** every feature in every plan; plans differ only in how many domains you send from. Details at [xolosend.com/pricing](https://xolosend.com/pricing/).

## Run it from your AI assistant (MCP)

Xolosend has a remote [Model Context Protocol](https://modelcontextprotocol.io/) server with 92 tools, so Claude, ChatGPT, Claude Code, Cursor and other MCP clients can work in your workspace: campaigns, contact lists, the inbox, domains and the pipeline. Anything that sends asks you first.

| | |
|---|---|
| Server URL | `https://app.xolosend.com/api/mcp` |
| Transport | Streamable HTTP, OAuth 2.1 sign-in |
| Setup guide | [xolosend.com/connect](https://xolosend.com/connect/) |

## Links

- Website: [xolosend.com](https://xolosend.com/)
- Pricing: [xolosend.com/pricing](https://xolosend.com/pricing/)
- Free tools: [xolosend.com/tools](https://xolosend.com/tools/)
- Connect AI (MCP): [xolosend.com/connect](https://xolosend.com/connect/)
- FAQ: [xolosend.com/faq](https://xolosend.com/faq/)
- Security: [xolosend.com/security](https://xolosend.com/security/)
