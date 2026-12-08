> **Archived (December 2026).** This plugin is no longer maintained here; development continues in a private monorepo. The code stays available as it is.

# pretix-voucher-statistics

A pretix plugin that adds detailed statistics and analytics for vouchers.

## Features

### Per-voucher statistics (event level)
- List of all vouchers in an event with ticket counts, sortable by code, tag, or count
- Voucher detail page with two tabs:
  - **Orders & Attendees**: paginated table of every ticket ordered via the voucher — customer email, invoice address (name, company, street, ZIP, city, country), attendee name/email, ticket type, order date and status; columns are sortable
  - **Statistics**: timeline chart (daily + cumulative tickets), a stacked comparison chart (this voucher vs. other vouchers vs. no voucher), and an all-vouchers daily traffic chart (30 days before event, current voucher highlighted)

### Organizer-level statistics
Accessible under the organizer navigation:
- Select any combination of events
- **Tickets per day** – overlaid line chart per event
- **Ticket ramp-up** – normalized chart with x-axis = days before event start (−30 to 0), daily sales per day so you can spot high-traffic days across events
- **Top vouchers leaderboard** – per event, top 10 vouchers by ticket count with percentage bars

> Cancelled and refunded orders are excluded everywhere (only paid + pending orders are counted).

---

## Local development with Docker Compose

### Prerequisites
- Docker >= 24 and Docker Compose >= 2
- No other service running on port 8000

### 1. Clone and start

```bash
git clone https://github.com/your-org/pretix-voucher-statistics.git
cd pretix-voucher-statistics

# Start all services (first run builds the image – takes ~2 min)
docker compose up --build
```

The web UI is available at **http://localhost:8000/control/** once the container prints `Listening on...`.

### 2. Create a superuser

```bash
docker compose exec pretix pretix shell -c "
from django.contrib.auth import get_user_model
User = get_user_model()
User.objects.create_superuser('admin@example.com', 'admin@example.com', 'admin')
"
```

Then log in at http://localhost:8000/control/ with `admin@example.com` / `admin`.

### 3. Enable the plugin for an event

1. Create an organizer and an event in the pretix UI.
2. Go to **Event Settings -> Plugins** and enable **Voucher Statistics**.
3. Navigate to **Vouchers** in the event sidebar — the **Voucher Statistics** link appears below.

The organizer-level view is always visible in the organizer sidebar (no per-event activation needed).

### 4. Live code editing

Python changes inside `pretix_voucher_statistics/` are reflected after a container restart:

```bash
docker compose restart pretix
```

Template and static file changes take effect immediately (no restart needed for templates in dev mode).

### 5. Stopping and cleaning up

```bash
# Stop without deleting data
docker compose down

# Stop and delete all volumes (wipes the database)
docker compose down -v
```

---

## Installation (production)

### General (any pretix installation)

The plugin is installed into the same Python environment that runs pretix.

Install directly from GitHub:

```bash
pip install git+https://github.com/vlietz/pretix-voucher-statistics.git
```

Or build and install inside the container (recommended when host and server architectures differ):

Clone the repo on the server, copy the source into the running container, and let pip build and install it there. This ensures the wheel is compiled for the correct OS and CPU architecture (important when your dev machine is macOS/ARM and the server is Linux/x86).

Run these commands from your pretix directory (e.g. `/opt/pretix`) where your `docker-compose.yml` lives. Replace `pretix` with your actual service name if different (`docker compose ps --services` to check).

```bash
# 1. Clone the repo on the server
git clone https://github.com/vlietz/pretix-voucher-statistics.git /tmp/pretix-voucher-statistics

# 2. Copy into the container
# Important: use a destination path that does not already exist (/tmp/pvs),
# otherwise docker compose cp will nest the directory inside the existing one
docker compose cp /tmp/pretix-voucher-statistics pretix:/tmp/pvs

# 3. Build and install inside the container
docker compose exec --user root pretix pip3 install /tmp/pvs

# 4. Collect static files
docker compose exec --user root pretix pretix collectstatic --noinput

# 5. Restart pretix
docker compose restart pretix
```

Then enable the plugin per event in the pretix control panel: **Settings -> Plugins -> Voucher Statistics -> Enable**

### Updating to a newer version

```bash
# Pull the latest source
cd /tmp/pretix-voucher-statistics && git pull

# Remove the old copy inside the container first (avoids nesting)
docker compose exec --user root pretix rm -rf /tmp/pvs

# Copy and reinstall
docker compose cp /tmp/pretix-voucher-statistics pretix:/tmp/pvs
docker compose exec --user root pretix pip3 install --upgrade --no-cache-dir /tmp/pvs
docker compose exec --user root pretix pretix collectstatic --noinput
docker compose restart pretix
```

Or if installed directly via pip:

```bash
pip install --upgrade git+https://github.com/vlietz/pretix-voucher-statistics.git
systemctl restart pretix-web
```

---

## Changelog & migration notes

### Breaking change: URL scheme changed (affects existing installations)

Earlier versions registered plugin URLs in the pretix shop-frontend namespace
(`event_patterns` / `organizer_patterns`). This caused the **"Shop offline"**
page to appear for any event whose shop was not live.

The URLs were moved to the control-panel namespace (`urlpatterns`) in the
commit tagged **`Fix: use urlpatterns instead of event_patterns`**. The new
URL format is:

| Page | Old URL | New URL |
|------|---------|---------|
| Event voucher list | `/{organizer}/{event}/voucher-stats/` | `/control/event/{organizer}/{event}/voucher-stats/` |
| Organizer overview | `/{organizer}/voucher-stats/` | `/control/organizer/{organizer}/voucher-stats/` |

**After updating to this version:**
1. Run the update commands above (pull → copy → pip install → collectstatic → restart).
2. Do a **hard refresh** in your browser (Ctrl+Shift+R / Cmd+Shift+R) to clear
   cached pages that still contain the old nav URLs — otherwise clicking the
   sidebar link will 404.

Bookmarks to the old URLs will no longer work; update them to the new `/control/…` paths.

---

## Compatibility

- pretix >= 2026.1.1
- Python >= 3.9
- PostgreSQL (Redis for caching/Celery)

---

## License

Apache Software License 2.0
