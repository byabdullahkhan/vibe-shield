# 5. Debug & admin routes left live

**Plain words:** During building, AI adds test pages: `/debug`, `/api/seed`, `/test-login`, a reset button. They ship to production, where anyone can open them.

**How an attacker uses it:** Guesses common paths, dumps data, resets accounts, or logs in as a test admin.

**Check:** Search routes/code for `debug`, `test`, `seed`, `reset`, `dev`, `backdoor`, hardcoded test users/passwords, framework debug mode in production config, verbose `/health` output.

**Fix:** Delete them. If one is genuinely needed, gate it: server-side admin auth **and** `process.env.NODE_ENV !== "production"`. Default answer is delete — you can recreate a test page in minutes; you cannot un-leak data.

**Verify:** Each removed path returns 404 in production build. App still boots and core flows work.
**Skip if:** None found — tick "checked, none present", don't invent work.
