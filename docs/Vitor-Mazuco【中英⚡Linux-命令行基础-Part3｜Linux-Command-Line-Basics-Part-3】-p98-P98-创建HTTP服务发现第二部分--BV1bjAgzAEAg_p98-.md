# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p98-P98-创建HTTP服务发现第二部分--BV1bjAgzAEAg_p98-

Hello， all students。This time we will continue the last class， basically we don't have any big news。

 let's improve this here。

![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_1.png)

Mainly our flask file， Well， what are we going to do here？



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_3.png)

Basically， we're going to first remove our services file from here。

 let's leave it in another file and import it here。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_5.png)

In our main file， this way we don't need to keep editing this file all the time。😡，Okay。

 let's go later。In the end， when using our post method， we will edit the file through a command。

 for example。And we're also going to use our web certificate。When we get it。

 when we enter the webpage on port 880， our certificate will be there。And authentication。

 so this will greatly improve the security of our web server， so you can rest easy。

Here is our information for those who don't have any questions， so to speak。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_7.png)

The open page Okay， so this is important here， let's go then。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_9.png)

First thing we are going to edit our Python。Let's improve here。

 let's import import and change our header here。Let's import our basic out here。

 then we will install it with PIipP install， and let's put here the from Services Import Services that is Services File and importm this one of ours。

This is our list of various services。Okay， so let's create a new services file here。We can create。

Let's delete it here， we don't need him anymore。Here I will put our new service。Our role here。

 new service that is important。So let me put new service here。Let's put it here too。

Authentication configuration。Below the Flask app name， username and password OK。

 you can put any type of username and password you want here OK。

 but I'm going to leave that pattern as it is。So let's leave it here as our basic off。

What we need is our new service。The wife of the Post， we will show this later。

And let's change our approach here， services。Leave here， look at our listist services function。

It will call the function， our services file， which is a type file。Here is our service。

 do you import services？Here in our method， we also have to put our basic authentic and leave it authenticated。

Is this important？I'm just going to basically put the line here， the authentic。Here in our if Maine。

 we have to change it too。We have to put our authentication file， which is ours， our certificates。

So before this nameline here， put our SSL settings。Just so we can edit here。

This public certificate file is this one。We will create the private key Now。

 so here are our settings for our web page to stay encrypted in case it comes to。Have， for example。

 some kind of interception with wirereshark， for example， you can't see， see。

 the username and password and have access to the web page， so this is important。Once that's done。

 we have to change our if name as well。Leaving our context with our culture is a good idea here。

So here is our service。All right。So it's important to leave everything configured。

Now let's create our services file。Okay， it's a service， it's a separate file。

 so we can import services here， importm services。So let's come here and import a services file。

 create a services file。So this will be our services file， which will have our little list here。

We're going to put this list， it's going to be basically the same one we're going to use。

 it's a Windows here。Let me put here the name Windows 8 2008， Windows 2022， Windows。

 Windows 2016 or any type。Post another IP address。En to the door。

There is no problem on our server as a Linux。So here's our little list。

So you will edit this file here， Server Y， instead of editing this file from。

Fask which is our main file， then you have to be more secure。

And everything else So here the import services The list of services is importm services services。

Now let's come here and install ours。Our basic out is our flask。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_11.png)

Then run PipP installs flask installs Flask dash basic out this command here。

Run the PIP command here install Flask basics Out。All done。

 so our package is now installed and we are going to create our certificates。

I'll leave them here in ours。Let's go Dar Prometheus。Let's leave him here。So let's go。

 here gives our Open SSL private key。And let's execute。

 and let's create a public key based on our private key， there will be questions within country。

 state， city。Anyway， the information， in case you wanted。Selfs certification， basicic information。

So you won't need external certification。So here it is， private key is key， it is fenced public。

Remembering that they must be in the same directory as our flask file， our HTTPS。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_13.png)

Important， let me see here。Let me Prometheus。Okay， our two files must be here to be sure。

The public certificate is the private key。So if you have any other name， just change it here。

So here we have our extra list that we have here。We now have authentication with username and password。

And we also have our own encrypted website。So this is the basics for us to configure。

Now what do we have to do， we now have to configure our job name and our Prometheus。

 which is our main file。He was like that， until the last class。

 we will make some more important configurations here， some several lines。

We're going to change it here， Let me just save it。So here it is。

 Meaddo HTTPHTTPS via web here is the full URL。Here HTTPS。

This is important because it will now be encrypted， it will be our certificate。Basic out， name。

 username and password， all skip checking it out。I'll skip the security part。Metrics remain services。

It's no longer metrics by default。So metrics will continue。Hey， there are services here。

 our labels too。So this is our new configuration for our Prometheus file。

 be careful with the spaces again。Use an IDE so you can configure it。

 which will make your configuration and formatting easier。And that has no errors。

 it's boring to keep changing our new job， not even services。I'll change here， okay。

Our Prometheus managed to get the lists。So it's going to take this list here。

 the name of our new service and our list here。Okay， let's go then。Don't forget to import it here。

The two modules SSL and S。

![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_15.png)

It won't give an error， and take the test here， see if it goes up。Do you see here？Then， great。

Let's now do a CTL restart。RSD Ser。Let's see， here it gives our status。All done， we can open it here。

 look。

![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_17.png)

Ah， so here's our file。It's already running Look， it's already encrypted。

 we have to accept the risk because it is not， it is self signed。

Barara services services with services。It asks here for username， username， and password password。

All done Usename and password are here， here it is。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_19.png)

Working perfectly OK， now let's restart our Prometheus server status。And give a status here。

You are active running， okay， that's important。

![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_21.png)

That's it， now let's go， let's view our Prometheus status server discovery here under services。

And that's it， it's here， all our hosts are already registered here。Here Windows rocked。

 Linux and everything here working perfectly。So anything you edit here will appear here。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_23.png)

Let's do a test here We're going to use our curl Command killll command。

 that command to be able to change the settings。So we're going to do a test here with this type of command here。

Just grab our remote as he is kind of big。Here it is， our command is quite big。

Then kill our command It is of typepe Jason， okay， that's important。And here are our targets。

 the year 2012 Windows 2016。Let me change Windows 2 year Windows one only so there is no name conflict Windows。

 Windows。2 Windows Ser。Usesrname and password Okay， here is our authentication。

 username and password and our full URL， so we can。Make an edit remotely。Let me see here。

So we can edit our files。Now， yes， a bracket is missing here。So we called our function， our function。

 write post， call it our creation。

![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_25.png)

Let's see here the change we edit our file， so we put Windows in Windows 2。Well， it wasn't there。

 it wasn't there。Wait for a refresh here。Windows 1 was added in Windows 2。

 which they didn't have until then。So guys， that's it。

 so we have encryption and we have authentication。

![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_27.png)

And we have our separate file。So we have a separate file here in our main file。

 right so we can make the configurations。So we have here a much more complete web server that you can edit here and configure and automatically will update your Prometheus file。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_29.png)

Okay， you can also see here in our Tpe kit that the services are here。So that's it。

 I hope you liked it， if you have any questions or queries you can ask them there。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_31.png)

On our course forum， remembering that in all these files。

 we also have our job name and the commands here。

![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_33.png)

Write command Docker command here。

![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_35.png)

So they are all available for you to download and follow our class step by step。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_37.png)

Remembering that you do it in an IDE， when editing these files here， use an IDE of your choice。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_39.png)

Be able to configure correctly and have no problems whatsoever， so that's it and see you later。



![](img/2e6e9ca66fdeeb91a2d1cd20bfb41911_41.png)