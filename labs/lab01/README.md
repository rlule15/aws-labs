# Lab 01 EC2 website

## Goal
What am I trying to build or understand?
The goal of this lab is to understand how to setup a VPC with HTTP access, and connect an EC2 instance to it.

## Setup
What resources, tools, and settings did I use?
Resources used:
- VPC
  - Internet Gateway
  - Public Subents
  - Security Groups
  - Network Access Control List
- EC2 Instance
  

## What I did
1. Summarize the main steps.
2. Include any key commands or configuration choices.

1. Created a new VPC service with an IPv4 CIDR block of 10.0.0.0/16
2. Created an internet gateway and associated it with the new VPC
3. Added two inbound rules to the security group created with the new VPC
  a. First rule allowed internet traffic to HTTP port 80
  b. Second rule allowed internet traffic to SSH on port 22. *This was only for testing purposes*
4. Created a EC2 instance
  a. Used the t3.micro instance type
  b. Changed network settings to use our custom VPC, public subnet, enable public IP assignment, and SG with inbound rules.
5. Used EC2 instance Connect to access our instance, and install httpd to server a basic webpage. 

## Verification
What did I test, what did I expect, and what actually happened?
After installing httpd, I copied the public IP associated with our instance, and tried to access it on my browser. I expected to get the default httpd index page, but instead got an "Unable to connect" error.

## What I learned
What clicked? If I ran into an issue, what fixed it?

