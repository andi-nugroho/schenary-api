# Deployment Guide

All steps here are performed by the owner. The end result: web hosted on Vercel, API hosted on a friend's server via Coolify (a web panel for deploying apps), both served over HTTPS. HTTPS is required so the PWA can be installed and notifications work on phones.

Requirements:

- A Vercel account.
- An account and project on the friend's Coolify instance.
- The API hostname `schenaryapi.andidelouise.id`, already configured in Cloudflare on the `debian13-server` tunnel.
- The server's CPU architecture (`uname -m`). The image built currently targets `x86_64` only.

## 1. Web on Vercel

1. Push the project to a GitHub repository. `.env` files are excluded because they are listed in `.gitignore`.
2. In Vercel, select **Add New > Project**, then choose that repository.
3. Set **Root Directory** to `web`.
4. Add the Environment Variables:

| Name | Value |
|---|---|
| `NEXT_PUBLIC_API_URL` | `https://schenaryapi.andidelouise.id`, without a trailing slash |
| `NEXT_PUBLIC_SUPABASE_URL` | same as `web/.env.local` |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | same as `web/.env.local` |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` | same as `VAPID_PUBLIC_KEY` in `api/.env` |

5. Click **Deploy**, then note the assigned URL (e.g.).

If any environment variable changes, the web app must be redeployed.

## 2. API Docker Image

GitHub Actions builds the image whenever changes land in `api/` on the `main` branch, so the shared server is not burdened with compiling. The workflow file is `.github/workflows/api.yml`. Its order is: lint, test, build, smoke-test starting the image, then push to:

```text
ghcr.io/:latest
```

After the first build, make sure the package is public: GitHub > profile > **Packages** > `schenary-api` > **Package settings** > **Change visibility**. The image contains no secrets.

## 3. Application in Coolify

1. Open the project, click **+ New**, and choose **Docker Image**.
2. Set the image to `ghcr.io/` with tag `latest`.
3. Set **Ports Exposes** to `8080`.
4. Under **Domains**, enter `http://schenaryapi.andidelouise.id`. Use `http`, because HTTPS is handled by Cloudflare and the tunnel forwards to `http://localhost:80`. Using `https` can cause an infinite redirect loop.
5. Under **Custom Docker Options**, enter:

```text
--cap-drop ALL --security-opt no-new-privileges:true --read-only --tmpfs /tmp:size=16m
```

6. Limit memory to 256 MB and CPU to 0.5.
7. Leave **Healthcheck** disabled, because the image does not include `curl`.

## 4. Environment Variables in Coolify

Fill in every variable listed in `api/.env`, following these rules:

- Set `ALLOWED_ORIGIN` to the Vercel URL (e.g.), with no trailing slash.
- `BIND_ADDR` does not need to be set.
- Set **Build time** to **Not available during build**.
- Set **Interpolation** to **Literal**, so `$` characters in passwords are not altered.
- Click **Lock** after verifying the values. Note that the server administrator can still technically read them.

## 5. Run

Click **Deploy**. The logs should print `server siap`. Test from your laptop:

```bash
curl -i https://schenaryapi.andidelouise.id/v1/tasks
```

A `401` response means the API is reachable and rejecting unauthenticated requests.

Stop the local API on your laptop afterward. Two running API instances are safe for data integrity, but screens connected to different instances will not live-sync with each other.

## 6. Install on Phone

Android: open the Vercel URL in Chrome, sign in, open **Settings** (*Atur*), and tap **Install app** (*Pasang aplikasi*). Open the installed app, then check **Active on this device** (*Aktif di perangkat ini*) under Notifications.

iPhone (iOS 16.4 or newer): open in Safari, tap **Share**, and select **Add to Home Screen**. Launch from the home screen icon, sign in, then check **Active on this device**.

## 7. Desktop Island on Laptop

Once the web app has a Vercel URL, build the installer from the `desktop` folder in PowerShell:

```powershell
$env:SCHENARY_WEB_URL = "https://"
npx @tauri-apps/cli@2 build
Copy-Item target/release/bundle/nsis/*-setup.exe ../web/public/unduh/Schenary.exe
```

Push that file, then download it from the web app: **Settings** → **Download for Windows** (*Unduh untuk Windows*). The button is shown only on Windows. To update later, bump `version` in `desktop/tauri.conf.json` and repeat the steps above. Keep only one installer in the `nsis` folder before copying. Windows may show a SmartScreen warning because this installer is unsigned.

The installer also registers the island to launch with Windows. To disable startup, open **Task Manager**, go to the **Startup apps** tab, and disable **Schenary**.

The island sends its own notifications. If **Active on this device** is also enabled in a browser on the same laptop, reminders will appear twice—pick one.

## Updating

Every push to `main` deploys both services automatically. Vercel rebuilds the web app. GitHub Actions tests and builds the API, then asks Coolify to deploy it. The API is redeployed only when files inside `api/` or its workflow change.

One-time setup:

1. In Coolify, go to **Keys & Tokens** → **API Tokens**, and create a token with **deploy** permission only. If available, scope it to `schenary-api`. The token is shown only once.
2. Open the `schenary-api` application, go to **Webhooks**, and copy the **Deploy Webhook**.
3. In the GitHub repository, go to **Settings** → **Secrets and variables** → **Actions**, and add two secrets: `COOLIFY_TOKEN` and `COOLIFY_WEBHOOK`.

If the `deploy` step in the **Actions** tab fails, click **Redeploy** in Coolify. Database schema migrations must still be applied manually before pushing.

## Troubleshooting

| Symptom | Check |
|---|---|
| Web shows "Tidak tersambung ke server." ("Not connected to server.") | `ALLOWED_ORIGIN` must match the Vercel URL exactly |
| API URL returns `502` or `No available server` | Application logs in Coolify, and ensure **Ports Exposes** is `8080` |
| API keeps crashing | Coolify logs will print the name of the invalid or missing env variable |
| Notifications do not arrive | Phone notification permission, quiet hours, and matching VAPID keypair between web and API |

To stop the service: click **Stop** in Coolify. Data remains safely stored in Supabase.
