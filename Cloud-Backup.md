# Cloud Backup — Google Drive & GitHub

SuperLocalMemory v3.4.10+ can automatically back up your memory databases to **Google Drive** and **GitHub**. All credentials are stored in your OS keychain — never in plaintext.

## GitHub Backup (Recommended)

Works out of the box. No additional setup needed beyond a Personal Access Token.

### Setup (2 minutes)

1. Open the SLM Dashboard (`http://localhost:8765`)
2. Click the **account widget** in the sidebar → click the **GitHub icon**
3. **Personal Access Token**: Click [Create one here](https://github.com/settings/tokens/new?scopes=repo&description=SLM+Backup) — GitHub opens with `repo` scope pre-selected. Generate and copy.
4. **Repository Name**: Default `slm-backup` (or anything you want)
5. Click **Connect**

SLM automatically:
- Verifies your token
- Creates a **private** repository (always private)
- Initializes it with a README
- Shows your avatar and username in the sidebar

### How It Works

| Feature | Detail |
|---|---|
| Storage format | GitHub Releases (assets) — no Git LFS needed |
| Databases included | memory.db, learning.db, audit_chain.db, code_graph.db, pending.db |
| Retention | Last 5 releases kept, older auto-deleted |
| Max file size | 2 GB per release (GitHub limit) |
| Runs in | Background thread — dashboard never freezes |

### Restoring from GitHub

```bash
# Download latest release assets from your slm-backup repo
gh release download --repo YOUR_USERNAME/slm-backup --dir /tmp/slm-restore
cp /tmp/slm-restore/*.db ~/.superlocalmemory/
slm restart
```

---

## Google Drive Backup

Google Drive backup requires a one-time OAuth client setup through Google Cloud Console.

### Why Is This Needed?

Google requires every application to register an "OAuth client" before it can access your Drive. This is a security measure — you know exactly which application accesses your data.

> **Note:** We're working on getting our OAuth app verified by Google so this setup won't be needed in a future release. For now, follow the steps below.

### Setup (5 minutes)

#### Step 1: Create a Google Cloud Project

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Click the project dropdown → **New Project**
3. Name: `slm-backup` → **Create**

#### Step 2: Enable APIs

Go to **APIs & Services** → **Library**, then enable:
- **Google Drive API**
- **People API**

#### Step 3: Configure OAuth Consent Screen

1. Go to **APIs & Services** → **OAuth consent screen**
2. Select **External** → **Create**
3. Fill in:
   - App name: `SuperLocalMemory`
   - Support email: your email
   - Developer contact email: your email
4. **Save and Continue** through all steps
5. Go to **Test users** → **Add users** → add your Google email

#### Step 4: Create OAuth Client

1. Go to **APIs & Services** → **Credentials**
2. **Create Credentials** → **OAuth client ID**
3. Type: **Web application**
4. Name: `SLM Dashboard`
5. Authorized redirect URIs:
   ```
   http://localhost:8765/api/backup/oauth/google/callback
   ```
6. Click **Create**
7. Copy the **Client ID** and **Client Secret**

#### Step 5: Connect in SLM

1. Open the SLM Dashboard
2. Click the **Google icon** in the sidebar
3. Paste Client ID and Client Secret
4. Click **Save & Connect Google Drive**
5. Google login opens — sign in and click **Allow**
6. Done!

### How It Works

| Feature | Detail |
|---|---|
| Storage location | `SLM-Backup/` folder in your Google Drive |
| File behavior | Replaces in-place (no duplicates) |
| Databases included | All managed databases |
| Credentials stored in | OS Keychain (macOS/Windows) or `.credentials.json` (Linux) |

---

## Sync & Schedule

| Action | How |
|---|---|
| Manual sync | Click **Sync Now** in sidebar widget |
| Auto-backup | Runs on schedule (default: weekly). Cloud sync triggers after each auto-backup |
| Export | Click **download icon** → downloads compressed `.gz` file |
| Configure | **Settings** → **Backup Configuration** → interval, max backups |

---

## What Gets Backed Up

| Database | Contents |
|---|---|
| `memory.db` | Facts, entities, graph edges, embeddings, sessions |
| `learning.db` | Learning signals, behavioral patterns, ranker |
| `audit_chain.db` | Audit trail, compliance |
| `code_graph.db` | Code knowledge graph |
| `pending.db` | Pending operations queue |

All backups use SQLite's `sqlite3.backup()` API — atomic, consistent snapshots even while the daemon is running.

---

## Security

- GitHub repos are **always private** (hardcoded)
- Credentials in **OS keychain** (macOS Keychain / Windows Credential Locker / Linux Secret Service)
- Google OAuth tokens can be revoked: [Google Account Permissions](https://myaccount.google.com/permissions)
- GitHub PATs can be revoked: [GitHub Token Settings](https://github.com/settings/tokens)

---

## Troubleshooting

| Issue | Solution |
|---|---|
| "Sync failed" | Check destination status in Settings. Token may be expired — reconnect |
| Google "Connection Failed" | Add yourself as test user in OAuth consent screen. Verify redirect URI matches exactly |
| Dashboard freezes during sync | Update to v3.4.10+ — syncs now run in background threads |
