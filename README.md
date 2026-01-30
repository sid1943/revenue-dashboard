# Revenue Dashboard

Simple, static HTML dashboard for tracking revenue goals and product performance.

## Features
- 📊 Current tier status and financial snapshot
- 🎯 Upgrade goal progress tracking
- 📈 Monthly revenue trend chart (Chart.js)
- 📦 Products table with status and pricing
- 📱 Mobile-responsive design
- ⚡ Works offline (CDN-cached)

## Local Viewing

**Option 1: Direct File Open**
```bash
# Open in browser
xdg-open /home/sidd/clawd/revenue-dashboard/index.html
# or
firefox /home/sidd/clawd/revenue-dashboard/index.html
```

**Option 2: Local Server (recommended)**
```bash
cd /home/sidd/clawd/revenue-dashboard
python3 -m http.server 8080
# Visit: http://localhost:8080
```

## GitHub Pages Deployment

1. **Create repo** (if not exists):
```bash
cd /home/sidd/clawd
git init
git add revenue-dashboard/ data/revenue-tracking.json
git commit -m "Add revenue dashboard"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/revenue-dashboard.git
git push -u origin main
```

2. **Enable GitHub Pages**:
   - Go to repo Settings → Pages
   - Source: Deploy from branch `main`
   - Folder: `/revenue-dashboard`
   - Save

3. **Access dashboard**:
   - URL: `https://YOUR-USERNAME.github.io/revenue-dashboard/`
   - Updates automatically on push

## Data Updates

Dashboard reads from: `/home/sidd/clawd/data/revenue-tracking.json`

**To update revenue data:**
1. Edit `data/revenue-tracking.json` with new numbers
2. Commit and push (if using GitHub Pages):
```bash
git add data/revenue-tracking.json
git commit -m "Update revenue data for [month]"
git push
```
3. Dashboard auto-refreshes every 5 minutes

## File Structure
```
revenue-dashboard/
├── index.html          # Main dashboard (single file)
└── README.md           # This file

data/
└── revenue-tracking.json  # Data source
```

## Customization

**Colors**: Edit CSS gradient values in `<style>` section  
**Refresh rate**: Change `setInterval(loadData, 300000)` (default: 5 min)  
**Chart height**: Adjust `<canvas height="80">` attribute  

## Dependencies
- Chart.js v4.4.1 (CDN)
- No npm, no build process
- Total size: ~15KB (under 100KB limit)

## Troubleshooting

**"Failed to load data" error**:
- Check that `revenue-tracking.json` exists at `../data/`
- Verify JSON is valid: `python3 -m json.tool data/revenue-tracking.json`
- If using GitHub Pages, ensure data folder is committed

**Chart not rendering**:
- Check browser console for errors
- Verify Chart.js CDN is accessible
- Try clearing browser cache

**Mobile display issues**:
- Dashboard is responsive by default
- Test on small screens: browser DevTools → Toggle device toolbar

---

**Created**: 2026-01-30  
**Size**: ~15KB (HTML + CSS + JS)  
**Browser support**: Modern browsers (Chrome, Firefox, Safari, Edge)
