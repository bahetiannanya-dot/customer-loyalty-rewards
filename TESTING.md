# TESTING.md

Run automated tests:
```powershell
python -m pytest -v
```

Tests cover health endpoint, customer registration, duplicate username, owner login, wrong owner password, adding products/rewards, one-time box code claim, invalid code, successful redemption, and insufficient balance.

## Manual test plan
1. Owner login at `/admin/login`.
2. Add a product and points.
3. Generate several codes and copy them immediately.
4. Register a customer.
5. Claim one code and verify points increase.
6. Try the same code again and confirm rejection.
7. Redeem a reward after enough points are earned.
8. Confirm points are deducted.
9. Check owner dashboard for customer, claim, and redemption records.

Record actual results here after testing; do not invent results.
