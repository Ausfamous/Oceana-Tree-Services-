# Oceana Tree Services – Premium Website Deployment Guide

Your enhanced, production-ready website is complete. Follow these steps to get it live on GitHub and Vercel within minutes.

---

## What You're Getting

✓ **Premium Modern Design** – Professional aesthetic with white, gold, sage, and green colour palette  
✓ **Smooth Animations** – Scroll-triggered reveals, hover effects, and page load sequences  
✓ **Professional CTAs** – Strategic calls-to-action throughout for quote requests and contact  
✓ **Mobile Optimised** – Fully responsive design for all devices  
✓ **Fast Performance** – Zero dependencies, pure HTML/CSS/JavaScript  
✓ **Professional Copy** – Tailored messaging for Essential Energy line clearance services  
✓ **Updated Business Info** – Address, ABN, phone, hours, and contract details integrated  

---

## Quick Start (5 Minutes)

### Step 1: Prepare Your Local Machine

You need Git installed. Download from: https://git-scm.com/

### Step 2: Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `oceana-tree-services`
3. **Uncheck** "Add a README file" (you already have one)
4. Click "Create Repository"
5. Copy the repository URL (looks like: `https://github.com/YOUR_USERNAME/oceana-tree-services.git`)

### Step 3: Set Up Your Local Repository

Open Terminal/Command Prompt and run:

```bash
# Create a new directory
mkdir oceana-tree-services
cd oceana-tree-services

# Copy your files into this directory:
# - index.html
# - package.json
# - vercel.json
# - README.md
# - .gitignore

# Initialize Git
git init
git add .
git commit -m "Initial commit: Enhanced Oceana Tree Services website with professional design and animations"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/oceana-tree-services.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

### Step 4: Deploy to Vercel (1 Click)

1. Go to https://vercel.com
2. Sign in with GitHub (easiest option)
3. Click "Add New Project"
4. Select `oceana-tree-services` repository
5. Leave all settings as default
6. Click "Deploy"

**That's it.** Vercel will automatically deploy your site and provide a live URL.

---

## Your Website Features

### Design Excellence
- **Hero Section** – Compelling headline about Essential Energy partnership with smooth animations
- **Services Grid** – 6 service cards with gradient effects and hover animations
- **About Section** – Company history, credentials, and statistics with modern layout
- **Why Choose Us** – 6 differentiators with colour-coded left borders
- **Gallery** – 6 project showcase images with zoom and overlay effects
- **Contact CTA** – High-impact call-to-action with gradient background
- **Professional Footer** – Contact, business info, ABN, hours, service areas

### Animation Effects
- Page load fade-in and slide sequences
- Smooth scroll navigation
- Card hover lift and colour transitions
- Gradient text effects on headings
- Image zoom on gallery hover
- Staggered element reveals on scroll
- Underline animations on links

### Responsive Design
- Desktop optimised for 1300px+ screens
- Tablet layout with adjusted spacing
- Mobile stack with touch-friendly interactions
- All images scale perfectly

### Professional Copy
- Essential Energy network focus
- Line clearance expertise messaging
- 12–18 month maintenance cycle mentioned
- Safety and compliance emphasis
- Emergency response capability highlighted
- Asplundh Tree Experts partnership noted

### Business Information (Embedded)
- **Phone:** (02) 6129 8316
- **Address:** 34 Van Stappen Rd, Wadalba NSW 2259
- **ABN:** 56 129 895 316
- **Hours:** Monday–Friday 7:00 AM – 5:00 PM | Saturday 8:00 AM – 2:00 PM | Emergency 24/7

---

## After Deployment

### Your Live URL
Once deployed, you'll receive a URL like:
```
https://oceana-tree-services.vercel.app
```

This is your shareable, public website. Share it with clients, on LinkedIn, or add to Essential Energy contact details.

### Custom Domain (Optional)
To use your own domain (e.g., `oceana-tree-services.com.au`):

1. In Vercel Dashboard → Your Project → Settings → Domains
2. Add your custom domain
3. Follow Vercel's DNS configuration instructions
4. DNS propagation: 24–48 hours

### Update & Redeploy
Any time you make changes:

```bash
# Make your edits to index.html (or other files)
git add .
git commit -m "Update: [describe changes]"
git push origin main
```

Vercel automatically redeploys within seconds.

---

## Customisation Tips

### Change Contact Information
Edit `index.html` and find these sections:

**Phone Number:**
```html
<a href="tel:+61261298316">(02) 6129 8316</a>
```

**Address:**
```html
34 Van Stappen Rd<br>Wadalba NSW 2259
```

**ABN:**
```html
ABN: 56 129 895 316
```

### Update Copy
All text is easily editable. Find sections by ID:
- `#services` – Services grid
- `#about` – About/company section
- `#gallery` – Project gallery
- `#contact` – Contact CTA
- `#why-choose` – Why Choose Us section

### Replace Gallery Images
The gallery currently uses placeholder images. To add your real photos:

1. Prepare high-quality images (JPG, landscape orientation)
2. Upload to a free CDN service like:
   - Imgix (free tier)
   - Cloudinary (free tier)
   - Unsplash (free)
   - Or self-host on your own server

3. Find gallery items in the HTML:
```html
<div class="gallery-item">
    <img src="YOUR_IMAGE_URL" alt="Description">
</div>
```

Replace `YOUR_IMAGE_URL` with your image link.

### Adjust Colours
CSS variables at the top of the file control the entire colour scheme:

```css
--color-dark-green: #1a4d2e;      /* Primary brand colour */
--color-golden: #d4a95f;           /* Accent gold */
--color-light-green: #8bb75f;      /* Secondary accent */
--color-sage: #a8b89f;             /* Subtle accent */
```

---

## Troubleshooting

**Build Failed on Vercel?**
- Check the build logs in Vercel dashboard
- Ensure all files are in the repository root
- Verify file names match exactly (case-sensitive on Linux)

**Images Not Showing?**
- Check that image URLs are complete (https://...)
- Verify the domain allows image hotlinking
- Use a CDN like Cloudinary for reliability

**Changes Not Appearing?**
- Wait 30–60 seconds for Vercel to redeploy
- Hard refresh browser (Ctrl+Shift+R on Windows, Cmd+Shift+R on Mac)
- Check that you pushed to `main` branch

**Domain Not Resolving?**
- DNS changes take 24–48 hours to propagate
- Check your registrar's DNS settings match Vercel's instructions
- Use online DNS checkers to verify

---

## Support Resources

**Vercel Documentation:** https://vercel.com/docs  
**GitHub Help:** https://docs.github.com  
**Git Basics:** https://git-scm.com/book/en/v2

---

## Summary

You now have a production-ready, premium website that:

✓ Looks professional and modern  
✓ Works perfectly on mobile, tablet, and desktop  
✓ Loads fast with zero external dependencies  
✓ Has smooth animations and professional interactions  
✓ Is easy to customise and update  
✓ Is automatically deployed and hosted on Vercel  
✓ Is connected to GitHub for version control  

Follow the deployment steps above to get it live. You should be live within 5 minutes.

---

**Questions?** Reach out to your Vercel support or GitHub documentation.

Your website is ready to represent Oceana Tree Services professionally to clients and prospects.
