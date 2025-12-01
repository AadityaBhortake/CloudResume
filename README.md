# Cloud Resume Builder

A cloud-native web application for building, uploading, and managing resumes. Built with Node.js, Express, MySQL, and AWS S3.

## Features
- **User Authentication**: Secure signup and login functionality.
- **Resume Builder**: Interactive web interface to create and customize resumes.
- **Cloud Storage**: Resumes are securely stored in AWS S3.
- **Database Management**: User data and resume metadata are managed in MySQL (AWS RDS).
- **PDF Generation**: Convert HTML resumes to PDF format.

## Tech Stack
- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: Node.js, Express.js
- **Database**: MySQL (AWS RDS)
- **Storage**: AWS S3
- **Deployment**: AWS Elastic Beanstalk

## Prerequisites
Before running the project, ensure you have the following installed/configured:
- [Node.js](https://nodejs.org/) (v14 or higher)
- [MySQL](https://www.mysql.com/) (Local or AWS RDS)
- AWS Account with S3 bucket created

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd final-cc2
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configuration**
   Create a `.env` file in the root directory to store your AWS credentials and configuration. You can use the example below:

   ```env
   AWS_REGION=your-aws-region
   AWS_BUCKET_NAME=your-s3-bucket-name
   AWS_ACCESS_KEY_ID=your-access-key-id
   AWS_SECRET_ACCESS_KEY=your-secret-access-key
   PORT=8081
   ```

   > **Note:** Currently, database credentials are configured in `server.js`. Update the `db` connection settings in `server.js` to match your MySQL instance, or modify the code to use environment variables.

4. **Database Setup**
   You need to create the necessary tables in your MySQL database. Execute the SQL commands provided in [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) (Section 4: Database Setup).

## Running Locally

1. **Start the server**
   ```bash
   npm start
   ```

2. **Access the application**
   Open your browser and navigate to:
   [http://localhost:8081](http://localhost:8081)

## Deployment

This project is configured for deployment on **AWS Elastic Beanstalk**.

For detailed, step-by-step deployment instructions, including setting up RDS, S3, and Elastic Beanstalk, please refer to the **[DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)** file included in this repository.

## Project Structure

- **`server.js`**: The main entry point for the Node.js application. Handles API routes, database connections, and S3 interactions.
- **`public/`**: Contains static frontend assets (HTML, CSS, JS).
  - `index.html`: Landing page.
  - `builder.html`: Resume builder interface.
  - `dashboard.html`: User dashboard to view uploaded resumes.
  - `auth.html`: Login and Signup page.
- **`DEPLOYMENT_GUIDE.md`**: Comprehensive guide for deploying the app to AWS.
- **`AWS_SETUP.md`**: Specific instructions for configuring AWS S3.
- **`.ebextensions/`**: Configuration files for AWS Elastic Beanstalk.

## License
This project is licensed under the ISC License.
