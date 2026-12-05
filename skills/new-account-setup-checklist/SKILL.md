---
name: New-account setup checklist
description: >-
  Use when signing up for a new service or connecting an account: pick the
  approved address, verify immediately, save the login, and confirm the live
  account address before starting a connect or sign-in card.
---

# New-account setup checklist

Run this whenever you create an account for a new service, reconnect after a bad sign-up, or start a connect flow for an account you just made.

## Order (do not skip)

1. **Sign-up address.** Use the exact address the owner already approved for sign-ups. Type it with care. Never invent a lookalike domain or a typo variant.
2. **Verify immediately.** As soon as the service sends a verification message, open it and confirm the account before the next sign-up or login step. Do not continue while the account is unverified.
3. **Save the login.** Store the username or address and the password in the password manager right after the password is set or reset. If the password changes later, update that same saved login before any reconnect.
4. **Confirm on the site.** In the service's own settings or account page, confirm the live account address matches the one you used and the one saved in the password manager.
5. **Connect last.** Only then start the connect or sign-in card. Never offer a reconnect while the address is wrong, unverified, or the saved password is stale.

## Auth-loop failures to treat as hard stops

| Failure | What went wrong | Fix before reconnecting |
| --- | --- | --- |
| Garbled address | The account was created or remembered under a mangled lookalike address | Use the exact approved address and confirm it in site settings |
| Unverified account | The sign-up message was never confirmed, so login then fails | Confirm the account first; retry only after the site shows it as verified |
| Saved password mismatch | The password was reset on the site but the password manager still has the old one | Update the saved login, then reconnect |

## Do not

- Start a connect card "to try again" while any of the three failures above are still true.
- Reuse a saved login that has not been checked against a successful sign-in after a reset.
- Skip the settings-page address confirmation because the connect flow looks ready.
