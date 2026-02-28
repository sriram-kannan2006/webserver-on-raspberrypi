# Raspberry Pi Web Server – TamilMedCare Online Pharmacy

A lightweight web server built using Raspberry Pi 4 and Apache2, hosting a custom-designed online pharmacy website called TamilMedCare. This project demonstrates how Raspberry Pi can be used as a low-cost, efficient web hosting platform.

# Table of Contents

Project Overview

Features

Hardware Requirements

Software Requirements

Installation and Setup

Project Structure

Website Preview

Learning Outcomes

Future Improvements

Author

#Project Overview

The objective of this project is to:

Install and configure Apache Web Server on Raspberry Pi

Host a custom HTML website

Access the website using Raspberry Pi IP address

Demonstrate real-world web server deployment using embedded systems

The hosted website is an Online Pharmacy Interface with medicine listing and prescription upload option.

# Features

Apache2 Web Server setup

HTML, CSS based responsive website

Medicine product listing

Add-to-cart button (frontend)

Prescription upload interface (UI)

Hosted locally on Raspberry Pi

Accessible via browser using IP address

# Hardware Requirements

Raspberry Pi 4

SD Card (16GB or higher)

Power Supply

Internet Connection

Laptop / PC

# Software Requirements

Raspberry Pi OS (Linux)

Apache2 Web Server

Terminal

Web Browser

# Installation and Setup
Step 1: Open Terminal
sudo su
Step 2: Install Apache
apt-get update
apt-get install apache2 -y
Step 3: Start Apache Server
systemctl start apache2

Check status:

systemctl status apache2
Step 4: Navigate to Web Directory
cd /var/www/html
Step 5: Create Website File
nano index.html

Paste your HTML code.

Save:

CTRL + X
Y
Enter
Step 6: Find Raspberry Pi IP
ifconfig

Example:

192.168.1.5
Step 7: Open Website

In browser:

http://192.168.1.5
📁 Project Structure
RaspberryPi-Web-Server/
│
├── index.html
├── README.md
│
└── Images/
    ├── output.png
    └── raspberrypi.png
# Website Preview

Features included:

Navigation bar

Medicine listing

Add to cart button

Upload prescription

Responsive design

# Learning Outcomes

After completing this project, you will understand:

How web servers work

How to install Apache in Linux

How Raspberry Pi hosts websites

How IP based hosting works

Basic web development

# Future Improvements

Possible upgrades:

Add login system

Add database (MySQL)

Real add-to-cart functionality

Payment gateway integration

Make it public using port forwarding

# Author

Sriram Kannan S

Electronics and Communication Engineering

Raspberry Pi Project

# If you like this project

Star the repository

# License

This project is for educational purposes.
