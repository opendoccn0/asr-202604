# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p191-P191-设置Kubernetes集群---第二部分--BV1QMAgzBE2F_p191-

Hello to all students Well， continuing here in the last class。

 we paused here at the part about building our game。Remembering to save our token here。

 it is saved here because we will use it to be able to index。



![](img/fd1d5b8881bb3965e807e9c133e08a7c_1.png)

![](img/fd1d5b8881bb3965e807e9c133e08a7c_2.png)

A nodes， so it is important that you keep them saved。But continuing here。

 we will now do the installation， the creation of a directory。Where we will save our cluster here。

 a hidden file。So let's follow exactly what is described in this file。

Here we will create a hidden file， a hidden directory， our rootot Use Home folder。No problem。

 the average user doesn't either， let's save give a CP menu there in the admin conference there in our hiddendden Conference directory and the viewing permissions。

Execution， finally， all this for our user。I'm only working with the root user。

Now we can configure Kubernetes itself。It consists of several pods that can be。

Returns will be executed by them。These will be our settings that we will configure。

They are our machines。So let's visualize， let's start with it here visualizing。

We do not have any type of container。But you can see it here on Master。

Let's work on the master still， that ICTL hotspots。

 all names we have some of them running with our master。Obviously。

 it is already running and we have some pending issues， which is our core DNS。

This is our core DNS and where our network settings are configured。Well no， they are not working。

So basically we're going to have to do it， we will have to implement a network of pots that can keep our configurations connected。

And we have several problems with that， then we have to install another program and the most used one that I recommend using is called fllammel。

Which is a program that configures networks even internal to Kubernetes。There are several others。

 okay， it's not just this type， but this is the one I'll be using and it works very well。

The important thing is that it works。So let's do our installation here。There on GitHub itself。

 we already have the talents of our core。Those we saw in the first class also work with orchestration。

So they also have a network program called Flanner。We will use it here in our Kubernetes。

It is fully compatible。Okay， now let's check the status again。You can see here， look。Now， yes。

 it's already walking like running。It's already running before they were like pending。

 like pending Now all are pods。We call them they are running successfully。

You can see the before and after here。Very good Now。

 what we will have to do is join our slave nodes and slave one slave to ours。

Master has already configured our master， is it ready to receive connections？

So how will our configuration be done？Let's see here in our master。

 and it shows that we don't have any node， no slave configured， obviously。Not configured yet。

 but we have our master ready hear the status。So he's ready， he's the master， he shows you。

  I'm in control， I'm master。And it also shows you how long it has been connected。

Six minutes or so in your version。So here's the name。

 that would be the name of our machine right here。And now what are we going to do， let's index。

 let's set up Rs。Our node， our node， our machines， our master and our slave。



![](img/fd1d5b8881bb3965e807e9c133e08a7c_4.png)

Oh master， So our file our join we copied， we will have to use it。

 you can see it has the address here。IP of our master Ma Like I said。

 so that's why you have to leave it with a fixed IP You can't change this。

 otherwise there might be a problem。It is our configuration， our token， our network as well。

 which is the certificate and our touch， so copy it all， it's all there， copy it carefully。

Don't break the line here。This bar here， be careful when copying and pasting not to break the line to avoid any problems。



![](img/fd1d5b8881bb3965e807e9c133e08a7c_6.png)

Here in our master we will not do anything； it will copy our code。And let's stick it to our slaves。

So let's see here running our slave one。Same command on Sla2 If you have S 3，4，5，6， the same command。

 that's fine。So now we just need to visualize it here。Let's take our command again， get notes。

 and it's already being synced。Look here， just by running the same control here it will be synchronized。

 just wait a little bit。It takes a little while for them to appear as ready。

 but they will be synchronized。Here they will check and hear。

 at least I think it has already been configured in two as well。Here， look。

Our slave one is already ready， so it's ready。It takes a little while。So they can sink in everything。

But here it is， master is already configured in the slaves too。Let me erase the screen here。

All right， it's ready too， so it took a few seconds。So here it is， Sla ready。Okay。

 let's take a look at our result here。So here we have our master and our two slave hosts。

So our cluster exists and is ready to be used。Our next step in the next classes is to actually use it。

 implement a container， and then do。Management and everything so guys， that's it。

 I hope you enjoyed it， we finished our class， let's continue in the next classes。

Remembering that any doubts are questions related to our courses or classes， they should。

Be made exclusively on the forum of our course， on our platform。So that's it。

Remembering that all these commands are also there for you to use。Step by step， do not modify。

 do not change anything。To avoid any type of error and follow exactly what we did in our classes。

 so that's it。The basis for everyone。

![](img/fd1d5b8881bb3965e807e9c133e08a7c_8.png)