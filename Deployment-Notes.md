Heroku Dyno Instuctions

Amazon EC2 Instructions

* Create VPC
1. follow these tutorials from amazon, pay attention to VPC's and subnets http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_Tutorials.WebServerDB.CreateVPC.html
2. From RDS Manager, Needed to create new subnet group
3. From VPC Manager --> Elastic IPs, Needed to allocate new address

* EC2 Amazon Linux AMI
1. Create EC2 Instance, Amazon Linux AMI free tier and install .Net Core 1.1 and Git
http://blogs.catapultsystems.com/khayes/archive/2016/12/13/howto-build-an-asp-net-core-web-app-on-aws-running-linux-with-dynamodb-part-2/
* Make sure you already have security groups and subnets configured first

2. Create RDS Instance and use Postgres 9.4
* Make sure you already have security groups and subnets configured first
* Restore DB from? dump file
* SSH into RDS and run psql restore commands; 
https://medium.com/@michalisantoniou6/connect-to-an-aws-rds-using-an-ssh-tunnel-22f3bd597924
* Previously had messed with security group rules to allow external pgAdmin control
1. Establish new pgAdmin connection to remote database
2. Using pdAdmin create a .dump file from local database and restore it to remote db 
http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToPostgreSQLInstance.html

3. Connect EC2 and RDS
https://medium.com/@justinminh225/venture-into-amazon-web-service-deployment-with-ec2-and-rds-postgres-from-a-z-d3369f16e99d
* Set environments variables
https://stackoverflow.com/questions/28643573/how-to-set-an-environment-variable-in-amazon-ec2
* Look for user-variables in ec2 instance actions

5. Using Amazon Linux AMI command line, download remote git repository
* Checkout specific Amazon branch

6. Run application, webserver hosting on localhost:5000

7. Download NGINX to direct all traffic to webserver