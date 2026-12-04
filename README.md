# ☕ Café Website -- AWS Cloud Architecture Project

![AWS](https://img.shields.io/badge/Cloud-AWS-orange) ![Amazon
S3](https://img.shields.io/badge/Service-Amazon%20S3-blue) ![Lab
Status](https://img.shields.io/badge/Status-Completed-success)
![Score](https://img.shields.io/badge/Score-29%2F29-brightgreen)

## 📌 Project Overview

This project demonstrates how to build and manage a cloud-based static
website for a café using Amazon S3.

It was completed as part of the **AWS Academy Cloud Architecting --
Module 3 Challenge Lab**. The lab focuses on static website hosting,
data protection, storage lifecycle management, and disaster recovery.

## 🎯 Objectives

-   Host a static website using Amazon S3.
-   Configure public read access using an S3 bucket policy.
-   Protect website files using S3 Versioning.
-   Optimize storage costs using S3 Lifecycle rules.
-   Implement Cross-Region Replication (CRR).
-   Understand data protection and disaster recovery concepts.

## 🛠️ AWS Services and Features

  -----------------------------------------------------------------------
  Service / Feature                   Purpose
  ----------------------------------- -----------------------------------
  Amazon S3                           Object storage and static website
                                      hosting

  S3 Bucket Policy                    Grant public read-only access to
                                      website objects

  S3 Versioning                       Preserve multiple versions of
                                      objects

  S3 Lifecycle Management             Transition and expire previous
                                      object versions

  S3 Cross-Region Replication         Replicate eligible objects to a
                                      bucket in another Region

  AWS IAM Role                        Allow S3 to perform replication
                                      operations
  -----------------------------------------------------------------------

## 🏗️ Architecture

The website is hosted from a source S3 bucket. Versioning and lifecycle
rules help protect and manage object versions. Cross-Region Replication
copies eligible new objects to a destination bucket in another AWS
Region.

``` mermaid
flowchart TD
    A[Website Visitors] --> B[Cafe Static Website]
    B --> C[Source S3 Bucket]
    C --> D[S3 Versioning]
    C --> E[S3 Lifecycle Rules]
    C --> F[Cross-Region Replication]
    F --> G[Destination S3 Bucket]
    G --> H[Different AWS Region]
```

## 🚀 Implementation

### 1. Static Website Hosting

-   Created the source S3 bucket in `us-east-1` (US East -- N.
    Virginia).
-   Configured the bucket for static website hosting.
-   Used `index.html` as the index document.
-   Uploaded the website HTML, CSS, and image assets.
-   Opened the S3 website endpoint and verified that the café website
    loaded.

### 2. Public Read Access

-   Configured a bucket policy to grant anonymous users read-only access
    to objects.
-   Used the `s3:GetObject` permission.
-   Verified that the website content was publicly accessible through
    the website endpoint.

> **Security note:** Public access is appropriate only for content
> intentionally published as a public website. Production buckets should
> follow least-privilege access practices.

### 3. Data Protection -- S3 Versioning

-   Enabled Versioning on the source bucket.
-   Updated the `index.html` file and uploaded the new version.
-   Used the object version view to confirm that multiple versions were
    retained.
-   Reviewed how versioning helps recover from accidental overwrites or
    deletions.

### 4. Storage Optimization -- Lifecycle Management

Configured two separate lifecycle rules for previous object versions:

  -----------------------------------------------------------------------
  Rule                                Configuration
  ----------------------------------- -----------------------------------
  Transition rule                     Move previous versions to S3
                                      Standard-IA after 30 days

  Expiration rule                     Delete previous versions after 365
                                      days
  -----------------------------------------------------------------------

These rules automate the management of older versions and can help
control storage costs.

### 5. Disaster Recovery -- Cross-Region Replication

-   Created a destination S3 bucket in a Region different from the
    source bucket.
-   Enabled Versioning on the destination bucket.
-   Created an enabled replication rule on the source bucket.
-   Set the rule scope to all objects.
-   Selected the `CafeRole` IAM role as required by the lab.
-   Selected **No** for replicating existing objects.
-   Uploaded a new test object and checked that it appeared in the
    destination bucket.

**Verification:** The newly uploaded object was visible in the
destination bucket.

## 📝 Challenge Lab Questions

  -----------------------------------------------------------------------
  Question                            Answer
  ----------------------------------- -----------------------------------
  Q1. When viewing the website after  Yes, everything looks great!
  Task 3, do you see the page in the  
  browser?                            

  Q2. What is another way to ensure   Multi-factor authentication
  maximum protection and prevent      
  accidental deletion of a preserved  
  version?                            

  Q3. Do you see the objects from     Yes
  your source bucket in the           
  destination bucket?                 

  Q4. Was the version deleted from    No
  the source bucket also deleted from 
  the destination bucket?             
  -----------------------------------------------------------------------

## 📸 Screenshots

Add the screenshots to a folder named `Screenshots` in this repository,
using these filenames:

### Café Static Website

![Café Static Website](Screenshots/01-Website.png)

### Final AWS Academy Grade

![Final Lab Grade -- 29/29](Screenshots/02-Grading-Result.png)

## 📊 Final Result

**Final Score: 29/29 -- 100%**

Successfully completed the AWS Academy Cloud Architecting -- Module 3
Challenge Lab and achieved full marks.

The completed work covered S3 static website hosting, public read
access, Versioning, Lifecycle Management, and Cross-Region Replication.

## 💡 Key Learnings

-   Hosting a static website with Amazon S3.
-   Managing public access with bucket policies.
-   Protecting data with S3 Versioning.
-   Automating object-version transitions and expiration with Lifecycle
    rules.
-   Configuring Cross-Region Replication between S3 buckets.
-   Understanding how replication supports disaster recovery.

## ⚠️ Important Notes

-   S3 Versioning must be enabled on both source and destination buckets
    for this replication setup.
-   With existing-object replication set to **No**, the rule does not
    automatically replicate objects that were already present when the
    rule was created.
-   Test replication with an eligible object uploaded after the rule is
    enabled.
-   Deleting a source object version does not automatically mean the
    corresponding destination version is deleted.
-   The lab environment may restrict AWS actions outside the provided
    instructions.

## 🧹 Cleanup

Review the resources created during the lab. Delete them only when they
are no longer needed and the AWS Academy environment permits it. Be
careful not to remove data or resources that you still need for review.

## 👨‍💻 Project Information

-   **Project:** Café Website -- AWS Cloud Architecture
-   **Course:** AWS Academy Cloud Architecting
-   **Lab:** Module 3 Challenge Lab
-   **Primary AWS Service:** Amazon S3
-   **Final Score:** 29/29
-   **Status:** Completed
