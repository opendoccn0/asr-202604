# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p142-P142-创建表空间--BV1bjAgzAEAg_p142-

Hello to all students。One more class， this time we are going to talk about steps。



![](img/6e49e458351f39cb5cfc24c0ab15cc80_1.png)

Here in our Oracle database， I will talk about our space theme， why is it useful then？



![](img/6e49e458351f39cb5cfc24c0ab15cc80_3.png)

Basically， our Oracle database。It divides a database into one or more logical units that it makes。

Your storage is this logical unit that we call here in terms of space。



![](img/6e49e458351f39cb5cfc24c0ab15cc80_5.png)

You may have seen this in other databases as well。Which is very common。

 so here our image shows in a little more detail how each tablespace works。Or term space。

 she has one or more data files that we have。There are usually several， obviously it's our data file。

It is stored so to speak physically in data objects， such as tables and indexes。For example。

Here in our database and with this， we can make it so that it saves our time。Logically。

 our term space and physically。It stores the data that is associated with it。

We will also see in the next class how we can associate one thing with another。And here。

 what would be the biggest advantage of us working with our time space and having control？

Better than the size of our storage。Make some kind of quota。

A specific type of space for each user in our database。So you have multiple users， for example。

 I think it's determining that each user has a quota of physical space。For example。

 which is very useful。There is also a data availability control， right， we will also see this in。

Leave it offline or online We'll see about that soon。

 what would it be and we can also get better performance from our database by allocating storage between。

Our devices and make partial backups and recoveries than making a backup， a recovery。



![](img/6e49e458351f39cb5cfc24c0ab15cc80_7.png)

Let's say。So basically here in our time， in our time， at Oracle， we have some already created。

How do you do the installation， some are already created with the system。

What is more for administrative objects that are from our system， such as tables and data dictionary？

You shouldn't store anything in them by default， it's always good to create others， leave them alone。

Let's put it this way， we have our users， which is for users for this purpose。

We'll see about that later。Then we have the TBBS handle one that contains the rollback handle data and the time it is for the temporary table。

Or to store hashes that must later be discarded。It's more or less the same logic as the TMP directory in Linux to store processing operations。

In short， these temporary things that are later discarded。

These are our space terms that are already created， but we will show you how to create them。

A new one， obviously， but here is the part where I talked about offline and online。

 and I will leave it to you。

![](img/6e49e458351f39cb5cfc24c0ab15cc80_9.png)

![](img/6e49e458351f39cb5cfc24c0ab15cc80_10.png)

What would our offline online be if we were offline？We can't access it。But if it's online。

 it will obviously be available for us to make connections and readings。And recordings anyway。

 and everything else， but by default， it is always online。So that it is available to our users。

 but you can leave it offline to make a backup or if you have some kind of hardware failure。

The Oracle system automatically leaves our time。Offline for security reasons and anyone trying to access it will not be able to an error will be thrown。

 in addition， we also have our red only， which are tables as the name suggests。



![](img/6e49e458351f39cb5cfc24c0ab15cc80_12.png)

![](img/6e49e458351f39cb5cfc24c0ab15cc80_13.png)

Read only， which basically prevents you from updating and configuring it。

It is very ideal for you to make， for example， a backuper to protect against changes or creations。

So it's pretty useful too。You can use this in the Al table Outer Space command。

It's not that we'll only see this later on。

![](img/6e49e458351f39cb5cfc24c0ab15cc80_15.png)

Exactly， so it's just so we can understand how it works with space tribes， a database。

 a table space is our cattle file。Here everything is separate， you can have as many as you want。

 there is your system and allow them to be created。So guys， that's it。

Let's continue in the next class， let's do it， let's move a little bit of our spacetime here in our database。

So that's it until the next class。

![](img/6e49e458351f39cb5cfc24c0ab15cc80_17.png)