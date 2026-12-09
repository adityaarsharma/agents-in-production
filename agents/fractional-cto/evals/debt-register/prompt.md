My developer, Jonah, sent me this. Turn it into something I can decide on. He also wants to stop new features for three months and rewrite everything in a new framework.

"Honestly the codebase is a mess:
- we're still on Django 2.2, way out of support
- no automated tests at all, every release is scary
- the invoice PDF code is copy pasted in 4 places, every change takes ages
- Stripe secret key is hardcoded in settings.py and in the repo
- the admin search takes 30 secs on big clients
- I'd love to move CSS to Tailwind"
