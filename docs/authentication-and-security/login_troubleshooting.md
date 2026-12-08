---
description: >-
  Diagnose common Zenlytic login failures across SSO, credentials, permissions,
  and workspace configuration.
---

# Login Troubleshooting

> Issues logging in? Read this doc

## "Network Error" in red text

If you see `"Network Error"` in red text, that can be due to a VPN on your computer not being activated as expected. Some work VPNs will block Zenlytic if your work VPN is not activated.

To fix this error, activate your VPN like you do to connect to other resources at your company.

## "Invitation required" on your first sign-in

Zenlytic accounts are created by invitation. If you sign in for the first time with an email address or Google account that hasn't been invited, Zenlytic shows **Invitation required** and doesn't create an account.

Ask an admin of your Zenlytic workspace or your Zenlytic representative to invite that address, then use the link in the invitation email or sign in again with the same address. If your company uses SSO, sign in with your company's SSO button instead.

If you see **Email Not Allowed** instead, your organization only accepts certain email domains. Sign in with your work email address.

## Username/password sign-in is missing

If your workspace previously accepted username/password sign-in and that option is no longer available, your workspace may have been configured for SSO-only login. See [Enforce SSO-Only Login](enforce-sso-only.md). Sign in via your configured SSO provider instead, or contact your workspace administrator.

## Password reset doesn't work or your password stops working

If **Forgot password** says it can't send a password reset for your account, or that password reset is turned off or temporarily unavailable, sign in with your company's SSO button instead.

If you were recently added to an organization that requires SSO and your account also signs in through that organization's SSO, your Zenlytic password stops working and you're signed out. Sign in with the SSO button instead.

## Multi-factor authentication (MFA)

Zenlytic's MFA applies only to accounts that sign in with an email and password. To turn it on, open your account settings in Zenlytic and switch on multi-factor authentication. Scan the QR code with an authenticator app (such as Google Authenticator, 1Password, or Authy) and enter the code it shows. From then on, Zenlytic asks for a code from the app each time you sign in. Each user sets up MFA for themselves: admins can see who has it turned on, but they can't turn it on for someone else or require it. If you lose access to your authenticator app, contact Zenlytic support.

If you sign in with Google or your company's SSO, you won't see the MFA setting in Zenlytic. Your MFA is managed by Google or your company's identity provider, so turn it on in your Google account or ask your IT team.
