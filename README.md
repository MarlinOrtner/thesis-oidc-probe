# thesis-oidc-probe

Private disposable lab repository for the master's thesis live validation of GitHub Actions OIDC → AWS STS.

- Scope: lab-only, own AWS sandbox account, no secrets stored.
- Workflows request short-lived OIDC tokens and print only selected claims/STS allow-deny decisions (never raw tokens or credentials).
- AWS roles used for validation are deleted after evidence capture.
PR probe 2026-12-22T10:28:47Z
