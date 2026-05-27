# Deploy Penalty Box Girls Website to GitHub Pages

## What You Have

A complete, static website with:
- Responsive design (works on mobile, tablet, desktop)
- Six activation architecture cards with filtering
- Proof of concept metrics
- Team information
- Smooth scrolling navigation
- Brand colors (cream, burnt orange, near-black)

## Step-by-Step Deployment

### Step 1: Create a GitHub Account (if you don't have one)
Go to https://github.com and sign up for a free account.

### Step 2: Create a New Repository

1. Click the "+" icon in the top right of GitHub
2. Select "New repository"
3. Name it: `penaltyboxgirls` (or `pbg-website`)
4. Add description: "Penalty Box Girls - Women's Sports Infrastructure"
5. Choose "Public" (so people can see it)
6. **Check the box** for "Add a README file"
7. Click "Create repository"

### Step 3: Upload Your Website Files

#### Option A: Using GitHub Web Interface (Easiest)

1. In your new repository, click "Add file" → "Upload files"
2. Drag and drop these files into the browser:
   - `index.html`
   - `styles.css`
   - `script.js`
3. Click "Commit changes"

#### Option B: Using Git Command Line (If you're comfortable with terminal)

```bash
# Navigate to your website folder
cd /path/to/pbg-website

# Initialize git
git init

# Add GitHub as remote
git remote add origin https://github.com/YOUR-USERNAME/penaltyboxgirls.git

# Stage files
git add .

# Commit
git commit -m "Initial commit: Penalty Box Girls website"

# Push to GitHub
git push -u origin main
```

### Step 4: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click "Settings" (top right)
3. Scroll down to "Pages" (left sidebar)
4. Under "Source", select "Deploy from a branch"
5. Select branch: `main` (or `master`)
6. Select folder: `/ (root)`
7. Click "Save"

### Step 5: Wait 1-2 Minutes

GitHub will build and deploy your site. You'll see a green checkmark once it's live.

Your site will be available at:
```
https://YOUR-USERNAME.github.io/penaltyboxgirls
```

## Example

If your GitHub username is `antoinetteduffy`, your site will be at:
```
https://antoinetteduffy.github.io/penaltyboxgirls
```

## Making Updates

Once deployed, any changes you make:

1. Edit the file directly on GitHub (click the file, then the pencil icon)
2. Or upload new versions using "Add file" → "Upload files"
3. Changes go live within 1-2 minutes

## What Each File Does

- **index.html** - The page structure and content
- **styles.css** - All the styling (colors, layout, responsive design)
- **script.js** - Interactive features (filtering, smooth scrolling)

## Customization Ideas

### Change the Contact Email
In `index.html`, find this line:
```html
<a href="mailto:hello@penaltyboxgirls.com" class="btn btn-primary">Get in Touch</a>
```
Replace `hello@penaltyboxgirls.com` with your actual email.

### Add More Content
Just edit `index.html` and add more sections. The CSS will style them automatically.

### Update Brand Colors
In `styles.css`, find the `:root` section at the top:
```css
:root {
    --cream: #F5F0E8;
    --burnt-orange: #8B4513;
    --near-black: #1a1a1a;
}
```
Replace the hex color codes with your preferred colors.

### Add a Logo
1. Save a PNG or JPG file to your repository
2. In `index.html`, add this in the navbar:
```html
<img src="logo.png" alt="PBG Logo" style="height: 40px;">
```

## Troubleshooting

**"My site isn't showing up"**
- Wait 2 minutes and refresh the browser
- Check Settings → Pages to make sure GitHub Pages is enabled
- Make sure you pushed the files to GitHub

**"The styling looks wrong"**
- Hard refresh your browser (Ctrl+Shift+R on Windows, Cmd+Shift+R on Mac)
- Check that `styles.css` was uploaded successfully

**"Links aren't working"**
- Make sure your repository name matches the URL structure
- If your repo is `penaltyboxgirls`, the site is `yourname.github.io/penaltyboxgirls`

## Next Steps

- Share the link with the Toronto Sceptres before your meeting
- Send it to sponsors and partners
- Add more case studies as you activate more suites
- Consider adding a blog section for game recaps

## Questions?

The website is completely static HTML/CSS/JavaScript, so you can easily:
- Edit it directly on GitHub
- Add new architectures
- Update metrics as you hit new milestones
- Host it on your own domain later (just update DNS settings)

---

**Good luck with your pitch to the Toronto Sceptres!** 🏒

You now have a professional website that shows your entire framework in one place. Perfect for sending to partners before meetings.
