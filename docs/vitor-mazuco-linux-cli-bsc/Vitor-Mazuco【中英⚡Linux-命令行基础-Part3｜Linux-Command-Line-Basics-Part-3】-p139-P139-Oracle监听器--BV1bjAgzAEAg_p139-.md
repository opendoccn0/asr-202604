# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p139-P139-Oracle监听器--BV1bjAgzAEAg_p139-

Hello to all students。Guys， another class here， this time we will give an introduction to Oracle listening。

 which is a mechanism that is part of。Of our processes from our Oracle database。



![](img/7eba4d0a3ff2d3e39b2b202b39b7dac2_1.png)

So basically how it works。It has our architecture here and when it gets any kind of request from the client side。

Ours， he is the first one to receive。So it establishes this connection between our client and our server。

 in our instance of our。Database So after our client。

 the customer or their application is connecting to ours。Our server successfully。

 it will transfer the connection from the client tower server。And if our listening。

 which would basically be like listening， stops working， we can't。

More connect to our Oracle database。But all other existing connections will not be affected。



![](img/7eba4d0a3ff2d3e39b2b202b39b7dac2_3.png)

Here in our terminal we have a specific command for this， which is the command LSNRL。

Then you can type LSN CTL just fine， opening a new shell in a shell， not in one of their terminals。

Then you can edit the Help command。We can view some types of commands such as start， stop， status。

To view its status or the version you are using， make some configurations。

Using the set command view something。With our show command， among others。

So the first thing you have to do is our status。So if we go to view our status here。

 you can see that it has our connection。Here in protocoltocol， error that is not working。

Our listener is all in error here， so the first thing you have to do is start it。

So here we have our command。Start command， hence our command start。

It will get our binary here that is there in our DB directory named DB Home One and will wait for one。

Little bit。It will start to give a start， and then we can go back。

 return to our status that it already shows。

![](img/7eba4d0a3ff2d3e39b2b202b39b7dac2_5.png)

To you directly。So， having done this here， our start is here。

 the binary file that is being used has the log files here。



![](img/7eba4d0a3ff2d3e39b2b202b39b7dac2_7.png)

Which is very important if you want to view the logs from the alert。

Here is a file in XML format where our logs are stored and here are all are。

Information we need a host coach， we are connected， what is the name of our machine？

What port is it running on， Do 1，521？Here is the type of protocol we are using as well。

What is the standard TCP， it is also very important， it's the status of our system。Which is cool。

 we see which version we are using， which is the date and time， right， that we read here are。

Start command the account， the time it has been on。You're uptime。

 Do you have any light traits that we will talk about later？We have our security。

 which is a type of security that we are connecting。As we are using a local way。

 we are connected within our own machine， so it is a security measure for the system itself。

 from the Linux system itself， which is what we are using here。SNMP for remote monitoring。

 for example， you use a ZabX is turned off。Then we can see that。As I said， the log file。

 which is very important the log files to know who。Who logged in， who didn't log in， anyway。

 and everything else， and that's it， it's working。It is already supported。



![](img/7eba4d0a3ff2d3e39b2b202b39b7dac2_9.png)

With this， we can connect a client application through our processes。Of the SQL language。

 with our instance of our database。So this one。This image here helps you a lot to understand how it works。



![](img/7eba4d0a3ff2d3e39b2b202b39b7dac2_11.png)

All right， so this is a really simple part， then we'll come back here， then we'll do it。

 but if you want to make a client application and everything， this is one of the first things that。

You have to leave it connected， let it start， leave it on so we can do it。Our connection。

So that's it， it's really simple， then we will work on other administrative classes so we can continue our course。



![](img/7eba4d0a3ff2d3e39b2b202b39b7dac2_13.png)

So that's it， hugs to everyone。