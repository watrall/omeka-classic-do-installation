# Omeka Classic Manual Installation Tutorial

This repository contains a step-by-step guide for installing [Omeka Classic](https://omeka.org/classic/) on a [DigitalOcean Droplet](https://www.digitalocean.com/).  
It is written with **students, scholars, and cultural heritage professionals** in mind — people who are experts in their own fields but may not have much technical background.  

**Please note, this tutorial was designed for graduate students in the Cultural Heritage Informatics Initiative Graduate Fellowship.  When originally deployed, it was available on the closed CHI Knowledgebase.  It has been moved to GitHub for public access**

The tutorial is designed to do two things at once:
1. Help you successfully install and run Omeka Classic.  
2. Teach you the basics of how servers work, how to connect to them, and how software like Omeka Classic fits together with web servers, databases, and the command line.  

By the end, you’ll have a working Omeka Classic site and a clearer sense of how server-based web applications are set up and managed.  

---

This guide walks you through a **manual install of Omeka Classic** on a fresh [DigitalOcean Droplet](https://www.digitalocean.com/).  
It is written for **students and scholars with little to no server experience**. Every step explains **what you are doing** and **why** you are doing it.

---

## Table of Contents
1. [What is Omeka Classic?](#what-is-omeka-classic)
2. [What You’ll Need](#what-youll-need)
3. [Step 1: Create the Droplet](#step-1-create-the-droplet-your-small-cloud-server)
4. [Step 2: Connect to the Server with SSH](#step-2-connect-to-the-server-with-ssh)
5. [Step 3: Create a Safe Admin User](#step-3-create-a-safe-admin-user-recommended)
6. [Step 4: Turn on a Simple Firewall](#step-4-turn-on-a-simple-firewall)
7. [Step 5: Update the System](#step-5-update-the-system)
8. [Step 6: Install Apache (the Web Server)](#step-6-install-apache-the-web-server)
9. [Step 7: Install PHP (the Language Omeka Classic Runs On)](#step-7-install-php-the-language-omeka-classic-runs-on)
10. [Step 8: Install MySQL (the Database)](#step-8-install-mysql-the-database)
11. [Step 9: Download Omeka Classic](#step-9-download-omeka-classic-into-your-web-folder)
12. [Step 10: Configure Omeka Classic Database Connection](#step-10-tell-omeka-classic-how-to-reach-the-database)
13. [Step 11: Permissions for Files](#step-11-allow-apache-to-write-where-it-needs-to)
14. [Step 12: Configure Apache for Omeka Classic](#step-12-configure-apache-for-omeka-classic)
15. [Step 13: Run the Web Installer](#step-13-run-the-omeka-classic-web-installer)
16. [Step 14: Optional Domain and HTTPS](#step-14-optional-use-a-real-domain-and-https)
17. [Troubleshooting](#troubleshooting-cheatsheet)
18. [Quick Command Summary](#quick-command-summary-copy-paste-block)
19. [Official References](#reference-links-official)

---

## What is Omeka Classic?

[Omeka Classic](https://omeka.org/classic/) is a free, open-source web publishing platform for cultural heritage collections.  
Key features include:

- Designed for **single-site installations** (unlike Omeka S).  
- Flexible metadata management with Dublin Core at its core.  
- Extensible with plugins and themes.  
- Widely used in libraries, museums, and classrooms for collection-based projects.  

---

## What You’ll Need

- A [DigitalOcean account](https://www.digitalocean.com/).  
- A basic Droplet (Ubuntu 24.04 LTS, 1–2 GB RAM is fine).  
- Optional: a domain name (for easier access and HTTPS).  
- No prior server knowledge is required — this tutorial explains everything step by step.  

Omeka Classic requirements:  
- PHP 7.1 to 8.5 (Ubuntu 24.04 installs PHP 8.3).  
- MySQL 5.5.5 or newer.  
- Apache with `mod_rewrite`.  
- ImageMagick, for making thumbnails.  

See: [Omeka Classic System Requirements](https://omeka.org/classic/docs/Installation/System_Requirements/).

---

## Step 1: Create the Droplet (your small cloud server)

Open the [Create Droplet page](https://cloud.digitalocean.com/droplets/new) in the DigitalOcean control panel and work down it:

1. Under **Choose a datacenter region**, pick one close to you.
2. Under **Choose an image**, select **Ubuntu** and version **24.04 (LTS) x64**.
3. Under **Choose a Droplet Plan**, select **Basic**, then **Regular**, then the $6/month plan with 1 GB of RAM (enough to start).
4. Under **Authentication**, select **Password** for simplicity and make up a strong password. Write it down, because you need it in Step 2.
5. Under **Give your Droplet a name**, type `omeka-classic-server`.
6. Click **Create Droplet**.

When the Droplet is ready, the control panel shows its **IP address**, four numbers separated by dots. Copy it, because every later step uses it. DigitalOcean's [own guide](https://docs.digitalocean.com/products/droplets/how-to/create/) has pictures of each section of this page.

**Why.** A Droplet is just a virtual computer. It will run Omeka Classic and serve your site to the world.

---

## Step 2: Connect to the Server with SSH

On your computer, you need a way to send commands to the server. This is done through something called the **terminal**:

- **Mac:** Open the **Terminal** application (search for "Terminal" in Spotlight).  
- **Linux:** Use your built-in Terminal application.  
- **Windows:** Open **PowerShell** (search for it in the Start menu).  

Now connect to your server using **SSH (Secure Shell)**. Replace `YOUR_SERVER_IP` with the IP address of your Droplet:

```bash
ssh root@YOUR_SERVER_IP
```

The first time you connect, your computer asks whether you trust this server. Type `yes` (**A**) and press Enter. Then enter the password you chose when creating the Droplet (**B**). Nothing appears on the screen while you type a password, which is normal. When you see `root@omeka-classic-server:~#` (**C**), you are working on the server.

![Terminal window after connecting. A marks yes, typed after the question about continuing to connect. B marks the password prompt. C marks the new prompt, root@omeka-classic-server.](images/ssh-login.png)

The examples in the pictures use the made-up IP address `203.0.113.10`. Yours will be different.

**Why.** The terminal is a text-based way to talk to computers. SSH is the safe, standard way to control a remote server.

---

## Step 3: Create a Safe Admin User (recommended)

```bash
adduser sammy
usermod -aG sudo sammy
```

`adduser` asks you to make up a password for the new user (**A**). It then asks for a name and phone numbers (**B**). You can press Enter to skip each of those, and Enter again to confirm.

![Terminal window after running adduser. A marks the two prompts for a new password. B marks the questions about the user's name, room and phone numbers, all left blank.](images/new-user.png)

Then log back in as that user:

```bash
exit
ssh sammy@YOUR_SERVER_IP
```

**Why.** It’s safer to work as a regular user with “sudo” powers, rather than root.

---

## Step 4: Turn on a Simple Firewall

```bash
sudo ufw allow OpenSSH
sudo ufw allow http
sudo ufw allow https
sudo ufw enable
```

The first time you use `sudo`, it asks for the password you gave `sammy`. When `ufw enable` warns about SSH connections, type `y` and press Enter. SSH is already allowed, so you will not be cut off.

Check the result:

```bash
sudo ufw status
```

You should see that the firewall is active (**A**), and that SSH, port 80 (http) and port 443 (https) are allowed (**B**).

![Terminal window showing the firewall status. A marks Status: active. B marks the rules that allow OpenSSH, 80/tcp and 443.](images/firewall-status.png)

**Why.** A firewall blocks unwanted traffic while allowing web and SSH access.

---

## Step 5: Update the System

```bash
sudo apt update
sudo apt upgrade -y
```

**Why.** Updates bring in the latest security patches and fixes.

---

## Step 6: Install Apache (the Web Server)

```bash
sudo apt install -y apache2
sudo systemctl enable --now apache2
```

Check in your browser: `http://YOUR_SERVER_IP` should show the Apache default page, with the words **It works!** (**A**).

![Apache2 Default Page in a browser. A marks the heading It works!](images/apache-default-page.png)

**Why.** Apache serves web pages to visitors.

---

## Step 7: Install PHP (the Language Omeka Classic Runs On)

```bash
sudo apt install -y php libapache2-mod-php php-mysql php-xml php-mbstring php-gd php-zip imagemagick
sudo a2enmod rewrite
sudo systemctl restart apache2
```

**Why.** Omeka Classic runs on PHP and needs specific extensions, such as the one that talks to the database. It uses a separate program, ImageMagick, to make thumbnails of your images. The `a2enmod rewrite` command lets Apache use the web addresses that Omeka Classic creates.

---

## Step 8: Install MySQL (the Database)

```bash
sudo apt install -y mysql-server
sudo systemctl enable --now mysql
```

Enter MySQL:

```bash
sudo mysql
```

The prompt changes to `mysql>`. Create a database and user, putting your own password in place of `STRONG_PASSWORD`:

```sql
CREATE DATABASE omeka;
CREATE USER 'omekauser'@'localhost' IDENTIFIED BY 'STRONG_PASSWORD';
GRANT ALL PRIVILEGES ON omeka.* TO 'omekauser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

After each line except the last, MySQL should answer `Query OK` (**A**).

![Terminal window with the database commands. A marks one of the Query OK replies.](images/database-created.png)

**Why.** These commands create a new database named `omeka`, set up a user with a password, and give that user full access to the database.

---

## Step 9: Download Omeka Classic into Your Web Folder

```bash
cd /var/www
sudo mkdir -p /var/www/omeka
sudo chown $USER:$USER /var/www/omeka
cd /var/www/omeka

sudo apt install -y unzip
wget -O omeka.zip https://github.com/omeka/Omeka/releases/download/v3.2.2/omeka-3.2.2.zip
unzip omeka.zip
shopt -s dotglob
mv omeka-*/* .
rm -rf omeka-* omeka.zip
```

**Why.** This fetches the official Omeka Classic release.  
The `shopt -s dotglob` command makes sure hidden files (like `.htaccess`) are also moved into place.

---

## Step 10: Tell Omeka Classic How to Reach the Database

```bash
sudo nano /var/www/omeka/db.ini
```

This opens the file in `nano`, a simple text editor. Use the arrow keys to move down to the four settings that contain `XXXXXXX`. Replace only the X's (**A**), using the password you chose in Step 8:

```
host     = "localhost"
username = "omekauser"
password = "STRONG_PASSWORD"
dbname   = "omeka"
```

Leave everything else in the file as it is, including the line `[database]`. Omeka Classic does not work without it.

To save, press **Ctrl+O** (**B**) and then Enter. To close the editor, press **Ctrl+X** (**C**). The bottom of the screen lists these shortcuts, with `^` standing for Ctrl.

![The db.ini file open in nano. A marks the four settings filled in. B marks the Write Out shortcut. C marks the Exit shortcut.](images/database-settings.png)

**Why.** This tells Omeka Classic where to find the database you just created.

---

## Step 11: Allow Apache to Write Where It Needs To

```bash
sudo chown -R www-data:www-data /var/www/omeka
```

**Why.** Omeka Classic needs broader write access than Omeka S — the web server must be able to update files in themes, plugins, and uploads. That’s why we give ownership of the whole Omeka folder to Apache.

---

## Step 12: Configure Apache for Omeka Classic

```bash
sudo nano /etc/apache2/sites-available/omeka.conf
```

Paste the text below. Change `YOUR_DOMAIN_OR_IP` to your Droplet's IP address, or to your domain name if you have one (**A**):

```
<VirtualHost *:80>
    ServerName YOUR_DOMAIN_OR_IP
    DocumentRoot /var/www/omeka

    <Directory /var/www/omeka>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/omeka_error.log
    CustomLog ${APACHE_LOG_DIR}/omeka_access.log combined
</VirtualHost>
```

![The omeka.conf file open in nano. A marks the ServerName line, with an IP address filled in.](images/apache-site-settings.png)

Save with **Ctrl+O** and Enter, and close with **Ctrl+X**.

Enable the site:

```bash
sudo a2ensite omeka.conf
sudo a2dissite 000-default.conf
sudo systemctl reload apache2
```

**Why.** This tells Apache where to find your Omeka Classic site and allows `.htaccess` files to control routing.

---

## Step 13: Run the Omeka Classic Web Installer

In your browser, go to:

```
http://YOUR_DOMAIN_OR_IP/install/install.php
```

Fill in:
- A **username**, a **password** twice, and your **email** (**A**). You will log in with this username.
- An **administrator email**, which can be the same address, and a **site title** (**B**).

![The top of the Omeka Classic installer. A marks the fields for the superuser's username, password and email. B marks the administrator email and site title.](images/omeka-classic-installer.png)

Scroll down to **ImageMagick Directory Path**. It should already say `/usr/bin` (**A**). If it is empty, type that in, because Omeka Classic cannot make thumbnails without it. Leave the other settings as they are and click **Install** (**B**).

![The bottom of the Omeka Classic installer. A marks the ImageMagick Directory Path field, which says /usr/bin. B marks the Install button.](images/omeka-classic-installer-end.png)

When you see **Success!**, click **Admin Dashboard** (**A**).

![The Success page after installing. A marks the Admin Dashboard button.](images/omeka-classic-installed.png)

Log in with the username and password you just chose (**A**), then click **Log In** (**B**).

![Omeka Classic login page. A marks the username and password fields. B marks the Log In button.](images/omeka-classic-login.png)

On the dashboard you can add your first item (**A**) or collection (**B**). To see your public site, click its title (**C**).

![Omeka Classic dashboard. A marks the Add a new item button. B marks the Add a new collection button. C marks the site title at the top left.](images/omeka-classic-dashboard.png)

Your public site is live too. It is empty for now, so it says **No recent items available** (**A**).

![The new public site. A marks the message No recent items available.](images/omeka-classic-public-site.png)

**Why.** This step initializes Omeka Classic, sets up the database tables, and creates your first admin user.

---

## Step 14: Optional: Use a Real Domain and HTTPS

- [Point your domain to DigitalOcean DNS](https://docs.digitalocean.com/products/networking/dns/getting-started/dns-registrars/).  
- Add an **A record** for your domain, and another for `www`, that point to your Droplet's IP address. See [how to manage DNS records](https://docs.digitalocean.com/products/networking/dns/how-to/manage-records/).
- In `/etc/apache2/sites-available/omeka.conf`, set `ServerName` to your domain and add a line under it for `www`:

```
    ServerName yourdomain.org
    ServerAlias www.yourdomain.org
```

- Reload Apache with `sudo systemctl reload apache2`.
- Install free HTTPS certificates with Let’s Encrypt:

```bash
sudo apt install -y certbot python3-certbot-apache
sudo certbot --apache -d yourdomain.org -d www.yourdomain.org
```

**Why.** HTTPS makes your site secure and professional.

---

## Troubleshooting Cheatsheet

- **PHP version errors**: Omeka Classic 3.2.2 works with PHP 7.1 to 8.5. Ubuntu 24.04 installs PHP 8.3, which works.  
- **"The ImageMagick directory path has not been set", or thumbnails missing**: install ImageMagick with `sudo apt install -y imagemagick`. Then click **Settings** at the top of the admin, type `/usr/bin` in **ImageMagick Directory Path**, and save.  
- **.htaccess errors**: Ensure Apache’s rewrite module is enabled and `AllowOverride All` is set.  
- **Permissions issues**: Omeka Classic may need writable access to `themes/` and `plugins/` as well as `files/`.  
- **"Section 'database' cannot be found"**: the line `[database]` is missing from `db.ini`. Put it back above the four settings.  
- **Database errors**: If you see a database connection error, double-check that the username, password, and database name in `db.ini` match exactly what you created in MySQL.

---

## Quick Command Summary (Copy-Paste Block)

First, as `root`, create your user and log back in (Step 3):

```bash
adduser sammy
usermod -aG sudo sammy
exit
```

```bash
ssh sammy@YOUR_SERVER_IP
```

Then run the rest as `sammy`. Replace `STRONG_PASSWORD` in both places and `YOUR_DOMAIN_OR_IP` before you paste.

```bash
# Firewall
sudo ufw allow OpenSSH
sudo ufw allow http
sudo ufw allow https
sudo ufw --force enable

# Update and install
sudo apt update && sudo apt upgrade -y
sudo apt install -y apache2 mysql-server unzip
sudo apt install -y php libapache2-mod-php php-mysql php-xml php-mbstring php-gd php-zip imagemagick
sudo a2enmod rewrite && sudo systemctl restart apache2

# MySQL database
sudo mysql -e "CREATE DATABASE omeka; CREATE USER 'omekauser'@'localhost' IDENTIFIED BY 'STRONG_PASSWORD'; GRANT ALL PRIVILEGES ON omeka.* TO 'omekauser'@'localhost'; FLUSH PRIVILEGES;"

# Download Omeka Classic
sudo mkdir -p /var/www/omeka && sudo chown $USER:$USER /var/www/omeka && cd /var/www/omeka
wget -O omeka.zip https://github.com/omeka/Omeka/releases/download/v3.2.2/omeka-3.2.2.zip
unzip -q omeka.zip && shopt -s dotglob && mv omeka-*/* . && rm -rf omeka-* omeka.zip

# Configure DB
echo -e "[database]\nhost = \"localhost\"\nusername = \"omekauser\"\npassword = \"STRONG_PASSWORD\"\ndbname = \"omeka\"\nprefix = \"omeka_\"\ncharset = \"utf8\"" | sudo tee /var/www/omeka/db.ini > /dev/null

# Permissions
sudo chown -R www-data:www-data /var/www/omeka

# Apache site
sudo tee /etc/apache2/sites-available/omeka.conf > /dev/null <<'EOF'
<VirtualHost *:80>
    ServerName YOUR_DOMAIN_OR_IP
    DocumentRoot /var/www/omeka

    <Directory /var/www/omeka>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/omeka_error.log
    CustomLog ${APACHE_LOG_DIR}/omeka_access.log combined
</VirtualHost>
EOF
sudo a2ensite omeka.conf
sudo a2dissite 000-default.conf
sudo systemctl reload apache2
```

Then open `http://YOUR_DOMAIN_OR_IP/install/install.php` and finish with [Step 13](#step-13-run-the-omeka-classic-web-installer).

---

## Reference Links (Official)

- **Omeka Classic**
  - [Home](https://omeka.org/classic/)  
  - [Docs](https://omeka.org/classic/docs/Installation/)  
  - [GitHub Repo](https://github.com/omeka/Omeka)  

- **DigitalOcean**
  - [Create a Droplet](https://docs.digitalocean.com/products/droplets/how-to/create/)  
  - [Initial Ubuntu Setup](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu)  
  - [Apache on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-22-04)  
  - [MySQL on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04)  
  - [Firewall with UFW](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu)  
  - [Let’s Encrypt SSL](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu)  
