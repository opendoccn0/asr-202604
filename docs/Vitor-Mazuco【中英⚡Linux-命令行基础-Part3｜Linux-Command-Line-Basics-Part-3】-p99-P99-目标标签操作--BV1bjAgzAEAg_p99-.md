# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p99-P99-目标标签操作--BV1bjAgzAEAg_p99-

Hello， all students。Guys， another class this time we're going to talk about target labels here in our Prometheus we used it a lot until then。

 but we didn't say it explicitly， so what would a label tag be。

 it refers to the labels or tags that are used to identify and group the targets that are monitored。

By Prometheus， so these labels， they are added to the metrics that are collected by Prometheus and can be used for filtering。

For example， grouping or even selecting targets in a specific way during a query in R metrics。

 so we can really use this as a help。So， for example。

 if you are monitoring multiple web servers with our Prometheus system。Then for each server。

 you can add a set of labels that do the identification in a way。Uniquely。

 uniquely named after our server and the environment it is running in。

And the type of service being provided OK， it's also very common to add broader labels， for example。

 whether the system is in development or in production。Its location。

 the type of data center and the IT team responsible， are also very common。So， for example。



![](img/35156d3c1b7f88094e46034a8fff63fd_1.png)

We have our targets here。Our target label so we can put it， for example。

 let me put here for you a job name that doesn't exist。Not me， I won't use it。Just so you know。

 so we have， here we define our web server's job name。

And we trigger two targets with their respective labels。

 so the first server is identified as web serverver。A certain web server is your gateway。

And web Server2 is your gateway Furthermore， we also define the environment labels here as production。

 that is， we are in。Production and server type here are another type of labels like Web。

So you can define here basically whatever you want， but it has to be intuitive。

He has to know really useful and relevant information about his system and his environment。

So that's it folks， so we can also use these labels to consult the metrics。

I said it more specifically， so we can also facilitate that as well。We can， we can too。

 define the labels that group and aggregate the targets in our place。

 which is the type of language that Prometheus uses。For example。

 if you want alerts from systems under development to be handled differently。

In relation to servers that are in production， then it is very common to know which database load。

 for example， is the most loaded or which team is， being equal which server is using more CPU。

 then this is also very common Well， but let's leave that for later。In the alert section。

 we will talk about our targets。Well， it's very simple， it's very intuitive。

 so there's not much to say。But what we are going to do in this class here is about our replace。

We can use replaceplace if I'm going to translate a label。

To specify our target labels so we can replace those names and those expressions。

This is quite interesting， so let me take it out here。😡，Let's change， for example， our targets here。

Let's change our file here， our Jason。So let me see here， let me change our files here。

So here we have our JO file， which has several hosts there。

And sometimes you don't need to touch the file directly。You can change our file here。

 changing our labels。For example， here we have the word or our label TimM and our monitoring value。

You can change this from here by changing here， for example。



![](img/35156d3c1b7f88094e46034a8fff63fd_3.png)

So you can do this， so， for example， here we Pro us， we have Tim monitoring here。

We can change this word monitoring to some other word， so what would it be like here in this case？



![](img/35156d3c1b7f88094e46034a8fff63fd_5.png)

So you can come here and just copy the block here。That he is like this here， look。

So we use our Config configuration， that is， where we can do a labeling。

Change the name of our Li tags without having to change the file itself。So， for example。

 this is useful， for example， if you need to move several without having to move in the main file。

 then you will find our source label team。If not these two here。Let's look for the word monitoring。

This is where the regular expressions part comes in now another issue comes up。

If you have already seen regular expressions， it is very useful for us to be able to better identify them。

 more accuracy in the words and then do the manipulation， alteration， in short。

 the filtering to be able to。Find that word more accurately。So our rex is called regular expressions。

 it is widely used and here it is no different。So we take the word monitoring and change it to monitor。

That's all。Tim will have to be It will remain EO action， what is action and Exchange action？Replace。

Okay， then let's go， let's save it here。Be careful with spaces。The spaces。



![](img/35156d3c1b7f88094e46034a8fff63fd_7.png)

Everything has to be perfect， let's change it then。

How are you here on the monitor we only have one host which is this one here。

 so only this one will be changed and we will restart it。



![](img/35156d3c1b7f88094e46034a8fff63fd_9.png)

In our Prometheus。Restart。And it gives a status， see if it really was， this is important too。



![](img/35156d3c1b7f88094e46034a8fff63fd_11.png)

Wait a little bit until tell the server reloads。To be a slave to the state， OK。

 the Discover labelbels file， let's look at the monitor here。

You see here it was changed without needing to be changed。There is our main file。Okay。

 so this is really cool， because we can change it without having to mess with the main file。

Using a little knowledge of regular expressions， it's not difficult to learn。

 but it's important in this case here。

![](img/35156d3c1b7f88094e46034a8fff63fd_13.png)

We can also use other types of regular expressions， for example， changing the final words。

For example， and change our rex here。Ah， we use the exact word that we want or that we are looking for。

We can filter only with Ig， which is also widely used in English。

So all the words that end with Iing leave it here in parentheses， asterisk， asterisk。And everything。

 that is anything that comes before and ends with the word in。In this case。

 I use the word monitoring， come to an agreement。She goes on this quest。

 so it's a way of being able to search。

![](img/35156d3c1b7f88094e46034a8fff63fd_15.png)

I'm going to change to monitor2， so it doesn't look too similar。

 so it was in monitorit to be changed 2。

![](img/35156d3c1b7f88094e46034a8fff63fd_17.png)

Monitor underline to right， the rest is the same as action replace。I already had it too。



![](img/35156d3c1b7f88094e46034a8fff63fd_19.png)

Alter， give a restart here。

![](img/35156d3c1b7f88094e46034a8fff63fd_21.png)

Let's see here now。Clear your browser cache。Here is Monit 2。We are seeing here。So that's it。

 so it's working， so Regx is interesting here in this case， or you can clean it。



![](img/35156d3c1b7f88094e46034a8fff63fd_23.png)

It's also a form too。You can use the whole version of our Regx。

 which is everything and clean to nothing。You can actually remove this tag this label here。

 let's say this label there， for example， Monitor2 will disappear here。



![](img/35156d3c1b7f88094e46034a8fff63fd_25.png)

Give it a restart again， change here。Every time you change the file。

 you have to restart our demon and clear my cache。Here is the file so we can change it。



![](img/35156d3c1b7f88094e46034a8fff63fd_27.png)

The strip here。It was missing here， so what was here is removed。Leave as empty label。

To remove the entire label， this little part was missing here。



![](img/35156d3c1b7f88094e46034a8fff63fd_29.png)

Sorry， just that part。Now yes， status， see if it's running correctly。Here we will open our file。

Here we removed our labels target。Has it been removed， all right， it's been supplied here。

Here remains discover labels。Okay， but what we are looking for is the labels target We are working with target labels。

 is that okay， so it's a way for you to be able to remove or even change the port here if you want to remove or change it。



![](img/35156d3c1b7f88094e46034a8fff63fd_31.png)

At the door。You can also do it here at replacementplacement。Let's change all ports to 8001。

Which contains target label address？This is where it gets interesting， take a replace action。

And leave Edwardwards like this。Let's change everything to 8001 here。Leave everything generic。

 and here leave it as a team。That is， we will change the port from 90 to 8001。



![](img/35156d3c1b7f88094e46034a8fff63fd_33.png)

Just that。

![](img/35156d3c1b7f88094e46034a8fff63fd_35.png)

Restar here is our service and we will clear our cache here。And open Monitor 8001 here。

 do you see here？Infrra 8001 changed the port， so to speak of our targets。



![](img/35156d3c1b7f88094e46034a8fff63fd_37.png)

Labels so it's a way for you to be able to change and move。Anyway， with this type of labels here。

 without having to touch the main files。

![](img/35156d3c1b7f88094e46034a8fff63fd_39.png)

So guys that's it if you like this class， any questions or doubts。

 you can take one of our courses Okay， I accept and see you later。



![](img/35156d3c1b7f88094e46034a8fff63fd_41.png)