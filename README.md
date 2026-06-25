# Windows Server RDS Learning Path 68 — Configure RDS Drain Mode

**Level:** Expert · **Module:** 68/70

## Goal
Prevent new sessions on one Session Host while allowing existing work to finish during maintenance.

## Setup
1. Record each host's current new-connection state and sessions.
2. Set RDSH02 to reject new connections while retaining existing sessions according to the maintenance design.
3. Start a new session and verify it lands on the other host.
4. Reconnect an existing RDSH02 session and record the result.
5. Notify remaining users and let sessions finish normally.
6. Patch or maintain the drained host.
7. Return it to accept new connections and retest.

```powershell
Set-RDSessionHost -SessionHost RDSH02.corp.lab -NewConnectionAllowed No `
 -ConnectionBroker RDS01.corp.lab
Get-RDSessionHost -CollectionName 'RDS-Lab-Desktop' `
 -ConnectionBroker RDS01.corp.lab
Get-RDUserSession -ConnectionBroker RDS01.corp.lab
```

## Evidence
Store before/after connection state, new-session target, reconnect result, user communication, maintenance work and return-to-service validation under `evidence/`.

## Troubleshooting
If new sessions still reach the drained host, confirm the change was applied to the correct deployment and distinguish new sessions from reconnections.

## Security
Do not forcibly end user work without authorization and communication. Record every administrative session action.

## Rollback
Return the host to its recorded connection state.

## Next
`Windows-Server-RDS-Learning-Path-69-Create-an-RDS-Capacity-and-Performance-Baseline`
