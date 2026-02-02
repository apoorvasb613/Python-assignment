# AWS S3 uploading files

This project is a small FastAPI application that exposes simple REST APIs to work with AWS S3. It allows you to manage buckets, folders (using prefixes), and files such as upload, delete, copy, and move operations. A basic health check endpoint is also included.

---

## Tech stack
- Python 3.10+
- FastAPI
- boto3 (AWS S3 client)

---

## Quickstart

### 1. Create and activate virtual environment

`bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

### 2. Provide AWS credentials
Set AWS credentials using environment variables or a .env file.

text
Copy code
AWS_ACCESS_KEY_ID=YOUR_KEY
AWS_SECRET_ACCESS_KEY=YOUR_SECRET
AWS_REGION=ap-south-2
Make sure AWS credentials are not committed to source control.

### 3. Run the app with Uvicorn
bash
Copy code
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
Open the interactive API documentation at:
http://localhost:8000/docs

API Reference
Base path: /
S3-related APIs are available under the /s3 prefix.

Health check
GET /ping

Response:

json
Copy code
{
  "status": "alive"
}
Implementation: app/health_check/ping.py

S3 endpoints (prefix /s3)
GET /s3/buckets
Description: List all S3 buckets for the configured AWS credentials

Response: Raw boto3 list_buckets response

POST /s3/create-bucket
Description: Create a new S3 bucket

Body: CreateBucketRequest

json
Copy code
{
  "bucket_name": "my-unique-bucket-name"
}
Bucket name is validated using AWS naming rules

Returns the boto3 create_bucket response

Errors are returned if the bucket already exists or is unavailable

DELETE /s3/bucket/{bucket_name}
Description: Delete the specified bucket

Path param: bucket_name

Note: If the bucket is not empty, the API returns 409 (BucketNotEmpty)

POST /s3/create-folder
Description: Create a folder inside a bucket (implemented as an object with a trailing /)

Body: CreateFolderRequest

json
Copy code
{
  "bucket_name": "my-bucket",
  "folder_name": "test_folder"
}
DELETE /s3/delete-folder
Description: Delete a folder by removing all objects under the given prefix

Body: Same as CreateFolderRequest

POST /s3/upload-file/{bucket_name}
Description: Upload a file to an S3 bucket

Path param: bucket_name

Form fields:

file (multipart upload)

folder_name (optional)

Response:

json
Copy code
{
  "message": "File '<name>' uploaded to bucket '<bucket>'."
}
DELETE /s3/delete-file/{bucket_name}
Description: Delete a file from a bucket

Query params:

file_name (required)

folder_name (optional)

POST /s3/copy-file
Description: Copy a file within the same bucket

Body: CopyMoveFileRequest

json
Copy code
{
  "bucket_name": "my-bucket",
  "file_name": "report.pdf",
  "source_folder": "inbox",
  "destination_folder": "archive"
}
POST /s3/move-file
Description: Move a file by copying it to the destination and deleting the source

Body: Same as CopyMoveFileRequest


For production, IAM roles are recommended instead of static keys

