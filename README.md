Linux Server Health Monitoring & Troubleshooting

Project Overview

This project documents practical Linux system administration and troubleshooting exercises using Ubuntu Linux.

The goal is to understand how to monitor system resources, investigate common issues, and maintain a Linux server.

Environment

* Operating System: Ubuntu (Xubuntu)
* Platform: Local Linux environment
* Shell: Bash

Project Modules

Module	Description	Status
01	System Information	Planned
02	CPU and Memory Monitoring	Planned
03	Disk Usage Monitoring	Planned
04	Process Management	Planned
05	Service Monitoring	Planned
06	Log Analysis	Planned
07	User and Permission Management	Planned
08	Troubleshooting Scenarios	Planned

Commands to Explore

uname -a
hostnamectl
free -h
df -h
top
ps aux
systemctl --failed

Learning Outcomes

* Understand Linux system resources.
* Monitor running processes and services.
* Investigate disk and memory usage.
* Read and analyze system logs.
* Troubleshoot common Linux issues.

Project Status

Currently in development. Each module will include practical commands, explanations, sample outputs and troubleshooting exercises.

Author

Inderpreet Singh

GitHub: https://github.com/1322inder


Lab: Nginx Web Server Deployment

Objective

Install, configure, and deploy a custom HTML webpage using Nginx on Ubuntu Linux.

Environment

* OS: Ubuntu Linux
* Web Server: Nginx
* Web Root: /var/www/html
* HTTP Port: 80

Tasks Completed

1. Updated package information using sudo apt update.
2. Installed Nginx using sudo apt install nginx.
3. Verified Nginx service status using systemctl status nginx.
4. Checked port 80 using ss -tulnp.
5. Tested HTTP response using curl -I http://localhost.
6. Validated Nginx configuration using sudo nginx -t.
7. Inspected web root directory and file permissions.
8. Created a custom HTML webpage.
9. Deployed the webpage in /var/www/html/index.html.
10. Successfully accessed the custom webpage through http://localhost.

Key Commands Practiced

sudo apt update
sudo apt install nginx
systemctl status nginx
sudo ss -tulnp | grep :80
curl -I http://localhost
sudo nginx -t
ls -ld /var/www/html
ls -l /var/www/html/

Skills Demonstrated

* Linux package management
* Systemd service management
* Web server administration
* HTTP troubleshooting basics
* Linux file permissions
* Nginx configuration validation
* Basic website deployment

Result

Successfully installed and started Nginx, verified its configuration and HTTP availability, and deployed a custom HTML webpage locally.
