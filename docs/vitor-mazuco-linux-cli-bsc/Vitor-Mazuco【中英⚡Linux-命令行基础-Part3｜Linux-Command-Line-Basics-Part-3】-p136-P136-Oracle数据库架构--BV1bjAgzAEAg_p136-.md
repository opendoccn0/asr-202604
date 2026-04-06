# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p136-P136-Oracle数据库架构--BV1bjAgzAEAg_p136-

Hello， all students。This time we are going to talk briefly about its architecture。How does it work。

 basically an Oracle database， so here we have it。Basically。

 it is a management system developed more for commercial use by large companies。

It is Oracle's database， it consists of a database and at least one single instance， right。

 we call this instance what it can be a combination of memory and processes that make。



![](img/e9d15815d64fb4f675ccbc435bc35383_1.png)

Part of an installation that is running。She is running。

 it is a database which is a set of files that store that data。

So we have an image so we can show our architecture。

So this is our client process application SQL processes fall directly to the server processes。

And in this we have our programs， we have the Connect Packages Hollister， which we will see later。

 all this more calmly。We have our connectors。We also have here within our processes。

 a database instance which is memories and processes。

Within them and access to databases that our files are through the file system。

This is all the server。Hereafter is the client side Exactly。

 So it's important for us to know here in this part to understand the distinctions。

 what an instance is in。Which is basically a database？So first we start a database instance。

It basically doesn't access any type of file， so like this， when you create a database。

 starting an instance first， then we create。The database， within that instance。

 we will see how this works in the next classes。Then that instance can access only one database at a time when initializing that instance。

The next step is to mount our database and our instance， and it can only mount one database。

Of data at a time， after multiple database instances， access the same database。

The same is not different and except for clusters， which are larger environments。

Many instances from different servers can access a central database。

We will also see later until we create a name for this to allow or enable high availability。

And its scalability。So you can scale， increase or decrease the number of databases。And lastly。

 the database can exist without an instance， but that is useless because it is just a set of files so it won't have the entire instance that it will have。

 that's all， and there's no way for you to access it， so it's very useless here in this case。



![](img/e9d15815d64fb4f675ccbc435bc35383_3.png)

We basically have here a system of notes of R， our file system。

So basically we have here our structure that we have here， our files， which are files。

Of control control， since in English， it is here for you to know。We have our control file。

 we have our data files and our online log files。So every database has this type of file which consists of two or more files。

We'll see later。The control is basically where the control that contains our metadata is located。

And the data files contain the real data， right that we can view， for example。

Our sales orders our customer data， among other things。In addition。

 we have several other files such as backup files， important log files。

For monitoring for our management。We have our blockchain of password files， which is very important。

 because with it we can。Storm more carefully， among many other things。

So this is basically what makes up a proper file system for our database。



![](img/e9d15815d64fb4f675ccbc435bc35383_5.png)

We'll look at that later。Moving on， here we have our storage structure， of course。

So basically Oracle uses a logic for our disk space usage。

So we have some structures like data blocks or data blocks， which corresponds to the number of bytes。

No disk。We have our extent， which is a specific number of data blocks that are logically contiguous。

Used to store information， for example。We have the segment or segments。

 which is a set of extensions that are allocated so that we can。Store， store in a database。

For example， a table or index that we have already used in other databases is our table spaces。

Which is basically the same thing as the other database。

 it is divided into units that we call tableablespace， a table space。

We can translate that it is basically a logical container per segment。



![](img/e9d15815d64fb4f675ccbc435bc35383_7.png)

And finishing our architecture here。For instance， how does it work？Basically， as I said。

 it is not an instance， an interface between the client applications and the server。

So here we have our client applications in our server。So this one would be an instance。

It is an instance， it consists of three main parts that we will also see later， which is the system。

Global Are， which is this one。We have our Global Area program， which is RP PGA。

And the background processes we call ground2。Basically， to summarize here， an SG is an SGA。

It is a memory structure that is a shared memory that it allocates。He basically rents。

When an instance is initialized is then released。When you turn it off。

And it contains the control information data for our instance。So we also have our PGA here。

 which is a private memory area。It was already private and it allocates to each session when it starts up。

Then it releases when it is finished correctly。That's basically it， so。

 just one is our global program and the other is the global system。So we'll see later。

The difference between one and the other is that we have other mental processes here。

 background processes and in the bank， of data we already saw in the previous slide correctly。

So this is just an idea of how it works。We have other types of architectures。

 depending on the system you are going to use。But the basic， basic basic of it is how it works。

So guys， that's it。I hope you liked it， I'll leave you some reference links that talk more about this architecture。

 because there are。More details， more texts， there are a lot of texts Anyway。

 I'm not going to spend 1H30 here just reading things， but just so you can understand how it works。

 our Oracle database architecture。

![](img/e9d15815d64fb4f675ccbc435bc35383_9.png)

So that's it， I hope you enjoyed it if you have any questions。

 you can take a photo of our course there。

![](img/e9d15815d64fb4f675ccbc435bc35383_11.png)

Hugs to everyone。