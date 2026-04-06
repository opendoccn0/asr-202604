# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p73-P73-日志文件管理--BV1QMAgzBE2F_p73-

Hello to all students Well guys， in our class today we are going to basically look at the log configurations in our MySQL。

We know that all database administrators are not only good for databases， but for any。

 type of system， logs or viewing the logs is always very important because it can help all。

DBAs know if there is any type of error， if there is any type of configuration there to be able to find a location。

Or even for simple monitoring of your database。So we know that logs are very important。

 so it also serves for you to view。Replication and failureil recovery。In addition to MySQL itself。

 we can produce several types of logs， so MySQL is very complete， it's in the log editing。



![](img/57354552ff2ae1bdbdecc2be9651c990_1.png)

We have several types of sessions here on the official logs page here。

 but let's get out of our kitchen here。Let's go there in your Linux configuration file。

 there in your MySQL configuration file。So your operating system。

 if you are going to open here on the official page。😡，We have a log section here。If I go down here。

 here is the login session and application。So we have some log files that are not enabled by default。

So it's important that you view them and enable them。So we have some interesting parameters here。

 such as the general log file。This tab General log file， it contains records of client connections。

 SQL statements received from clients and various。Other types of miscellaneous events。

 so it is very useful to monitor server activity， such as who is connecting。

Where and what is he doing then？This is a tab on the blog， so you can come here and comment。

This file type here to enable Look how cool these two files are。

 here is the directory of your log file。So whenever you want to view or monitor the log file。

 this file。Here everything is fine， we have the log， well it's one of the most common；

 the name itself says it all， it contains a log of all your MySQL errors。No， not just that。

 but all logs of start shut down， as well as problems or conditions。

Exceptional events that may occur in your MySQL。So this is the ideal place for you to look to see if the server is starting or not。

So if there is any kind of error in your MySQL startup。It will generate a log。

 this file contains all the error files， that is， all your MySQL trunks will be recorded。

Here in the log file。Here we have other log configurations。

 such as the query log slot in the Lo Car Lo。Guys， the slot。

We can say that it is a log that helps you identify variables that may need to be redone。

For better performance， In other words， the server maintains a log carry and long carry time system variable that defines the queries。

Slow， let's say， slow queries that are 1 halves by definition。

And if the query takes more than several seconds of real time。

 it will be considered slow and will be。Recorded in these logs。So we have the S logs。

 which are the slows。Which can also be used to log queries for which no index type was used。

So here is the log query not using indexdex。So this is a parameter， let's say， less used。

So you can change it here。Obviously， the configuration file。From 1 to 10， for example。

 in case you only want one。So this here is a query log query。

 it's aS query for S queries on your database。It is also interesting to view this log file when you need to do any type of performance。

So guys that's it， here is the MySQL log section， the basics and main thing is always this。

Let's save and let's exit。Let's restart the MySQL system。But Kelly services and let's see the logs。

So you restarted the log， let's give a， let's view the tail file。

There in the log in the general file， it will generate all the configuration files。If I， for example。

 start here in the kitchen and go out。Let's see if he recorded any kind of configuration。

Look here at the exact date and time of your MySQL connection configuration。Was it on local hosts。

 Did you use the query， here you used a simple query。

One command here from MySQL and came out on Twitter。Automatically。

 so it records all the commands that were executed， connections where they came from。

If it is a connection， if it is a command in SQL。Okay， what time did he leave？

So everything is well recorded here in the MySQL file。Log OK。

 so this type of setup is pretty interesting。We also have the S log file too。

 if there is any kind of configuration， it is not always。

Which will generate a slow file for you only when you really need it。Okay， and we have the log file。

 so we have the file whenever there is some kind of error。

Any kind of error in your MySQL will be logged here。So you can see here， I have some various errors。

In this case， these are replication errors on the master and slavelave server。

 so we have several types of errors here。So it is important that you always view the errors that your MySQL contains。

How are you guys， so this is a really interesting part。We can too。

 in addition to configuring this in our MySQL conference file。😊，If we enter our MySQL key。

 we can configure or enable the options in the MySQL itself。MySQL shell。

 such as Se Global General Lo on。For example， not only the general log。

 but the log and the S query log can also be turned on or off。Slow off， slow on Okay。

 so we can also configure it here using the little key。If you don't want to record， for example。

 a type of log of a type of command here。You come here and turn off or on the configuration files。

And guys， to finish here， when are you going to configure your log file settings？

Never forget the log rotate。So that the log files don't get so huge。

 so you come here to the rotate blog on SQL Server to see how many days the file will stay。

Saaved on your computer okay， so seven days is basically what it will be stored for。

But you can change the configuration type。Otherwise it will get really， really huge。

 so imagine a MySQL there with a few hundred， if not thousands of connections at the same time。

So here it's going to be huge， so it's always a good idea to clean up your database。

And to finish here， let's return our database key to view all the files。

Of logs and all configurations， whether or not configured in your database。

So show variables like the percentage log percentage so you can see all the settings here。

From your general log database， whether it is turned off or whether you are turned on or off。

Whether you are connected or not， how many days will the logs be expired or not？This in the bin file。

We have the NODB logs file from our NODB engine。Log the binary error log。

Where is the log verbosity located？Also error 23 is the standard；

 this can be decreased or increased depending on your needs。

And we have all the other logs here from configuring your own database。So that's it。Very simple；

 however， I never failed to consult the logs for your safety as well。



![](img/57354552ff2ae1bdbdecc2be9651c990_3.png)

Well guys， that's it， hugs to all。

![](img/57354552ff2ae1bdbdecc2be9651c990_5.png)