# Data-Migration-using-AWS-Database-Migration-Service-DMS
This project documents the step-by-step process of migrating a database from an Amazon RDS for MySQL instance to an Amazon Aurora (MySQL-compatible) instance using AWS Database Migration Service (DMS).
Project Overview
The objective was to perform a full-load data migration, demonstrating the capabilities of DMS for moving data between different AWS database services. The project covers the setup of both source and target databases, the creation of the replication instance and endpoints, and the configuration and monitoring of the migration task.

Step-by-Step Instructions
Step 1: Set Up Source & Target Databases
Launch an Amazon RDS MySQL instance to serve as the source database.

Launch an Amazon Aurora (MySQL-compatible) instance to serve as the target database.

Load sample data (e.g., the Sakila DB) into the source RDS instance using mysql commands.

Step 2: Create a DMS Replication Instance
Navigate to the AWS DMS Console.

Go to Replication Instances and click Create replication instance.

Configure the instance with a name, instance class (e.g., dms.t3.medium), and storage.

Ensure the replication instance is in the same VPC as your RDS instances.

Step 3: Create Source & Target Endpoints
In the DMS Console, go to Endpoints and click Create endpoint.

Create a Source endpoint by providing the details for your RDS MySQL instance (endpoint, port, username, password).

Create a Target endpoint by providing the details for your Aurora instance.

Test the connection for both endpoints to ensure they are configured correctly.

Step 4: Create a Migration Task
Go to Database migration tasks and click Create task.

Provide a name for the task and select the replication instance and endpoints you created.

Choose the Migration type: Full load to migrate all existing data. You can also enable Full load plus CDC for ongoing replication.

Configure Table Mapping to specify which tables to migrate.

Step 5: Monitor the Migration
After creating the task, monitor its status in the DMS Console. The status will transition from Starting to Running and finally to Load complete.

Check CloudWatch Logs for any errors or warnings.

Verify the data in the target Aurora database using a query tool to confirm a successful migration.

Step 6: Clean Up (Optional)
Once the project is complete, you can clean up resources to avoid incurring costs.

Stop and delete the migration task.

Delete the replication instance and endpoints.

Terminate the RDS and Aurora instances.
