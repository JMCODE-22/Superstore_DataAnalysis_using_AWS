# Project Report: Superstore Data Analysis using AWS

**Author:** Jesna Menezes   **Date:** April 30,2026
<hr>

## Table of Contents
   1. [Project Overview](https://github.com/JMCODE-22/Superstore_DataAnalysis_using_AWS/edit/main/README.md#1-project-overview)
   2. [Architecture Diagram](https://github.com/JMCODE-22/Superstore_DataAnalysis_using_AWS/edit/main/README.md#2-architecture-diagram)
   3. [Step 1: Identity and Access Management(IAM) User Creation](https://github.com/JMCODE-22/Superstore_DataAnalysis_using_AWS/edit/main/README.md#3-step-1-identity-and-access-managementiam-user-creation)
   4. [Step 2: Simple Storage Service(S3) Bucket](https://github.com/JMCODE-22/Superstore_DataAnalysis_using_AWS/edit/main/README.md#4-step-2-simple-storage-services3-bucket)
   5. [Step 3: AWS Glue and Data Catalog](https://github.com/JMCODE-22/Superstore_DataAnalysis_using_AWS/edit/main/README.md#5-step-3-aws-glue-and-data-catalog)
   6. [Step 4: AWS Athena](https://github.com/JMCODE-22/Superstore_DataAnalysis_using_AWS/edit/main/README.md#6-step-4-aws-athena)
   7. [Step 5: Amazon Quicksight](https://github.com/JMCODE-22/Superstore_DataAnalysis_using_AWS/edit/main/README.md#7-step-5-amazon-quicksight)
   
<hr>

### 1. Project Overview

This document outlines the step-by-step process to creating a end-to-end superstore data analysis using various AWS services.
<hr>

### 2. Architecture Diagram

<img width="696" height="331" alt="Superstore_AWS_Architecture" src="https://github.com/user-attachments/assets/4b3b2771-6211-4e3c-9c07-73c4b4ac285a" />
<hr>

### 3. Step 1: Identity and Access Management(IAM) User Creation
- Navigate to IAM and click on **Create User**
- Specify the usedetails and enable **Provide user access to the AWS Management Console - optional**
- Attached admin access directly to the user under set permissions.
- The user is created as below,
 
  <img width="1877" height="275" alt="image" src="https://github.com/user-attachments/assets/fe4bceb7-026c-4b62-9896-da875e0f7825" />
  
- Login using IAM user credentials

<hr>

### 4. Step 2: Simple Storage Service(S3) Bucket 
- Navigate to S3 and click on **Create bucket**
- Create a general purpose bucket with a unique bucket name in the specific AWS Region.
- Create a **orders** folder in the S3 bucket.
- Download the Superstore Dataset(https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) from Kaggle.
- Select only data with order date 2017-01-01 and upload the same to folder **orders/snapshot_day=2017-01-01/**

  <img width="1887" height="596" alt="image" src="https://github.com/user-attachments/assets/4e572439-108c-4aab-b451-60f5a53f63ec" />


<hr>

### 5. Step 3: AWS Glue and Data Catalog
- Navigate to **AWS Glue-> Databases -> Add Database**
- Create a Database as below,
  <img width="1527" height="257" alt="image" src="https://github.com/user-attachments/assets/f7e51adc-3b20-46a7-ae63-873446dbfdc5" />

- Navigate to **AWS Glue->Crawlers->Add crawler**
- Create a crawler on S3 bucket
- Add a IAM user Role for the AWS services to use
- Run the crawler on the data available to create a table definition without storing the data. This is creating the Data catalog/meteadata for the data.
- Partition is also created based on the folder name.
- Upload the data for next few dates and run the crawler on the same.
  
  <img width="1541" height="287" alt="image" src="https://github.com/user-attachments/assets/ecf22db5-3b8b-44ad-a3a7-6998a2f38dcd" />

<hr>

### 6. Step 4: AWS Athena
- Navigate **Athena->Query Editor**
- Select the appropriate Databa source and Database 
- Create a S3 folder to save the Athena results
- Preview the orders table

  <img width="1865" height="727" alt="image" src="https://github.com/user-attachments/assets/4f23878e-1c01-4b62-851c-9f5b45ea0070" />

<hr>

### 7. Step 5: Amazon Quicksight
- Navigate to **Quicksight**
- Create the Database under Athena
- Start analysing the data using quicksight and create the dashboard and publish the same.

<hr>





   
