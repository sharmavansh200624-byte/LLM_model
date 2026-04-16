# Quick Setup Guide - FitLife Coaching Website

## 🎯 5-Minute Quick Start

### Step 1: Open the Website
- Open `index.html` in your web browser
- The website is fully functional and ready to browse!

### Step 2: Update Basic Information
Edit these files with your information:

**File: index.html, blog.html, services.html, about.html, contact.html**
```
Find and Replace:
- FitLife Coaching → Your Business Name
- info@fitlifecoaching.com → Your Email
- (555) 123-4567 → Your Phone
- New York, NY → Your Location
```

### Step 3: Customize Pages

**Home Page (index.html):**
- Change hero section title
- Update feature cards descriptions
- Edit featured blog previews

**Blog Page (blog.html):**
- Add/edit blog posts
- Update post dates
- Change blog tags

**Services Page (services.html):**
- Edit service descriptions
- Update pricing
- Modify package details

**About Page (about.html):**
- Write your bio
- Update certifications
- Change statistics

**Contact Page (contact.html):**
- Update contact details
- Set business hours
- Add location map

## 🎨 Branding Customization

### Change Colors:
1. Open `css/styles.css`
2. Locate the `:root` section (top of file)
3. Update color values:

```css
:root {
    --primary-color: #YOUR_COLOR;      /* Main accent color */
    --secondary-color: #YOUR_COLOR;    /* Headers/dark sections */
    --accent-color: #YOUR_COLOR;       /* Additional highlights */
    --light-bg: #YOUR_COLOR;           /* Light backgrounds */
    --dark-text: #YOUR_COLOR;          /* Text color */
}
```

### Change Fonts:
1. Open `css/styles.css`
2. Find `font-family` in body:
```css
body {
    font-family: 'Your Font', sans-serif;
}
```
3. Add Google Fonts link in HTML:
```html
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@400;600;700&display=swap" rel="stylesheet">
```

### Add Your Logo:
1. Replace favicon (add favicon.ico)
2. Update logo in navbar:
```html
<div class="logo">
    <img src="images/your-logo.png" alt="Your Logo">
    Your Business Name
</div>
```

## 📸 Adding Images

### Place Images:
1. Add images to `images/` folder
2. Update references in HTML

### Blog Post Images:
- Replace gradient backgrounds with actual images
- Find `.blog-image` classes
- Replace `background: linear-gradient(...)` with `background-image: url(...)`

### Gallery:
```html
<img src="images/your-image.jpg" alt="Description">
```

## 🔗 Adding Social Media

Update these links in footer (all pages):
```html
<a href="https://facebook.com/yourprofile">
<a href="https://instagram.com/yourprofile">
<a href="https://twitter.com/yourprofile">
<a href="https://youtube.com/yourprofile">
```

## 📧 Email Integration

### Using Formspree (Free):
1. Go to https://formspree.io
2. Sign up and create new form
3. Copy your endpoint
4. Update contact.html form action:
```html
<form action="https://formspree.io/f/YOUR_ID" method="POST">
```

### Using EmailJS (No Backend):
1. Sign up at https://www.emailjs.com
2. Get your service and template IDs
3. Add this script to contact.html:
```html
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/index.min.js"></script>
<script>
  emailjs.init("YOUR_PUBLIC_KEY");
  // Your email handling code
</script>
```

## 📱 Testing on Different Devices

- **Desktop**: Open in Chrome, Firefox, Safari
- **Tablet**: Resize browser or use device preview
- **Mobile**: Use phone or mobile emulator (F12)

## ✅ Pre-Launch Checklist

- [ ] Updated all contact information
- [ ] Changed business name throughout
- [ ] Added personal bio/about section
- [ ] Updated pricing if needed
- [ ] Added your social media links
- [ ] Tested on mobile devices
- [ ] Set up email form
- [ ] Added your images
- [ ] Changed color scheme (optional)
- [ ] Tested all links and pages
- [ ] Checked spelling and grammar

## 🚀 Deployment Options

### Option 1: Netlify (Recommended - Free)
1. Go to netlify.com
2. Drag and drop your folder
3. Site is live immediately

### Option 2: GitHub Pages (Free)
1. Create GitHub repository
2. Upload files
3. Enable GitHub Pages in settings

### Option 3: Traditional Hosting
1. Get domain name (GoDaddy, Namecheap, etc.)
2. Get web hosting (Bluehost, SiteGround, etc.)
3. Upload files via FTP

### Option 4: Web.com or Wix
1. Can import HTML files
2. Add custom domain
3. Use built-in hosting

## 📊 SEO Optimization

### Add Meta Tags:
In `<head>` of each HTML file:
```html
<meta name="description" content="Your business description">
<meta name="keywords" content="gym trainer, fitness coach, personal training">
<meta property="og:title" content="Your Business Name">
<meta property="og:description" content="Your description">
```

### Create sitemap.xml:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://yourwebsite.com/</loc>
  </url>
  <!-- Add other pages -->
</urlset>
```

## 🔒 Security Tips

- ✅ Use HTTPS (most hosting provides this)
- ✅ Don't store passwords in code
- ✅ Validate form inputs
- ✅ Use environment variables for sensitive data
- ✅ Keep contact information secure

## 📈 After Launch

1. **SEO Optimization**
   - Submit sitemap to Google Search Console
   - Monitor search rankings
   - Create content regularly

2. **Analytics**
   - Add Google Analytics
   - Track visitor behavior
   - Monitor conversion rates

3. **Content Updates**
   - Post blog articles weekly
   - Update testimonials
   - Add success stories

4. **Maintenance**
   - Fix broken links
   - Update outdated information
   - Keep plugins updated

## 🆘 Troubleshooting

**Website won't open:**
- Check file path in browser
- Ensure all files are in correct folders
- Try different browser

**Styling looks broken:**
- Check CSS file path
- Clear browser cache (Ctrl+Shift+Delete)
- Verify styles.css is in css/ folder

**Mobile menu not working:**
- Check JavaScript is enabled
- Clear browser cache
- Test in different browser

**Forms not working:**
- Check browser console for errors (F12)
- Verify form endpoints are correct
- Test with different form service

## 📞 Need More Help?

1. Check README.md for full documentation
2. Review HTML comments in source files
3. Check CSS custom properties section
4. Test in browser developer tools

---

**Happy Building! Your gym trainer blog website is ready to go! 💪**
