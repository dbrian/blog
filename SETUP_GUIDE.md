# WordPress Blog Setup Guide

Complete step-by-step guide to launch your blog using managed WordPress hosting and connect your custom domain.

---

## Table of Contents

1. [Before You Begin](#before-you-begin)
2. [Step 1: Choose Your Hosting Provider](#step-1-choose-your-hosting-provider)
3. [Step 2: Sign Up and Install WordPress](#step-2-sign-up-and-install-wordpress)
4. [Step 3: Connect Your Domain](#step-3-connect-your-domain)
5. [Step 4: Configure WordPress](#step-4-configure-wordpress)
6. [Step 5: Choose and Setup Your Theme](#step-5-choose-and-setup-your-theme)
7. [Step 6: Create Your First Content](#step-6-create-your-first-content)
8. [Step 7: Final Configuration and Go Live](#step-7-final-configuration-and-go-live)

---

## Before You Begin

### What You'll Need
- [ ] Your custom domain name
- [ ] Access to your domain registrar account (GoDaddy, Namecheap, Google Domains, etc.)
- [ ] Credit/debit card for hosting payment
- [ ] Email address
- [ ] 2-3 hours of time (spread over 2-3 days due to DNS propagation)

### Budget
- Hosting: $3-4/month (introductory pricing)
- Domain: You already have this
- Total monthly cost: $3-4

---

## Step 1: Choose Your Hosting Provider

If you haven't decided yet, review the [Hosting Comparison Guide](HOSTING_COMPARISON.md).

**Recommended:** SiteGround StartUp Plan

**Quick comparison:**
- **SiteGround**: Best support and features ($3.99/month)
- **Hostinger**: Most affordable ($2.99/month)
- **WordPress.com**: Easiest but less flexible ($4/month for Personal plan)

---

## Step 2: Sign Up and Install WordPress

### Option A: SiteGround (Recommended)

#### 2.1 Sign Up
1. Go to [siteground.com/wordpress-hosting](https://www.siteground.com/wordpress-hosting.htm)
2. Click "Get Started" under **StartUp** plan
3. Choose your signup option:
   - Click "Get a New Domain" if you don't have one yet, OR
   - Click "I already have a Domain" (recommended since you have a domain)

#### 2.2 Enter Your Domain
- If you already have a domain, enter it here (example: `yourdomain.com`)
- Don't worry, you'll connect it properly in Step 3
- For now, this just tells SiteGround which domain you plan to use

#### 2.3 Complete Account Setup
1. Fill in your account information
2. Choose your **plan period**:
   - 12 months recommended (best balance of price and commitment)
   - Longer = better discount, but higher upfront cost
3. Review "Purchase Information"
4. **Important:** Uncheck optional extras you don't need:
   - SG Site Scanner (not needed initially)
   - SiteGround CDN (free version is included)
   - Only keep: **Domain Privacy** if you want to hide your personal info from WHOIS lookup

#### 2.4 Complete Payment
- Enter payment details
- Review total cost
- Click "Pay Now"

#### 2.5 Automated WordPress Installation
After payment, SiteGround will:
1. Ask if you want to "Start a New Website" - Click **Yes**
2. Choose "WordPress" as your platform
3. Set up login credentials:
   - **Email**: Your email for WordPress admin
   - **Password**: Strong password (save this!)
4. Click "Continue"

SiteGround will automatically install WordPress (takes 1-2 minutes)

---

### Option B: Hostinger

#### 2.1 Sign Up
1. Go to [hostinger.com/wordpress-hosting](https://www.hostinger.com/wordpress-hosting)
2. Click "Add to Cart" under **Single WordPress**
3. Choose your plan period (12 months minimum for best price)

#### 2.2 Create Account
1. Enter your email
2. Create a password
3. Complete payment

#### 2.3 Setup WordPress
1. After payment, click "Complete Setup"
2. Enter your domain (if you're not transferring it, select "I'll use my existing domain")
3. Click "Install WordPress"
4. Fill in:
   - WordPress username
   - WordPress password (save this!)
   - Site title (your blog name)
5. Click "Install"

---

### Option C: WordPress.com

#### 2.1 Sign Up
1. Go to [wordpress.com/pricing](https://wordpress.com/pricing/)
2. Click "Start with Personal" (or Free to try first)
3. Enter a site name (you can change this)
4. Select a design (you can change this later)

#### 2.2 Connect Domain
1. When prompted, enter your existing domain
2. Choose "Use a domain I own"
3. Enter your domain name
4. Follow prompts to connect (WordPress.com will guide you)

WordPress is already installed - you're ready to go!

---

## Step 3: Connect Your Domain

This is the most technical step, but it's straightforward if you follow carefully.

### Understanding the Process

Your domain is currently registered with a domain registrar (like GoDaddy, Namecheap, etc.). To point it to your new WordPress blog, you need to update the **nameservers**.

**What are nameservers?** They tell the internet where to find your website.

### 3.1 Get Nameserver Information from Your Host

#### For SiteGround:
1. Log into your SiteGround account
2. Go to **Websites** tab
3. Click **Site Tools** next to your domain
4. Go to **Domain** → **Nameservers**
5. You'll see something like:
   ```
   ns1.siteground.net
   ns2.siteground.net
   ```
6. Keep this tab open - you'll need these

#### For Hostinger:
1. Log into Hostinger panel
2. Go to **Domains**
3. Click **Manage** next to your domain
4. Look for **DNS/Nameservers**
5. You'll see:
   ```
   ns1.dns-parking.com
   ns2.dns-parking.com
   ```
   (or similar - copy the exact ones shown)

#### For WordPress.com:
WordPress.com will provide specific nameservers or DNS records during the domain connection process.

### 3.2 Update Nameservers at Your Domain Registrar

This process varies by registrar, but the concept is the same:

#### General Steps (works for most registrars):
1. Log into your domain registrar (where you bought the domain)
2. Find your domain in your account dashboard
3. Look for "Manage Domain," "Domain Settings," or "DNS Settings"
4. Find "Nameservers" or "Name Servers"
5. Click "Change" or "Edit"
6. Select "Custom Nameservers" (not "Default" or "Parked")
7. Enter the nameservers from your hosting provider:
   - Nameserver 1: `ns1.siteground.net` (or whatever your host provided)
   - Nameserver 2: `ns2.siteground.net`
8. Save changes

#### Specific Registrar Instructions:

**GoDaddy:**
1. Log in → My Products → Domains → Click your domain
2. Scroll to "Nameservers" → Click "Change"
3. Select "Custom" → Enter your host's nameservers → Save

**Namecheap:**
1. Log in → Domain List → Click "Manage" next to your domain
2. Find "Nameservers" section
3. Select "Custom DNS" → Enter nameservers → Click green checkmark

**Google Domains:**
1. Log in → Click your domain
2. Go to "DNS" tab
3. Scroll to "Name servers" → Click "Use custom name servers"
4. Enter nameservers → Save

### 3.3 Wait for DNS Propagation

**Important:** After changing nameservers, you must wait for DNS propagation.

- **Time required:** 4-48 hours (usually 4-8 hours)
- **What this means:** The internet is updating to point your domain to your new host
- **What to do:** Just wait! This is normal.

**How to check if it's done:**
1. Go to [whatsmydns.net](https://www.whatsmydns.net)
2. Enter your domain
3. Select "NS" (nameserver) from dropdown
4. Click "Search"
5. When most locations show your new nameservers, propagation is complete

---

## Step 4: Configure WordPress

Once your domain is connected (or while waiting for DNS), configure WordPress.

### 4.1 Access WordPress Admin

**Your WordPress admin URL:**
- `https://yourdomain.com/wp-admin`
- Or use the link from your hosting dashboard

**Login with:**
- Username/email you set during installation
- Password you created

### 4.2 Basic Settings

#### General Settings
1. Go to **Settings** → **General**
2. Verify:
   - **Site Title**: Your blog name
   - **Tagline**: Brief description (1-2 sentences about your blog)
   - **WordPress Address & Site Address**: Should both be `https://yourdomain.com`
3. Click **Save Changes**

#### Reading Settings
1. Go to **Settings** → **Reading**
2. Set:
   - **Your homepage displays**: Your latest posts
   - **Blog pages show at most**: 10 posts
   - **Syndication feeds show**: Full text
3. Click **Save Changes**

#### Discussion Settings
1. Go to **Settings** → **Discussion**
2. Recommended settings:
   - ☑️ "Comment author must fill out name and email"
   - ☑️ "Users must be registered and logged in to comment" (if you want to prevent spam)
   - ☑️ "Comment must be manually approved" (recommended for spam control)
   - ☑️ "Email me whenever anyone posts a comment"
3. Click **Save Changes**

#### Permalink Settings (IMPORTANT for SEO)
1. Go to **Settings** → **Permalinks**
2. Select **Post name** (this creates clean URLs like `yourdomain.com/my-post-title`)
3. Click **Save Changes**

### 4.3 Delete Default Content

WordPress comes with sample content - delete it:
1. Go to **Posts** → **All Posts**
2. Find "Hello world!" post
3. Hover and click **Trash**
4. Go to **Pages** → **All Pages**
5. Delete "Sample Page"
6. Go to **Comments**
7. Delete any default comments

---

## Step 5: Choose and Setup Your Theme

Themes control how your blog looks.

### 5.1 Recommended Theme: Twenty Twenty-Four

This is WordPress's default theme - clean, fast, and professional.

**To activate:**
1. Go to **Appearance** → **Themes**
2. Find **Twenty Twenty-Four**
3. Click **Activate**

**If it's not installed:**
1. Click **Add New Theme**
2. Search for "Twenty Twenty-Four"
3. Click **Install** then **Activate**

### 5.2 Alternative Themes (All Free)

If you want something different:

**Astra** - Very lightweight and customizable
1. Go to **Appearance** → **Themes** → **Add New Theme**
2. Search "Astra"
3. Install and Activate

**GeneratePress** - Minimalist and fast
1. Same process as above, search "GeneratePress"

### 5.3 Basic Theme Customization

1. Go to **Appearance** → **Customize**
2. Adjust:
   - **Site Identity**: Upload logo (optional), update site icon/favicon
   - **Colors**: Choose your color scheme
   - **Fonts**: Select typography
   - **Menus**: Create navigation menu (we'll add pages next)
3. Click **Publish** when done

---

## Step 6: Create Your First Content

### 6.1 Create an About Page

1. Go to **Pages** → **Add New Page**
2. Title: "About"
3. Write a brief introduction about you and your blog:
   ```
   Example:
   "Hi! I'm [Your Name] and I write about [your topics].
   I started this blog to [your reason].
   Feel free to reach out at [your email]."
   ```
4. Click **Publish**

### 6.2 Create a Contact Page (Optional)

1. Go to **Pages** → **Add New Page**
2. Title: "Contact"
3. Add your contact information or a contact form
4. Click **Publish**

**For a contact form:**
- Install plugin: **WPForms Lite** (free)
- Go to **WPForms** → **Add New**
- Choose "Simple Contact Form" template
- Customize and save
- Copy the shortcode and paste it into your Contact page

### 6.3 Create Your First Blog Post

1. Go to **Posts** → **Add New Post**
2. Title: Something relevant to your blog topic
3. Write your content (aim for 300+ words for first post)
4. **Featured Image**: Add an image (optional but recommended)
   - Free images: [Unsplash.com](https://unsplash.com), [Pexels.com](https://pexels.com)
5. **Categories**: Create a category (on right sidebar)
6. When ready, click **Publish**

### 6.4 Create Navigation Menu

1. Go to **Appearance** → **Menus**
2. Click **Create a new menu**
3. Name it "Main Menu"
4. Check **Primary Menu** under Display location
5. Click **Create Menu**
6. Add your pages:
   - Click "Pages" on the left
   - Select: Home (create this as a page if needed), About, Contact
   - Click **Add to Menu**
7. Drag to reorder
8. Click **Save Menu**

---

## Step 7: Final Configuration and Go Live

### 7.1 Install Essential Plugins

Only install what you need. For a simple blog:

#### Required: Yoast SEO
1. Go to **Plugins** → **Add New Plugin**
2. Search "Yoast SEO"
3. Click **Install Now** → **Activate**
4. Go through the Yoast setup wizard (just follow the prompts)

#### Recommended: Backup Plugin
1. Search for "UpdraftPlus"
2. Install and Activate
3. Go to **Settings** → **UpdraftPlus Backups**
4. Click **Settings** tab
5. Schedule automatic backups (weekly is fine for a blog)
6. Choose backup location (Google Drive, Dropbox, or email)
7. Save changes

#### Already Included: Akismet (Spam Protection)
1. Go to **Plugins**
2. Find **Akismet Anti-spam**
3. Click **Activate**
4. Get a free API key from Akismet.com
5. Enter the key to enable

### 7.2 Enable SSL (HTTPS)

Most hosts automatically enable SSL, but verify:

#### Check if SSL is Active:
Visit your site as `https://yourdomain.com` (note the 's' in https)
- If it loads without security warnings, SSL is active ✓

#### Force HTTPS (if not already forced):

**SiteGround:**
1. Go to Site Tools → Security → HTTPS Enforce
2. Enable "HTTPS Enforce"

**Hostinger:**
1. Go to Websites → Manage
2. Find "Force HTTPS" and enable it

**WordPress.com:**
Automatic - SSL is always enforced

### 7.3 Basic SEO Setup with Yoast

1. Go to **SEO** → **General**
2. Complete the configuration wizard if you haven't
3. Go to **SEO** → **Search Appearance**
4. Set your site-wide SEO settings:
   - Meta description (appears in search results)
   - Social media defaults
5. For each post/page, scroll down to "Yoast SEO" section and:
   - Optimize your SEO title
   - Write a meta description (155 characters)
   - Set a focus keyword

### 7.4 Setup Google Analytics (Optional)

Track your visitors:
1. Create Google Analytics account at [analytics.google.com](https://analytics.google.com)
2. Create a property for your domain
3. Get your Measurement ID (starts with G-)
4. Install plugin: **Site Kit by Google**
5. Connect your Google account and Analytics

### 7.5 Final Checks

Use the [CHECKLIST.md](CHECKLIST.md) to ensure everything is ready:
- [ ] Domain is connected and loading with HTTPS
- [ ] At least one blog post published
- [ ] About page created
- [ ] Navigation menu working
- [ ] Theme looks good on mobile (check on your phone)
- [ ] Contact information available
- [ ] Comments settings configured
- [ ] Backup system active
- [ ] Yoast SEO configured

---

## You're Live!

Congratulations! Your blog is now online at your custom domain.

### Next Steps

1. **Write Regularly**: Aim for 1-2 posts per week to build an audience
2. **Promote**: Share posts on social media
3. **Engage**: Respond to comments
4. **Monitor**: Check Google Analytics to see what content performs well

### Ongoing Maintenance

- Update WordPress core, themes, and plugins monthly (WordPress will notify you)
- Check backups are running weekly
- Monitor for spam comments
- Review site speed occasionally

### Need Help?

- **Hosting issues**: Contact your host's support (SiteGround has excellent 24/7 support)
- **WordPress questions**: [wordpress.org/support](https://wordpress.org/support/)
- **Errors or problems**: See [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

---

## Quick Reference

**WordPress Admin:** `https://yourdomain.com/wp-admin`

**Common Tasks:**
- Write a post: Posts → Add New Post
- Edit your site: Appearance → Customize
- Install plugins: Plugins → Add New Plugin
- Change settings: Settings → [relevant section]

Happy blogging!
