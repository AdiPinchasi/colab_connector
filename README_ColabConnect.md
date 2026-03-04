# ⚡ ColabConnect

A lightweight, single-file web app that opens any GitHub notebook directly in Google Colab — no sign-in, no install, no backend.

---

## 🚀 Quick Start

1. Download `colab-connector.html`
2. Open it in any browser
3. Paste your GitHub notebook URL → click **Open ↗**

That's it.

---

## 🎯 The Problem It Solves

Normally, opening a GitHub notebook in Colab takes 5+ steps:

1. Go to GitHub, find your notebook
2. Open Colab separately
3. File → Open notebook
4. Click the GitHub tab
5. Paste the URL and search

**ColabConnect does it in 1 step** — paste your GitHub URL, click open.

---

## ✨ Features

### GitHub → Colab
Paste any GitHub notebook URL and it instantly builds the correct Colab link and opens it in a new tab.

**Supported URL formats:**
```
https://github.com/user/repo/blob/branch/notebook.ipynb
https://raw.githubusercontent.com/user/repo/branch/notebook.ipynb
https://gist.github.com/user/gistid
```

### Google Drive → Colab
Paste a Google Drive share link or file ID and open the notebook directly in Colab.

```
https://drive.google.com/file/d/FILE_ID/view
```

### Badge Generator
Generate an "Open in Colab" badge for your README in Markdown, HTML, or RST format.

**Markdown:**
```markdown
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/user/repo/blob/main/notebook.ipynb)
```

### History
Tracks every notebook you've opened in the current session for quick re-access.

---

## 💡 How It Works

Google Colab has a built-in URL scheme:

```
https://colab.research.google.com/github/{user}/{repo}/blob/{branch}/{path}
```

ColabConnect simply parses your GitHub URL and constructs this link automatically — nothing more, nothing less. No API calls, no server, no data sent anywhere.

---

## 📋 Once Your Notebook Is Open in Colab

**Clone & run your full repo:**
```python
!git clone https://github.com/yourname/yourrepo.git
!pip install -r yourrepo/requirements.txt
!python yourrepo/script.py
```

**Save work to Google Drive so it persists:**
```python
from google.colab import drive
drive.mount('/content/drive')
!cp notebook.ipynb /content/drive/MyDrive/
```

**Use a free GPU:**
- Runtime → Change runtime type → T4 GPU → Save

---

## 🛠 Tech Stack

| | |
|---|---|
| **Frontend** | Vanilla HTML, CSS, JavaScript |
| **Dependencies** | None — zero libraries |
| **Backend** | None — runs entirely in the browser |
| **Storage** | `sessionStorage` for history (local only) |

---

## 📁 File Structure

```
colab-connector.html    ← the entire app (single file)
README.md               ← this file
```

---

## ⚠️ Requirements

- Your GitHub repository must be **public** for Colab to access it
- For private notebooks, use the **Google Drive** tab instead
- Any modern browser (Chrome, Firefox, Safari, Edge)

---

## 📄 License

MIT — free to use, modify, and share.
