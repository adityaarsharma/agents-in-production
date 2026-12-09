# Official sources

Each page below was read on 2026-12-09. Rules and limits change, so read the page again before relying on it and cite it with that date. These cover US law and two inbox providers only. For any other country, the local law must be checked on that country's own official site.

## FTC: CAN-SPAM Act, a compliance guide for business
https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business (US Federal Trade Commission; page dated August 2023, edited January 2024)

What the page lists for commercial email:
- Do not use false or misleading header information. From, To, Reply-To and routing must identify who sent it.
- Do not use deceptive subject lines. The subject line must accurately reflect the content of the message.
- Identify the message as an ad, clearly and conspicuously. The law leaves flexibility in how.
- Tell recipients where you are located: a valid physical postal address. The page says this can be a current street address, a post office box registered with the U.S. Postal Service, or a private mailbox registered with a commercial mail receiving agency.
- Tell recipients how to opt out of future marketing email, in a way an ordinary person can recognise and understand. A menu of choices is allowed if it includes stopping all marketing messages.
- Subscribers and members can opt out of marketing emails too.
- Honor opt out requests within 10 business days. The opt out must keep working for at least 30 days after the send. No fee, no personal information beyond an email address, and nothing more than a reply email or a visit to one web page to opt out. After someone opts out, their address cannot be sold or transferred, except to a company hired to help comply with the Act.
- Monitor what others do on your behalf. Hiring another company to send does not remove the legal responsibility.
- The page says the law makes no exception for business to business email.
- For an email with both commercial and transactional content, the primary purpose decides. If the subject line would lead the reader to think it is commercial, it is commercial.
- The page says each separate email in violation is subject to penalties of up to $53,088.

## Gmail: Email sender guidelines
https://support.google.com/a/answer/81126 (Google, Gmail Help)

All senders to personal Gmail accounts: set up SPF or DKIM; valid forward and reverse DNS (PTR) records; a TLS connection; keep spam rates reported in Postmaster Tools below 0.3%; do not impersonate Gmail From headers.
Senders of more than 5,000 messages a day to personal Gmail accounts, in addition: SPF and DKIM, and DMARC for the sending domain; the From domain aligned with the SPF or DKIM domain; marketing and subscribed messages must support one click unsubscribe and show a clearly visible unsubscribe link in the body. The page also recommends keeping spam rates below 0.10% and avoiding 0.30% or higher.

## Yahoo: Sender best practices
https://senders.yahooinc.com/best-practices/ (Yahoo Sender Hub)

All senders: SPF or DKIM at a minimum; keep the spam rate below 0.3%.
Bulk senders: both SPF and DKIM; a valid DMARC policy of at least p=none that passes; a working list unsubscribe header that supports one click unsubscribe for marketing and subscribed messages; honor unsubscribes within 2 days; spam rate below 0.3%.
