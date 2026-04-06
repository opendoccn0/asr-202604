# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p89-P89-使用警报--BV1bjAgzAEAg_p89-

Hello， all students。This time we are going to talk about alerts or sending alerts。

 or creating alerts here in our system。Of our Prometheus， which is very simple。

When it reaches some kind of metric or some kind of logic that we are going to build here。

 for example。A host that is not being seen。It's not giving the famous ping， He's not， he's not。

 he's not active。Then send an alert anyway， in this case we will send an email with the problem that occurred here in our system。

So it's very simple， we basically have to create a logic， a metric here。And if it gets hit。

 it will send an alert。So， for example， let's stop our note Explorer here。



![](img/57bf115b9b9b79ee3a096e1fa640b271_1.png)

Prometheus then gives a system CTL， their stopne Explorer if we go here to the part of our target。



![](img/57bf115b9b9b79ee3a096e1fa640b271_3.png)

Status target a keyO status down。So our node。Or our system anyway， whatever you want to monitor。

 it is in down status， that is， it is disabled。Here it generates an error， a simple error。

 and we will be able to create an alert based on it。So， for example， a connection。

 a connection refused， because it was on the TCP port and it was not us anyway。

 so if we go here to our Prometheus website and use the expression up equal to zero。

You can see it here， we found this one here。Or this node。Here it is a zero。

 so this is the expression we want to use All right， let's get back here， let's get started。

 and let's start here。

![](img/57bf115b9b9b79ee3a096e1fa640b271_5.png)

![](img/57bf115b9b9b79ee3a096e1fa640b271_6.png)

Let's see， here is our target， OpPA Target Up。Excellent， so let's go then。😡。

First thing we are going to change our file， our main Prometheus file。



![](img/57bf115b9b9b79ee3a096e1fa640b271_8.png)

So here we go， one I came here， I came Prometheus， Prometheus， YML。I see it here。

 so let's press enterter and configure our roles here。Okay， let's change it here。

 let's leave it for 10 seconds。Okay， I think 15 seconds is too high， many authors， they use it as 10。

The part here we will see here is the part of our target。

Let's use LocalHost because we're going to use it here。It basically leaves you below the air。

 the little dash， there is space here because we are going to install our alert。

 our alert system is our own host。Everything is local hosts， so it's easier for you to learn。

But you can obviously remember to install this alert system on any host。

Then you configure the IP address and port here。Correctly Okay。

 but we're going to use everything as local hostst to make our learning easier。Okay， but like I said。

 you can install it on any system。Well， our file already gives it， it already gives it。

 including in the file itself。How do you do it so we will follow this logic。

Let's put our targets here， that is our roles， our configuration file。

Leave the arrow below the Utah right rules or the name of the file you want。Yml。

The file is whatever file you want， if there is more than one file。

 follow this logic here and put it below it。Okay， so it's very simple for us to configure here。

Now what are we going to do， let's create this file， He doesn't have it， so let's create hello。

 hello。😡，And now let's create our file， let me copy it here to make it faster。

Our file is this one here， it's YML inside the Prometheus directory you cannot change。

 and we will put our code here。So be careful with the spaces， Okay guys。Again。

 spaces are very important。Group's name text， whatever name you want here is the most important。

Here the alert is down， that is， we will show here that our alert will be activated。

We can know if our visitor down is really activated。



![](img/57bf115b9b9b79ee3a096e1fa640b271_10.png)

If our metric that we used here is really true。

![](img/57bf115b9b9b79ee3a096e1fa640b271_12.png)

Up equals0 and is actually down。We have for one here， that is， it will be continuously monitoring。

And the alert will be triggered every one minute。Until he finishes and he stops。

So it will stay there for a minute firing and sending an alert until you fix it， so to speak。Okay。

 at least a minute。If it is here for a minute continuously， it triggers the alert。

So you can change that here for example， my system is down and I want to wait five minutes to avoid false positives。

 which。It's very common， so you put in five minutes or 10 minutes anyway， here you go。

 put whatever metric you want here。All is well then， but just remember， it has to be a whole minute。

To be able to send our alert here。So this is very important here。Here is our expression， our warning。

It's a very simple type of alert。Let's talk and let's go out。Now， let's create our system now。



![](img/57bf115b9b9b79ee3a096e1fa640b271_14.png)

Let's download it into our Prometheus。But before that， let's do some configuration。

The alreadyy advance。This is it look， alert manager see here。

This is the file here that we are going to download。



![](img/57bf115b9b9b79ee3a096e1fa640b271_16.png)

Let me。Let me come back here and we'll make our preparations。

We have to do everything from scratcht again， exactly how we installed our Prometheus。

 createate the user。That does not have a home directory。Create the alert Manager directory。

 create our templates createre A。A Lib directory to store the data。So it's going to be a bit boring。

 unfortunately， as I said， the system does not come readyMade。

 so let's go user add in the Cre Home directory and create a specific user， the alert manager。

Let's create an alert Manager directory and our template inside it。Oh， okay。

 it also requires that and no less important a directory for our data， so let's do a MKDIR。

 let's go to the LibB Alert Manager Data directory and where our data will be。



![](img/57bf115b9b9b79ee3a096e1fa640b271_18.png)

He demands this too。Okay， once that's done， let's copy the link to our manager here for Linux。



![](img/57bf115b9b9b79ee3a096e1fa640b271_20.png)

It's okay to copy the link here。And let's do a famous W get there where the repositories are。

All done， let's take a look here， Al manager comes compressed， so it's the same thing， right？

Let's unzip it。To create a folder or directory here， you can type LS on it。Here we have two binaries。

Okay， was's this one？It's our alert manager， which is another binary， so the same thing， OK。

 let's copy these two binaries， let's put them in our binary directory R system。

And then we'll copy this file here to our directory that we just created。So it's the same logic OK。

 let's copy the Alex Manager binary hereD location。Ben is the Uunntu binary。Anyway， there's no way。

 tell me more about this other binary here。Okay， there for the local bin directory。

And now let's copy our file。Our alert Manager for the directory you just created。

 give it a correct CP。So we extract everything here， it's important， this isn't necessary here。

 this is just warning information。This one here， they have all been copied already OK， the binaries。

 binary directories and configurationration file to the directory correctly let's now change the permissions to the correct user。

Is this important for the UTC directory as for LibB and our binaries？Lib2。

 The directory we created is no less important than our beloved binaries Alert manager is the。

Destination as owner and groups， the user group itself。We created everything well there。

Let's test our binaries。Is the Ro directory okay？It is important to know that it has to run anywhere in the system；

 let's roll here， let's call our alert manager and Config file。Let's see if he will go up。

 press enter and call the configuration file， you also need to call it on port 1993 and it will run。



![](img/57bf115b9b9b79ee3a096e1fa640b271_22.png)

Okay， so let's go then。Door 993。Let's see here。

![](img/57bf115b9b9b79ee3a096e1fa640b271_24.png)

You have to open the door， sorry。Opening the door。I make Theo。



![](img/57bf115b9b9b79ee3a096e1fa640b271_26.png)

I forgot that part， Let's run it again。Now yes， so that's it， look， is it working？Do you see here？

Status The status here is working。Not yet， we haven't set it up yet， that's fine。

 but we need to configure it later， but it's working here， look， so this one is more， it's one more。

A web page。Let's put it this way OK， it's just another web page that he makes for you to create and manage。

 but it's also quite simple， okay， we're going to configure our file there so we can make our settings。

Well， let's go then， let's go back here。

![](img/57bf115b9b9b79ee3a096e1fa640b271_28.png)

Good is it working excellent Now let's get here let's create our demon。

 it is important to create our demo， I know it's kind of boring。

 but it's important because it will store our settings。Let's create here alert managed Services。

And let's create it here in our incomplete file， it will not only run the command we used。

 but also other commands such as the directory。R storage。Here we have it。

 we called our configuration file， but we also have to call our storage file， OK， that's Lib。

This is important。Press enterter here， so we created another one a demon。

So we can be working perfectly。So let's reload， enable Now alert Manager and a status here。

 it's already great。Is it working， are you seeing it here。

 it will call the binary configurationration file is the storage file。

Here is the file that will store our data。Well， then this is important。

You can even test it with the SS command to make it listen to Port 90-1993。

Are you listening Are you listening user that is running because it is important to create users and configure them correctly？

To avoid security problems。Here it is， the PID too， finally， everything is working correctly。Okay。

 now let's do our settings。We created our alert manager， but we don't configure it in our system。

 our Prometheus。Even though it is on the same server， but if it wasn't， we need to set it up anyway。

So let's go then， we have to index， so to speak。Let's configure our alert manager here。

Let's first change our main file。And this file here is like the ebook。But I will use it as email。

So I'm going to bring you the command as an email。So let me see。

 I'm going to delete all of this here， look， I'm going to delete it up to here， look。

Rules will remain， but from now on I'll to lead everything。I'm going to create another file here。

Because I'm going to send it by email， there are other methods， okay， but email is the simplest。

I will use my Yahoo email， Don't worry about seeing my password， because it is a temporary password。

 I'll delete it soon， when you least expect it， all' delete it。

 so there's no point in you testing it。It's good that Yahoo email allows it。

This password issue is just to show you how it works。

I used Yahoo because it is good in this case and you can easily create your email there too。

No youo totally free and it will work perfectly。Or any other email you want to use。

 but there are servers that no longer allow use applications， so to speak。But anyway， let's go then。

So I'm going to use it as email， so I'm going to configure the email servers here， SMTP。

 the Yahoo Porto 187 from。So this is my email address here， both from identitydent TLS and Tru。

Sim O templates。Configure the fields of our templates， our root here。If there is a problem sending。

 it will repeat every 12 hours。How to send email Our receiver This here is a code that you create。

 then you call here， for example， sendend email， but you can create any kind of name here。

It's just so we can identify this， sending an email is this one， look。

 so you can set up as many emails as you want， so you can set up as many emails as you want。Here。

 just configure， Just respect the spaces correctly。Okay， that's important。

 the spaces must all be configured correctly， otherwise an error will occur。

So be careful with the spaces Okay， I know it's kind of annoying because if you don't configure this file here correctly。



![](img/57bf115b9b9b79ee3a096e1fa640b271_30.png)

Including the spaces， everything is fine。When we do it here， the status will be a problem。



![](img/57bf115b9b9b79ee3a096e1fa640b271_32.png)

So， this is important。So pay attention to the file， there's the exact copy。Use an IDE for this。

 not to， to be able to open correctly。😡，No NV rules here。You can leave it as it is。

 the critical warning alert name Dev Part is the instance。We won't mess with that here for now。

Here in the receiver section 2。Here you send it to someone。I'll send it to myself。

 just so it can work。But you can send it to another email to any email anyway。

 support email or email and person responsible for your company's issues。Here again。

 my email is my password even。Okay， but don't worry this password here is temporary。

 you won't be able to use it， obviously I'll delete my email password right away， so no chance。

And here it is， so that's the confusion for email。All right， let's save。

 let's just save here and exit。Now let's restart our alert manager。We changed the file。

So restart here， see if there were any problems Okay， that's important。

 how did you change a file here？

![](img/57bf115b9b9b79ee3a096e1fa640b271_34.png)

See if it's running again， okay， okay， okay， everything is fine here too。

The status is also displayed on the web page。Check if your email is actually configured。

 it shows you here the entire file that we configured， it shows you here minus the password。

As secret here， obviously。But anyway， the rest is all here， look。

 so it's important for you to see it first， everything is fine。

 everything is as you configured it correctly。Eo status ready？



![](img/57bf115b9b9b79ee3a096e1fa640b271_36.png)

So let's go then。Let's also change our Prometheus。Let's do a CTL restart as well in our Prometheus。

 because we even configured our file。

![](img/57bf115b9b9b79ee3a096e1fa640b271_38.png)

Prometheus pointing to where our alert manager is。So let's go then。Let me copy it here。

Let's change it here to 9090。Shall we come back here？So everything is working， everything perfect。

 shall we go in， everything is working a。Everything perfect Now let's simulate a problem again and receive our email here。



![](img/57bf115b9b9b79ee3a096e1fa640b271_40.png)

In this case， I'm using my Yahoo。

![](img/57bf115b9b9b79ee3a096e1fa640b271_42.png)

Let's go then， let's take a break from Note Explorer。Let's wait for it to show us down here。

 it will take about 10 seconds。Down is very quick。Perfect。The alert should already be sent。

 but it will take a little while。I think it will take a little while and we will look again in our expression。

Let's go to up。Just like， just like he already created it here。

So just wait a little here and the alert will be sent。Let me see here。It will take a little while。

 I think it's a minute。We set it up。It's going to take a while， actually。To avoid false positives。

 why don't you keep sending things that have already returned， so a minute might be。

 it could be five minutes anyway， that little time that you set up in our file and after。In a minute。

 the alerts appeared here。All alerts will appear here automatically， OK， but you can filter it too。

You can also use the tag。And you can filter it too。But anyway， but it will appear here。

Do you see the alert here， and there are sources you can mute them？

This is the link so you can see what our link is。Inst， but it's here。

 our local host is our IP address and the name of our server。In quotes。

 So then you would have to put his name。But here's the warning， let's see here in the email here。

I already received an email， can you see it quickly。

 so you will receive an email that looks something like this here， Look， there's a fire alert here。

The link for you to be able to open and what kind of problem？And how many？What is the instance？

What is the warning and the name job？Note。So guys， that's it。

 so you get a nice little email here for you guys to see。



![](img/57bf115b9b9b79ee3a096e1fa640b271_44.png)

So it's working。So let's get started here。

![](img/57bf115b9b9b79ee3a096e1fa640b271_46.png)

Start， we will recover here， and that's it， folks， so our alert sending system is working。

Here our target is already an app and ready。The alert has already been sent。So in relation to that。

 it was already calm here。So guys that's it， I hope you enjoyed it。

 so we created a simple alert system here for sending emails and it's all working。So guys that's it。

 if you have any questions， just ask， remember to always do it on our course forum， that's fine。

 but everyone and even more。

![](img/57bf115b9b9b79ee3a096e1fa640b271_48.png)