# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p58-P58-创建备份--BV1QMAgzBE2F_p58-

Hello students， how are you？Well， in our class today。

 we are going to talk about backups and restoring backups， but guys。

 when we go to work with backups in。In MySQL， not only the most， but any type of database， guys。

 it takes a lot more than a simple MySQL dump command， for example， it takes。

You create a backup policy。You need to know what your system needs are。

The MySQL storage engine architecture already affects the Linux operating system more。

If you're working with Linux， you're going to have a cluster， a cluster， you're going to have tuning。

 tuning。So all of this， people can change a lot。How does a MySQL backup work？

But basically the backup is the MySQL D； he copies and doesn't stop， D。It will just copy a table。

 a database from your MySQL Sky to a SQL file。You can encrypt files。You can create a password for it。

Obviously， you can encrypt all this and it will take longer。

All these extra password changes and database encryption， all this takes more time。

Takes more resource， so all this must be calculated correctly by you and by you， who is the database？

Know the time， know if you are going to back only， for example， cluster database data。

If you have a cluster with only slaves so that the master does not stop， for example。

 or so that it does not consume more RA CPUU resources， ultimately。

 all of this must be properly calculated so that you can make or create a database。



![](img/cc1b25b11c0ca4511057f18bedeb6d62_1.png)

Or a more secure backup routine。So let's see here we have a test tables database。

So here we have databases to show the databases。So we have here some standard databases like MySQL。

 for example。And the test was what we worked on here。Throughout our course， what will we want to do？

Let's make a backup here。I'm going to remove this file here，D let's make a backup here test SQL D。😡。

The database name is always the name of the user who has permission for that database。

Then you will need to execute。You can create users just for backups， for example。All right。

 except SQL dumb。You create a password here。Here is the SQL D。

 so this dump here has a file that contains all the information from the test database。Okay。

 so you can give unless here。The word dumped the entire table and the entire test database was saved。

So it's all here with the information。You can back up all of them。



![](img/cc1b25b11c0ca4511057f18bedeb6d62_3.png)

So you can use my SQL Dump database and we have many other optionals。

We have this entire table here of all the options。O databases aWwords。

If you want to save me specifying a specific MySQL network interface， you can change the host。

If you want to connect via remote password。You can， as I said before， encryptrypt。Okay。

 you can encrypt your database to make it more secure。

So you can do all this when you do the MySQL dump。We have several options， save it as XML。

 so it's really interesting to read the documentation and see what the optional features are。



![](img/cc1b25b11c0ca4511057f18bedeb6d62_5.png)

Here are very interesting when working with my SQL。For example。

 let's save all the databases to the database and let's save it in a different directory。

On our Linux， So imagine you have a HD cluster， for example。

Then you can save it in a location other than the traditional directory。So they're at the MP。

A directory is temporary， it's just to show you the SQL dump here。

 so you can save them anywhere on your Linux。So you can make a backup of a specific table。

 for example， SQL D minus the log。You will lock the test database tables。Only the tables table。Quite。

 we have a table that we worked on throughout our SQL test course。

Then you will save just one test table in the middle of the database。Test is it okay。

 so if you want to specify just one table。You can also choose one of the optional features contained here。

And the coolest thing， the most interesting thing is that you， for example。

 create a script on your Linux， so you can create backup routines， for example。So it's very simple；

 for example， you can create a specific directory for backup and create a small file here。Back up。

I'll even leave it for you， we have several scripts on the internet， but I found this one well。

Interesting， which is a file that makes a dump。On the specific user and all the tables that have been selected here。

All databases。So we have two types of databases here， the test is MySQL。

 which is already the default， username and password。So you come here。Saves a backup， for example。

Then you can come here to data backup。Give a LS。Here we have the date。

You can set the date and time of the backup。Here， so guys， that's it。Done successfully。

So all files in these two databases were saved successfully。All right guys。

 so this is just an example of mySQL dump backups， we have other types of commands in my SQL import。

We have other types of SQL dump programs。So guys， that's it， very interesting that you liked it。

And let's move on to the next class of our MySQL course。



![](img/cc1b25b11c0ca4511057f18bedeb6d62_7.png)