---
title: "Zapier Spam Filter Integration"
linkTitle: "Zapier"
date: 2024-10-21T11:02:05+06:00
lastmod: 2026-12-15T12:00:00+04:00
weight: 2
draft: false
# search related keywords
keywords: ["zapier"]
description: "Add an Oopspam spam check step to your Zaps to filter spam form submissions before they reach your CRM, inbox or spreadsheet."
---

### How do I filter form spam with Zapier and Oopspam?

Add Oopspam's **Check for Spam** action to a Zap, between the step that receives a form submission and the step that sends it on. Check for Spam returns a spam score from 0 to 6 and a detailed report, so a Filter step can stop anything scoring 3 or higher before it reaches your CRM, inbox or spreadsheet.

A typical Zap looks like this:

1. **Trigger:** a new submission in your form app.
2. **OOPSpam, Check for Spam:** checks the message, email address and IP address.
3. **Filter:** continues only if the spam score is below 3.
4. **Action:** adds the genuine entry to your CRM, sends an email or adds a spreadsheet row.

See [what you can do with Oopspam and Zapier](https://zapier.com/apps/oopspam/integrations).

### How do I connect Oopspam to Zapier?

1. Log in to [Zapier](https://zapier.com/apps/oopspam/integrations) or create an account.
2. Go to **App connections** and click **Create connection**.
3. Search for **OOPSpam** (the app's name in Zapier) and paste your Oopspam API key when Zapier asks for it. You'll find the key in your [Oopspam dashboard](https://app.oopspam.com/). Zapier handles the login for every other app you connect.
4. Build your Zap in the Zap editor and add the **Check for Spam** action.

Questions? Contact Oopspam support at contact@oopspam.com.

### False positive and false negative reporting

To report false positives and false negatives, see [the reporting documentation](/report/).

### Related blog posts:

- [Stop spam on Webflow contact forms using Zapier and Oopspam](https://www.oopspam.com/blog/webflow-contactform-spam)
- [Stop spam on Netlify Forms using Zapier and Oopspam](https://www.oopspam.com/blog/netlify-contactform-spam)
- [Stop spam on HubSpot contact forms using Zapier and Oopspam](https://www.oopspam.com/blog/hubspot-contactform-spam)
- [Stop spam on Typeform using Zapier and Oopspam](https://www.oopspam.com/blog/typeform-form-spam)


## Next

Dive right into the following section to get started:

{{< cards cols="4">}}
{{< card link="https://www.oopspam.com/docs/" title="Oopspam API ↗" icon="code" subtitle="Integrate custom solutions with the Oopspam API." >}}
{{< card link="https://help.oopspam.com/wordpress/" title="WordPress" icon="table" subtitle="Comprehensive guide to the Oopspam WordPress plugin." >}}
{{< card link="https://help.oopspam.com/other-integrations/" title="Other integrations" icon="lightning-bolt" subtitle="Incorporate Oopspam into Zapier, Make, or Bubble.io workflows." >}}
{{< card link="https://help.oopspam.com/report/" title="Report" icon="microphone" subtitle="Train Oopspam to adapt to your specific use case." >}}
{{< /cards >}}