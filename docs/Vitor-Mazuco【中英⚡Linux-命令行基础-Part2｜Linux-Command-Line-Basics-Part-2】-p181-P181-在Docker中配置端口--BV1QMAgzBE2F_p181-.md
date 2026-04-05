# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p181-P181-在Docker中配置端口--BV1QMAgzBE2F_p181-

Hello to all students。Well， in the room we are going to configure the ports in our docker， so we can。

 for example， do。Run on different ports， we can not only run on different networks。

 but on different ports， do a redirect。Of ports and in Docker， we can do this。So we can， for example。

 let Docker decide which host port it will be mapped to。

Or you can set this manually in a more forced way， so to speak。What kind of door will it run on？

A type of application。In our Docker and on our machine。How would it look？

Here we will basically create a mapping。If you are going to create， for example， a container。

 we will do the container tests here or the name a web。Less， less of Hendricks。

We can do some tests here， you can see that we are going to run a container， basically。

Let me see here。So you come here create and now what for example。

 if you are going to run our engine in a standard way， it will run on port 80。

 which is the default port for our engine， do you want to visualize how it's actually running run the Docker report web command。

 you will be able to view the door look here at port 80， which is the default port for our engine。

This is standard in Apache as well and also， and finally， all of them running on port 80。

 which is the wheel。The default port， but you can see that it has been mapped to another port。

From our host， which is 032768 OK， so you can see that it was a port mapping and we opened a new window of our browser。

And navigate to our local host on this port here， 32768。You can see it here。

 we will find the same solution。

![](img/4691960c7523aed05262438b3c8bb928_1.png)

Let's see here。Let me put O 92，000 of 0。20 here。Here。😡。



![](img/4691960c7523aed05262438b3c8bb928_3.png)

C at Port 32768， it's a mapping。Automatic， which fell on port 80， our docker of our container。



![](img/4691960c7523aed05262438b3c8bb928_5.png)

So you can see that our machine is working correctly here， so an alternative， for example。

 is to also find out which port our Docker faces he is using as you inspect him。



![](img/4691960c7523aed05262438b3c8bb928_7.png)

You can use Pip Grp。Remember the GrP that we can filter， so we can use it here too。

 with the Docker container Webpipe GrP command so we can filter。

Remember in regular expressions class？So we're going to use it here again Host Port 32768。

 which is the mapping port of our host and the third。

A third way to find out is to use the LS container。

We also have the option of viewing your container door here。So you can even use it if you want。

 for example， to map a different port1。Different port than what has already been configured。

 you can use the minus P parameter that we used minus lowercase P， and what would it look like。

 for example？Let me run it here， I don't know if our container will cause problems here。

 but as Web2 there is no problem。Because it has。We'll have to stop and remove the other one called Web2。

Herear the least PAdo Ado。At port 80 minus D， then you put our Hendrickx alpine so we can ride。Oops。

 there was one missing here and that's it。What will work successfully now。

 give Turner LSA call so you can see our door here。And now， like this。

 so instead of leaving it on automatically， which isn't very cool。

 sometimes you can mapport 8080 correctly， let's take a look here too。



![](img/4691960c7523aed05262438b3c8bb928_9.png)

Oh， it worked here。So here you have successfully configured our container。

And that's how it works Okay so we can map and configure， redirect our ports to our container。

To our real machine， So guys， that's it。So you liked it。

So this is a very simple and practical way for us to be able to map ports here or configure the ports。

That we use in our Docker All right， so that's it hugs to everyone。



![](img/4691960c7523aed05262438b3c8bb928_11.png)