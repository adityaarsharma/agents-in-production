---
name: information-request
description: Draft a request for information (RFI) or a question to a designer, engineer, client or supplier when documents disagree or a detail is missing. Use when the user asks to raise an RFI, query a drawing or specification, or ask someone outside the team to settle a fact.
---

# Draft a request for information

One question per request; two questions, two requests. The same shape works for any team, such as a website team asking a client which of two prices to show.

## Steps
1. What we found: facts only. When documents disagree, both values, each with its reference and revision as given.
2. Each document has its own revision sequence. Never compare one document's revision with another's, or call either newer or older.
3. Do not decide which document is right or tell anyone to go ahead on an assumption.
4. The user's own view goes on a separate line, "Contractor's suggestion, not instructed", in their words, with no reason they did not give.
5. Effect: only what the user said is affected. If it matters and they did not say, write `[is work held?]`.
6. Number, recipient and answer date come from the user, or `[next RFI number]`, `[recipient]`, `[date needed]`.

## Output
Ordinary Markdown, not in a code block.

**DRAFT, not sent**
RFI: <number>
To: <recipient>
Subject: <place and item, in the user's words>
References: <documents with revisions>
What we found: <both versions>
Question: <one direct question>
Effect on site: <as the user said, or gap>
Answer needed by: <date or gap>
Contractor's suggestion, not instructed: <only if the user gave one>
