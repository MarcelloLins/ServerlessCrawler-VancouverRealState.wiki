# 3 Parts Setup
In order to make this setup work, you'll need to configure and create the resources for 3 different AWS services: DynamoDB, Lambda and RDS.

# Setting up RDS
Head to your RDS console within your AWS console click on Instances -> Launch DB Instance -> MySQL -> Community Edition -> Dev/Test (which makes it free as per the [RDS Free Tier](https://aws.amazon.com/rds/free/)).

From the instance configuration, you can pick the defaults (just make sure to get the latest MySQL version for more stability), using instance type t2.micro and with Multi-AZ Deployment as "No". Pick your database and instance names and credentials (and make sure to memorize this/write these down).

On the second screen you can leave everything as is (Have in mind that the default option for the Security Group is to "Create a new security Group". This newly create Security Group will only allow traffic from your current IP, but you can change this later). Once you're done, Launch your instance and wait for it to be provisioned.

After the instance is launched, you can download [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) (or any other  SQL GUI) and make sure you can connect to your database using the credentials you created and the endpoint that the RDS Console will show you.

# Setting up DynamoDB
Go to your DynamoDB page within your AWS console and head to "Create Table". Here you'll need to create two different tables (I have named mines: "rew_ca_urls" and "rew_ca_neighborhood_urls"). When dynamo asks for the "partition key" you'll want to type either "listing_url" (for the rew_ca_urls table) or "neighborhood_url" (for the rew_ca_neighborhood_urls table).

Have in mind that you can adjust the capacity (read/write) of your DynamoDB table at any time, which helps keep it's cost on under 1.5 dolars a month. I keep mine at 1 read unit and 1 write unit at all times. Before I execute each capture, I leave reads as 1 unit and pump writes to 12 units (bringing them back to 1+1 after the capture ends).

Finally, you'll have to define a TTL (time to live) mechanism for each DynamoDB table (so that your tables can clean themselves up for free, during each execution). To do that, click on one table at a time, go to "items" and click on "Actions" -> "Manage TTL". Whenever it asks for a field name, simply type "ttl" (without the quotes, all in lower case). The records that this code inserts into dynamo, will contain a field named "ttl" with a properly filled value set for each record (so that It can expire properly).

# Lambda Setup
The setup for the Lambda Functions is the bigger of the 3, but it's far from being hard. Luckily, AWS Lambda allows you to upload a .zip package for each lambda function (which is why I have provided [this folder](https://github.com/MarcelloLins/ServerlessCrawler-VancouverRealState/tree/master/Lambda_Setup%20-%20ZIP%20Packages%20for%20each%20function) containing the .zips you'll want to upload to each Lambda Function)


