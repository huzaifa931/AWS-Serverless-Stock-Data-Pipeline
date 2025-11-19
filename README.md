# AWS Serverless Stock Data Pipeline

This project demonstrates an end-to-end **serverless data pipeline** using AWS:

**Architecture Flow:**
1. EventBridge triggers Lambda 1 → generates stock JSON files.
2. Lambda 1 uploads files to S3 bucket.
3. S3 triggers SQS → messages queued.
4. Lambda 2 triggered by SQS → reads S3 file → inserts into DynamoDB.
5. DynamoDB stores clean and structured stock data.

**Technologies Used:**
- AWS Lambda (Python 3.9)
- Amazon S3
- Amazon SQS
- Amazon DynamoDB
- EventBridge

**Key Features:**
- Fully serverless and automated.
- Reliable SQS message queuing.
- DynamoDB stores structured data.
- Easy to extend for more stock symbols or real-time ingestion.

**Project Demo:**
- Lambda 1 automatically uploads JSON files every 5 minutes.
- Pipeline inserts data into DynamoDB table `huzi_data_table`.
