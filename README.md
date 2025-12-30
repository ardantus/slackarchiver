# Slack Archiver & Viewer

A self-hosted Docker Compose solution for periodically backing up Slack workspace history and viewing it through a web interface.

## Features

- **Incremental Backups**: Automatically archives Slack workspace data at configurable intervals
- **Auto-Reload Viewer**: Web interface automatically updates when new backups are available
- **Zero-Downtime Updates**: Viewer restarts only when new data is detected
- **Persistent Storage**: All backups stored in local `./data` directory

## Quick Start

### 1. Get Slack Credentials from Browser

You need two pieces of information from your Slack workspace using browser DevTools:

#### **Get SLACK_TOKEN (xoxc- token):**

1. **Open Slack in your web browser** (go to `[your-workspace].slack.com`)
2. **Open DevTools:**
   - Chrome/Edge: Press `F12` or `Ctrl+Shift+I` (Windows) / `Cmd+Option+I` (Mac)
   - Firefox: Press `F12` or `Ctrl+Shift+I` (Windows) / `Cmd+Option+I` (Mac)
3. **Go to the Network tab** in DevTools
4. **Filter by XHR or Fetch** (to reduce noise)
5. **Click on any channel or refresh the page** to generate API requests
6. **Find a request** that starts with `client.counts`, `conversations.list`, or any Slack API call
7. **Click on the request** and look in:
   - **Headers tab** → Request Headers → Look for `Authorization: Bearer xoxc-...`
   - OR **Payload/Form Data tab** → Look for `token: xoxc-...`
8. **Copy the entire token** starting with `xoxc-` (it's a long string)

> [!IMPORTANT]
> You need the **user token** (`xoxc-...`), NOT a bot token (`xoxb-...`). Bot tokens won't work!

#### **Get SLACK_COOKIE (d cookie):**

1. **In the same DevTools window**, go to **Application tab** (Chrome) or **Storage tab** (Firefox)
2. **Expand Cookies** in the left sidebar
3. **Click on your workspace URL** (`https://[workspace].slack.com`)
4. **Find the cookie named `d`**
5. **Copy its entire Value** (long URL-encoded string)

**Example values:**
```
SLACK_TOKEN=xoxc-1234567890-1234567890-1234567890-abc123def456...
SLACK_COOKIE=xoxd-Ab1Cd2Ef3...%2FGh4Ij5Kl6...
```

### 2. Configure Environment

```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your credentials
nano .env  # or use your preferred editor
```

### 3. Start Services

```bash
# Build the archiver image (first time only)
docker-compose build

# Start both archiver and viewer
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### 4. Access Web Viewer

Once the first backup completes, access the viewer at:

**http://localhost:4000**

## Configuration

Edit `.env` to customize:

| Variable | Default | Description |
|----------|---------|-------------|
| `SLACK_TOKEN` | Required | Slack user token (xoxc-...) from browser |
| `SLACK_COOKIE` | Required | Slack session cookie (d cookie) |
| `SYNC_INTERVAL` | 3600 | Backup interval in seconds |
| `EXPORT_DAYS` | 0 | Export time range: 0=all history, 7=last week, 30=last month |
| `DOWNLOAD_FILES` | false | Download attachments: true=with files, false=text only |

## Architecture

### Services

**archiver:**
- Runs `slackdump` every `SYNC_INTERVAL` seconds
- Exports to `/data/raw_export` (incremental - images aren't re-downloaded)
- Supports time filtering via `EXPORT_DAYS` (0=all, 7=last week, 30=last month)
- Creates `/data/latest.zip` archive

**viewer:**
- Monitors `/data/latest.zip` for changes using MD5 checksum
- Auto-restarts `slack-export-viewer` when new data arrives
- Serves web interface on port 5000 (mapped to host port 4000)

## How It Works

```mermaid
graph TB
    subgraph "Container Start"
        A[🚀 Docker Compose Up] --> B{Workspace<br/>Exists?}
        B -->|No| C[📝 Import Credentials<br/>from .env]
        B -->|Yes| D[✅ Use Existing<br/>Workspace]
        C --> D
    end
    
    subgraph "Archiver Service Loop"
        D --> E[⏰ Wait for Interval<br/>SYNC_INTERVAL]
        E --> F[📥 Run slackdump export<br/>to /data/raw_export]
        F --> G[🗜️ Create latest.zip<br/>from raw_export]
        G --> E
    end
    
    subgraph "Viewer Service Loop"
        H[👀 Check latest.zip] --> I{File<br/>Exists?}
        I -->|No| J[⏳ Wait 10 seconds]
        J --> H
        I -->|Yes| K[🔢 Calculate MD5<br/>checksum]
        K --> L{MD5<br/>Changed?}
        L -->|No| M[⏳ Wait 10 seconds]
        M --> H
        L -->|Yes| N[🔄 Kill old viewer<br/>process]
        N --> O[🚀 Start new viewer<br/>on port 5000]
        O --> P[✅ Web UI Updated]
        P --> M
    end
    
    subgraph "Shared Volume"
        Q[💾 ./data/raw_export/<br/>Slack messages & files]
        R[📦 ./data/latest.zip<br/>Compressed archive]
    end
    
    G -.->|writes| R
    F -.->|writes| Q
    R -.->|reads| K
    
    subgraph "User Access"
        S[👤 User] -->|http://localhost:4000| O
    end
    
    style A fill:#e1f5ff
    style D fill:#c8e6c9
    style F fill:#fff9c4
    style G fill:#ffccbc
    style O fill:#f8bbd0
    style S fill:#d1c4e9
    style Q fill:#ffe0b2
    style R fill:#ffccbc
```

### Workflow Explanation:

1. **Initialization**: Container imports Slack credentials and sets up workspace authentication
2. **Archiver Loop**: 
   - Exports Slack data using `slackdump` (incremental - only downloads new/changed content)
   - Compresses the export into `latest.zip`
   - Sleeps for configured interval (default: 1 hour)
3. **Viewer Loop**:
   - Monitors `latest.zip` file every 10 seconds
   - Detects changes using MD5 checksum
   - Auto-restarts viewer with new data when detected
4. **User Access**: Browse archived Slack data at `http://localhost:4000`

## Directory Structure


```
.
├── docker-compose.yml
├── .env
├── .env.example
├── README.md
└── data/
    ├── raw_export/     # Raw Slack export data
    └── latest.zip      # Compressed archive for viewer
```

## Troubleshooting

**Archiver not starting:**
- Verify `SLACK_TOKEN` and `SLACK_COOKIE` in `.env`
- Check logs: `docker-compose logs archiver`

**Viewer showing "Waiting for archiver...":**
- First backup is in progress, wait for completion
- Check archiver logs to monitor progress

**Web interface not loading:**
- Ensure first backup completed: `docker-compose logs viewer`
- Verify port 4000 is not in use: `lsof -i :4000`

**Data not updating:**
- Check `SYNC_INTERVAL` setting
- Verify archiver is running: `docker-compose ps`

## Maintenance

```bash
# View real-time logs
docker-compose logs -f viewer

# Restart specific service
docker-compose restart archiver

# Clean up old data
docker-compose down
rm -rf data/
```

## Security Notes

> [!WARNING]
> - Never commit `.env` file to version control
> - Keep your `SLACK_TOKEN` and `SLACK_COOKIE` secure
> - The viewer is accessible to anyone on `localhost:4000` - use a reverse proxy with authentication for production

## License

This solution uses:
- [slackdump](https://github.com/rusq/slackdump) - Slack export tool
- [slack-export-viewer](https://github.com/hfaran/slack-export-viewer) - Web viewer for Slack exports
