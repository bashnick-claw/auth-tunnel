# auth-tunnel

Secure browser-based authentication for headless servers via Tailscale Funnel.

## Problem

You run OpenClaw (or any agent) on a headless server and need to log into web services (Amazon, JeFIT, etc.) to grab session cookies/tokens. Currently this means:

1. SSH port forward
2. VNC into the server
3. Open browser, log in
4. Copy cookies manually

## Solution

`auth-tunnel` automates this into a one-link flow:

1. Run `auth-tunnel.sh <login-url>`
2. Opens headless Chromium → exposes via noVNC → Tailscale Funnel
3. You get a secure HTTPS link — open it on your phone/laptop
4. Log in directly (credentials go to the service via HTTPS, never through the tunnel server)
5. Press Enter → cookies extracted via Chrome DevTools Protocol
6. Everything tears down

## Requirements

- `Xvfb` — virtual display
- `chromium-browser` — headless Chrome
- `x11vnc` — VNC server for the virtual display
- `websockify` + `noVNC` — web-based VNC client
- `tailscale` — with Funnel enabled
- `node` (18+) with `ws` module (or set `NODE_PATH` to a dir containing it)
- `jq`, `curl`

### Install on Ubuntu/Debian

```bash
sudo apt install -y xvfb chromium-browser x11vnc novnc python3-websockify jq curl
```

Tailscale: https://tailscale.com/download

## Usage

```bash
# Basic: open a login page
./auth-tunnel.sh https://www.jefit.com/login

# Extract cookies for specific domains after login
./auth-tunnel.sh https://www.amazon.co.uk/ap/signin \
  --extract-cookies amazon.co.uk \
  --output amazon-cookies.json

# Custom ports (if defaults conflict)
./auth-tunnel.sh https://example.com/login \
  --port 10000 \
  --vnc-port 5901 \
  --novnc-port 6081
```

## Security Model

- **Credentials never leave HTTPS.** You type them directly into the target service's login page, rendered in your browser via noVNC. The tunnel only carries VNC pixel data.
- **Tailscale Funnel** provides HTTPS with a valid certificate, authenticated by your Tailscale identity.
- **Temporary:** Everything (browser profile, tunnel, VNC) is torn down after use.
- **No passwords stored:** Only session cookies/tokens are extracted — never your login credentials.

## Cookie Output

Extracted cookies are saved as JSON (Chrome DevTools Protocol format):

```json
[
  {
    "name": "session_id",
    "value": "abc123...",
    "domain": ".example.com",
    "path": "/",
    "expires": 1741234567.89,
    "httpOnly": true,
    "secure": true,
    "sameSite": "Lax"
  }
]
```

## License

MIT
