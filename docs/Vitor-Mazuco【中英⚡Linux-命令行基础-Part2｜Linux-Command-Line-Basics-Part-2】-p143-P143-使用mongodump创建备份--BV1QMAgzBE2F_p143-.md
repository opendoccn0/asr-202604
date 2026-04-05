# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p143-P143-使用mongodump创建备份--BV1QMAgzBE2F_p143-

Hello everybody， Well， our class today is going to be about how you can create backups。

This is a simple backup， we will use the tool basically the dump。

Which is a tool practically similar to my SQL D dump？Basically a backup of all the databases。

 collections and documents that MongoDB has。So the easiest thing for us to manage here is to create a backup directory so we can put it。

All backups on our Linux here in a safe way。Then MKDIR backups Let's try inside this directory backups here remembering that it is in the root directory of your Linux。

 so you can put it in any type of directory of your choice， OK。

 it's not mandatory to put it in the root directory， but in this case I found it safer and it's much。

 it's easy to back up all your databases， collections， etc， just run it。



![](img/a8dbc6a07138715c52f8a598e2a8ede8_1.png)

Then he makes a backup of his entire machine here。Remembering that if you have a password， that is。

 if you are asked for a username and password， enter your username。

And password without admin username and password， preferably all the backup will be done here successfully。

 then you can see all the backups here。It backs up all collections， all databases。

All databases that clearly exist。If you have admin password， it will do all。If he doesn't。

 he'll just do what he can。Your username and login and password that you entered。

So he's going to do the dumping， then he will do all the documents。

 we show how many documents were saved。So here we show all the documents that were saved in your MongoDB。

So all index is also saved too。All of this is done automatically by MongoDB。Very simple。

 very easy for you to do。We can go into the dump directory here so you can see here。

All databases here are properly stored here。You can even come back here to do an LS all dump so you can see all the banks here。



![](img/a8dbc6a07138715c52f8a598e2a8ede8_3.png)

![](img/a8dbc6a07138715c52f8a598e2a8ede8_4.png)

Of data and its read， execute and write permissions。So the user group and others。

 then you can see here。I have already confirmed the permissions as well。

 it is super important that you check them too， we have another command that is also more interesting。

 which is the LS command。HL test dump space for you to see， for example， the Test database。

So here are all the collections that were made here in poison type formats， which is binary。

Of Jason and Jason type files， including the size of each one。

Here it shows that in 87 bytes each byte is a megabyte。You can see the size of each of them here。

It's also quite interesting。We can do it here too。Let's remove the backup dumps here as well。

Here we will remove all of them。What are we going to do now let's create another type of backup。

 but in a compensated way， which I find more interesting here。

So we see here that it is compensated like GIP， so it takes a little longer。Okay， guys。

 it's normal that it takes a little longer because he's going to compensate。

 so he's going to save money， more space， right， than a pure dumping。So you can see here。

 it will take a little longer though， okay， it's super normal for it to take a while。

Here you can see the LSLH command that everything is more balanced。

All files here are no larger than 30 mebytes。Which is the biggest one here。

 before we had 300 megabyte files， so you can see here， it will definitely decrease a lot here。

Total of 57 mebytes The total size of all files， so this helps a lot to save space on your HD。

So it makes things a lot easier， I imagine a database there with several gigabytes。

And why not terabytes there from data then？It helps a lot to compress all your data in your MongoDB。

All right， guys， and we can also do an understanding to create build enabled files， for example。

If you want to create one just for one file type， you can also create one for just one file type。

So guys， the world also supports audio outputs as well。So if you want， for example， to create a name。

 for example， here is my Mongo archive。If you want to create a name， for example。

 which is my Mongo cheese， you can do that too。Then you can also compress your file too。Or even put。

Sending this backup to another machine via SSH would also be very interesting。

Here is the compressed Mongo DBG zipip command。Or a single file。SSH here。

The username and password are fine， so if you want to use it。

 it is necessary that that type of server is already registered with。

Your username and password so you can log in directly。

 and here we can see with the CA if it was actually done。

Is the file that was created really the file on the other， on the other server or not？Okay。

 so compressed files are always a good choice in these cases remembering here that it consumes a little more processing power。

 so it takes a little longer， consumes more processing， but saves space on your HD。

All right then guys， here are some tips from our class today， how can you make backups。

 there are more backup classes with more details in the next classes。

 but this is the basics that we learned in today's class。So guys。

 let's go to the next class of our good course。

![](img/a8dbc6a07138715c52f8a598e2a8ede8_6.png)