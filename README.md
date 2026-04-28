# QuickFixx24 Staff Verification — Integration Guide

Adds a `/verify/` system to your existing `quickfixx24.github.io/website` repo
**without touching your current homepage.**

Live verification URLs will look like:
```
https://quickfixx24.github.io/website/verify/md-karim-hossain/
https://quickfixx24.github.io/website/verify/rahim-uddin/
```

---

## Files to Upload to Your Repo

Upload these into your existing `quickfixx24/website` GitHub repo:

```
_config.yml                          ← replaces or creates config
_layouts/
  verification.html                  ← ID card template
_staff_members/
  _TEMPLATE.md                       ← copy this to add new staff
  md-karim-hossain.md                ← sample: driver
  rahim-uddin.md                     ← sample: electrician
.github/
  workflows/
    deploy.yml                       ← auto-deploy on push
```

> ⚠️ Do NOT upload a new `index.html` — your existing homepage is kept as-is.

---

## Step-by-Step Upload (GitHub Web UI)

### Step 1 — Upload `_config.yml`

1. Go to `github.com/quickfixx24/website`
2. Click **Add file → Upload files**
3. Upload `_config.yml`
4. Commit: *"Add Jekyll config for staff verification"*

### Step 2 — Create `_layouts/verification.html`

1. Click **Add file → Create new file**
2. Type path: `_layouts/verification.html`
3. Paste the full contents of `_layouts/verification.html`
4. Commit: *"Add verification layout"*

### Step 3 — Create `_staff_members/` folder

GitHub doesn't allow empty folders, so create the first file directly:

1. Click **Add file → Create new file**
2. Type path: `_staff_members/md-karim-hossain.md`
3. Paste contents of `md-karim-hossain.md`
4. Commit: *"Add Karim to staff directory"*

Repeat for `rahim-uddin.md` and `_TEMPLATE.md`.

### Step 4 — Add GitHub Actions Workflow

1. Create file at path: `.github/workflows/deploy.yml`
2. Paste contents of `deploy.yml`
3. Commit: *"Add GitHub Actions deploy workflow"*

### Step 5 — Enable GitHub Pages

1. Go to **Settings → Pages**
2. Under **Source**, select **GitHub Actions**
3. Save

---

## Adding a New Staff Member

1. Go to `_staff_members/` in the repo
2. Click **Add file → Create new file**
3. Name it: `firstname-lastname.md` (lowercase, hyphens)
4. Copy `_TEMPLATE.md`, fill in the fields:

```yaml
---
layout: verification
name: "Nadia Akter"
designation: "Plumber"
designation_bengali: "প্লাম্বার"
department: "Home Services — Plumbing"
employee_id: "QFX-PLM-0012"
join_date: "June 2024"
blood_group: "A+"
phone: "+880 1805-455811"
service_area: "GEC, Panchlaish"
location: "CU Gate Base"
---
```

5. Commit → page live in ~2 minutes at:
   `https://quickfixx24.github.io/website/verify/nadia-akter/`

---

## Employee ID Convention

| Department          | Format           | Example          |
|---------------------|------------------|------------------|
| Driver / Vehicle    | QFX-DRV-XXXX     | QFX-DRV-0001     |
| Electrician         | QFX-ELC-XXXX     | QFX-ELC-0007     |
| Plumber             | QFX-PLM-XXXX     | QFX-PLM-0012     |
| AC Technician       | QFX-ACT-XXXX     | QFX-ACT-0003     |
| Tech/Device         | QFX-TEC-XXXX     | QFX-TEC-0005     |
| Admin               | QFX-ADM-XXXX     | QFX-ADM-0001     |

---

## Adding Staff Photos

1. Navigate to `assets/images/staff/` (create folder if needed)
2. Upload photo named after employee ID: `QFX-DRV-0001.jpg`
3. In their `.md` file, uncomment and set:

```yaml
photo_url: "/website/assets/images/staff/QFX-DRV-0001.jpg"
```

---

## QR Code Generation

```bash
pip install qrcode[pil]
python tools/batch_qr.py --csv tools/staff_urls.csv --out qr_codes/
```

Edit `staff_urls.csv`:
```csv
slug,name,base_url
md-karim-hossain,Md. Karim Hossain,https://quickfixx24.github.io/website
rahim-uddin,Rahim Uddin,https://quickfixx24.github.io/website
```

---

## Monitoring

Go to the **Actions** tab in your repo:
- ✅ Green = build successful, page is live
- ❌ Red = YAML error — check for missing colons or unclosed quotes
