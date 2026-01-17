# Odoo Development Environment Guide

## What We Installed

### Source Installation (Not CLI)
We installed Odoo from **source code**, not as a packaged CLI tool. Here's what we set up:

| Component | Description | Location |
|-----------|-------------|----------|
| Odoo Source Code | The full Odoo 19.0 codebase | `C:\Users\PC\Desktop\odoo` |
| Tutorial Modules | Official Odoo tutorial addons | `C:\Users\PC\Desktop\odoo-tutorials` |
| PostgreSQL 16 | Database server | `C:\Program Files\PostgreSQL\16` |
| Python Dependencies | Libraries Odoo needs | Installed via pip |
| Configuration File | Odoo settings | `C:\Users\PC\Desktop\odoo\odoo.conf` |

### What is `odoo-bin`?
`odoo-bin` is the **Odoo executable script** - it's the entry point to run Odoo. It's not a "CLI tool" like npm or git, but rather the Python script that starts the Odoo server.

---

## How to Run Odoo

### Start Odoo Server
Open a terminal (Command Prompt or PowerShell) and run:

```bash
cd C:\Users\PC\Desktop\odoo
python odoo-bin -c odoo.conf
```

Then open your browser to: **http://localhost:8069**

### Stop Odoo Server
Press `Ctrl + C` in the terminal where Odoo is running.

### Quick Start (One-liner)
```bash
python C:\Users\PC\Desktop\odoo\odoo-bin -c C:\Users\PC\Desktop\odoo\odoo.conf
```

---

## How to See UI Changes (Hot Reload)

### For Python Changes
We configured `dev_mode = reload` in `odoo.conf`. This means:
- Python file changes are **auto-detected**
- Server restarts automatically when you save a `.py` file

### For JavaScript/OWL Changes (Frontend)
Odoo doesn't have hot reload like React. Here's what to do:

#### Method 1: Hard Refresh (Quick)
After saving your JS/XML changes:
1. Go to your browser
2. Press `Ctrl + Shift + R` (hard refresh, clears cache)

#### Method 2: Enable Assets Debug Mode
Add `?debug=assets` to your URL:
```
http://localhost:8069/web?debug=assets
```
This disables JS/CSS bundling and makes debugging easier.

#### Method 3: Update Module (For XML/View Changes)
If changes don't appear, update the module:
1. Go to **Apps**
2. Find your module (e.g., `awesome_owl`)
3. Click the **three dots menu** (...)
4. Click **Upgrade**

Or via command line:
```bash
python odoo-bin -c odoo.conf -u awesome_owl
```

### For CSS/SCSS Changes
Same as JavaScript - hard refresh (`Ctrl + Shift + R`) usually works.

---

## Development Workflow

### Typical Workflow
1. **Start Odoo** in a terminal (keep it running)
2. **Edit code** in your editor (VS Code recommended)
3. **Save the file**
4. **Refresh browser** (`Ctrl + Shift + R`)
5. See your changes!

### Recommended Setup
Open two terminals:
- **Terminal 1**: Running Odoo server
- **Terminal 2**: For git commands, installing packages, etc.

---

## Useful Commands

### Start with specific database
```bash
python odoo-bin -c odoo.conf -d odoo-db
```

### Update a module
```bash
python odoo-bin -c odoo.conf -u awesome_owl -d odoo-db
```

### Update multiple modules
```bash
python odoo-bin -c odoo.conf -u awesome_owl,awesome_dashboard -d odoo-db
```

### Install a new module via CLI
```bash
python odoo-bin -c odoo.conf -i module_name -d odoo-db
```

### Start with debug mode
```bash
python odoo-bin -c odoo.conf --dev=all
```

---

## Debug Modes

Add these to your URL for different debug features:

| URL Parameter | Description |
|---------------|-------------|
| `?debug=1` | Basic debug mode |
| `?debug=assets` | Debug mode + unminified JS/CSS |
| `?debug=tests` | Enable test mode |

Example: `http://localhost:8069/web?debug=assets`

---

## Your Credentials

| Item | Value |
|------|-------|
| Database Name | `odoo-db` |
| Master Password | `aydi-jcje-yuqu` |
| Odoo URL | http://localhost:8069 |
| DB User | `odoo` |
| DB Password | `odoo` |

---

## File Structure

```
C:\Users\PC\Desktop\
├── odoo/                      # Odoo 19.0 source code
│   ├── odoo-bin               # Main executable
│   ├── odoo.conf              # Configuration file
│   ├── addons/                # Built-in Odoo modules
│   └── odoo/                  # Core Odoo framework
│
└── odoo-tutorials/            # Tutorial modules (YOUR WORK HERE)
    ├── awesome_owl/           # Chapter 1 - OWL basics
    ├── awesome_dashboard/     # Chapter 2 - Dashboard
    ├── awesome_gallery/       # Gallery tutorial
    └── awesome_kanban/        # Kanban tutorial
```

---

## Comparison: React vs Odoo Development

| Feature | React | Odoo |
|---------|-------|------|
| Start dev server | `npm run start` | `python odoo-bin -c odoo.conf` |
| Hot reload (JS) | Automatic | Hard refresh (`Ctrl+Shift+R`) |
| Hot reload (Python) | N/A | Automatic (with dev_mode) |
| View changes | Instant | Refresh browser |
| Update component | Automatic | Upgrade module (sometimes) |

---

## Troubleshooting

### "Port 8069 already in use"
Another Odoo instance is running. Kill it or use a different port:
```bash
python odoo-bin -c odoo.conf --http-port=8070
```

### "Module not found"
Make sure addons_path in `odoo.conf` includes your module's parent folder.

### Changes not showing
1. Hard refresh: `Ctrl + Shift + R`
2. Clear browser cache
3. Upgrade the module
4. Restart Odoo server

### Database connection error
Make sure PostgreSQL is running (check Windows Services).

---

## Next Steps

1. Start with **Chapter 1** (awesome_owl) - Learn the OWL framework
2. Edit files in `C:\Users\PC\Desktop\odoo-tutorials\awesome_owl\`
3. Follow the official tutorial at: https://www.odoo.com/documentation/19.0/developer/tutorials/

Good luck with your Odoo learning journey!
