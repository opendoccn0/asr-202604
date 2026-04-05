# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p66-P66-创建MySQL复制--BV1QMAgzBE2F_p66-

Hello students， how are you all？Well， in our class today。

 we are going to tell you how you can create a simple replication with。A master and a slave， that is。

 we have two Linux machines here running two My SQLs each。So I have a different IP。

 which is this one。I have the slave machine that would be my slave database。



![](img/ff7e83a3665a25e4335260fa3e476ab9_1.png)

I have another IP OK， it's the same type of Linux that I'm using here in our course and we're going to make a replica。



![](img/ff7e83a3665a25e4335260fa3e476ab9_3.png)

![](img/ff7e83a3665a25e4335260fa3e476ab9_4.png)

Simple， right people， what are we going to do， everything you have on the master machine， everything。

 all the databases， tables， content and also。All removals will also be replicated directly to the slave machine。

Okay， so one will be an exact copy of the other in real time。Okay。

 so this is a very common type of H configuration。A cluster method is also practically mandatory in all databases to make a copy。

Of security quote"Because if you delete that content from the master in the slavela replication。

 it will also be deleted in a way。Auttomatic OK， then guys。

 both machines must be in full communication， so if it is a local network。

With no type of IP tables on Linux any type of firewall， if they are remote machines， if they are。

Other internet networks， then you need to configure your public IP with NaT anyway， then you。

Need to do all directions correctly。All right， so that's it。What are we going to do。

 shall we make the settings on the master， let's configure it in the SQL file。And CNN。

Let's change this part here and add some settings。

![](img/ff7e83a3665a25e4335260fa3e476ab9_6.png)

So the master would be our main machine。Okay， this will be our server ID1。Serve ID1。

 some log files so we can see all the binary log files in the logs。



![](img/ff7e83a3665a25e4335260fa3e476ab9_8.png)

In 10 days the maximum of them is 100 megalog slave。



![](img/ff7e83a3665a25e4335260fa3e476ab9_10.png)

Update 1 and auto increment 1 to2 to1。Inclusive O offsetet。Here and bind。

That is remote connections I will accept as 0000， but you can put the IP。Of the slave only， right。

 if you want more security here， then it's in master and you have to do my settings here。



![](img/ff7e83a3665a25e4335260fa3e476ab9_12.png)

In your slave， OK， so same settings， pretty much same fields and variables。



![](img/ff7e83a3665a25e4335260fa3e476ab9_14.png)

So slave， let's edit here， but it will only change a Ser ID too， right？



![](img/ff7e83a3665a25e4335260fa3e476ab9_16.png)

So the server ID will be two， you will be the slave， so when you put the number to it automatically。

Indicates that the server will be a slave。All right。

 so the settings are auto increment 2 offset dummy2， bind address 000。Or your master's IP。

 only if it is a public IP， only his IP。If it is a local IP。

 you can put the local IP on your machine， then you will have to restart it without any problems。



![](img/ff7e83a3665a25e4335260fa3e476ab9_18.png)

Everything is fine on both machines， so give a SQL server restart on both the master when we wash it well to。

You make the settings effective。Now let's create a replication user。

Let's go back to Master and enter the MySQL line。

![](img/ff7e83a3665a25e4335260fa3e476ab9_20.png)

And let's create a replication user。Create Use application can be any type of name you want in its access settings。

It can be percentage。Here is a password， obviously a silly password， a strong password preferably。

 OK， let's give a replication， which is a command for S type replication， the replication user。



![](img/ff7e83a3665a25e4335260fa3e476ab9_22.png)

It's okay， don't get confused， the replication command with the username。They are separate things。

Gives a flush privilege privileges to give them a flush。All right。The flush was made。

Now let's go to the slave machine。Let's leave our master slave here。

 and let's try to make the remote connection of this user with the same type。



![](img/ff7e83a3665a25e4335260fa3e476ab9_24.png)

Password。So minus1 user application minus P password， which we will put 1，2，3，4，5。

6 and minus H the host hosts and port 123456。You have successfully logged in， perfectfect。

 so you need to see if the slave is accessible under that type of user on the master machine All right。

 so let's go back to the master machine。

![](img/ff7e83a3665a25e4335260fa3e476ab9_26.png)

Let's go back to the Master and run the show Master Status Command。



![](img/ff7e83a3665a25e4335260fa3e476ab9_28.png)

In other words， we have to get some types of configuration codes， including the binary number。

The binary configuration file。Okay， so it's my SQL， dashed bin and any number there。No， it can't be。

Exactly like mine， so it's your unique number， and the position is also different from mine here。

So you definitely need to see what type of position numbering is there in your MySQL。

So you need to save these numbers here okay， save these numbers here for later use。

 because we are going to use them。Further ahead。Now what are we going to do， let's go back to Sla。

Let's go inside our slave's key。What are we going to do， let's stop S if it's running， okay。

 and let's do the change master to master command。So let's create our connection from the slave to the master and leave the slave in standby mode。

Now with the automatic replication of all data on the master machine， then we have here the host。

 the address。IP everything comes from the machine， the door2 330 and here we have the username。

 master user。So here we have applicationp， which is the username， his password。

Is the Master log file？So it's more binary QL 006， that is， it's exactly the same number。

 here is the position， okay？8ight73-873。So you need to change these values here， okay。

 if you need to， press enter and now press start S。Give a start slave。



![](img/ff7e83a3665a25e4335260fa3e476ab9_30.png)

Now put on a show， slave status。Let's see if the communication is okay。



![](img/ff7e83a3665a25e4335260fa3e476ab9_32.png)

So if you need to fix some types of variables， for example， it's showing up here。

 waiting for master and event。

![](img/ff7e83a3665a25e4335260fa3e476ab9_34.png)

![](img/ff7e83a3665a25e4335260fa3e476ab9_35.png)

It is yes， no slave slave。SQL running， so these are the things you need to see。



![](img/ff7e83a3665a25e4335260fa3e476ab9_37.png)

And if there is any kind of error， you need to see what kind of error is appearing here。



![](img/ff7e83a3665a25e4335260fa3e476ab9_39.png)

![](img/ff7e83a3665a25e4335260fa3e476ab9_40.png)

So guys， that's it， Are you ready yet， is it already configured correctly， your' slave。



![](img/ff7e83a3665a25e4335260fa3e476ab9_42.png)

Now we can test whether it is actually working or not。

Very simple Let's go back to the master machine here and let's create a database and a table on it and let's just。

Come back here on the slavela machine。Slave machine and see only if the same content is possible to view on it here。

So let's come back here。On the master machine， we will run a createate database test and we will insert a table。

Let's go back here to our slave machine and let's give us show tables the same name test。Look here。

 all done。Go back to the master and run the same command there in the tables show， just right。

Then perfectfect your database replica is already up and running， so you can put 1， 2， 3， 4，5 anyway。

 as many slave databases as you want。All right， guys， so this is very simple， very easy， very calm。

You just need to follow the tables and the correct configurations that we went through in our class。

 No difficulty。

![](img/ff7e83a3665a25e4335260fa3e476ab9_44.png)

Doubts， questions only in the course forum， hugs tall。

