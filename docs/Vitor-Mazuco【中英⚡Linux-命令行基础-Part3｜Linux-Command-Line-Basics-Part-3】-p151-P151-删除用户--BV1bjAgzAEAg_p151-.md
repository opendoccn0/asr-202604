# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p151-P151-删除用户--BV1bjAgzAEAg_p151-

Hello to all students。Well， one more lesson， this time I'll show you how we can remove a user。

It's a simple process， not difficult， this class will be very calm。So let's start with its syntax。

 which is also very simple。So Drop user is the command we are going to use。

 the username we are going to put in the option。Cascade is when you have obviously some kind of object that is attached it。

 some。Type of table schema that was created by it。You can't remove it if you have something for it。

And if you do， you need to delete it or remove your owner， so to speak。

So let's learn here how we can do it。Oh， and remember not to delete the SYS or system users。

 otherwise you will corrupt your database data in full OK， so here's an important tip。

 so the first thing we're going to do is create a new user and learn how we can remove it。



![](img/d1ac6b82ff3f35d0ace933f1d8be2765_1.png)

So let's create a new user here called Let's change our Al session。

Let's create a new user called User5 so we can create。And let's remove it， simple as that。

So since I don't have anything created on it， it's easy to remove， just as it's easy to create。

But if it has some kind of object in it， a table， for example， then it's a little more complicated。

For example， let's create here。Let me clean our screen here。I'm going to create another user here。

And create some kind of data in it， or are we also going to give it permissions？



![](img/d1ac6b82ff3f35d0ace933f1d8be2765_3.png)

Create Use VDor 4。Let's create an account， let's go， then it's the password， the password。

Let's give it here， grant the permissions to create， enable login， and create a table correctly。

Are the ones we saw in the last class？Let's exit our SYS user here and create our SQL+。

What about the 4。4？Sorry。A BC password。All done Now here we are going to do what。

 let's create a table in it， any table， okay， create doesn't even do the insertion right。

But for reasons of doubt， we make an insertion here。



![](img/d1ac6b82ff3f35d0ace933f1d8be2765_5.png)

Let's go out。So now I have something going into this user， which is a table。



![](img/d1ac6b82ff3f35d0ace933f1d8be2765_7.png)

Let's go back to the system and let's drop user。Otherwise， you won't be able to do it。

It will give this error， it is not possible to delete the user here。

 it is an administrative assignment。Why， because we created that table here linked to that user。😡。

So obviously it won't be possible， then solving it is very simple， just use the Drop user cascade。

 which will also remove all the objects。Okay， so be careful when you use our drop user removal。

In order for us to be able to remove it without any problems。

 you have to use the open session part here。

![](img/d1ac6b82ff3f35d0ace933f1d8be2765_9.png)

![](img/d1ac6b82ff3f35d0ace933f1d8be2765_10.png)

So here it is， USAO Al Sessions。EODrop user Cascade， then it will be successfully eliminated。



![](img/d1ac6b82ff3f35d0ace933f1d8be2765_12.png)

So guys that's it， so I hope you enjoyed it if you have any questions just ask you can use it on our course forum。

 hugs to everyone。

![](img/d1ac6b82ff3f35d0ace933f1d8be2765_14.png)