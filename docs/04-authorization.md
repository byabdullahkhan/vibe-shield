# 4. Authorization only in the UI

**Plain words:** AI hides the "Admin" button for normal users and calls it security. The button is hidden; the API behind it still answers anyone who asks directly.

**How an attacker uses it:** Skips your UI entirely and calls `POST /api/admin/delete-user` with their normal login — or no login.

**Check:** List every API route that reads/changes data or does admin things. Does each one check auth **and** permission on the server?

**Fix:**
```ts
// Every sensitive route, server-side, every request:
const session = await getSession(req);
if (!session) return unauthorized();                 // 401
if (session.user.role !== "admin") return forbidden(); // 403
// ...only now do the admin thing
```
Apply the same pattern to ownership (doc 03) and paid-plan features — check the plan on the server, not in the button label.

**Verify:** Call the admin API as a normal user and logged out — refused both times. Admin flow still works.
**Skip if:** No accounts/admin features — mark N/A.
