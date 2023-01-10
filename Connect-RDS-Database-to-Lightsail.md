1. Create an RDS database, recommended to initially use the free tier using the [t4g](https://aws.amazon.com/about-aws/whats-new/2021/09/amazon-rds-t4g-mysql-mariadb-postgresql/) instances (that usually [perform](https://www.learnaws.org/2020/12/19/t3-t3a-t4g/) better) that should be more than enough for most use cases, and the t4g.micro free tier instance provides the same resources that the initial instance of lightsail (2 vCPU, 1GB of memory). You can leave most defaults, in particular:
   - No public access (for increased security)
   - Use default VPC and security group (allow only connection from within the same region)
   - Password authentication (store the user and password this securely somewhere)
   - Create an initial database
2. Once created, make a note of the endpoint and then go to edit the VPC security options
   ![Screenshot 2023-01-10 at 9 37 32](https://user-images.githubusercontent.com/15214/211595193-2fa8a201-5a7a-4334-b8ab-2f0d66cbc9a8.png)
3. Click `Edit the inbound rules`
   ![Screenshot 2023-01-10 at 9 40 23](https://user-images.githubusercontent.com/15214/211595739-8d267d83-ff9d-41f6-ba7c-804eea4f3598.png)
4. Add a new rule for type `PostgreSQL` (TCP port 5432) and as source add `127.26.0.0/16` which is the default submask of all the Lightsail instances (took that from [this blog](https://aws.amazon.com/blogs/compute/amazon-lightsail-database-tips-and-tricks/))
   ![Screenshot 2023-01-10 at 9 44 07](https://user-images.githubusercontent.com/15214/211596864-4c960798-b16f-4c37-9fda-cd59e90f1ac6.png)
5. That's it, try connecting through SSH to your lightsail instance and connecting to your new RDS:
   ```sh
   psql -d postgresql://<username>:<password>@<rds-instance-url>/<db-name>
   ```