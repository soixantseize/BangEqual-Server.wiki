Heroku Dyno Instuctions

Amazon EC2 Instructions

1. Create EC2 Instance and install .Net Core 1.1
http://blogs.catapultsystems.com/khayes/archive/2016/12/13/howto-build-an-asp-net-core-web-app-on-aws-running-linux-with-dynamodb-part-2/

2.Create RDS Instance and use Postgres 9.4
*Use default security settings when creating RDS instance so that you can connect with pgAdmin

3.Using pdAdmin create a .dump file from local database

4.Using pgAdmin restore remote database from local dump file
*Establish new pgAdmin connection to remote database 
http://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToPostgreSQLInstance.html