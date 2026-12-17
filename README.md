# Hosting a Static Website on AWS EC2 Using GitHub Actions (CI/CD)

**Technologies:** AWS EC2 | Ubuntu Server | Apache2 | Git | GitHub Actions

## 1. Project Overview

In this project, we will host a static website on an AWS EC2 Ubuntu server using Apache2 and automate deployment using GitHub Actions.

Whenever new code is pushed to GitHub, GitHub Actions automatically deploys the updated website to the EC2 instance.

## 2. Requirements

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosting server |
| Ubuntu Server 24.04 LTS | Operating system |
| Git & GitHub | Source code management |
| GitHub Actions | CI/CD automation |
| Apache2 | Web server |

---

## 3. Step 1: Create GitHub Repository

1. Login to GitHub.
2. Click **New Repository**.
3. Repository name: `aws-cicd-demo`.
4. Select Public or Private.
5. Click **Create Repository**.

## 4. Step 2: Create Your Website

Create a project folder named `ResumeWebsite`.

Project structure:

```text
ResumeWebsite/
│
├── index.html
└── style.css
```

Create your static website using HTML and CSS.

## 5. Step 3: Upload Code to GitHub

Open Terminal or CMD inside your project folder.

Initialize Git:

```bash
git init
```

Add remote repository:

```bash
git remote add origin https://github.com/USERNAME/aws-cicd-demo.git
```

Add and commit files:

```bash
git add .
git commit -m "First Commit"
```

Push code to GitHub:

```bash
git branch -M main
git push -u origin main
```

Your website code is now available on GitHub.

## 6. Step 4: Create AWS EC2 Instance

Go to AWS Console → EC2 → Launch Instance.

Configure the instance:

- **Name:** Website-Server
- **AMI:** Ubuntu Server 24.04 LTS
- **Instance Type:** t2.micro or eligible alternative
- **Key Pair:** Create a new key pair named `website-key.pem`.

Download and securely store your private key.

## 7. Step 5: Configure Security Group

Allow the following inbound ports:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |

Launch the EC2 instance.

## 8. Step 6: Connect to EC2

Move your `.pem` file to your terminal directory.

Give permission:

```bash
chmod 400 website-key.pem
```

Connect to EC2:

```bash
ssh -i website-key.pem ubuntu@YOUR_PUBLIC_IP
```

After successful connection, you should see a terminal prompt similar to:

```text
ubuntu@ip-172-31-xx-xx:~$
```

## 9. Step 7: Install Apache2

Update Ubuntu packages:

```bash
sudo apt update
```

Install Apache2:

```bash
sudo apt install apache2 -y
```

Enable Apache2:

```bash
sudo systemctl enable apache2
```

Start Apache2:

```bash
sudo systemctl start apache2
```

Check Apache2 status:

```bash
sudo systemctl status apache2
```

Expected status:

```text
Active: active (running)
```

## 10. Step 8: Test Apache2

Open your browser:

```text
http://YOUR_PUBLIC_IP
```

You should see the **Apache2 Ubuntu Default Page**.

This confirms Apache2 is installed and running successfully.

## 11. Step 9: Configure GitHub Secrets

Open your GitHub repository.

Navigate to:

**Settings → Secrets and variables → Actions → New repository secret**

Create the following four secrets:

| Secret Name | Value |
|---|---|
| EC2_SSH_KEY | Complete contents of your private PEM file |
| HOST_DNS | EC2 public IP or public DNS |
| USERNAME | ubuntu |
| TARGET_DIR | /home/ubuntu/website |

**Important:** Never upload your private PEM key directly to GitHub. Store it securely in GitHub Secrets.

## 12. Step 10: Create GitHub Actions Workflow

Inside your repository, create this directory structure:

```text
.github/
└── workflows/
    └── github-actions-ec2.yml
```

## 13. Step 11: Configure GitHub Actions Workflow

Add the following configuration to `github-actions-ec2.yml`:

```yaml
name: Deploy Website to EC2

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Upload Files to EC2
        uses: easingthemes/ssh-deploy@main
        env:
          SSH_PRIVATE_KEY: ${{ secrets.EC2_SSH_KEY }}
          REMOTE_HOST: ${{ secrets.HOST_DNS }}
          REMOTE_USER: ${{ secrets.USERNAME }}
          TARGET: ${{ secrets.TARGET_DIR }}

      - name: Execute Commands on Server
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.HOST_DNS }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            sudo apt update
            sudo apt install apache2 -y

            sudo systemctl enable apache2
            sudo systemctl start apache2

            sudo mkdir -p /var/www/html
            sudo cp -r /home/ubuntu/website/* /var/www/html/

            sudo systemctl restart apache2
```

## 14. Step 12: Commit and Push Workflow

Open your terminal:

```bash
git add .

git commit -m "Added GitHub Actions"

git push origin main
```

## 15. Step 13: Verify GitHub Actions

1. Open your GitHub repository.
2. Navigate to the **Actions** tab.
3. Select **Deploy Website to EC2**.
4. Monitor the workflow execution.

A green checkmark indicates successful deployment.

## 16. Step 14: Access Your Website

Open your browser:

```text
http://YOUR_PUBLIC_IP
```

Your `index.html` website is now live on AWS EC2 using Apache2 and GitHub Actions.

---

## 17. Test Automatic Deployment

1. Modify your `index.html` or `style.css`.
2. Save the changes.
3. Push updated code to GitHub:

```bash
git add .

git commit -m "Updated website"

git push origin main
```

4. Open GitHub Actions and verify the workflow.
5. Refresh your website.

GitHub Actions will automatically upload the updated files and deploy your website.

---

## Project Outcome

Successfully hosted a static website on AWS EC2 using Apache2 and implemented an automated CI/CD pipeline using GitHub Actions.

**Skills Learned:**

- AWS EC2 Instance Configuration
- Ubuntu Server Administration
- Apache2 Installation and Configuration
- Git and GitHub
- GitHub Actions
- SSH-Based Remote Deployment
- CI/CD Pipeline Automation
