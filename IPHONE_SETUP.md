# iPhone Share-Sheet Setup

Two ways to send a video URL from your iPhone browser directly to the yt-dlp Dropper backend. Choose one or use both.

Throughout this guide, **backend host** means the machine running the Docker backend (your home server, or your Windows PC), and **port** means its `HOST_PORT` (`5000` unless you changed it in `.env`).

| | **iOS Shortcut** | **PWA Share Target** |
|---|---|---|
| Works over plain HTTP | ✅ | ❌ (needs HTTPS) |
| Appears in share sheet | ✅ | ✅ (after install) |
| Setup time | ~5 min | ~10 min |
| Requires app install | No | Add to Home Screen |
| Works in Safari, Chrome, DDG | ✅ all | ✅ all |

---

## Option A — iOS Shortcut (recommended for plain HTTP / LAN)

This is the fastest path. The shortcut appears in every browser's share sheet and POSTs the URL straight to the backend.

### 1. Find the backend host's address

Use one the iPhone can reach:

- **Its LAN IP**, when the iPhone is on the same Wi-Fi. On Unraid it's shown on the Dashboard; on Windows run `(Get-NetIPAddress -AddressFamily IPv4 -InterfaceAlias Wi-Fi).IPAddress`.
- **Its Tailscale name** (`<host>` or `<host>.<tailnet>.ts.net`), if both devices are on Tailscale. This also works away from home.

### 2. Create the shortcut on your iPhone

1. Open the **Shortcuts** app.
2. Tap **+** (top right) to create a new shortcut.
3. Tap **Add Action** → search **"Get Contents of URL"** → select it.
4. Configure the action:
   - **URL**: `http://<address>:<port>/download` *(e.g. `http://192.168.1.42:5000/download`)*
   - **Method**: POST
   - **Request Body**: JSON
   - Add a JSON key **`url`** with value **Shortcut Input** (tap the blue token button to pick it from the variables list)
5. Tap the shortcut name at the top → rename it to **"Queue on yt-dlp"** (or whatever you like).
6. Tap **Done**.

### 3. Add the shortcut to the share sheet

1. In the **Shortcuts** app, long-press the shortcut card → **Details**.
2. Enable **"Show in Share Sheet"** (toggle it on).
3. Back in the shortcut settings, under **Receive**, enable **URLs**.

### 4. Use it

Open any video in Safari, Chrome, or DuckDuckGo → tap the **Share ↑** button → scroll to your shortcut → tap it. A notification briefly confirms the POST succeeded (or shows an error if the backend is unreachable).

> **Tip:** If the shortcut can't reach the backend, check that the container is running and that the iPhone is on the same network (or on Tailscale). A backend on Windows also needs the port allowed in Windows Defender Firewall for Private networks.

---

## Option B — PWA Web Share Target (requires HTTPS)

The backend itself serves a small installable web app. Once installed to the iPhone home screen, it registers as a share target — identical UX to a native app.

### Why HTTPS?

iOS Safari only registers a PWA as a share target when the page was loaded over **HTTPS**. Plain `http://192.168.x.x:<port>` won't work for installation (the share-sheet entry never appears).

### Recommended: Tailscale Serve (free, no code changes)

[Tailscale](https://tailscale.com) gives each machine a stable `*.ts.net` name with a valid HTTPS certificate, and `tailscale serve` puts HTTPS in front of the backend without touching it.

1. **Install Tailscale** on the backend host and your iPhone, signed in to the same account. (On Unraid, use the Tailscale plugin.) Make sure MagicDNS and HTTPS certificates are enabled in the Tailscale admin console under **DNS**.
2. On the backend host, serve the backend over HTTPS. Pick an HTTPS port **different from `HOST_PORT`**, since Docker already listens on that one, for example `HOST_PORT + 1`:
   ```bash
   tailscale serve --bg --https=<https-port> http://127.0.0.1:<port>
   tailscale serve status   # shows the https://<host>.<tailnet>.ts.net:<https-port> URL
   ```

### Install the PWA

1. On your iPhone, open **Safari** and go to `https://<host>.<tailnet>.ts.net:<https-port>`.
2. Tap the **Share ↑** button → **Add to Home Screen** → **Add**.
3. A new icon ("yt-dlp") appears on your home screen.

### Use it

Open any video in any browser → **Share ↑** → **yt-dlp Dropper** (scroll the share sheet if needed). A small page briefly shows "Queued!" and closes itself.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Shortcut returns error | Backend not running, or wrong address/port | Check the container is up (`docker compose ps`); open `http://<address>:<port>/health` in Safari — it should show `{"status":"ok"}` |
| Share sheet entry missing | PWA not installed / no HTTPS | Use Tailscale Serve; re-add to Home Screen |
| "No URL found" on share page | App shared text, not a URL | Some apps (Reddit, Twitter) put the URL in the `text` field — the share page handles this automatically |
| Download starts but stalls | yt-dlp JS challenge issue | Already handled by deno in the Dockerfile; rebuild with `docker compose up --build` to pull a fresh yt-dlp |
| Port unreachable from iPhone (Windows backend) | Windows Firewall blocking | Allow the port in Windows Defender Firewall → Inbound Rules |
