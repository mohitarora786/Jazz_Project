AWS CLI & Infrastructure Setup Guide

This document provides a complete, professional walkthrough for installing and configuring the AWS Command Line Interface (CLI) on Windows, setting up an AWS account, and validating your CloudFormation infrastructure deployment.

1. Overview

AWS CLI enables you to manage AWS resources directly from the command line, automating infrastructure creation through Infrastructure as Code (IaC) tools like AWS CloudFormation.
This guide ensures a smooth setup and covers common troubleshooting cases.

2. Prerequisites

A Windows 10/11 system with administrative access

Stable internet connection

(Optional but recommended) A Git-enabled workspace or VS Code for managing YAML templates

3. AWS CLI Installation (Windows)
Step 1 — Open PowerShell

Search for PowerShell in the Windows Start menu → Right-click → Select “Run as Administrator.”

Step 2 — Install the AWS CLI

Run this command:
winget install --id Amazon.AWSCLI -e --silent

Step 3 — Verify Installation

After installation completes, run:
aws --version

Step 4 — Fix PATH Issue (If Command Not Found)

If you see:
aws : The term 'aws' is not recognized as the name of a cmdlet...

Run this command to add the AWS CLI directory to your system PATH:
$paths=@("C:\Program Files\Amazon\AWSCLIV2","$env:LOCALAPPDATA\Programs\Amazon\AWSCLIV2"); foreach($p in $paths){$exe=Join-Path $p "aws.exe"; if(Test-Path $exe){setx PATH "$env:PATH;$p" | Out-Null; Write-Host "Added $p to PATH. Now close this window, reopen PowerShell, and run: aws --version"; exit}}; Write-Host "aws.exe not found in default locations"


Then close and reopen PowerShell, and retry
aws --version

If the version now appears, the PATH is correctly configured.


4. AWS Account Setup
Step 1 — Create an AWS Account

Go to:
 https://aws.amazon.com/

Click Create an AWS Account and complete these steps:

Use a valid email address.

Set the account type to Personal.

Add your debit or credit card .

Verify your phone number via OTP.

Choose Free Tier (Basic Support) plan.

Note: AWS requires a valid payment method for verification, even for free-tier use.

Step 2 — Access Keys

After your account is active:

Sign in to the AWS Management Console.

Navigate to: Account Name → Security Credentials → Access Keys.

Click Create Access Key → Command Line Interface (CLI).

Copy the Access Key ID and Secret Access Key securely.


5. AWS CLI Configuration
Step 1 — Configure Profile

Open VS Code terminal or PowerShell and run:
aws configure --profile alivehire-infra

Provide your credentials:  --- credentals you set in aws
AWS Access Key ID [None]: <Your Access Key ID>
AWS Secret Access Key [None]: <Your Secret Access Key>
Default region name [None]: ap-south-1
Default output format [None]: json

Step 2 — Verify Configuration

Run:
aws sts get-caller-identity --profile alivehire-infra --region ap-south-1
you will get json

6. CloudFormation Deployment (VPC Template)
Step 1 — Validate the Template

From the same directory containing your YAML file (e.g., infra/basic-vpc.yaml):
aws cloudformation validate-template --template-body file://infra/basic-vpc.yaml --region ap-south-1

Expected result:
Template validation succeeded

Step 2 — Create the Stack

Deploy your infrastructure:
aws cloudformation create-stack --stack-name basic-vpc-stack --template-body file://infra/basic-vpc.yaml --region ap-south-1 --capabilities CAPABILITY_NAMED_IAM

Step 3 — Check Stack Status
aws cloudformation describe-stacks --stack-name basic-vpc-stack --region ap-south-1

expected output
"StackStatus": "CREATE_COMPLETE"


