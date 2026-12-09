---
name: user-flow
description: Use when the owner wants a user flow, user journey, task flow, sign up or checkout flow, onboarding steps, or wants to know the steps a customer takes and where they get stuck.
---

# User flow

## Steps
1. Name the user (from the owner's words), the one task, where they start and what counts as done.
2. List the steps in order. For each: what the customer sees, what they do, what the system does back.
3. Mark each decision point and its branches (new or returning customer, paid or free, valid or invalid input).
4. For each step, the ways it can go wrong (error, slow load, missing information, changed mind) and the way back: undo, back, save and return later. Name the heuristic when a step lacks one, such as "3, user control and freedom".
5. Count the steps and the fields the customer must fill. Point out any step or field that could be cut, merged or moved after the task is done, and any information asked twice (WCAG 2.2, 3.3.7 redundant entry, A).
6. Mark steps that depend on another tool (payment, calendar, email) and what the customer sees if it fails.
7. Mark what the owner must confirm: rules, prices, opening hours, what is required by law in their area. Never fill those in.
8. Measure: for any rate the owner asks about (drop off, completion), say it is unknown and where to read it in their own analytics or booking tool, with the sum: people who finished the step divided by people who reached it.

## Output
```
User: <who>. Task: <task>. Starts: <where>. Done when: <...>.

1. <Screen>: sees <...>, does <...>, system <...>.
   Goes wrong: <...>. Way back: <...>.
2. ...
   Decision: <condition>, yes go to 3, no go to 2a.

Steps: <n>. Fields to fill: <n>. Could cut: <...>.
Open questions: <...>
```
Use a plain numbered list. Offer a Mermaid flowchart only if asked.

## Never
- Invent drop off rates or how many people leave at a step. Say how to measure it from the owner's analytics.
- Add steps that collect more personal data than the task needs.
