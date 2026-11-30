# ASSUMPTIONS.md

| Topic | Assumption | Reason |
|---|---|---|
| Purchase proof | Each box has a unique printed code inside/on the packaging. | No POS/invoice integration was specified. |
| Code security | Random 16-character hex code; SHA-256 hash stored. | Harder to guess and raw codes are not stored. |
| Code reuse | Each code can be claimed once. | Prevents ordinary duplicate claims. |
| Points | Product owner sets points per box. Sample product earns 10 points. | Products may have different values. |
| Customer account | Name, unique username, password. | Customers can return to see their points. |
| Passwords | Salted PBKDF2 hash. | Avoid plain-text passwords. |
| Rewards | Owner adds reward and point cost. | Reward catalogue was not specified. |
| Redemption | Points are deducted when redeemed; fulfilment is offline. | Keeps prototype balance consistent. |
| Fraud controls | Unique code, hashed storage, one-time claim, rate limit. | Reduces code reuse and guessing. |
| Owner | One configurable owner account. | Simple factory dashboard for assignment. |
| Storage | SQLite. | Easy local demo. |
| Deployment | Not deployed. | Requires host, HTTPS, persistent storage, and secure secrets. |

## Limitations
A unique box code does not prove a paid sale if a code is copied before packaging. Use tamper-evident scratch-off labels or QR labels. No POS integration, SMS OTP, multiple admin roles, payment, shipping, or automated reward fulfilment is included. Change demo credentials before public deployment.
