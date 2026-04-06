# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p141-P141-SQL-Developer--BV1bjAgzAEAg_p141-

Hello to all students。Another lesson here， this time showing you how we can install the graphical interface。

So we can access our Oracle database and they make it available to the socalled SQL developer。



![](img/2b1453f0eb80fca7c0f4a38bb34ea5ef_1.png)

It is a system that already has all the access to the Oracle database platform and many。Other things。

 so it's basically complete， you can apply various types of solutions in it， SQL language。

 and also placeSQL also within it。So it is a very complete tool for us to use。And in addition。

 we also need to install JDK version 8 on our system here。

So these are the two systems that we are going to install。



![](img/2b1453f0eb80fca7c0f4a38bb34ea5ef_3.png)

So let's start here with our terminal。So we need to start here。

 let's enter the route user so we can apply some pseudo user permission settings。Of the powers。

So let's edit the file and give it a wh。And note that our file needs to apply the Oracle user permissions for us to be able to apply them。

The Su command。So put it here at the bottom of the file。Next， below the Oracle Rood user。

Until we can use and allow the use of the pseudo command。

Here in our system we can download the programs， the two programs then install successfully。

After this blog on Oracle Use。Then log out of the user and log in again if you have it in your Noome system。

 log in and log in again。Just give a log， log out and log in again。

Just right so we can apply the permissions。And it's important to remember to start your listening。

So in addition to your startup there in the system。So go to your system to SQL+ and start it up。

Remember this， give it a start and then go to your listening。Start it and see its status。

See if it was applied too。So here you can see your database open in your startup。

Then we will look at our listening， see if he was a start or not， if it doesn't work。

 run this command here SSN start。We can take a look at it and see the status。

We have to wait and see the CDB， giving an R gives a status here， look。See if our CDV is already red。

 that is， so we can create it， so we can。Log into our system where we created our database， right。

 that we logged in here and it takes a while。A little bit， but we can。Here， he's back now。

 so it has to appear like this， Look， CDB In 1 tries as red。

Our database also has to be ready so we can log in correctly。So once that's done。

 our instance is ready， what do we have to do， we have to check now let's create a new user for him in the database。

So give it a SQL plus here， let's go back to our system and see which ones we have。

We already created one in the installation class from our Oracle database。

 Run this select command here and we have this one which is DVD1， which is what？What we created？

And that's what we're going to use to make our connection。So before that we also have root。

That's what we're connected to here， looked。If you run the show command with the name。

 we are connected to the rootot database， which is the。Initial， so to speak。

 since we created a database in the installation class， let's configure it correctly。

So let's have an alter session。Let's change our container to our PDB1 and let's leave it open。

Let's leave it open because it is currently closed， so run the command here， Walter。

Database D be open。We can open it， so see if it will be like this。

 the author database through Open is already open。So how can we make our change correctly？

Now let's create a username and password for him。So with that。

 we need to create a username and password for this new database that。We will use it。

 so I'll call it user VDorR OK， so create Use VDorR any user you want is there。

I'll call him VDorR and the password， the password。

 a standard password that we will use in several classes， so this here is the user VDR Pass。

 which is the password we are going to create to be able to access R。SQLDevelop user created Perfect。

Shall we leave now， what are we going to have to do。

 we will have to download these two programs here， we have it on the official website。



![](img/2b1453f0eb80fca7c0f4a38bb34ea5ef_5.png)

Let me put the password here。So let's first show JDKATTA or version 11。If I'm not mistaken。

 it's one of these two versions that it supports and then we'll download SQL Develop。

So first let's install the JDK This is the first one we'll have to install。

 so Linux 64 is 64 B RPRPM。We are going to use our system here， so let's download these two programs。

Remembering that you have to be there with your bank login， log in to your Oracle site。Logged in。

 then he will ask you。So you can enter， so let's go here， let's download our JDK。Quiet。

 so this is ours， our type and our SQL developer， which is our system of being able to enter。

In our graphical interface。Here in it， a key OSQL developer。And let's go down。Linux RPM。

 do you see here？😡，I just came here。Except the terms here。And let's download them too。

So there are two these are two little programs that we can download， the download is now finished。

So let's go back here to our terminal and we'll download it now。



![](img/2b1453f0eb80fca7c0f4a38bb34ea5ef_7.png)

They find it there in the download。By default， okay。The two programs here are the JVK。

 which is what you downloaded。Which is JavaScriptSQLDevelop so we can install our graphical interface here。

So let's install these two systems here。But before that， what are we going to do。

 let's create a file called TNS Nas。This file is a file where we configure the configuration standards。

The name is our protocol used， the host port， any user of any service， the ID。

This will make it much easier when connecting to our database via SQL developer， because imagine。

You with multiple types of connections， with multiple databases spread across multiple places。

 so this can be a bit annoying， but it makes things much easier when it comes to connecting。

 you will see further ahead as you what would it be like then once that's done。

 let's go to the directory we need to enter， which is this directory here in the app。Orracle。

 Product 19 DB Network admin， directory that we created when installing our database。Orracle data。

So this is our directory that we will have to go to。

A PWD verifies that you are actually in our directory here， the network admin C。

So here we are going to create the name of our file and the DNS names。The prefix is our。

So this is the name you will have to create the name of our file and just insert it。Of this code。

 remembering that these codes are available for you to download， Okay guys， it's going to the file。

 there everything is available， everything ready for you。Just follow step by step。

 there are several steps， follow it step by step without skipping or changing anything。

 so PDB is okay。Description here we have our protocol address used which is the TCP host。

 our local host。If it is a remote machine， you can put an IP address， you can put another DNS。

 you can put the host of that machine anyway， so here you can manage multiple connections at the same time you can create multiple multiple TNS。

 so it's quite interesting， default port to port which is 521。

 the port it runs through is our website， which is important because it is the CDB。

 our website was created there during the Oracle database installation。If you don't remember。

 you can go there right away。That's all， just copy it there correctly。

 our file saves and exits our text editor。And now， what are we going to do。

 let's download our programs from Do。Let's install our JDK。So let's go to the Downloads directory。

This is where they meet， which is our JDK， and then we will install our SQL developer。

So the first thing we're going to do is install， obviously， RJDK。This command here。

 which is also everything is available for you， so we can do the。

Installation and enter the Oracle user password that you created at the beginning of our course to do。

The installation。It doesn't take long， you can install the JDK version。

 but you can use other versions as per。The need for SQL developer。If there is any type of update。

 it will be available for you to install。So to do the installation。

 you will then make a pack or pack of all the files。Exactly。So that's it。

Now let's install it in our SQL Develop。Let's run another pseudo command there。

 and these are our commands here。Developer。We can do our installation。He will check， he will prepare。

 it will check if Java is installed。Then we will install SQL Developer。

Then just open it via terminal。Our system， and you will see how much easier it will be。

With the installation， with the creation of that file of ours。Imagine with multiple connections。

So it's much easier for you to do this。Then SQLDevelop is ready to be installed。

We will run the command， its very simple SQL developer。This is our command。

 he will open our little window here， which is already ready。

So it will open here in our little window。If there is a problem with Java 8。

 you can test with Java 11 OK， so go install the 8。Install 11 correctly。

 if there is any kind of problem， then here it is。It shows you if you。

 in case you want to import some kind of preference。

 this is not only the case on the first installation， but there are no previous versions， so no。

 there is no configuration of any kind， this is our first experience with SQLDevelop， so no。

 for now we don't have any kind of。Of configuration yet。You're going to do it here。

 you're going to do it here。

![](img/2b1453f0eb80fca7c0f4a38bb34ea5ef_9.png)

Then it will open the SQL Develop window here and finish doing the installations here。And here it is。

 look there， our use of tracking， if you want， you can allow it or not。So guys。

 here we are with our new SQL developer and here we have several types of configurations。Okay。

 but as I already do。We have already created the TNS file， it already detects it automatically。

 so that is the big advantage。That's why we created our PDB file at the beginning of the class。

 a need one， you just have to click on it。In it here。

 it's much easier because if it weren't that way， you would have to do what you would have to。

Come here as a new connection to the database and do everything here。Enter the name。

 authentication type， username and password， host name， etc， of T。

 and this will make things a lot easier。So you come here， click here， use the username Victor。

 which is what we created AB。C password is our password。That alone is enough。

Then it will load the tables， views， in short everything。It might take a little while。

 what is the first connection like it might take a little while。

 and that's it Our connection is now open here。Look here on your left side at our tables， our views。

 indexes， functions， cues， triggers。Sequences and many others。Okay， so here it is。

 in case you want to use our graphical interface。To do yours， your commands， anyway。



![](img/2b1453f0eb80fca7c0f4a38bb34ea5ef_11.png)

But I'll use the terminal。

![](img/2b1453f0eb80fca7c0f4a38bb34ea5ef_13.png)

So in my classes， personally， I'm going to use the terminal a lot。

 maybe I'll use something here from Mars。

![](img/2b1453f0eb80fca7c0f4a38bb34ea5ef_15.png)

Graphical Inter from SQLDevelop， but the vast majority of my classes will be done via terminal command。



![](img/2b1453f0eb80fca7c0f4a38bb34ea5ef_17.png)

Which I think is a little better so we can learn properly。

So here you can run your commands to your SQL commands that we will do in our classes。So。

 for example， you come here， paste and SQL command and put the arrow here。

 and it will execute or that。Command。For example， the show to know which database is connected。

CB Ro Anyway， among many other things， we also have a rollback here in case you want to revert。

We have a commit here。We have our history here too。In case you want to see the command history。

History of commands that were executed， we have it here too， finally， several types of options。

You can clean it too， so it's quite interesting， so here you can copy and paste all the SQL commands that we are going to use。

And here the exact result will appear。So guys， that's it。

 so I think it's more of a tool for you to use。Many people use SQLDeveloper。

 so you can use SQLDeveloper on your Windows， for example。

With a remote connection in your Oracle database on Linux。So you can do this just using SQLDeveloper。

 which already makes the connections directly。So guys， that's it， it's more for us to show。

 it's here。

![](img/2b1453f0eb80fca7c0f4a38bb34ea5ef_19.png)

Let me cancel SQLDevelop here。If you want to enter through the terminal as well， you can。

Then just run the SQL+ command。The username it in the name of our database， which is PDB1。

It will ask for the password， AB， C password。And that's it。Connected。But here we are， via terminal。

 so this is another one that I particularly prefer to use here to be able to visualize。

You can visualize the commands better， you know， we can see better and this will help a lot。

All good So guys that's it and I'm also going to use the system a lot， which is the O。

 the connection tower system， our database。So guys， that's it， it's ready you guys liked it。

 remembering that all these commands are available for you to download， do it step by step。

Don't change， don't change， don't do anything different。So that nothing goes wrong。

 there is no problem whatsoever， so that's it， you enjoyed it and let's continue here in our next class。



![](img/2b1453f0eb80fca7c0f4a38bb34ea5ef_21.png)