# AWS S3 Setup Instructions

## Prerequisites
1. Create an AWS account if you don't have one
2. Create an S3 bucket for storing resumes

## Steps to configure AWS S3:

### 1. Create S3 Bucket
1. Go to AWS S3 Console
2. Click "Create bucket"
3. Choose a unique bucket name (e.g., "my-resume-builder-bucket")
4. Select your preferred region
5. Keep default settings and create the bucket

### 2. Create IAM User
1. Go to AWS IAM Console
2. Click "Users" → "Create user"
3. Enter username (e.g., "resume-builder-user")
4. Click "Next"
5. Choose "Attach policies directly"
6. Search and select "AmazonS3FullAccess" (or create a custom policy for specific bucket access)
7. Click "Next" and "Create user"

### 3. Create Access Keys
1. Click on the created user
2. Go to "Security credentials" tab
3. Click "Create access key"
4. Choose "Application running outside AWS"
5. Click "Next" and "Create access key"
6. **IMPORTANT**: Copy the Access Key ID and Secret Access Key

### 4. Update .env file
Replace the placeholder values in `.env` file with your actual AWS credentials:

```
AWS_REGION=us-east-1                    # Your bucket region
AWS_BUCKET_NAME=my-resume-builder-bucket # Your bucket name
AWS_ACCESS_KEY_ID=YOUR_ACCESS_KEY_HERE   # From IAM user
AWS_SECRET_ACCESS_KEY=YOUR_SECRET_KEY_HERE # From IAM user
```

### 5. Database Setup
Make sure your MySQL database has the required table:

```sql
CREATE TABLE resumes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    s3_key VARCHAR(255) NOT NULL,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

## Security Note
- Never commit your `.env` file to version control
- The `.env` file contains sensitive credentials
- Consider using IAM roles instead of access keys for production