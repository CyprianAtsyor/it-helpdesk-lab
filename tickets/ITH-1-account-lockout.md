# ITH-1: I can't log in to my laptop

| Field | Value |
|---|---|
| Channel | Customer portal |
| Work type | Incident (moved from Service request) |
| Request type | Report a system problem (was Get IT help) |
| Priority | High |
| Resolution | Done |

## Report
> Since this morning, my password has been rejected with "incorrect password". I restarted the laptop and checked Caps Lock. I have a meeting at 10:00.

![Queue](../screenshots/05-ticket-in-queue.png)

## Triage
- Assigned to myself, priority High (user blocked before a meeting).
- Asked the user: office or remote, and does webmail accept the password?
- Internal note: check AD for lockout or expiry, verify identity before any reset.

![Triage](../screenshots/06-triage-notes.png)

## Reclassification
Something was broken, so this is an incident and not a service request.
![Move](../screenshots/07-move-to-incident.png)
![In progress](../screenshots/08-incident-in-progress.png)

## Fix (simulated)
Identity verified, account locked after failed logins, account unlocked, temporary password with change at next logon.

## Root cause (simulated)
An old password saved on a mobile phone kept retrying and locked the account.

![Resolution](../screenshots/09-resolution.png)
