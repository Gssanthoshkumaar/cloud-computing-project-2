# AWS EC2 Setup Guide

## Step 1: Launch an EC2 Instance
- Log in to AWS Management Console.
- Open EC2 Dashboard.
- Click **Launch Instance**.
- Choose **Ubuntu Server 22.04 LTS**.
- Select **t2.micro** (Free Tier Eligible).
- Create or select an existing key pair.
- Configure Security Group:
  - SSH (Port 22)
  - HTTP (Port 80)

## Step 2: Connect via SSH

```bash
ssh -i your-key.pem ubuntu@YOUR_PUBLIC_IP
```

## Step 3: Update the System

```bash
sudo apt update
sudo apt upgrade -y
```

## Step 4: Install Apache

```bash
sudo apt install apache2 -y
```

## Step 5: Start Apache

```bash
sudo systemctl start apache2
sudo systemctl enable apache2
```

## Step 6: Deploy the Website

```bash
cd /var/www/html
sudo rm index.html
sudo nano index.html
```

Paste the contents of your `index.html` file, save it, then restart Apache:

```bash
sudo systemctl restart apache2
```

## Step 7: Verify

Open your EC2 Public IP in a browser:

```
http://YOUR_PUBLIC_IP
```

You should see the "Welcome to DecodeLabs" webpage.