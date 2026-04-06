# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p05-P5-端点--BV1bjAgzAEAg_p5-

Hello to all students。Okay， one more lesson， this time we will work with endpoints here in our Kubernetes。

 so here are Kubernetes。With our endpoints， it is more useful for us to be able to see how our services。

They are tracked by the IP addresses of the objects and to which that service sends our traffic。

So in the last class about services in our Kubernetes， we can use the Li too。

 which we also saw that they are the labels so we can match a frontend service to a backend pod automatically using。

A selector， we saw this in past classes。It's with our endpoints。

 we have to know that it is an address list。A list of addresses。

 depending on the number of replicas we are going to use for which the。

Services sent traffic and management of our endpoints。Okay， so they can be updated automatically。

 We're going to show you that。Oh we'll use a visualization method on the spot for you。

AsHow does an endpoint's behavior work？From the part of their creation removal and from the recreation again。

 then you can see that they are。All updated automatically。And in this class we can change a little。

 we will create a file with the services。Deployment in one。To make it easier here。

And what it actually is is good practices for using you to actually create a file。



![](img/100c9d1cb189427a0ddac10c768de319_1.png)

So let's see here I'm going to create a test file calledDash Endpoints。Then you create your own name。

No problem。

![](img/100c9d1cb189427a0ddac10c768de319_3.png)

Let me show you here， my idea is to leave the markers here to open correctly here。

Now let's create our content， so， like I said， I'm going to create just one file。

 it will be our deployment， and we will also have the services part。So let me show you。

 here is something new in the deployment part。I'm going to use an engine for this。

 but you can use any type of image， including that room that we were using。😡，No problem at all。

Nothing new here。 Nothing new。Here we have our lips， we have our replicas all'll use three。

 but you can use more than one， what's this， but I'll use three， which is enough。

This is important because this is where it will show our IP addresses， which will be created here。

 which are virtual IPs。It will be created according to our configuration there in container。

 an image in export 80， which is。It doesn't matter much of the moment。And down here in the same file。

I'm going to create it here， I'm going to put a dash， right。

 to be able to show what difference ended up here， it started there and ended here。

 and here I will put our client servicesWow， can you put to he can， you can put a server。

 you can put a deployment， you can put a pod， you can put whatever， if you want。

 just leave it organized here。The indentation part2。Organized anyway， all of this has to be in order。

 this will not give an error。It's that version， one version one client Services。Noe port service。

We are going to create here so we can do our creation。

It will be created automatically when we create the services， it's our deployment。So， now we。

Let's save it here。Leave saved。Now let's take a look at our file。



![](img/100c9d1cb189427a0ddac10c768de319_5.png)

This is important。Let's do a CTL apply。We can then create the command here CTL apply minus F is the name of the file。

Test placement points。All done， created quickly， see。Now let's test it now。

 give us a CTL describe so we can see here that you CTL describe。Endpoints are IP addresses。

As I said， put the name En X， which is the name we gave it。

Let's see if this name has already been created here。

 the name of our service here that we created here。



![](img/100c9d1cb189427a0ddac10c768de319_7.png)

![](img/100c9d1cb189427a0ddac10c768de319_8.png)

In this class， sometimes it can take a little while， but here look， did you get it here？

You're using our address， our IP addresses。So these are the IP addresses that they use so that we can change them。

Case in point， so there are three replicas， which was created reminding you to see your nodes。

 see if they are ready， so we can work properly。All of them are ready， or at least most of them。

 so we can create our endpoints here。May they be created。Up to here at the doors is our protocol。

 so if you go and open up your Firefox， for example， and scan here。Let me open it here。R IPP address。

Want to see Firefox？

![](img/100c9d1cb189427a0ddac10c768de319_10.png)

Let me open 29 here。Hey， do you see our hendrickx here， it worked， we have 129030 and 03130。

And the 31st。

![](img/100c9d1cb189427a0ddac10c768de319_12.png)

四。😊，Successfully。So that's it， you see that it already worked here and we can use the watch method so we can view it in。

Hour so let's see here。They have already been created。Four minutes ago。

 so here you have the IP addresses are 29 or 30 and or 31 in any kind of change or alteration。

It will change automatically， so let me reduce my screen here so you can see it here。

So what am I going to do， I'm going to delete， I'm going to delete our deployment。😡。

Then I will recreate it again， then do a delete deployment。😡。

I deleted it and it immediately showed as none。四。It already shows here that there is nothing。

So there's nothing left。If we are going to recreate our apply again。

 add an apply here so we can recreate it。It's okay if the service is not deleted。

It just won't be changed。But he was recreated again。Look， it gives you an IP address。

 it's already changed here， 3，3，1，2 IPs and3 IPs。So you see that it automatically creates it。

So he goes， It leaves the Is hacked。I delete and eliminate and I recreate。He recreates again。

 so that's the logic here。In this configuration， we can also see our API。Let me go out here。

 we have our show so we can see our states here。Deployment there are three， I put up three replicas。

And what is the not， which node is it running on， there at the beginning of our class as the IP address。

 33304032， they are all running on Slave1 and Slave1 machine。On Slave Ser 1。

 they are running successfully， Nicece level。And here are our pots。

Look here how important app Engine is， our production environment is version 2。

So if you have more than one， then you can create more than that。

More engines with other types of versions， anyway， you can filter too。

 you need to find if there are many， obviously。It is normal for us to have thousands or hundreds of Kubernetes。

 so filtering is used。We can use， use our lips。Liipps there you use， Let me delete our selector here。

 for example， version 2 or by name。Engines may anyway， so you can filter here using the selector。

 it helps when searching， when searching here。Of our of our deployment So guys， that's it。

 have you enjoyed it， if you have any questions， ask them on our course forum and any questions you may have。

 then can also ask for an extra class， a class that I didn't do that we'll see there to study to try to make the course as complete as possible。

 so that's it hugs to everyone。

![](img/100c9d1cb189427a0ddac10c768de319_14.png)