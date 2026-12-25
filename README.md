# SP-Ops-Google-Appscripts

Monorepo for managing and deploying the three Google Apps Script projects on merge/push to `main` via GitHub Actions and `@google/clasp`:

| Project | Folder | GitHub Secret (Script ID) |
| :--- | :--- | :--- |
| **SP CORE** | `sp-core/` | `SP_CORE_SCRIPT_ID` |
| **SP OPS** | `sp-ops/` | `SP_OPS_SCRIPT_ID` |
| **SP Ashram Support** | `sp-ashram-support/` | `SP_ASHRAM_SUPPORT_SCRIPT_ID` |

---

## One-Time Setup (Collaborator with Node.js)

1. **Enable the Google Apps Script API** on the Google account that owns/edits the scripts:
   - Open https://script.google.com/home/usersettings and turn **Google Apps Script API** **On**.
2. **Generate `~/.clasprc.json` locally:**
   ```bash
   npm install -g @google/clasp
   clasp login
   ```
3. **Add GitHub Repository Secrets** in **Settings → Secrets and variables → Actions**:
   - `CLASPRC_JSON`: full contents of `~/.clasprc.json` (`%USERPROFILE%\.clasprc.json` on Windows)
   - `SP_CORE_SCRIPT_ID`: Apps Script ID for **SP CORE**
   - `SP_OPS_SCRIPT_ID`: Apps Script ID for **SP OPS**
   - `SP_ASHRAM_SUPPORT_SCRIPT_ID`: Apps Script ID for **SP Ashram Support**
   *(Alternatively, you can put each `scriptId` directly in `<project>/.clasp.json`; if a secret is set, it takes precedence.)*
4. **Pull existing code into each `src/` folder (first time):**
   ```bash
   # Example for sp-core (repeat for sp-ops and sp-ashram-support)
   cd sp-core
   # Put scriptId in .clasp.json, then:
   clasp pull
   ```
   Commit and push to `main`.

---

## How Deployment Works

- **Automatic on `main`:** Any push or merged PR to `main` checks which of `sp-core/`, `sp-ops/`, or `sp-ashram-support/` changed and runs `clasp push --force` only for those changed project(s).
- **Manual trigger:** From GitHub **Actions → Deploy Apps Script → Run workflow**, you can deploy `all` or a single project on demand.
- **Safety guard:** A project is skipped (not overwritten) if its `scriptId` is blank or its `src/` folder does not yet contain any `.gs`, `.js`, or `.html` files.
