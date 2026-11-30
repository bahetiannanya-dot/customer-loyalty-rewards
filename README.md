# Customer Loyalty Rewards System

A FastAPI + SQLite web application for a factory selling products in boxes.

## Features
- Customer registration and login.
- Customers enter unique box codes and earn product-specific points.
- Each code can be claimed once only.
- Customer points wallet, transaction history, and reward redemption.
- Factory owner dashboard to add products, set points, generate codes, add rewards, and monitor customers, claims, and redemptions.
- Customer passwords are salted PBKDF2 hashes.
- Box codes are random; only SHA-256 hashes are stored.
- Repeated invalid code attempts are temporarily rate limited.

## Windows setup
Open PowerShell in the folder containing `requirements.txt`:

```powershell
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload
```

Open customer site: http://127.0.0.1:8000
Owner login: http://127.0.0.1:8000/admin/login

Demo owner login:
- Username: `owner`
- Password: `change-this-password`

Change the demo password and `SESSION_SECRET` before any public deployment. Configure environment variables before starting the app.

## Demo flow
1. Owner logs in.
2. Owner adds product and points.
3. Owner generates box codes and copies them immediately. Raw codes are shown once.
4. Customer registers and claims a code.
5. Customer sees points added and can redeem a reward.
6. Owner dashboard shows customers, code claims, and redemptions.

## Tests
```powershell
python -m pytest -v
```

## Assumptions and limitations
The assignment does not specify a purchase verification method. This prototype assumes each physical box contains a unique random one-time code. It does not integrate with a billing/POS system, invoice verification, QR scanner, SMS OTP, or physical reward delivery. The factory fulfils rewards outside the application. Use HTTPS, persistent storage, backups, and production secrets before deployment.
