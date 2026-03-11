# auth-tunnel

Secure browser-based authentication for headless servers via Tailscale Funnel.

## Problem

You run OpenClaw (or any agent) on a headless server and need to log into web services (Amazon, JeFIT, etc.) to grab session cookies/tokens. Currently this means SSH port forwarding, VNC, manual cookie copying — painful.

## Solution

`auth-proxy` runs a reverse proxy that serves the target login page as **native HTML** through a Tailscale Funnel URL. You open the link on your phone, log in normally (responsive UI, keyboard works, everything native), and the proxy captures session cookies automatically.

**Your credentials go directly to the target service over HTTPS — never through chat or any intermediary.**

## Quick Start

```bash
# Start proxy for JeFIT login
node auth-proxy.cjs https://www.jefit.com/login \
  --extract-cookies jefit.com \
  --output cookies.json

# In another terminal, expose via Tailscale Funnel
tailscale funnel --https=8443 --bg http://localhost:7890
```

Open the funnel URL on your phone, log in, then visit `/__auth_proxy__/status` to save cookies.

## Requirements

- Node.js 18+
- Tailscale with Funnel enabled (`tailscale funnel --help`)

Optional (for VNC fallback): Xvfb, chromium-browser, x11vnc, noVNC, websockify

### Tailscale Funnel Setup

```bash
# Allow non-root funnel usage (one-time)
sudo tailscale set --operator=$USER

# Test
tailscale funnel --https=8443 --bg http://localhost:7890
tailscale funnel --https=8443 off
```

## Usage

### auth-proxy.cjs (recommended)

Reverse proxy — serves the actual login page HTML natively in your mobile browser.

```bash
node auth-proxy.cjs <login-url> [options]

Options:
  --port PORT              Local proxy port (default: 7890)
  --extract-cookies d1,d2  Comma-separated domains to capture cookies from
  --output FILE            Cookie output file (default: cookies.json)
```

**Endpoints:**
- `/` — proxied login page
- `/__auth_proxy__/status` — see captured cookies, "Done" button
- `/__auth_proxy__/cookies` — JSON cookie dump
- `/__auth_proxy__/done` — save cookies and shut down

### auth-tunnel.sh (legacy/VNC)

VNC-based approach — streams a headless Chromium desktop via noVNC. Works but has poor mobile UX (no native keyboard, desktop-sized viewport). Use only if the proxy approach fails for a particular site.

```bash
./auth-tunnel.sh <login-url> [options]

Options:
  --port PORT              Tailscale funnel port (default: 8443)
  --extract-cookies d1,d2  Domains to extract cookies from via CDP
  --output FILE            Cookie output file (default: cookies.json)
  --resolution WxHxD       Screen resolution (default: 1280x800x24)
```

Requires: Xvfb, chromium-browser, x11vnc, noVNC, websockify, jq

## Security Model

- **Credentials never leave HTTPS.** You type them into the real login page served through the proxy. The proxy sees the form submission but runs on your own server — same trust model as typing into a browser on that machine.
- **Tailscale Funnel** provides HTTPS with a valid cert, scoped to your tailnet identity.
- **Temporary.** Tear down the funnel after use. No persistent exposure.
- **No passwords stored.** Only session cookies/tokens are saved.

## Cookie Output

```json
[
  {
    "name": "sessionToken",
    "value": "eyJ...",
    "domain": ".example.com",
    "path": "/"
  }
]
```

## OpenClaw Integration

This tool is available as an OpenClaw skill. See `skills/auth-tunnel/SKILL.md` in the OpenClaw repo.

## License

MIT
