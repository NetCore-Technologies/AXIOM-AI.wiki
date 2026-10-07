# First Boot & Administrator Setup

AXIOM uses a guided first-boot experience.

```text
WELCOME
   ↓
ADMINISTRATOR SETUP
   ↓
LOGIN
   ↓
CONTROL CENTER
```

## Welcome

The first screen introduces AXIOM and starts setup.

## Administrator account

The setup flow collects:

- Administrator username
- Administrator password
- Password confirmation

Password requirements are shown as semantic validation indicators.

## Login

After administrator setup, AXIOM presents the login screen before entering the Control Center.

## Inactivity timeout

The current UI implementation logs the administrator out after **10 minutes of inactivity**.

Activity detection includes common pointer, keyboard, touch and scrolling interactions.

## Change password

The administrator menu provides:

- Current password
- New password
- Confirm password
- Requirement indicators
- Success feedback

After a successful password change, the authentication flow is shown again.

> Authentication behaviour is part of the current beta UI and should be reviewed carefully before security-critical deployment.
