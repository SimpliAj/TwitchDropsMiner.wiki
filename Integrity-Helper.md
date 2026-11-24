# Integrity Helper

## Why it exists

Twitch only lets drops be claimed, and campaign details be read, with a **Client-Integrity token** from a browser it trusts. TDM creates one itself in a throwaway Chrome or Chromium. That works on normal PCs and x86 servers, but the Chromium on a Raspberry Pi or other ARM device only produces tokens Twitch rejects. Symptoms: drops pile up under **Ready to claim manually**, or campaigns fail with "failed integrity check".

The helper lets another machine create the token for TDM.

## Check first

**Settings → System → Twitch integrity check** shows the state:

- **Working**: Twitch accepted the token.
- **Waiting for Twitch**: a token exists, Twitch has not confirmed it yet (updates after the next campaign reload).
- **Twitch rejected the token**: claims will not work until this is fixed.
- **No token yet**: requested after login and again when the old one expires.

It also shows where tokens come from (this device or your helper) and the device architecture. On Linux ARM it suggests a helper.

## Set it up

On a normal PC (or NAS, or a VPS on your VPN) with Chrome or Chromium and a TDM checkout:

```bash
TDM_INTEGRITY_HELPER_KEY=<long random secret> python -m src.auth.integrity_helper --host <LAN or VPN IP> --port 8099
```

Then in the dashboard, **Settings → System → Twitch integrity check**: enter **Helper URL** (`http://<IP>:8099`) and **Helper key**, press **Test connection** (the helper starts a browser, this can take a minute), then **Save**. Leave the URL empty and save to switch the helper off.

Alternatively set `TDM_INTEGRITY_HELPER_URL` and `TDM_INTEGRITY_HELPER_KEY` in TDM's environment; these win over the dashboard setting.

## Security

- Your Twitch session is sent to the helper for every token (about every 16 hours). Only use a machine you own.
- Bind the helper to a LAN or VPN address, never a public one. Plain `http://` is only accepted for LAN and Tailscale addresses.
- Use a long random key. Changing the helper address requires entering the key again.
- On a dashboard without a password, the helper settings only work from the same machine. Set a dashboard password to change them over the network.
