# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p67-P67-创建主-主复制--BV1QMAgzBE2F_p67-

Hello， everybody。Well， in our class today we are going to do another type of configuration okay。

 it's not that difficult， it's pretty much the same thing as the last class。

 but we're going to have two masters servers and our MySQL。Thus configuring a large cluster。

 in other words， exactly， we will have two masters and both will be sharing all the movements of。

Database， tables， deletions， changes， insertions。All of this will be replicated automatically for both SQLs。

Okay， so if you can have two masters， three masters， four masters， and even adding up。The last class。

 you can create a slave to leave as one of the masters， so you can have two。3，4，5，6， in short。

 an infinity of database SQL at your disposal creating。This type of configuration， All right。

 so master and master2 were exactly the same settings。If you configure it in one。

 it will automatically be replicated in another， and if you configure it on master 1， for example。

 it will automatically replicate on master 2。This， folks is instantaneous both when creating。

 removing and changing data。It will be， then it is moved and changed in both databases。All right。

 guys， so this will give you more reliable information。

You can create a load dilution of servers with HDs， RAM， etc。So you can do everything。

This makes it even easier All right， so I have Master Ser1 here。



![](img/795785647b866256bdea6e9df8103fd8_1.png)

All right， this is my Master 2 server。Two servers here are ours。In our class。

 the first thing we have to do is go to SQL Conference and make the settings first。😊。

So you can come here on the Ser log bin tabab Wait， then Ser ID1。Okay， it will be server ID1。

We have the logs here too， if you want to see the binaries of the logs， that's fine。

It's interesting that you do this， it doesn't matter if it's one or the other。So come here。

 besides AdWs， OK， AdWs has to be 000 or the IP of。Your' master， too。

The same must be done on the other Master server。Let's do a SQL start and let's configure our other master。

 our master too。Let's configure the same things here too。

I suggest if you have created a slave server there。

 configuring another machine to create two masters。Servees ID2 login and binary size without mega。

The maximum number of logs there is 10 days。From expiration saved， obviously。

Check if the address is configured to be accessed remotely。Great， let's give my SQLA start。Okay。

 now guys， let's go back to EnSQL and one in Master 1。And let's create a replication user。

 so master a root user。Let's create here a C user Replication password， 1，2，3，456。

And let's give it the slave type replication permission。How are you， F privilege。

Shall we leave now Let's go back to Master 2 Okay， it's our master Ser。

2 Master 2 and test Aation via remote。To see if it is working。All done， it worked successfully。

The master already has access to the user。In master 1。Now let's go back to Master 1。

Let's see his master versions。Show master status We have to get the binary， the value of the binary。

 and the position to set it in our other MySQL。All right， then let's come here。Oops。

 there was a restart here， let's go into our master 2 and make the replication settings。Stop S yes。

 let's now configure something we did in the last class， position 76。1761 is the binary plus QL bin。

005。Is this the binary we are going to do here？Our replication。IP address 20 in this case， 1982180。

20 door OK， username and password2。Setting up a slave starts。

 and let's see if it was configured successfully here in the show Slave command。Status， all done。

 it's set up， right？Let's see here wait for Master， send event and A slavela， that's it。

E slaveves sequL1 Sim Great， so this is now configured correctly in our master 1 by  two。Now guys。

 what do we have to do， we're going to have to go back and do the same thing on Master 2 to 1 OK。



![](img/795785647b866256bdea6e9df8103fd8_3.png)

So we did master1 to two， so we have to go by two to1。



![](img/795785647b866256bdea6e9df8103fd8_5.png)

All right， so let's go back here to Master 2 and let's see what we're going to create。

The application user with the password。Let's give the application Lets give replication permissions on the slave to the user we created。

User application。Let's do a flush privilege and let's test it。

Let's to the Let's go to our master and let's test the connection to the IP address of Master 2。



![](img/795785647b866256bdea6e9df8103fd8_7.png)

![](img/795785647b866256bdea6e9df8103fd8_8.png)

He has this IP address here， 19268。0。21。Let's test the connection here， there you go。

 it's working perfectly， it is accessible remotely now what do we have to do， we have to get in here。

It is to configure the slave server， so let's go back， so let's go back to the Master 2 server， okay？

Master Ser， 2 let's set up。Let's see the master statuss binary 004 position 701 as well。

So let's go back to Master1。Let's give stop Sla and let's configure our beloved Change master to master change master host。

0。21 which is the address of Master2 port， right binary 0004。Then it changes。

 here our binary is position 701， so let's go。Physician 701 as the binary already changes。004 right。

 let's start Sla and then we'll put on a show。Slave status here is our configuration。All right， guys。

 it is already perfectly configured。 Look here， Wait for master and event。In other words， folks。

 we have two masters in our MySQL right now。All right， we have two masters working perfectly。

Look here， master。EO Master 021。The IP address here is now working smoothly。Now。

 what do we have to do here， the tests so everything will be done in a database。

 it will automatically be replicated to the other and vice versa， All right， so let's do it here。



![](img/795785647b866256bdea6e9df8103fd8_10.png)

![](img/795785647b866256bdea6e9df8103fd8_11.png)

Let's create a database here。Let's go to Master UCreate databasease Test。Let's insert a table here。

Let's put on a table show here real quick。Excellent tables under test。

Let's go back to Master 2 and run the same show tables command。Perfect， look here， the same table。

 same database。It's okay if I go back to Master 2 and it's a drop， for example。

 it's going back to Master 1 and putting on a tables show。Will no longer existstand So Gu， that's it。

 it was done successfully， remember that whatever is done in one database will be done in another。

Both in alteration， removal， creation， so we will have two masters and you can create a slave on top of a master。



![](img/795785647b866256bdea6e9df8103fd8_13.png)

Remember that you can do this without any problems。

 you can create a slave on top of a master or a slave for two masters as well。

You can also do this by creating multiple slaves for your database master servers。



![](img/795785647b866256bdea6e9df8103fd8_15.png)

![](img/795785647b866256bdea6e9df8103fd8_16.png)

So that's it， that's it， I hope you enjoyed it and let's move on to the next class。

