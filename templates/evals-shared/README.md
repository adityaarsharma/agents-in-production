# Shared test cases

Every agent runs these on top of its own evals/ folder, because every agent shares the same onboarding and learning loop (scripts/role-bundle.mjs, onboardingMd). An agent's own case with the same name replaces the shared one.

Words in double braces are filled in for each agent by scripts/eval-role.mjs:

- {{name}}: the agent's name
- {{goal}}, {{check}}: the first goal in its listing.json and how it is checked
- {{appMaker}}: an app from its kinds of work with a connection from the maker
- {{appPaste}}: an app from its kinds of work with no checked connection
