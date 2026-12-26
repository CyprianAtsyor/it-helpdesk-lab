# Account locked: password rejected at Windows login

## Symptoms
Password is rejected at Windows login and in webmail.

## Checks
1. Verify the user's identity.
2. Check in AD whether the account is locked or the password has expired.

## Fix
1. Unlock the account.
2. If needed, set a temporary password and require a change at next logon.
3. Ask the user to confirm that login works.

## Root cause
Look for old saved passwords on phones, mapped drives or other devices.

## Escalate
Repeated lockouts from an unknown device go to security.

![Published](../screenshots/10-kb-published.png)
