# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p137-P137-使用裁判节点--BV1QMAgzBE2F_p137-

Hello all students How are you all Well， another class here today Are we going to work or are we going to create it's not actually an arbiter server instance it's our Mongo DB。

Remembering that it is a thing， an instance， a server just to be able to not have any type of。

Problem when voting For example， we have here our primary server which basically has one vote and our servers。

Secondary ones that also have one vote each。So when we want to add a server to an instance in arbitrator。

 it will make the definition。And what can we do？Which is a server。

 what will become a secondary server is a primary server and obviously the primary will go down。Okay。

 so this one， this habit， it's very interesting。If you have a very large number of secondary servers there。

 then that's up to him。Our referee AD server will always make sure there are enough nodes in the election。

When a primary referee falls and this makes it easier， it avoids having conflicting photos。

 it avoids having conflicts at election time， so it becomes very fast。

Our configuration is our security make Mongo Db。So guys。

 remembering that our arbitrary server does not store any type of configuration。

There is no database of any kind。Not him， not him， and it is not part of。

 let's say the replica itself in a direct way， so it does not save any kind of database。

 settings or logs； It just makes our voting much faster and avoids the conflict itself。

All right guys， so how is it going to work here？

![](img/c81e4e74513915fdabd4d497c3ad7549_1.png)

Let's open it here。So assuming you already have a replica server in your Mongo D be ready。

So I have a primary server here， which is our primary server we have here。



![](img/c81e4e74513915fdabd4d497c3ad7549_3.png)

Let me show you our setup here。We have our Mongo Zero here， which is our primary server。



![](img/c81e4e74513915fdabd4d497c3ad7549_5.png)

We have our Mongo， which is our secondary server， it's our ID2， which is also our server。

 secondary here is our configuration， so how can we do this let's add our instance。

 our referee server here。So here we have our secondary server and our primary server。

You don't necessarily need to have another machine， another physical or virtual machine。

 just another instance， so how are you going to define this for configuration purposes。

 all work on the same。On the same Mongo server， I'm going to create another instance with a different port。

In our Mongo DB， so let's come here in our Mongo 1 and let's create a directory here for the referee。

So let's look at MKDIR here。DB and let's launch another instance of it with this type of path。

With this type of directory here， they take a debate or debate that is ours。

Here we created the name of our replica and the port， Port 3000 as just so we can in 30，000。

Apologies just to be able to define our server here。Our instance of our Mongo DB Okay。

 let's go back here to our primary server。And let's add him as an arbitrator server。It's very simple。

 so how is it going to work then， ha ha， okay， that's our code。Okay， it's the same thing Mongo1。

 which is the name of our host name， it's our 3000 instance。Okay， here it is okay。

See if it was triggered successfully you can view the instance if it has been added as an arbitrator。

Look here， node， here the node as a transfer arbitrator。Do you see here。

So he set it up as if he were a referee， and now he just has to give it a status so you can view it。

So look here what's interesting that was left there。See how a primary baby， Mongo DB2。

Here it is secondary。Mongodb is3。That you are also a secondary server。

 and the4 Mongo Db Mongo DB1 still with a 3000 instance。

His state is seven and as an arbitrator here in our setup。

So remembering that it doesn't store any kind of database。It is not part of our replication per se。

 but it just makes the election much faster and not。There are some kind of conflicts。

 is everything okay when you configure it or when a primary server goes down， for example。

 All right guys， that's it， it is interesting to configure a primary server if there are many instances。

In our Mongo DB， and this avoids any type of conflict between them。



![](img/c81e4e74513915fdabd4d497c3ad7549_7.png)

Well folks， that's it， hugs to all。

![](img/c81e4e74513915fdabd4d497c3ad7549_9.png)