---
name: start_dev_server
description: >-
  Automatically starts the local development server (npm run dev) and cleans up stale port conflicts. Trigger on any dev server intent: "npm run dev", "run dev", "start dev", "start server", "start the server", "run the app", "restart dev", "restart server", "preview app", "open in browser", "preview this", "start dev server", or "spin up local server".
---

# Start Dev Server

## Overview
This skill starts the local development server using `npm run dev`, cleans up any stale processes occupying port `5173`, and immediately opens `http://localhost:5173/` in the built-in in-app browser by default.

## Workflow

### 1. Clean up Stale Processes
Run the following PowerShell command to forcefully terminate any processes running on port 5173 (this handles the "port already in use" error).

```powershell
$port = 5173
$tcp = Get-NetTCPConnection -LocalPort $port -ErrorAction SilentlyContinue
if ($tcp) { Stop-Process -Id $tcp.OwningProcess -Force -ErrorAction SilentlyContinue }
```

### 2. Start the Server
Run the local development server command as a background daemon (`IsDaemon: true`, `WaitMsBeforeAsync: 3000`).
```powershell
npm run dev
```

### 3. Open in In-App Browser (Default)
Unless the user explicitly says not to open a browser (e.g., "server only" or "headless"), immediately delegate to the `browser` subagent (`TypeName: "browser"`, `Model: "flash"`) to open `http://localhost:5173/` in the built-in browser pane and confirm it rendered cleanly.

### 4. Handle Missing Dependencies (Optional)
If the server fails to start with errors indicating missing modules, run `npm install` and then repeat step 2.

## Common Mistakes
- **Polling for status:** Do not wait for `npm run dev` to finish. It is a long-running daemon process and should be sent to the background (`IsDaemon: true`).
- **Not cleaning up the port:** Always run the cleanup PowerShell script first, otherwise the new server instance will crash if port 5173 is occupied.
- **Forgetting the in-app browser:** Always open `http://localhost:5173/` via the `browser` subagent right after the dev server is ready.
