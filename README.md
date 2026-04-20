Real-Time Data Pipeline on AWS

I implemented a real-time data ingestion pipeline to process streaming network data for GLOBNET. The solution uses Amazon Kinesis Data Streams, AWS Lambda, and Amazon DynamoDB.

Data Ingestion (Kinesis)

Created a data stream named globnet-network-stream.

Designed to ingest real-time telemetry messages from network devices.

Stream Processing (Lambda)

Built a Lambda function that is triggered by incoming Kinesis records.

The function decodes the base64-encoded payloads from the stream and extracts the message content.

Successfully tested using a simulated Kinesis event to ensure correct decoding and processing.

Data Storage (DynamoDB)

Created a NoSQL table named globnet-network-data.

Used the Kinesis sequence number as the partition key to ensure uniqueness.

Lambda writes each processed record to the table for downstream analysis.

Data Validation

Verified stored events using DynamoDB’s PartiQL editor with:

SELECT * FROM "globnet-network-data";


Confirmed the incoming stream event was processed and persisted successfully.

Result:
The final pipeline consumes real-time streaming data, processes records serverlessly, and stores results in a scalable NoSQL database, enabling continuous monitoring and analysis of network performance.
