# 🚀 Deployment Guide - BVM Digital Craftsmanship

## Pre-Deployment Checklist

### 1. Domain & Hosting Setup
- [ ] Domain name registered and configured
- [ ] Web hosting service activated (Apache/Nginx)
- [ ] SSL certificate installed and configured
- [ ] DNS records properly configured

### 2. File Preparation
- [ ] All HTML files tested locally
- [ ] CSS and JavaScript minified (optional)
- [ ] Images optimized for web
- [ ] All external links verified

### 3. Configuration Updates
Before deploying, update these configurations:

#### Update Sitemap.xml
```xml
<!-- Replace 'yourdomain.com' with your actual domain -->
<loc>https://yourdomain.com/</loc>
```

#### Update Robots.txt
```
# Replace with your actual domain
Sitemap: https://yourdomain.com/sitemap.xml
```

#### Update .htaccess (if using HTTPS)
```apache
# Uncomment these lines for HTTPS redirect:
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

# Uncomment for HSTS header:
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains; preload"
```

## Deployment Methods

### Method 1: FTP/SFTP Upload
1. Connect to your hosting via FTP client (FileZilla, WinSCP)
2. Upload all files to the public_html or www directory
3. Ensure file permissions are set correctly (644 for files, 755 for directories)

### Method 2: Control Panel File Manager
1. Access your hosting control panel
2. Navigate to File Manager
3. Upload and extract files to the web directory

### Method 3: Git Deployment (Advanced)
```bash
# Clone repository to server
git clone [your-repo-url] /path/to/web/directory

# Set up auto-deployment (optional)
# Configure webhook for automatic updates
```

## Post-Deployment Verification

### 1. Functionality Testing
- [ ] All pages load correctly
- [ ] Navigation works on all devices
- [ ] Theme toggle functions properly
- [ ] Contact forms submit successfully
- [ ] All animations and interactions work
- [ ] Mobile responsiveness verified

### 2. SEO & Performance
- [ ] Sitemap accessible at: `https://yourdomain.com/sitemap.xml`
- [ ] Robots.txt accessible at: `https://yourdomain.com/robots.txt`
- [ ] Google Search Console configured
- [ ] Google Analytics connected (if implemented)
- [ ] Page speed tested and optimized

### 3. Security Verification
- [ ] HTTPS certificate working
- [ ] Security headers active (check with securityheaders.com)
- [ ] No sensitive files exposed
- [ ] Contact form protected against spam

## Maintenance & Updates

### Regular Tasks
1. **Weekly**: Check site functionality and load times
2. **Monthly**: Review analytics and user feedback
3. **Quarterly**: Update content and check for broken links
4. **Annually**: Renew SSL certificates and review security

### Backup Strategy
- Set up automated backups (daily/weekly)
- Test backup restoration process
- Store backups in multiple locations

## Troubleshooting Common Issues

### Site Not Loading
1. Check DNS propagation (can take 24-48 hours)
2. Verify file permissions and directory structure
3. Check hosting server status

### HTTPS Issues
1. Ensure SSL certificate is properly installed
2. Update all internal links to use HTTPS
3. Check mixed content warnings in browser console

### Performance Issues
1. Enable GZIP compression in .htaccess
2. Optimize images and enable browser caching
3. Consider using a CDN for static assets

## Support Contacts
- Domain Provider: [Your domain registrar support]
- Hosting Provider: [Your hosting support]
- Developer: [Your contact information]

---

**Note**: Always test changes in a staging environment before applying to production.