# WordPress Blog Troubleshooting Guide

Common issues and their solutions when setting up and managing your WordPress blog.

---

## Table of Contents

1. [Domain & DNS Issues](#domain--dns-issues)
2. [SSL Certificate Problems](#ssl-certificate-problems)
3. [WordPress Installation Issues](#wordpress-installation-issues)
4. [Login Problems](#login-problems)
5. [Website Display Issues](#website-display-issues)
6. [Performance Problems](#performance-problems)
7. [Plugin & Theme Conflicts](#plugin--theme-conflicts)
8. [Email Issues](#email-issues)
9. [Error Messages](#error-messages)
10. [Security Issues](#security-issues)

---

## Domain & DNS Issues

### Issue: Domain not connecting to WordPress site

**Symptoms:**
- Domain shows parked page or registrar's default page
- "Site not found" error
- Old website still showing

**Solutions:**

1. **Verify nameservers are updated**
   - Log into your domain registrar
   - Check nameservers match what your host provided
   - Common mistake: Entering nameserver info into DNS records instead of nameserver fields

2. **Wait for DNS propagation**
   - Can take 4-48 hours (usually 4-8 hours)
   - Check progress at [whatsmydns.net](https://www.whatsmydns.net)
   - Enter your domain and select "NS" from dropdown
   - When most locations show your new nameservers, it's propagated

3. **Clear your browser cache and DNS cache**
   - Your computer may be caching the old DNS
   - Windows: Open Command Prompt and run `ipconfig /flushdns`
   - Mac: Open Terminal and run `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder`
   - Try accessing site in incognito/private browsing mode

4. **Check with your host**
   - Contact hosting support to verify your domain is properly configured on their end

### Issue: Website works without "www" but not with "www" (or vice versa)

**Solution:**
1. Go to WordPress admin: Settings → General
2. Make sure both URLs match your preference:
   - Either both `https://www.yourdomain.com`
   - Or both `https://yourdomain.com` (no www)
3. Save changes
4. In your hosting panel, set up a redirect from one to the other

---

## SSL Certificate Problems

### Issue: "Not Secure" warning in browser

**Symptoms:**
- Browser shows "Not Secure" or warning icon
- Mixed content warnings
- Site accessible only via http:// not https://

**Solutions:**

1. **Verify SSL certificate is installed**
   - SiteGround: Go to Site Tools → Security → SSL Manager
   - Hostinger: Go to Websites → Manage → SSL
   - WordPress.com: Automatic, shouldn't have issues
   - Install free Let's Encrypt certificate if not already installed

2. **Force HTTPS redirect**
   - SiteGround: Site Tools → Security → HTTPS Enforce → Enable
   - Hostinger: Enable "Force HTTPS" in domain settings
   - If unavailable, add to `.htaccess` file:
     ```
     RewriteEngine On
     RewriteCond %{HTTPS} off
     RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
     ```

3. **Fix mixed content warnings**
   - Install plugin: "Really Simple SSL"
   - Activate and follow setup wizard
   - This fixes internal links that still use http://

4. **Update WordPress URLs**
   - Go to Settings → General
   - Change both URLs to use `https://` instead of `http://`
   - Save changes

### Issue: SSL certificate shows wrong domain

**Solution:**
- Wait 24 hours after DNS propagation
- Certificate may have been issued for temporary domain
- Contact hosting support to regenerate SSL for your actual domain

---

## WordPress Installation Issues

### Issue: WordPress installation failed or stuck

**Solutions:**

1. **Try the manual installation**
   - Download WordPress from [wordpress.org](https://wordpress.org/download/)
   - Upload files via FTP (ask your host for FTP credentials)
   - Create MySQL database through hosting control panel
   - Run installation by visiting `yourdomain.com/wp-admin/install.php`

2. **Check database connection**
   - Verify database credentials are correct
   - Ensure database exists in hosting panel
   - Verify database user has proper permissions

3. **Contact hosting support**
   - They can often complete installation for you
   - Or troubleshoot what's blocking the installation

### Issue: Can't find WordPress one-click installer

**Where to find it:**
- **SiteGround:** Site Tools → WordPress → Install & Manage
- **Hostinger:** Websites → Auto Installer → WordPress
- **cPanel hosts:** Look for "Softaculous" or "Installatron" icons
- If unavailable, contact support

---

## Login Problems

### Issue: Forgot WordPress admin password

**Solutions:**

1. **Use "Lost your password?" link**
   - Go to `yourdomain.com/wp-admin`
   - Click "Lost your password?"
   - Enter your admin email
   - Check email for reset link

2. **Reset via hosting control panel**
   - SiteGround: Site Tools → WordPress → Install & Manage → three-dot menu → "Change Admin Pass"
   - Hostinger: Similar option in WordPress management

3. **Reset via database (advanced)**
   - Access phpMyAdmin through hosting panel
   - Find `wp_users` table
   - Edit your user record
   - Set new password (select MD5 function)
   - This is technical - ask hosting support for help

### Issue: Can't access wp-admin (404 error or redirect loop)

**Solutions:**

1. **Clear browser cookies and cache**
   - Try incognito/private browsing mode

2. **Check .htaccess file**
   - Access your site via FTP or File Manager
   - Find `.htaccess` file in root directory
   - Rename it to `.htaccess.old`
   - Try accessing wp-admin again
   - If it works, regenerate .htaccess: Go to Settings → Permalinks → Save

3. **Deactivate all plugins**
   - Via FTP/File Manager, rename the `wp-content/plugins` folder to `plugins.old`
   - Try logging in
   - If successful, a plugin was causing the issue
   - Rename folder back and deactivate plugins one by one to find culprit

---

## Website Display Issues

### Issue: White screen of death (blank page)

**Solutions:**

1. **Increase PHP memory limit**
   - Add to `wp-config.php` file (near the top):
     ```php
     define('WP_MEMORY_LIMIT', '256M');
     ```

2. **Enable debugging**
   - Edit `wp-config.php`
   - Find `define('WP_DEBUG', false);`
   - Change to `define('WP_DEBUG', true);`
   - Reload page to see error message
   - Fix the error, then turn debug back to false

3. **Deactivate recent changes**
   - Via FTP, rename most recently installed plugin folder
   - Or switch themes by renaming theme folder

### Issue: Website looks broken or unstyled

**Solutions:**

1. **Clear all caches**
   - Browser cache
   - WordPress cache (if using cache plugin)
   - Server cache (via hosting control panel)
   - CDN cache (if using a CDN)

2. **Regenerate CSS**
   - Go to Appearance → Customize
   - Make any minor change (even just clicking a setting)
   - Click "Publish"

3. **Check permalink settings**
   - Go to Settings → Permalinks
   - Click "Save Changes" (even if nothing changed)

4. **Verify file permissions**
   - Contact hosting support to verify correct permissions
   - Files should be 644, folders should be 755

### Issue: Images not displaying

**Solutions:**

1. **Check file permissions**
   - `wp-content/uploads` folder needs write permissions
   - Should be 755 or 775

2. **Verify uploads directory is writable**
   - Try uploading a new image
   - If it fails, contact hosting support

3. **Regenerate thumbnails**
   - Install plugin: "Regenerate Thumbnails"
   - Go to Tools → Regenerate Thumbnails
   - Click button to regenerate all

4. **Check for mixed content issues**
   - Images might be referenced as http:// on https:// site
   - Install "Really Simple SSL" plugin to fix

---

## Performance Problems

### Issue: Website loading slowly

**Solutions:**

1. **Test actual speed**
   - Use [GTmetrix.com](https://gtmetrix.com) or [PageSpeed Insights](https://pagespeed.web.dev)
   - Get specific recommendations

2. **Optimize images**
   - Large images are the #1 cause of slow sites
   - Install plugin: "Smush" or "ShortPixel"
   - Compress existing images
   - Always compress images before uploading (aim for under 200KB per image)

3. **Enable caching**
   - Many hosts include caching (SiteGround has SuperCacher)
   - Or install plugin: "WP Super Cache" or "W3 Total Cache"

4. **Remove unnecessary plugins**
   - Deactivate and delete plugins you're not using
   - Each plugin adds overhead

5. **Use a CDN**
   - Cloudflare offers a free CDN
   - Speeds up delivery of images and static files

6. **Upgrade hosting**
   - If you have high traffic, starter hosting may not be sufficient
   - Contact host about upgrading plan

### Issue: Admin dashboard is slow

**Solutions:**

1. **Increase PHP memory**
   - Add to `wp-config.php`: `define('WP_MEMORY_LIMIT', '256M');`

2. **Reduce heartbeat API frequency**
   - Install plugin: "Heartbeat Control"
   - Reduce frequency to every 60 seconds

3. **Disable plugin auto-updates checking**
   - Some plugins constantly check for updates
   - Review and deactivate unnecessary background tasks

---

## Plugin & Theme Conflicts

### Issue: Site broke after installing/updating a plugin or theme

**Solutions:**

1. **Deactivate the problematic plugin**
   - If you can access wp-admin: Plugins → Deactivate
   - If you can't access wp-admin: Rename plugin folder via FTP

2. **Switch to default theme**
   - Via FTP, rename your theme folder
   - WordPress will automatically use Twenty Twenty-Four (default theme)

3. **Restore from backup**
   - Use your backup plugin (UpdraftPlus, etc.)
   - Restore to state before the change

4. **Enable WP_DEBUG**
   - See what error message appears
   - Search for the error online or share with support

### Issue: Plugin won't activate

**Solutions:**

1. **Check PHP version compatibility**
   - Plugin may require newer PHP version
   - Check hosting panel for current PHP version
   - Upgrade if needed (via hosting control panel)

2. **Check for conflicts**
   - Deactivate all other plugins
   - Try activating the problematic one
   - Reactivate others one by one

3. **Reinstall the plugin**
   - Delete and reinstall from WordPress.org plugin directory

---

## Email Issues

### Issue: WordPress not sending emails (password resets, notifications, etc.)

**Solutions:**

1. **Install SMTP plugin**
   - WordPress's default mail function often fails
   - Install plugin: "WP Mail SMTP" or "Post SMTP"
   - Configure with your email provider's SMTP settings

2. **Common SMTP settings:**
   - **Gmail:** smtp.gmail.com, port 587, TLS
   - **Outlook/Hotmail:** smtp-mail.outlook.com, port 587, TLS
   - Ask your hosting provider for their SMTP settings

3. **Check spam folder**
   - Emails might be going to spam
   - Add proper SPF and DKIM records (ask hosting support)

4. **Use hosting's SMTP**
   - SiteGround and most hosts provide SMTP
   - Check hosting documentation for SMTP credentials

### Issue: Contact form not receiving submissions

**Solutions:**

1. **Check form plugin settings**
   - Verify email address is correct
   - Test with a different email address

2. **Install SMTP plugin** (see above)

3. **Check spam folder**

4. **Enable form logging**
   - Many form plugins can log submissions
   - WPForms: WPForms → Settings → Enable form entry storage

---

## Error Messages

### Error: "Error establishing database connection"

**Solutions:**

1. **Verify database credentials**
   - Check `wp-config.php` file
   - Ensure DB_NAME, DB_USER, DB_PASSWORD match what's in hosting control panel

2. **Check if database exists**
   - Log into hosting control panel
   - Verify database exists in phpMyAdmin

3. **Contact hosting support**
   - Database server might be down
   - Credentials may have been changed

### Error: "Fatal error: Maximum execution time exceeded"

**Solutions:**

1. **Increase max execution time**
   - Add to `wp-config.php`:
     ```php
     set_time_limit(300);
     ```
   - Or contact hosting support to increase it

2. **Deactivate problematic plugin**
   - Usually caused by a plugin doing too much processing

### Error: "Sorry, you are not allowed to access this page"

**Solutions:**

1. **Check user role**
   - Your user account needs Administrator role
   - Ask another admin to change your role

2. **Fix .htaccess**
   - Rename `.htaccess` to `.htaccess.old`
   - Try again
   - If it works, regenerate: Settings → Permalinks → Save

3. **Reset capabilities**
   - Install plugin: "User Role Editor"
   - Reset administrator capabilities

### Error: 404 errors on all posts/pages

**Solutions:**

1. **Reset permalinks**
   - Go to Settings → Permalinks
   - Click "Save Changes"
   - This regenerates the .htaccess file

2. **Check .htaccess file exists**
   - If missing, WordPress will create it when you save permalinks
   - File should be in root directory (same level as wp-config.php)

---

## Security Issues

### Issue: Site was hacked or shows spam content

**Solutions:**

1. **Change all passwords immediately**
   - WordPress admin password
   - Hosting account password
   - FTP password
   - Database password

2. **Restore from clean backup**
   - Use backup from before the hack

3. **Scan for malware**
   - Install plugin: "Wordfence Security" or "Sucuri Security"
   - Run full scan
   - Remove infected files

4. **Update everything**
   - Update WordPress core
   - Update all themes
   - Update all plugins
   - Delete unused themes and plugins

5. **Contact hosting support**
   - They may have server-level backups
   - They can help clean the infection

### Issue: Getting logged out repeatedly

**Solutions:**

1. **Clear browser cookies**

2. **Check WordPress URLs**
   - Settings → General
   - Ensure both URLs match exactly (including www or non-www)

3. **Increase security keys**
   - Visit [api.wordpress.org/secret-key/1.1/salt/](https://api.wordpress.org/secret-key/1.1/salt/)
   - Copy the generated keys
   - Replace the security keys section in `wp-config.php`

---

## Still Having Issues?

### Get Help

1. **Hosting Support**
   - Your first line of defense
   - SiteGround has excellent 24/7 support
   - They can help with most issues

2. **WordPress Forums**
   - [wordpress.org/support](https://wordpress.org/support/)
   - Search for your specific error message
   - Post your issue with details

3. **Plugin/Theme Support**
   - Check the plugin's/theme's support forum
   - Contact developer directly

### Information to Provide When Asking for Help

- WordPress version (Dashboard → Updates)
- PHP version (Tools → Site Health → Info)
- Exact error message (screenshot or copy/paste)
- What you were doing when the error occurred
- Recent changes (new plugins, themes, updates)
- Browser you're using
- Whether the issue happens in incognito mode

---

## Prevention Tips

To avoid future issues:

1. **Always backup before making changes**
2. **Update WordPress, themes, and plugins regularly**
3. **Only install plugins/themes from reputable sources**
4. **Use strong passwords**
5. **Test major changes on a staging site first** (many hosts offer staging environments)
6. **Keep only the plugins you actively use**
7. **Monitor your site regularly**
8. **Enable automatic backups**

---

## Emergency Contacts

**Hosting Support:**
- SiteGround: [my.siteground.com/support](https://my.siteground.com/support)
- Hostinger: [support.hostinger.com](https://support.hostinger.com)
- WordPress.com: [support.wordpress.com](https://support.wordpress.com)

**WordPress Support:**
- Official Forums: [wordpress.org/support](https://wordpress.org/support/)
- Documentation: [wordpress.org/documentation](https://wordpress.org/documentation/)

**Security Help:**
- Sucuri: [sucuri.net](https://sucuri.net)
- Wordfence: [wordfence.com](https://www.wordfence.com/)

Remember: Most issues have been encountered and solved by others before. Don't panic, search for the error message, and reach out for help if needed!
