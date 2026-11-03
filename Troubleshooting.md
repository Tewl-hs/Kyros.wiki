# Troubleshooting

## Unable to connect

Confirm the hostname, port, TLS setting, internet connection, firewall, and system clock. TLS failures commonly indicate the wrong port, an invalid or expired certificate, or an incorrect clock. Certificate failures requiring a decision stop automatic reconnect.

## Connected but not registered

Review the Server transcript for nickname conflicts, authentication requirements, bans, or registration errors.

## Lua command is unknown

Open Lua Scripts and confirm the script is loaded. Startup and runtime failures identify the responsible script in the Server window. Crash reports are stored under `%LocalAppData%\Kyros\CrashLogs`.

## A script cannot access the network

Review **Network Access** in the Lua Script Editor. Unloading a script revokes its session and persistent network approvals. Editing a script changes its content fingerprint and may require approval again.

## Windows blocks Kyros

See [[Installation#Windows-SmartScreen]].

When reporting a problem, include the exact error, reproduction steps, connection type, and whether restarting changes the behavior. Never include passwords, tokens, or private chat content.
