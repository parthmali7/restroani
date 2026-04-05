# Quick Start Guide - Anirudha's Kitchen

## Getting Your Restaurant Website Running in 5 Minutes

### Step 1: Download & Extract
- Download all project files
- Extract to a folder (e.g., `anirudhas-kitchen`)

### Step 2: Choose Your Server Method

#### Option A: Python (Easiest)
```bash
cd anirudhas-kitchen
python -m http.server 8000
```
Then open: http://localhost:8000

#### Option B: VS Code Live Server
1. Open folder in VS Code
2. Install "Live Server" extension
3. Right-click `index.html` → "Open with Live Server"

#### Option C: Node.js
```bash
cd anirudhas-kitchen
npx http-server -p 8000
```
Then open: http://localhost:8000

### Step 3: Explore Features

#### Navigation
- Click on menu items in the navbar
- Smooth scroll to different sections

#### Menu Filtering
- Click category buttons: All Dishes, Biryanis, Starters, Main Course, Desserts
- Type in search box to find specific dishes

#### Ordering
- Click "Add to Order" on any dish
- Adjust quantity with +/- buttons
- Click "Add to Cart"

#### Table Reservation
- Click "Reserve Table" button
- Fill in your details
- Submit reservation

### Common Issues & Solutions

#### Issue: Menu items not loading
**Solution**: Make sure you're running a local server (not just opening index.html directly)

#### Issue: Images not showing
**Solution**: The project uses placeholder images from Unsplash. Images will load automatically if you have internet connection.

#### Issue: JavaScript not working
**Solution**: 
- Check browser console for errors (F12)
- Ensure all files are in correct directories
- Use a modern browser (Chrome, Firefox, Edge)

### File Structure Quick Reference

```
📁 Your Project Folder
├── 📄 index.html          ← Main page
├── 📁 css
│   └── 📄 style.css       ← All styles
├── 📁 js
│   ├── 📄 script.js       ← Main logic
│   ├── 📄 dataService.js  ← Fetches data
│   └── 📄 renderMenu.js   ← Displays menu
├── 📁 data
│   └── 📄 menu.json       ← Menu items (edit this to change menu)
├── 📁 img
│   └── 📄 img1.png        ← About section image
└── 📁 assets
    └── 📁 images          ← Menu item images
```

### Next Steps

1. **Customize Your Restaurant Info**
   - Edit `index.html` - change name, address, phone
   - Update logo from "AL" to your initials
   - Modify "About" section content

2. **Update Menu Items**
   - Edit `data/menu.json`
   - Add your own dishes
   - Update prices

3. **Change Colors**
   - Edit `css/style.css`
   - Find `:root` section at top
   - Change color variables

4. **Add Your Images**
   - Place images in `assets/images/`
   - Update image paths in `menu.json`

### Tips for Best Experience

✅ Test on different screen sizes (mobile, tablet, desktop)
✅ Use high-quality food images (at least 800x600px)
✅ Keep descriptions concise (2-3 lines max)
✅ Update contact information before going live

### Need Help?

- Check the full README.md for detailed documentation
- Review the learning_summary.md to understand the code
- Check browser console (F12) for error messages

---

## 🎉 You're All Set!

Your Lucknowi restaurant website is now running. Enjoy customizing it!

**Pro Tip**: Bookmark http://localhost:8000 while testing for quick access.
