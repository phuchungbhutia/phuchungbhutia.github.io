---
title: "The Ultimate Guide to Audit Reporting and Mobile Publishing"
date: "2026-12-12"
categories: ["Productivity", "Static Site Generators", "DevOps", "Mobile Workflows"]
tags: ["Obsidian", "Notion", "Hugo", "Quartz", "GitHub Pages", "Android", "Termux", "Audit Reports", "Markdown"]
description: "A comprehensive guide to capturing, organizing, and publishing field audit reports using Notion, Obsidian, Hugo, Quartz, and Android Git workflows."
---
# The Ultimate Guide to Audit Reporting and Mobile Publishing

Field documentation, audit reporting, and technical blogging share a core set of requirements. You must capture structured observations, attach high-resolution photographic evidence, organize tabular data, and publish or export the final output reliably. This is often required while moving between desktop workstations and mobile devices in the field.

This guide covers every layer of the workflow:
- Tool selection: Notion versus Obsidian for structured audit reporting and photographic evidence.
- Audit reporting in Notion: Building relational findings databases, reusable templates, multi-column image layouts, and clean PDF exports.
- Audit reporting in Obsidian: Configuring local-first attachment folders, YAML metadata properties, Markdown tables, pixel-width image scaling, and PDF generation.
- Desktop blogging with Obsidian and Hugo: Turning an existing Hugo repository into an Obsidian vault, resolving Wikilink versus standard Markdown conflicts, handling Page Bundles versus static images, and automating commits.
- Digital gardening with Quartz and GitHub Pages: Setting up Quartz from scratch, configuring GitHub Actions deployment workflows, and publishing wikilinked notes.
- Mobile publishing on Android: Full step-by-step setup for Obsidian Git, Hybrid Git Sync, and Termux with native Git and one-tap home screen widgets.
- Field optimization and troubleshooting: Automatic image compression scripts and solutions for common sync, build, and rendering errors.

## Tool Selection: Notion versus Obsidian for Audit Reports

Before configuring templates or pipelines, it helps to understand how Notion and Obsidian differ at an architectural level when handling field observations and photographs.

| Feature | Notion | Obsidian |
| --- | --- | --- |
| **Core Architecture** | Cloud-hosted block editor and relational database | Local-first plain-text Markdown file manager |
| **Photo Layout and Resizing** | Native drag-and-drop multi-column grids, visual edge resizing, and built-in captions | Attachment links. Resizing uses pixel syntax or HTML and CSS |
| **Structured Metadata** | Native database properties (Select, Multi-select, Date, Person, Formula) | YAML Frontmatter, queryable via community plugins like Dataview or Bases |
| **Templates** | One-click database page templates with pre-populated blocks and sub-tables | Core Templates plugin or advanced Templater community plugin |
| **PDF Export Engine** | Clean cloud renderer with A4 or Letter sizing and automatic scaling | Native Chromium-based PDF exporter, customizable via CSS snippets |
| **Offline and Field Reliability** | Limited offline caching; heavy photo uploads require active internet | Native offline operation; files write directly to local device storage |
| **Data Ownership and Privacy** | Stored on Notion cloud servers | Local ownership on your hard drive or phone storage; ideal for confidential audits |
| **Web Publishing** | Public share links or Notion Sites | Direct integration with Hugo, Jekyll, Quartz, or Obsidian Publish |

### Verdict
- Choose Notion if you work in a collaborative team environment with constant internet access, need visual side-by-side photo columns without touching syntax, and want instant client-ready PDF exports.
- Choose Obsidian if you conduct audits in remote or offline locations, handle sensitive records that cannot live on third-party SaaS clouds, or want your notes to double as a static website on GitHub Pages.

## Step-by-Step Audit Reporting in Notion

Notion excels when you treat each audit observation as a database record rather than a standalone loose document.

### Create the Audit Findings Database
1. Create a new blank page in your workspace and name it **Master Audit Log**.
2. Type `/table` in the page body and select **Table view** then **New database**.
3. Rename the default `Name` column to **Observation ID and Title** (for example, `OBS-001: Exposed Junction Box`).
4. Click the `+` icon on the right side of the table header to add structured tracking properties:
   - **Status** (Select): Add options `Open`, `In Progress`, `Pending Verification`, and `Closed`.
   - **Severity** (Select): Add options `Critical`, `High`, `Medium`, and `Low` (color-code them red, orange, yellow, and gray).
   - **Audit Date** (Date): Set date format to ISO (`YYYY-MM-DD`) or regional format (`DD/MM/YYYY`).
   - **Location or Asset ID** (Text): For recording floor, room, rack, or equipment serial numbers.
   - **Auditor** (Person or Text): Assigns responsibility.

### Build a Standardized Observation Template
1. In the top-right corner of your database, click the small dropdown arrow next to the blue **New** button and select **+ New template**.
2. Title the template **Standard Field Observation**.
3. Build the body layout using slash commands:
   - Type `/h2` and enter **1. Executive Observation and Risk Summary**. Follow it with a placeholder paragraph explaining the root cause and compliance standard violated.
   - Type `/h2` and enter **2. Photographic Evidence**.
   - Type `/image` to insert an empty Image placeholder block.
   - Type `/h2` and enter **3. Inspection Measurements and Data**.
   - Type `/table` and select **Table** (choose Simple table, not database) to insert a clean inline data table for readings, serial numbers, or pass/fail checks.
4. Click outside the template modal to save. Set it as the **Default** template for all views via the menu next to the template name.

### Capture Photos, Create Side-by-Side Columns, and Populate Data
1. Click **New** in your database to generate a new finding. The template auto-populates.
2. **Adding Photos (Desktop or Mobile)**:
   - On **Desktop**, drag and drop `.jpg` or `.png` files directly onto the image block.
   - On **Mobile (Notion App)**, tap inside the page, tap the `+` icon, select **Image**, then **Take a photo** to shoot directly from your phone camera into the report.
3. **Arranging Photos Side-by-Side**:
   - Drag a second image block to the far right edge of the first image until a vertical blue drop-guide appears. Release the mouse button to place two photos side-by-side in equal columns (ideal for Before versus After comparisons).
4. **Adding Reference Captions**:
   - Hover over any uploaded photo, click **Caption**, and label it clearly (for example, *Figure 1.1 — Thermal scan showing 78 degree Celsius hotspot on Breaker B4*).
5. **Filling Inline Tables**:
   - Click inside your simple table to add rows and columns and record quantitative measurements.

### Export a Clean PDF Report
1. Open the completed audit page (or the parent database page if exporting a full summary).
2. Click the menu in the top-right corner and select **Export**.
3. Configure the export modal:
   - **Export format**: `PDF`
   - **Include content**: `Everything` (ensures subpages and images render)
   - **Page size**: `A4`
   - **Scale percent**: `90%` or `100%` (prevents wide tables from clipping at page margins)
4. Click **Export** to download the finalized PDF.

## Step-by-Step Audit Reporting in Obsidian

Obsidian stores every report as a portable `.md` file on your local drive, making it ideal for offline field audits, strict data compliance, and local archiving.

### Configure Vault Folders and Attachment Routing
Keeping raw camera images out of your root folder prevents vault clutter and broken relative links.
1. Create two top-level folders in your Obsidian vault:
   - `Audits/` (for your report Markdown files)
   - `Attachments/` (for all captured photos and PDFs)
2. Open **Settings** (gear icon) then **Files and links**.
3. Configure these exact options:
   - **Default location for new attachments**: Select `In the folder specified below`.
   - **Attachment folder path**: Enter `Attachments`.
   - **Automatically update internal links**: Toggle **ON** (so renaming an image automatically updates every report referencing it).

### Create a Master Audit Report Template
1. Open **Settings** then **Core plugins** and toggle **Templates** **ON**.
2. Create a folder named `Templates/` and set **Template folder location** to `Templates` in **Settings** then **Templates**.
3. Create a new note inside `Templates/` named `Audit-Report-Template.md` and paste the following structure:

```markdown
---
title: "Audit Report: [Facility or System Name]"
audit_id: "AUD-{{date:YYYYMMDD}}-01"
date: "{{date:YYYY-MM-DD}}"
auditor: "Phuchung Bhutia"
location: ""
status: "Draft"
severity: "Medium"
categories: ["Audit", "Field Inspection"]
tags: ["audit", "compliance", "inspection"]
---

# Audit Report: [Facility or System Name]

## 1. Scope and Executive Summary
- **Inspection Date:** {{date:YYYY-MM-DD}}
- **Area Inspected:** 
- **Overall Compliance Rating:** 

### Key Findings Summary
Provide a concise high-level summary of critical observations and immediate actions required.

---

## 2. Detailed Observations and Photographic Evidence

### Observation 01: [Title of Finding]
- **Severity:** High, Medium, or Low
- **Condition:** Describe the exact non-conformance or defect observed.
- **Root Cause:** 
- **Corrective Action Required:** 

#### Photographic Evidence
![[placeholder-photo-1.jpg|400]]
*Figure 1.1: [Describe photo evidence here]*

---

## 3. Quantitative Verification and Readings

| Check ID | Parameter or Asset | Specification or Target | Observed Value | Status | Remarks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CHK-01 | Main Input Voltage | $230\text{ V} \pm 5\%$ | $228.4\text{ V}$ | PASS | Within tolerance |
| CHK-02 | Earth Loop Impedance | $< 1.0\,\Omega$ | $1.45\,\Omega$ | FAIL | Requires re-termination |
| CHK-03 | Ambient Enclosure Temp | $< 35^\circ\text{C}$ | $31.2^\circ\text{C}$ | PASS | Normal airflow |

---

## 4. Sign-Off
- **Auditor Signature or Initials:** 
- **Site Representative:** 
- **Target Closure Date:** 
```

### Insert Photos, Resize Images, and Edit Tables
1. **Create a Report**: Create a new note inside `Audits/`, open the Command Palette (`Ctrl+P` or `Cmd+P`), run **Templates: Insert template**, and select `Audit-Report-Template`.
2. **Insert Photos**: Drag and drop images from your file manager (or paste from clipboard) directly into the note. Obsidian saves the file to `Attachments/` and inserts `![[Pasted image 20261212113400.png]]`.
3. **Resize Photos Cleanly**: Append a pipe `|` followed by the desired width in pixels:
   - `![[Pasted image 20261212113400.png|350]]` (renders at 350px wide)
   - To place two photos side-by-side, put them on the same line without a line break and set each width to `300`:
     ```markdown
     ![[before.jpg|300]] ![[after.jpg|300]]
     ```
4. **Edit Tables Visually**: Modern Obsidian includes a built-in visual table editor. Right-click any cell to insert or delete rows and columns, or align text. For spreadsheet-like formulas and auto-sorting, install the **Advanced Tables** community plugin.

### Export to PDF with Clean Page Breaks
1. Open your completed audit note.
2. Click the **More options** icon in the top-right corner of the editor pane and choose **Export to PDF**.
3. Set **Page size** to `A4`, adjust **Margins** to `Default`, and click **Export**.
4. If you want to force a clean page break before a major section in your PDF, insert this HTML snippet anywhere in your Markdown file:
   ```html
   <div style="page-break-after: always;"></div>
   ```

## Blogging with Obsidian and Your Existing Hugo and GitHub Pages Site

If you already host a Hugo blog on GitHub Pages, you do not need to migrate platforms or copy and paste articles. You can open your local Hugo repository directly inside Obsidian so Obsidian acts as a focused local content management system.

### Open Your Hugo Repository as an Obsidian Vault
1. Launch Obsidian and click **Open folder as vault**.
2. Select the root directory of your local Hugo repository (for example, `~/projects/phuchungbhutia.github.io/`).
   - Opening the **root repository folder** (rather than just `content/`) allows Obsidian to access both `content/posts/` and `static/images/` simultaneously.

### Configure Obsidian Settings for Hugo Compatibility
By default, Obsidian uses `[[Wikilinks]]`, which the Hugo Goldmark Markdown parser does not render out of the box. Change three settings in **Settings** then **Files and links**:
1. **New link format**: Change to `Relative path to file`.
2. **Use `[[Wikilinks]]`**: Toggle **OFF**. Obsidian will now generate standard Markdown links (`![alt text](path/to/image.jpg)`), which work identically in Obsidian Live Preview and Hugo HTML builds.
3. **Default location for new attachments**: Choose one of the two recommended Hugo organization strategies below.

### Choose Your Image Architecture
#### Strategy A: Hugo Page Bundles (Recommended)
In Hugo, if you organize each blog post as a folder containing `index.md` and its images, both Obsidian and Hugo resolve relative links natively without any path rewriting.
```text
content/
└── posts/
    └── audit-workflow-guide/
        ├── index.md
        ├── diagram-1.png
        └── field-photo.jpg
```
- **Obsidian Setting**: Set **Default location for new attachments** to `Same folder as current file`.
- **Result**: Dragging `field-photo.jpg` into `index.md` inserts `![field-photo](field-photo.jpg)`. It renders immediately inside Obsidian and builds cleanly to `/posts/audit-workflow-guide/field-photo.jpg` in Hugo.

#### Strategy B: Single Markdown Files and Static Folder
If you prefer flat Markdown files (`content/posts/my-post.md`) and store all media inside `static/images/`:
- **Obsidian Setting**: Set **Default location for new attachments** to `In the folder specified below` then `static/images`.
- **Important Note on Paths**: When Obsidian inserts a relative link from `content/posts/` to `static/images/`, it writes `![photo](../../static/images/photo.jpg)`. Hugo serves files inside `static/` from the root URL `/images/photo.jpg`.
- **How to Fix Automatically**: Install the **Custom Attachment Location** community plugin in Obsidian and configure the generated path format so links resolve cleanly, or use the Hugo static mount render hook in `layouts/_default/_markup/render-image.html`:
```html
{{- $src := .Destination | strings.TrimPrefix "../../static" | strings.TrimPrefix "../static" -}}
<img src="{{ $src | safeURL }}" alt="{{ .Text }}" {{ with .Title }}title="{{ . }}"{{ end }} loading="lazy" />
```
Saving that template in `layouts/_default/_markup/render-image.html` teaches Hugo to automatically strip `../../static` from any Obsidian relative image link.

### Create a Hugo Post Template with Timezone Offset
Create `Templates/Hugo-Post.md` in your vault:
```yaml
---
title: "{{title}}"
date: {{date:YYYY-MM-DD}}T{{time:HH:mm:ss}}+05:30
draft: false
categories: ["Technology"]
tags: ["Obsidian", "Hugo"]
summary: ""
---

Write your introduction here...
```
Including `+05:30` ensures Hugo never treats a newly published post as future-dated when GitHub Actions builds your site in UTC.

### Publish from Desktop Obsidian via Obsidian Git
1. Open **Settings** then **Community plugins** then turn off Restricted Mode then **Browse**.
2. Search for **Git** (by Vinzent03), click **Install**, and click **Enable**.
3. Open the Command Palette (`Ctrl+P`) and run **Git: Commit and sync**.
4. Obsidian stages your new post and images, commits them, and pushes to GitHub, triggering your existing GitHub Pages build automatically.

## Setting Up Quartz and GitHub Pages

If you want to publish interconnected notes, graph views, backlinks, and callouts without converting wikilinks to standard Markdown, Quartz is an open-source static site generator engineered specifically for Obsidian vaults.

### Prerequisites and Local Installation
Ensure Node.js (v22 or higher) and Git are installed on your computer.
1. On GitHub, create a new empty repository named `notes` (do not initialize it with a README or license).
2. Open your terminal and clone Quartz:
   ```bash
   git clone https://github.com/jackyzha0/quartz.git notes
   cd notes
   npm i
   npx quartz create
   ```
3. When prompted by `npx quartz create`:
   - Select **Empty Quartz**.
   - Select **Treat links as shortest path** (matches Obsidian default linking mode).
4. Test the local server:
   ```bash
   npx quartz build --serve
   ```
   Visit `http://localhost:8080` in your browser.

### Connect Your Obsidian Vault to Quartz
1. Open Obsidian then **Open folder as vault** then select `notes/content`.
2. Create `notes/content/index.md` to act as the landing page of your digital garden:
   ```markdown
   ---
   title: Welcome to My Digital Garden
   ---

   This is my public knowledge base built with Obsidian and Quartz.

   - Check out [[Audit Reporting Workflow]]
   ```
3. Set Obsidian attachment folder (**Settings** then **Files and links**) to `assets` inside `content/` so all embedded photos are included when Quartz builds the site.

### Configure GitHub Actions and Deploy to GitHub Pages
1. Link your local folder to your GitHub repository:
   ```bash
   git remote set-url origin https://github.com/phuchungbhutia/notes.git
   ```
2. Check your active branch name (`git branch`, usually `v4` or `main`).
3. Create `.github/workflows/deploy.yaml` inside your `notes` folder:
```yaml
name: Deploy Quartz site to GitHub Pages

on:
  push:
    branches:
      - v4

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - name: Install Dependencies
        run: npm ci
      - name: Build Quartz
        run: npx quartz build
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: public

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```
4. On GitHub, go to your `notes` repository then **Settings** then **Pages** then set **Source** to **GitHub Actions**.
5. Push everything live from your terminal (or via the Obsidian Git plugin):
   ```bash
   npx quartz sync
   ```
   Your Quartz site will deploy live to `https://phuchungbhutia.github.io/notes/`.

## Publishing from Android to Hugo

Writing audit observations or blog posts on your Android phone, clicking photos with your phone camera, and pushing directly to your GitHub repository works reliably once configured properly.

Because Android apps cannot execute desktop native Git binaries directly inside the Obsidian sandbox, you have two approaches:
- **Method A (Obsidian Git Plugin)**: Purely inside Obsidian using isomorphic-git. Best for lightweight repositories.
- **Method B (Termux and Native Git)**: Uses real Linux git on Android with a one-tap home screen widget. Best for large repositories, heavy commit histories, or large batches of audit photos.

### Method A: Pure Obsidian Android Setup
#### Create a GitHub Personal Access Token
Android isomorphic-git engine does not support SSH keys. You must authenticate via HTTPS using a Personal Access Token.
1. Open GitHub in your phone browser then **Settings** then **Developer settings** (at the very bottom of the left sidebar).
2. Tap **Personal access tokens** then **Tokens (classic)** then **Generate new token (classic)**.
3. Give it a note (for example, `Obsidian-Android`), set an expiration, and check the `repo` scope box.
4. Tap **Generate token** and copy the `ghp_...` string immediately.

#### Create an Empty Vault and Install the Git Plugin
1. Open the Obsidian Android app and tap **Create new vault**.
2. Name it `hugo-blog` and save it in your device internal storage (for example, `/storage/emulated/0/Documents/hugo-blog`). Do not enable Obsidian Sync or cloud sync on this folder so Git remains the single source of truth.
3. Open **Settings** (gear icon) then **Community plugins** then tap **Turn on community plugins**.
4. Tap **Browse**, search for **Git** (by Vinzent03), tap **Install**, and toggle it **ON**.

#### Authenticate and Clone Your Hugo Repository
1. Go to **Settings** then **Git** (under Community Plugins).
2. Scroll to **Authentication or Commit Author**:
   - **Username on your git server**: Enter your GitHub username.
   - **Password or Personal access token**: Paste your token.
   - **Author name for commit**: Enter your name.
   - **Author email for commit**: Enter your GitHub email address.
3. Swipe down from the top of the screen (or tap the ribbon menu) to open the **Command Palette**.
4. Search for **Git: Clone an existing remote repo** and select it.
5. Enter your repository URL:
   ```text
   https://github.com/phuchungbhutia/phuchungbhutia.github.io.git
   ```
6. When prompted for directory depth, enter `1` (a shallow clone saves significant RAM on Android) and wait for the clone notification to finish.
7. Close and reopen the vault if the folders do not appear immediately.

#### Configure Mobile Attachment and Link Settings
In **Settings** then **Files and links**:
- **New link format**: `Relative path to file`
- **Use `[[Wikilinks]]`**: `OFF`
- **Default location for new attachments**: `Same folder as current file` or `static/images`.

#### Write, Attach Phone Camera Photos, and Publish
1. Create a new post in `content/posts/my-mobile-post/index.md`.
2. Tap the **Insert attachment** icon on the mobile toolbar above your keyboard, choose your camera photo, and insert it.
3. Set `draft: false` in your YAML frontmatter.
4. Open the Command Palette and run **Git: Commit and sync**.
5. Within 60 to 90 seconds, GitHub Actions builds your Hugo site and your post is live.

### Method B: Industrial-Strength Android Sync
If your Hugo repository has hundreds of commits or large photos that cause Obsidian Git to run out of memory on Android, use Termux (a full Linux terminal environment for Android) alongside Obsidian.

#### Install Termux and Termux Widget
1. Download and install **Termux** and **Termux:Widget** from F-Droid or GitHub Releases (do not use the outdated Google Play Store build).
2. Open Termux and grant storage permissions:
   ```bash
   termux-setup-storage
   ```
   Tap **Allow** on the Android permission popup.

#### Install Git and GitHub CLI and Clone Your Repository
Run these commands inside Termux:
```bash
pkg update && pkg upgrade -y
pkg install git gh imagemagick -y
```
Authenticate with GitHub interactively:
```bash
gh auth login
```
Choose `GitHub.com` then `HTTPS` then `Login with a web browser`, copy the 8-digit code, and authorize in your mobile browser.

Now clone your Hugo repository into shared storage where Obsidian can open it:
```bash
cd ~/storage/shared/Documents
git clone https://github.com/phuchungbhutia/phuchungbhutia.github.io.git
```
Open **Obsidian** on Android, tap **Open folder as vault**, and select `Documents/phuchungbhutia.github.io`.

#### Create a One-Tap Home Screen Publish Widget
Create a shortcut script that pulls remote changes, compresses oversized camera photos, commits your new posts, and pushes to GitHub with one tap from your Android home screen:
```bash
mkdir -p ~/.shortcuts
cat << 'EOF' > ~/.shortcuts/Publish-Hugo-Blog.sh
#!/data/data/com.termux/files/usr/bin/bash
cd ~/storage/shared/Documents/phuchungbhutia.github.io || exit 1

echo "=== 1. Pulling latest changes ==="
git pull --rebase

echo "=== 2. Compressing oversized JPG or PNG photos (>1600px) ==="
find content static -type f \( -iname "*.jpg" -o -iname "*.jpeg" -o -iname "*.png" \) -size +800k -exec magick {} -resize 1600x1600\> -quality 82 {} \;

echo "=== 3. Committing and pushing to GitHub Pages ==="
git add .
git commit -m "Mobile publish: $(date '+%Y-%m-%d %H:%M')"
git push

echo "=== Done! GitHub Pages is building your site. ==="
sleep 3
EOF
chmod +x ~/.shortcuts/Publish-Hugo-Blog.sh
```
Add the **Termux:Widget** widget to your Android home screen. `Publish-Hugo-Blog.sh` will appear as a single button. Whenever you finish writing in Obsidian on your phone, tap that widget to compress your photos and publish your blog.

## Troubleshooting and Field Optimization Reference

### Android Obsidian Git Crashes or Freezes During Clone or Push
- **Cause**: isomorphic-git loads packfiles into JavaScript heap memory. Large git histories or unoptimized smartphone photos exceed Android per-app RAM allocation.
- **Fix 1 (Shallow Clone)**: When cloning on mobile, always set clone depth to `1`.
- **Fix 2 (Hybrid Git Sync Plugin)**: Replace Obsidian Git on Android with the Hybrid Git Sync community plugin, which uses the GitHub REST API on mobile instead of cloning the full git history locally.
- **Fix 3 (Switch to Termux)**: Follow Method B above; native C-compiled git in Termux handles large repositories effortlessly on Android.

### Hugo Build Succeeds, But New Post Does Not Appear
- **Check draft status**: Ensure `draft: false` is set in your YAML frontmatter.
- **Check Future Dates and Timezone**: GitHub Actions runners operate in UTC. If you are in India (IST, UTC+5:30) and write `date: 2026-12-12T18:00:00` without a timezone offset, Hugo interprets it as 18:00 UTC (23:30 IST) and hides the post for 5.5 hours. Always append `+05:30` to your date timestamp:
  ```yaml
  date: 2026-12-12T18:00:00+05:30
  ```

### Images Display in Obsidian, But Show Broken Icons on Live Hugo Site
- **Cause A (Wikilink Syntax)**: You left `Use [[Wikilinks]]` enabled in Obsidian, producing `![[photo.jpg]]` instead of `![alt](photo.jpg)`. Toggle `Use [[Wikilinks]]` **OFF** in **Settings** then **Files and links**.
- **Cause B (Static Prefix)**: Obsidian inserted `![photo](../../static/images/photo.jpg)`. Either switch to Hugo Page Bundles or add the render-image.html hook shown in the previous section.
- **Cause C (Spaces in Filenames)**: Phone screenshots often save as `Screenshot 2026-12-12 at 11.30.00.png`. Spaces in URLs can break strict parsers unless URL-encoded. Enable automatic filename sanitization or avoid spaces in image filenames.

### Git Push Rejected
- **Cause**: You edited a post on your desktop and pushed it to GitHub, then tried to push from Android without pulling first.
- **Fix**: Always run **Git: Pull** (or `git pull --rebase` in Termux) before starting a writing session on a second device. In Obsidian Git settings, enable **Pull on startup** so your phone automatically fetches desktop edits every time you open the app.

### Preventing Repository Bloat from High-Resolution Camera Photos
Modern Android cameras shoot 12MP to 50MP photos (4MB to 12MB per image). Pushing 20 raw audit photos per week will quickly push your GitHub Pages repository past the GitHub 1GB soft limit.
- **In Obsidian (Mobile and Desktop)**: Install the **Image Converter** community plugin. Configure it to automatically convert pasted or dropped photos to WebP or JPEG (80% quality) and resize the longest edge to 1600px on paste. This shrinks a 6MB phone photo down to approximately 180KB automatically before it ever hits your Git repository.

## References
Obsidian Official Website
https://obsidian.md/

Hugo Official Documentation
https://gohugo.io/documentation/

Quartz Official Documentation
https://quartz.jzhao.xyz/

Termux Official Website
https://termux.dev/
