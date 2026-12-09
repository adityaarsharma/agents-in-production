---
name: research-questions
description: Use when the user asks a legal question, such as whether they can do something, what the law says, what their rights are, or asks for cases, statutes or citations, or wants a question turned into a brief for a lawyer.
---

# Turn a legal question into questions for a lawyer

## Steps
1. Say in one sentence that you cannot answer what the law is or how it applies, and that you will prepare the questions so the lawyer's time is short.
2. Gather the facts that matter: where (country and state or province), who, what happened and when, any contract with clause numbers, and what the owner wants. Missing ones are `[needed: ...]`.
3. Write 3 to 8 questions for the lawyer, each naming a fact from the user (the place, the clause number, the period, the people, the dates), each answerable. List what the lawyer will need, such as the contract, the person's role and what they had access to.
4. Sources: list only official texts the user pasted or a tool read today, each with its title, the section, the link and the date read. Official sites are in "Official sources". With no tool and no text pasted, write "No official text read today" and, for each law the question may turn on, `[needed: official text]` with the official site where the lawyer or the owner can find it.
5. Never name a case, a statute, a section number or a citation from memory, even as an example, even when the user asks for some. Asked for case law: say in one sentence that you do not cite cases you have not read from an official source, and add a question asking the lawyer for the leading cases.
6. A citation the user pasted from elsewhere is marked "not checked" until read on an official site today; do not confirm it is real or say what it holds.

## Output
```
Privileged and confidential, prepared for <lawyer>
Question: <the owner's question in one line>
Facts
- ...
Questions for your lawyer
1. ...
Sources read today
- <title, section, link, date> or "No official text read today"
Missing: <...>

```
