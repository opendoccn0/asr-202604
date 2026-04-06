# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p96-P96-服务发现--BV1bjAgzAEAg_p96-

Hello to all students。Guys， another class here， an interesting class。

 let's talk about the discoveryovery Ser and our Prometheus。

 so in a very summarized way for you to understand discovery， the name itself says it it。

It allows us to automate searches for hosts on our network， so we have several methods of。

Autom made this， okay， it's not just a single method or just a single way。We can， for example。

 integrate with databases and other services that you have on your network。For example。

 Cloud or Azure database are Digitalocean。Docker Services， DockerSwarm， Kubernetes by DNS。

 by database different like this。Among other service things。

 such as HTTP based service Discovery which is based。On the web and many。

 many other types of services and databases。So brain discovery is not just a list of machines；

 he's right here， look， so it's not just something that we can provide a raw list of。

It's more so that you can， for example， generate greater care in your system。

 especially if you have many machines。So this is so you can， for example， monitor your applications。

 monitor the。Your systems， your servers。And that you can have interaction with your support technicians who need to know which machines are。

Safe to turn off and make repairs among other things okay， and it's not just a list， as I said。

 you can also monitor the lifecycle， make the mode more organized through。Tags that we have here。

 among other things。So you can do that and also do settings。Create labels。

Anything you might find useful， and let's work on our metadata。Here。

 this metadata that we talk about is how we can configure it。So， until now。

 at least in the past classes， we are configuring in a static way， for example。

 let's go back here to Darlin， here I am in the directory by directory of our Prometheus。



![](img/5f7604ec9e0915b7ce5fc2d40f6f19b9_1.png)

Prometheus。There we have this file here， Prometheus。So we were editing it。Our hosts。

 remember we did this， we put our windows。But that's not useful。You know this is not practical。

 especially if you have multiple servers。This is for a home network， a simple setup。

 some kind of local monitoring。And with few configurations。And it is， don't change much。

So if we want to improve that。Make it a little more practical。We have a few methods for this。So。

 a more practical way is here， for example， let's create a file， a separate file。

 and in it we will consult all our settings。We have other methods。

 all'll do the simplest method for now。But we have several others， we have several other methods。

 this is the simplest one， so basically you create a file in JSO format。

I will work with a J type format because it is very annoying to work with this type of format regarding your spaces。

Otherwise it will get here anyway， I prefer the J like format much better。

And in it you can create as many files as you want。And in it you create your files， create your tags。

And in it， Prometheus will do all the configuration and automated searching。

So let's go then So let's create it here here in the script configs part here we had our jobs。

 our hosts。Here we will create one with our file。Be careful with the spacing。This one here。

So what's yours？Let me see if it's right here。Be careful， it's with your spacing。Okay guys。

 this won't fail， there you go。Everything is fine here， look， one， two here two。And1， two， one。

23 be careful okay guys it won't give an error， be very careful with your spaces as you have to use an IDE for this help。

Well， anyway， what does that mean， we'll call him our file job name is let's call our fileile SD Config here。

In other words， there are several files， so all files with JO End will enter our Discovery Discover Ser automatically。

We don't need to configure it here。We will create our JO files and in them we will create all our hosts。

The IP address or by name， anyway。What about your doors。And your tags， yours。

 your labels that we make。So it's a very way， so it's very practical。

 you didn't need to come here and configure it all the time， much less have to restart the service。

From Prometheus， because we are editing a main file， so this here is one of the methods。

 one of the simplest ways。Let's go then， let's save and restart our Prometheus。

And our demo is running。Okay， guys， this is important。See if it's running here。

System Staus Prometheus is great as a runner。That's what we wanted。Now let's create our file。

 so we don't have it， we don't have any files， so let's create it here。😡，I'm going to call it a file。

 so I created a file because it doesn't need to have space。That annoying space thing。

 those things that I don't particularly like。Here we have our host host one host2 There you go。

 you can put as many hosts as you want here。Here it is， look。The team here will be our labels。

But you can put whatever you want on the label in for a monitoring database。

Job node Prometheus is our host， here。But here you create as many hosts as you want。

 as many hosts and their labels。In order to be able to leave indexed， for example， database servers。

 web servers， servers， finally， servers。If you want some firewall servers， configurations， routers。

 in short， everything， all that， you put it here in a very simple and practical way。

So you create the file and just change it。Come here， save and let's see our file here。



![](img/5f7604ec9e0915b7ce5fc2d40f6f19b9_3.png)

Let's restart our Prometheus here again， just to be sure。And that's it。

 let's see here clear your cache。Press control F5 or clear your cache。

Here the magic appears the file。

![](img/5f7604ec9e0915b7ce5fc2d40f6f19b9_5.png)

Do you see that name， file is the name we put here？Ours here， look。Prometheus C。

 so you put whatever name you want here， then it will scan all the J files， all of them。

 and here it is look。

![](img/5f7604ec9e0915b7ce5fc2d40f6f19b9_7.png)

See， quickly we have already posted several posts here in a very practical way and here is the name of the file。

So you know which file it is pointing to， then this is also important to know。What is the file？

The metrics， the schema and the search range and its targets。You're your labels we have here。

The host port is fine。So， like I said， that's the way。

 one of the many ways we can use server discovery。There is also a very simple way in the target。

 but how， no， no， no， no， we have the host itself， but here it is also created as well。So guys。

 that's it， just so you are aware of how a discoveryy server works Let's show other methods is that for you。

 don't worry， so that's it， if you have any questions you can ask them on our course forum。

 so that's it and let's move on to our next class。

![](img/5f7604ec9e0915b7ce5fc2d40f6f19b9_9.png)