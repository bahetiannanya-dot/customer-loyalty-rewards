# AI_LOG.md

Edit this log to match the prompts and AI tools actually used during your work. Do not claim tests were run unless you ran them.

| Prompt | AI suggestion | Human review |
|---|---|---|
| Plan factory customer loyalty app | Customer login, box codes, points wallet, rewards, owner dashboard | Selected for the prototype |
| Verify product purchase | Unique one-time code inside/on each box | Documented assumption; no POS integration was specified |
| Prevent code reuse | Random code, hash storage, one-time claim | Implemented server-side |
| Reduce code guessing | Rate limit repeated invalid attempts | Included in prototype |
| Protect passwords | Salted PBKDF2 password hash | Included |
| Monitor factory rewards | Customer balances, code claims, redemptions | Included in owner dashboard |
| Redeem points | Check balance, deduct points, record transaction | Included |
| Test application | Automated tests for login, codes, points, rewards | Run tests locally and record actual results |

## Review / corrections
- File or code reuse: use unique random codes and one-time claim state.
- Raw codes in database: store SHA-256 hashes instead.
- Insufficient reward balance: check on server before deduction.
- Demo owner password: change before deployment.
- Box code is not POS proof: disclose the printed one-time code assumption.

The student must run the project, understand the code, verify results, and update this log truthfully.
