# Python Dev Container Starter (GHCR Base)

Fast, reproducible Python 3.12 environment for **GitHub Codespaces** and **VS Code Dev Containers**.  
This repo uses a **prebuilt base image** so first open is quick; add per‑repo extras with a tiny `requirements-extra.txt`.

---

## 🚀 Quick start (GitHub Codespaces — recommended)

1. Click **Code → Codespaces → Create codespace on main**.  
2. It pulls **`ghcr.io/<OWNER>/py-base:1.0`** and opens the dev container.  
3. Verify it works:
   ```bash
   python main.py
   ```

> The devcontainer references the public image in `.devcontainer/devcontainer.json`. Replace `<OWNER>` with your org or username.

---

## 💻 Local setup (VS Code + Docker Desktop)

**Prereqs**
- Docker Desktop
- VS Code
- VS Code extension: **Dev Containers** (`ms-vscode-remote.remote-containers`)

**Open in container**
1. Open this folder in VS Code.  
2. Press `F1` → **Dev Containers: Rebuild and Reopen in Container**.  
3. Then run:
   ```bash
   python main.py
   ```

---

## 📁 What’s in here?

- **`.devcontainer/devcontainer.json`** → points to the GHCR image; installs extras if `requirements-extra.txt` exists.  
- **`requirements-extra.txt`** → _optional_. Add **repo-specific** Python packages here (keep it small).  
- **`main.py`** → tiny sanity check (prints Python version + hello).  
- **`starter.ipynb`** → starter notebook for class/labs (open via Jupyter in VS Code).

---

## ➕ Installing per‑repo extras

If this repo needs additional libraries, add them to `requirements-extra.txt`, for example:

```text
fastapi==0.115.*
uvicorn[standard]==0.30.*
```

On open, the container will install them automatically **only if the file exists** via the devcontainer `updateContentCommand`.

---

## 🧱 Base image & versioning

- Current base: **`ghcr.io/<OWNER>/py-base:1.0`** (public).  
- Keep the tag **pinned** in this repo for reproducibility.  
- When a new base is published (e.g., `1.1`), bump this line in `.devcontainer/devcontainer.json`:
  ```jsonc
  "image": "ghcr.io/<OWNER>/py-base:1.1"
  ```
- Reopen/Rebuild in container to pull the new image.

**Tip:** Leave older tags (e.g., `1.0`) available until all teaching repos have moved.

---

## 🧪 Verify the environment

Inside the container:

```bash
python - <<'PY'
import sys, numpy, pandas, matplotlib
print("Python:", sys.version.split()[0])
print("NumPy:", numpy.__version__)
print("Pandas:", pandas.__version__)
print("Matplotlib:", matplotlib.__version__)
PY
```
