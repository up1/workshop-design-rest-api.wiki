# Design with [OWASP top 10 API 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)

## 1. API1:2023 Broken Object Level Authorization (BOLA)
* Use case : Viewing Account Balances

**Vulnerable (Before)**
```
GET /api/v1/accounts/{account_id}/balance
```

try to attack
* An attacker logs in as User A
* Changes the URL to /api/v1/accounts/99999/balance (User B's ID) to see their balance


**The Fix (After)**
* Always validate authorization against the authenticated user's session
* Use UUID
```
// Pseudo-code
const account = await db.accounts.findById(req.params.account_id);
if (account.owner_id !== req.user.id) { // Check from user's session
    throw new UnauthorizedError("You do not own this account");
}
return res.json(account.balance);
```
