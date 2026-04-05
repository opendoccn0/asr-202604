# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p44-P44-安装后设置--BV1QMAgzBE2F_p44-

Hello， all students。Well， our class today， after you have finished your installation。

 we will make some configurations。Initials in your MySQL。

When you finish installing what you have to do or at least see and know where the settings are。

Of your MySQL configuration， so in MySQL， this on Linux。They are here in my SQL。

So here is the directory where your MySQL main settings are located， the main file is。My SQL CNNF。

So you can stay here and do the settings。So they are when it installs。We have its default settings。

 such as the directory where all the databases will be saved。Of data in MySQL are log files。

So when there is any kind of error， for example， in logs， you will paint a log。

So the directory is this one obviously you can change everything fine， the socket is the ID。

 so there in the run。Okay， so you can change that too。E no sequL， all good。

You can also see other file types a CD and an LS。We have other types of configurations too。

 like back， SQL， configuration terms， and more global。Let's say。

Here then is another type of configuration， it has practically nothing， but you can make changes。

And there are several people，" okay， I'm not lying to you here。

There are several types of configurations that I left there for you。

 I'll leave the link on my GitHub。

![](img/703948f9dd9dc55c76831653a8a22474_1.png)

A very complex setup we have here on this type of setup。

Then we can change the port and socket directories。Here we have the MySQL clientient part。

 which is more of a SQL D database part。The maximum number of packets you can dump using the MySQL D command。

 Uma SQL SaQL。So that's where the main settings are。

You can see that we have many types of configurations like NODB， which is the database engine。

The maximum packet size allowed。You can also change the maximum connections as well。

You can also put people the maximum number of database connections is also possible as well。

And the fee。So the cache is also very interesting too。You know how to configure it correctly。

 as well as the buffer， or buffer size， the size of the。TableCash Lo。

 MySQL logs can then be changed in many places as well。Some of these settings work in mySQL 5。65。

7 in 8 as well。Some things have changed there。Not all， so you need to view it in the documentation。

So you can view it in the documentation there in my SQL。Of course。

 you need to view your version here。Whether or not those configuration commands are continuous。

So you need to know where the main settings are。For example。

 on Windows theyre in the MySQL SQL Ser programs。So here we have some MySQL dump or client configurations。

As I have already shown you。In short， we are many things。

 it would be practically impossible for me to talk about all of them。

 but we will definitely use some types of configurations， especially when it comes to clusters。

When we are going to work with a cluster with more than one server or several servers。

 we will have to change。Some configurations when working with cluster。All right。

 so this is for you to know that the many settings， all of them， are commented out。Here step by step。

 I hope you like it。

![](img/703948f9dd9dc55c76831653a8a22474_3.png)

But I'll leave it to you。And if you need to， just come here and make the change in the right place。

Just make the change in the right place and after making a change， do a system and restart。

System CTL restart my SQL。Okay， I always do this kind of command。

When you're going to make any kind of change there， that's fine。So guys， this is the most basic part。

If you want， for example， to make other types of configurations after installation。

 which is to change the root password for example， so you have created a root password。

 if you want to change the root password， you can use the MySQL admin MySQL admin command。

It is a MySQL command that can be used to do administrative things， change the password。

Reload tables in database table permissions。The Fush2 logs also change files， also default file。

Anyway， passwords also debug mode。So all of this can be changed through my SQL admin。Okay。

 it's one of the best known and you can change the password， for example， rootot user without Ro。

We want to change the route user password to 12，3，456。Are you coming here？The other。

To change your route password， let me see if it has already been changed here。

 it has already been changed。If you want to change your password， for example。

 change it successfully。It already gives you a warning that if you are going to use the same Linux to change。

 it may be unsafe。Because it may be intercepted。Anyway， but in this case， no。

 it's not because we're using an SSL connection。Okay， but if you have。

 be careful with rude user password changes。Anyway， this is a very simple。

 very practical way for you to make the change。Okay， you can even test one， two，3，4，5，6 here。

All right， we enter our shell。One of the things that's also interesting too。

 before you start creating tables， creating databases in short， making all the modifications in。

 view all users ever created in your MySQL。Then you can use the command；

 you don't necessarily need to go inside my SQL。You can run the command from the outside。

 and in double quotes the MySQL command。For example， MySQL minus the root user minus the password。

 I'm going to put less in the command of your key and double quote Select user hosts from MySQL 4。

Being able to view all my SQL users and all users ever created is your access host。So for example。

 the root user， we haven't created any user types at the moment。

 but it already has some default users。The MySQL Info Schema section SYS is the rootot user。

 that's OK because they are users， they are not common users， let's say。

 users for other types of configurations。The user himself。

 here the root user and we can create a user in our MySQL with less powers， obviously。

So let's enter our MySQL here。We can create a test user， for example。

 with a test password and permissions to log in。Then create user Test at LocalHost， for example。

So it can only log in if it is local host identified by test。Okay。

 so you can give the database access permissions。So the command grant grantant and the word grant and give。

Then you can give a database access permissions to all its tables。

To what extent dot asterisk means all your tables， finally， to the user test local host。

Then you can generateHere give permission so as you create a user by default and it doesn't have any kind of permission by default。

 then， you need to grant that permission here for him。Okay， you can go out， you can preview。

Here in command for you to see here。User test was created recreate localhost。

 so our user is successful here。We can also， Guise create another type of user， for example。

 with some type of domain， if you have to work with Active directory for。

 so you put here the domain of that user who will log in not only the domain， but a local network。

A local network， finally。So you can create a user if you want and give permissions。

 obviously later too。Databases you want。So database you can give Grant is already required。

That's enough。Then you can preview again。Then run this type of command here。

 or just run this command as root。It's the same， okay， I'll show you here。Run the same thing。

Whatever， it's just more practical because you don't need to enter the MySQL jail anyway。

 so it's a little more practical to run a command from the outside， so to speak。

 to get right into the。Settings， All right guys， so this is a practical part。

These are simple configurations， user creations， MySQL configurations， database configurations。

Customer data So this is all the basics of the basics；

 we will later try to configure these encryption and security settings with a password。Let's stay。

 let's have a security only session， so let's focus on the main good security practices with MySQL。

 with databases， etc。But this is the ABC's， so to speak， so。

 but then let's go to the next class where we will continue talking about database creation。

Tables in a very basic way， so that's it， let's go to the next class。



![](img/703948f9dd9dc55c76831653a8a22474_5.png)