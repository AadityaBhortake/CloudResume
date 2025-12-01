# AWS Deployment Guide for Resume Builder

This guide explains how to deploy your Node.js Resume Builder app using AWS services: Elastic Beanstalk, S3, and RDS. It covers all connections, including login, file upload, and database setup.

---

## 1. AWS Services Used
- **Elastic Beanstalk**: Hosts and manages your Node.js application.
- **S3**: Stores uploaded resume PDFs securely.
- **RDS (MySQL)**: Stores user and resume metadata.
- **IAM**: Manages credentials and permissions for S3 and RDS access.

---

## 2. Prerequisites
- AWS account
- Node.js project (this repo)
- S3 bucket created for resumes
- RDS MySQL instance created and accessible
- IAM user with S3 access keys
- SQL Workbench/J for database management

---

## 3. Project Structure
```
├── .ebextensions/           # Elastic Beanstalk environment configs
├── .env                    # Local environment variables (not uploaded)
├── Procfile                # Tells EB how to start the app
├── server.js               # Main Node.js backend
├── scripts.js              # Frontend logic
├── builder.html, ...       # Frontend pages
├── package.json            # Node.js dependencies
```

---

## 4. Database Setup (RDS)
1. Create a MySQL RDS instance in AWS.
2. Use SQL Workbench/J to connect and run:
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE resumes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    s3_key VARCHAR(255) NOT NULL,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```
3. Make sure the RDS security group allows inbound traffic from Elastic Beanstalk.

---

## 5. S3 Setup
1. Create an S3 bucket (e.g., `my-resume-bucket`).
2. Create an IAM user with `AmazonS3FullAccess` or a custom policy for your bucket.
3. Store the access key and secret key securely.
4. Update your Elastic Beanstalk environment variables with these credentials.

---

## S3 Bucket Setup Instructions

### 1. Create an S3 Bucket
1. Go to the [AWS S3 Console](https://s3.console.aws.amazon.com/s3/home).
2. Click **Create bucket**.
3. Enter a unique bucket name (e.g., `my-resume-bucket`).
4. Select your preferred AWS region.
5. Leave other settings as default (block public access ON).
6. Click **Create bucket**.

### 2. Set Bucket Permissions
- By default, your bucket is private. No changes needed for basic use.
- For production, you may want to restrict access further using bucket policies or IAM roles.

### 3. Create an IAM User for S3 Access
1. Go to the [AWS IAM Console](https://console.aws.amazon.com/iam/home#/users).
2. Click **Add users**.
3. Enter a username (e.g., `resume-builder-user`).
4. Select **Programmatic access**.
5. Click **Next: Permissions**.
6. Click **Attach existing policies directly**.
7. Search for and select **AmazonS3FullAccess** (or create a custom policy for your bucket).
8. Click **Next: Tags** (optional), then **Next: Review**, then **Create user**.
9. Copy the **Access Key ID** and **Secret Access Key** (you'll need these for your app).

### 4. Add IAM Credentials to Elastic Beanstalk
- In the AWS Console, go to your Elastic Beanstalk environment.
- Under **Configuration > Software > Environment properties**, add:
    - `AWS_ACCESS_KEY_ID`
    - `AWS_SECRET_ACCESS_KEY`
    - `AWS_BUCKET_NAME`
    - `AWS_REGION`

### 5. (Optional) S3 Bucket Policy Example
To restrict access to only your IAM user, use a policy like:
```
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::YOUR_ACCOUNT_ID:user/resume-builder-user"},
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-resume-bucket",
        "arn:aws:s3:::my-resume-bucket/*"
      ]
    }
  ]
}
```
Replace `YOUR_ACCOUNT_ID` and `my-resume-bucket` with your values.

---

## 6. Elastic Beanstalk Setup
1. Install the [EB CLI](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html) or use AWS Console.
2. Add a `Procfile` with:
```
web: node server.js
```
3. Add `.ebextensions/01_env.config` to set environment variables (see example in repo).
4. Zip your project (excluding `node_modules` and `.env`).
5. Deploy using EB CLI:
```
eb init
# Follow prompts to set up your app and region

eb create resume-builder-env
# Deploys your app

eb open
# Opens your app in browser
```
Or upload the zip via AWS Console.

---

## 7. Environment Variables
Set these in Elastic Beanstalk (via `.ebextensions` or AWS Console):
- `AWS_REGION`
- `AWS_BUCKET_NAME`
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `DB_HOST`
- `DB_USER`
- `DB_PASSWORD`
- `DB_NAME`

---

## 8. Application Connections
- **Login/Signup**: User credentials are stored in RDS. The backend checks credentials on login.
- **Resume Upload**: After login, user uploads a resume. The backend receives the PDF, uploads it to S3, and stores metadata in RDS.
- **Resume Fetch/Download**: The backend generates a pre-signed S3 URL for secure download.
- **Frontend/Backend**: Frontend uses fetch/XHR to communicate with backend endpoints for login, upload, and fetch.

---

## 9. Security Checklist
- Never commit `.env` or AWS credentials to version control.
- Use IAM roles for production if possible.
- Restrict S3 bucket and RDS access to only necessary resources.
- Use HTTPS for all connections.

---

## 10. Troubleshooting
- **DB Connection Issues**: Check RDS security group and credentials.
- **S3 Upload Issues**: Check IAM permissions and bucket policy.
- **App Not Starting**: Check `Procfile` and environment variables.

---

## 11. Useful Links
- [Elastic Beanstalk Docs](https://docs.aws.amazon.com/elasticbeanstalk/)
- [S3 Docs](https://docs.aws.amazon.com/s3/)
- [RDS Docs](https://docs.aws.amazon.com/rds/)
- [EB CLI Install](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/eb-cli3-install.html)

---

**Your app is now ready for cloud deployment!**

---

## RDS (MySQL) Setup Instructions

### 1. Create an RDS MySQL Instance
1. Go to the [AWS RDS Console](https://console.aws.amazon.com/rds/).
2. Click **Create database**.
3. Choose **MySQL** as the engine.
4. Select **Free tier** if eligible.
5. Set DB instance identifier, master username, and password.
6. Choose a VPC and subnet group (default is fine for most cases).
7. In **Connectivity**, set **Public access** to YES if you want to connect from your local machine (recommended: NO for production).
8. Add your Elastic Beanstalk environment’s security group to the RDS instance’s inbound rules (port 3306).
9. Click **Create database**.

### 2. Connect to RDS Using SQL Workbench/J
1. Get the **endpoint** from your RDS dashboard (e.g., `mydb.xxxxxxx.us-east-1.rds.amazonaws.com`).
2. Open SQL Workbench/J.
3. Create a new connection profile:
    - **Driver**: MySQL
    - **URL**: `jdbc:mysql://<RDS-endpoint>:3306/<your-db-name>`
    - **Username**: Master username you set
    - **Password**: Master password
4. Test the connection.

### 3. Create Tables
Run the following SQL in SQL Workbench/J:
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL
);

CREATE TABLE resumes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    s3_key VARCHAR(255) NOT NULL,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 4. Update Environment Variables in Elastic Beanstalk
Add these to your EB environment:
- `DB_HOST` = RDS endpoint (e.g., `mydb.xxxxxxx.us-east-1.rds.amazonaws.com`)
- `DB_USER` = Master username
- `DB_PASSWORD` = Master password
- `DB_NAME` = Database name you created

---