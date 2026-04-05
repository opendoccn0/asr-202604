# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p184-P184-创建Docker-Swarm--BV1QMAgzBE2F_p184-

Hello to all students。Another lesson here， this time we will start our configuration with our Docker swarm。

We can use it here， which is basically a native cluster tool for Docker。

So it was created there a few years ago by the community itself。

We can use a more sophisticated way to better manage and scale the。

Our containers and work with various software and also with a focus on high availability。

Here in our Docker， then it was created especially for this。It has several types of benefits。

 as you can see here。Some key ones are the cluster management built into our Docker engine。



![](img/b5df2c4f767ad24a997a6ab108467de0_1.png)

In other words， if you already have our Docker engine， which would be our CLI。

Our own Docker CLI will already do our integration。



![](img/b5df2c4f767ad24a997a6ab108467de0_3.png)

You don't need any extra software for this。So you don't need to install an extra thing to be able to work with it。

It is already preinstalled。We also have it centralized。

So you can deal with the differentiation between the functions of our node， for example， or our node。

Sorry at the moment of our implementation， you can also use a declarative service model so that you can allow。

 for example。You define the desired state of various types of services。

So that's a cool part Our scaling cannot be left out either。Our Docker allows， for example。

 for each type of service to declare the number of tasks that you want to run。We also have here。

 for example， working with host networks with several networks。Anyway。

 if you want to work with multiple types of networks or overlay networks。

You can also see discovery as well。And if you want to use， for example， our DNS name， for example。

 unique， that can。Load balance running containers， then you can do this。And obviously。

 a load balance， so the name itself says you can balance your network， so use it。

It allows you to specify how to distribute service containers across nodes themselves， say。So。

 from our container it is very safe， okay， he has the TLS cartography there。

 it contains the actual signed certificates。Anyway， and you can use all of this。

 in addition to it being the update， updatesates， continuous actions， updates。

 Cons at the time of our implementation， you can automatically apply those service updates。

Incrementally， so it's basically Docker swarm。It is a competitor， so to speak of Kubernetes。

 which we will also study further on。So it already comes integrated。

 but you have the option of using it in our Docker。It's very simple。

 we're going to show you here how we can initialize it。It does not require， as I said。

 additional programs are tools。

![](img/b5df2c4f767ad24a997a6ab108467de0_5.png)

So you don't need to install anything， if you already have Docker， use the Docker command。

 then it will do ours。We can now initialize Docker Swarm， All right。

So how can we do this you just need to run the separate Docker swarm command here is a blank in its space to boot our computer now。

After you did this kind of command and our computer is just a node， that is a part of the。

Ours are Docker swarm and its role。So we created a role here， let's say our manager， that is。

 the leader that he is the。Which makes our main configuration， for example？

We created a password here， for example， which is a certification from a root certification Author。

And we also created a key value store as well， which we'll show you as well。In the next classes。

 it would basically be used to store our entire swarm。So here we have our token， as you can see here。

 which is a random number here。One，1， one a sentence， let's say， a jumble of letters。

 capital letters， characters。Specials there in numbers， anyway。And we also have our IP。

 which would be the IP of our main machine， which is 0920000。20 is the port， standard which is 02377。

 so this is our leader's IP， so to speak。Our node is node Do not confuse it with JavaScript's node。

 which would be the node， so to speak。One gives how we work with age。

So we have several centralized or connected blockers。And one of them here。

 in this case will be our leader。Why are we a leader， Because we are initializing here。

 so what starts and what makes him the main manager， so to speak？Then we'll rotate， we'll work here。

 we have many other classes on this。So， basically the beginning is you create a node， so to speak。

 and our Docker as the leader。And our cluster， so to speak， if you want to visualize， for example。

 it lists all the nodes that are part of our sweat。

You can run the command node LS Tn normally and do not confuse T with node。

This node here with the JavaScript node。This node here is just one node， so to speak of our H node。

So it's normal for you to create several nodes and learn several nodes or several lockers here we can create。

Really a great network of。From Docker or containers here。Here we have our ID， which is this。

 all these numbers here， between capital letters and numbers。Tiny， anyway。

And this is our ID that we will study later。Just so you know， you can run the spec command。

This is very important， so you can see it here， copy the ID。

 then all this numbering here and we can obtain several types of information for you。

Who has already studied MongoDB or cluster with MongoDB， it is very similar。

 a little similar because it works with the adjacent type， with the configuration， key value， key。

 value， and here we have our version。That is being used， the date and time it was created or updated。

Here we have a brief description of the platform or system it is。

 what it is runningning or the number。Of CPUUs are the number of memory that is allocated here。

Our engine also has several types of engines here， such as log files， among other things。As networks。

We also have a network and our volume， which is also very important。

So remember our certificate there too， he also has it here， so this would be ours， our certificate。

That we have our certificate here。We also have our public key， our subject。

It even has a subject which is also the status。Whether it's active， whether it's ready or not。

 its IP address is yours， itss configuration， whether it。Is a leader or not so look here， look。

 so how are we starting out in this class in the next classes we will， obviously continue。

We created a leader here， a manager in our network， our Docker Swarm。Then he sees if it is active。

 facilitate。In other words， if it is operational， it is findable， so to speak on our network。

And what is the IP address and port it is running on？What port is he using？

So this here is just us being able to initialize our class。

 we still have many other commands that we can do， but it is somewhat similar to MongoDB。

In case you're curious， we have a MongoDB course， then you create a leader and attach our docker。

Our leader， so to speak。And we can see all of our members。Let's put it this way。No。

 it's not difficult， it's very simple， and we're going to show you step by step。

In the next classes is everything okay， so folks that's it， so if you liked it。

 I'll send you our link， it's very important for you to read it。



![](img/b5df2c4f767ad24a997a6ab108467de0_7.png)

So that you can visualize here， we have some specific commands and some important concepts。

It's not difficult， but if you can， take a look at the official documentation here。

It is here in a well explained and summarized way so you can understand how it works。



![](img/b5df2c4f767ad24a997a6ab108467de0_9.png)

Our Docker swarm that we are going to work with， so give it a read；

 This is important so that we can continue our course here， so that's it below for everyone。



![](img/b5df2c4f767ad24a997a6ab108467de0_11.png)