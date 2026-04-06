# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p26-P26-使用Fail2Ban加固SSH--BV1QMAgzBE2F_p26-

Hello， all students。Well， our class today is also a very interesting class。

 so let's make it even stronger。Even more robust your SSH， your remote connection。

 so let's use the command and the tool Well guys that's it folks。

 it is also a protection mechanism that all Linux systems should have。Okay， guys。

 this is at least mandatory。So if you are a Linux system administrator。

 then you should also use this type of system。Okay， then guys。

 if you want to understand more about what Facebook is， guys。

 it is a system that it regularly monitors the logs of the most diverse services on your Linux system。

We even have an official website here for us to access， but it can monitor everyone。

The types of services are the most important ones like SSH， authentication， S port for asterisk。

 elasticastics。Apache engine。Jinx， post fix。Finally， FTP servers Well， that's all folks。

 it can provide much better and very efficient protection why。

 because it works together with the IP table's firewall rules， it can create a mechanism。

Fully automatic and secure at the same time on your Linux system。

Then he can immediately block sessions or communications from the alleged attacker。Obviously。

 according to the settings you made there with your Facebook。



![](img/b0a0f08714f6747aad8531b85ab83b94_1.png)

How are you guys， so for us to understand how it works， I have my machine here， my Uuntu and myself。



![](img/b0a0f08714f6747aad8531b85ab83b94_3.png)

I have it here in the Center West so I can work with the two different machines in our two systems。

In Ubutu， just run the command app to get install Facebook。What about fedora？Anyway。

 just run the command in an install to ban on your system。If we get this type of error here。

 no package is available。Remember to install the Apple repositories。

EPL releasease So this is quite important， Can you do the installation？

So let's do the installation here。Our sentto system。

He will do the update here and we will do the installation of Facebook so from here on both。

Commands Both systems work the same with the same codes， so not much will change。Okay。

 so let's see here in System Start so we can enable restart and Uuntu， Deian。



![](img/b0a0f08714f6747aad8531b85ab83b94_5.png)

Also System CTL restart。So let's first come here in A Uuntu so we can make the configurations here。



![](img/b0a0f08714f6747aad8531b85ab83b94_7.png)

Necessary Gu， in Ubuuntu we need to create our own rules so we can understand and implement the mechanism。

Work smoothly， all right， so we need to edit the ugly C file。There we have several types of files。

 we have the default file， which would be the conference。

 which even has some types of configurations like。For example here。

 he already has some SSH configurations， this HD for types of attempts。Dial of Servicer。

 look here at the HDHDHD that we are going to work on as well Here we have the motto of the service that we talked about。

Apache engine also has it。So you can see that Apache has several very interesting types of security mechanisms engines。

PHp。Anyway， folks， Facebook has several types of protection mechanisms for Sid， proxy FTP。Anyway。

 folks for various types of postfi。So， in order to edit， we need to edit another type of file。

 which would be the local one。😡，So this would be the file we need。So let's just change this file。

So let's see here， let's create a file from scratch， let's actually copy our slide。

 all the code we have here。Guys， here I copied it here， so let's do a test here。For example。

 here for every three failed SSH connection attempts， we will apply a ban。For 15 minutes。

 so time is here on the team。Here is the maximum attempt。Here's Max retry3 hey guys。

 so we can see how it works here。He will be persistently monitoring the logs。No， guys。

 in Debian Uuntu， it is in the log log and is already in the security log。Okay。

 so you just have to remove this line here from the data centers because it is not part of our system in it。

We'll be constantly monitoring。The logs， each failed attempt will be saved in the Facebook log。

We arrived in these trying conditions， it was over， he does the banishment right away。

 you can even do it。You can ignore your local Is on your local host。

So this would be more suitable for remote connection。

So external connections would be the most appropriate in this case here。

Then you can define the network you want here， not that they don't pass over it。

And we also have a data mechanism which is the denial of service attempt。

Then it would be interesting too， I'll even take my line here for monitoring Sos。So here it is。

 folks are settings， okay， so this is the standard。Then it will work directly with IP tables。

So that's the pattern he'll want to work towards。And that's it folks， this alone is necessary。

 save and know。Give your restart service a bad restart。And you can monitor it through the logs。

There in the log log。Then you can tail F。

![](img/b0a0f08714f6747aad8531b85ab83b94_9.png)

Log， let me get out of here。Now on a cleaner screen， look here， so here's the log。

 here are the band settings， okay？And our system is already configured correctly。

If you want to see IP tables， what does the IP tableables table look like？

Remembering that we studied IP tables well in the specific sessions of our course。

If you haven't seen IP tables， I suggest you access the classes to understand more about IP tables。

And our system of our Linux IipTables L。Space end so you can see what it's like here。

Here we have our Chas， our chains output forwarding input settings。2 BSSHF2 BSSHD。

 which would be our configuration。So if any type of blocking is done by Facebook。

 it will be shown within this table here。Do IP tables。

 so let's keep monitoring our IP tables here and let's do some tests on our control panel。This is it。

How can we do the test？Let's try to log in remotely。

Let me try to log in here remotely on our machine， but with errors。

You can see that with each failed attempt our connection to Auuntu and Facebook itself。

We'll monitor and send a warning。The attempt was wrong。Anything he already applies a ban。

Let's try to enter rootot here， a wrong password here。Have you monitored yet？

Let's go out one more time。Another error has already banned easily and quickly like this。

Already banned quickly here the band has already applied a band to the IP address。

So it is already blocked by the IP tables table， we go out here and see again the table is already blocked。

It's already blocked here。The IP was already gone， missed three wrong attempts。

Have you ever missed a connection chance on your system？From your Linux， so that's it。

 it's on the Santo server side。It would be the same thing， the same settings。

 the only thing that changes in this case would be if you configure the path of your log there。

This will soon change， so you come here， create the location here， and instead of putting it there。

Log。Let me copy this configuration better here。All done So， for example。

 that spring is a little different， but it's all here for you。All done。

 so it's no longer log out log。Log secure Let me also delete this one here and also delete this one here and this line that is deleted。

All right guys， so this is the correct configuration。Love security The rest remains the same。

 everything else is the same， save and know。Let's restart our Facebook and accents and we can see the IP tables。

We know that IP Tables is much more complete and complex， and has several types of fields。

And various types of areas and fields in the source。So you can see here that it's here， look。

Our teens here。哎。2 B SSH。We have them all here in our system。How are you guys。

 so if you want to do the tests， you can also monitor through Facebook。There you go。

 just to the connection tests and erroneous log attempts that will also be blocked by。Your senses。

 okay guys， so I'll leave this one for you to test。So guys， that's it， Our class is very interesting。

 practically mandatory for any type of Linux system。I use the handbrake to further protect。Oh。

 just the Linux server。This is in addition to all the previous configurations we have made so far。



![](img/b0a0f08714f6747aad8531b85ab83b94_11.png)

So guys， that's it， hugs to all。