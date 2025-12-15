# My Simple Blog

A clean, simple, static blog built with HTML and CSS.

## Files

- `index.html` - Home page with blog post list
- `about.html` - About page
- `post-welcome.html` - First blog post
- `post-getting-started.html` - Second blog post
- `style.css` - All styling

## Deploy to Netlify (Easiest - 2 Minutes)

### Option 1: Netlify Drop (No Account Needed for Testing)
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the entire `blog` folder
3. Your site will be live instantly with a URL like `https://random-name.netlify.app`
4. Create a free Netlify account to claim the site and connect your custom domain

### Option 2: Netlify with Git (Recommended for Long-Term)
1. Create a GitHub account if you don't have one
2. Create a new repository on GitHub
3. Push this code to GitHub:
   ```bash
   cd /Users/brian.gosnell/code/blog
   git init
   git add .
   git commit -m "Initial blog setup"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```
4. Go to [netlify.com](https://netlify.com) and sign up (free)
5. Click "Add new site" → "Import an existing project"
6. Connect to GitHub and select your repository
7. Deploy settings:
   - Build command: (leave empty)
   - Publish directory: (leave empty or put `/`)
8. Click "Deploy site"

Your site will be live in ~1 minute!

## Connect Your Custom Domain

### On Netlify:
1. Go to Site settings → Domain management
2. Click "Add custom domain"
3. Enter your domain (e.g., `yourdomain.com`)
4. Netlify will show you nameservers or DNS records to add
5. Update your domain registrar with these settings
6. Wait 24-48 hours for DNS propagation
7. SSL certificate is automatic and free!

## Adding New Blog Posts

1. Copy `post-welcome.html` to a new file (e.g., `post-my-new-post.html`)
2. Edit the content, title, and date
3. Add a link to it in `index.html`:
   ```html
   <article class="post">
       <h2><a href="post-my-new-post.html">My New Post Title</a></h2>
       <div class="post-meta">
           <time datetime="2025-12-16">December 16, 2025</time>
       </div>
       <div class="post-excerpt">
           <p>Post excerpt here...</p>
           <a href="post-my-new-post.html" class="read-more">Read More →</a>
       </div>
   </article>
   ```
4. If using Netlify with Git, commit and push:
   ```bash
   git add .
   git commit -m "Add new post"
   git push
   ```
5. Your site updates automatically!

## Customization

- Change site title: Edit `<h1 class="site-title">` in all HTML files
- Change colors: Edit `style.css` (look for color values like `#2563eb`)
- Add more pages: Copy `about.html` as a template
- Update footer: Edit the `<footer>` section in all HTML files

## Quick Deploy Now

If you have Netlify CLI installed:
```bash
cd /Users/brian.gosnell/code/blog
netlify deploy --prod
```

Or just drag the folder to [app.netlify.com/drop](https://app.netlify.com/drop) right now!

## Going Live Checklist

- [ ] Update site title in all HTML files
- [ ] Update About page with your info
- [ ] Update footer copyright
- [ ] Deploy to Netlify
- [ ] Test on mobile
- [ ] Connect custom domain
- [ ] Share your blog URL!
