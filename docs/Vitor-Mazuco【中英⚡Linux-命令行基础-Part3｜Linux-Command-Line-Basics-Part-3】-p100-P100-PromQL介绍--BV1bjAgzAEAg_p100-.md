# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p100-P100-PromQL介绍--BV1bjAgzAEAg_p100-

Hello， all students。 How are you。Guys， another class。

 this time we're going to talk about how studying the basics is a brief introduction to PromQL。

 what would be the Prometheus query language？It provides the ability to do all kinds of aggregations。

 analyses and arithmetics， allowing that you understand the best about the performance of your monitored systems using from your。

Mets So in these classes we will study it a little more in depth；

 we've already talked about some things in previous classes， in short about metrics in this class。

 let's go。In these classes we will delve a little deeper into what this PromQL would be Okay。

 so in this class we're going to reuse our server， our Prometheus。

We are monitoring and we will also use our Note Explorer， which is our Linux basically。

But you can also switch to a Windows system if you want， there's no problem。

But then you have to make your own adaptations regarding the names of the metrics， we will use them。

Well， let's start here with the notions of queries of simple aggregations。

So let's work with the most useful metrics we can use。So let's start with the gauge。

Gages measure a momentary instantaneous state； that is。

 it is just a number that is always alternating。I always changing and usually when you aggregate them。

 that is， when you add them up， you want to get some kind of。Result， be it a sum， an average。

 a minimum value or some maximum value。So let's use this metric， for example。

 from our file system of our size bytes。So let's use this metric here。

 we already studied it in the last class， node file system。Here the size is bytes of size size。

Here is this metric here。So basically it informs， as we already said in the last class。

 it informs the size of each one of your mounted file systems and has some tags。Let's see here。

 shallll we execute， here we have some tags， for example， we have the FS type。

 we have the mountpoint， our mount point。Among others， like our device OK， so we can calculate。

 for example， the total size of a file system on each machine。So how would we do this。

 we would use the sum metric， which is sum。That this word here look。The name itself says it all。

 and we're going to do the sum， excluding some metrics， excluding some tags， some labels。

What are these labels， it could be the word device， it could be the word mouth mouthpoint。

 which would be our mouthpoint。Or even RFFS type， which would be the system type。

So we can add this up here， excluding several things。So we will have a different sum。

 we will have a sum of ours， of our records。Let's sayto， and by machine， OK。

 the word sow without does this， it excludes some tags。So here we go then device。

 let's remove our device here， it already fills in the device， our FS type comma and the Mount point。

Which is the Mount point？And here it opens and closes parentheses。All done， so let's run。

Then only our instance and our job will be left， in other words， we will only show all， all of our。

 let's say， HDDs。All our storage and our machine。So we're going to do the whole sum。

Let's add it all up， excluding any of our tags that came up here。

Almost 50 gigs right guys Listen here， there are the graphs here too。

 it has basically 50 gigabytes of space。So this is our very common type of metric。Okay。

 there's a very simple type of metric， but not just one type of metric。

We have other types of results。We can go further and remove the instance label as well。Here， look。

 we can come here instance and execute the value is the same。

The value remains the same and are compared to our other type of metric。

But the approach is interesting。We can do it in a very interesting way。And then we just add our face。

 our entire job。Well， let's see here another type of approach would be Max。The maximum value。

 so would Max tell you the largest size of which it is or would it be the largest size of our system？

So let's remove the sum here and put the maximum value max without。

Let's keep the tags in our device FS type Mountpoint labels here。Let's remove the instance。

 just the mount point in the node， and the node says size bytes will remain。

Let's run here then some results are basically the same。But since we only have a single job。

 then not much will change。But we also have the maximum value here too。

So we're not just limited to adding metrics。We also have another type of metric， which is a VG。

 which would be our values。Average。So how can we use it。

 let's use the average average value of an open scriptor across all our jobs description。

If you don't know about opening a file that we have in our system， then let's use。

The AVG command that calculates the average also without that is， without any labels or tags。

Let's delete our instance。Instance and job。Okay， let's open it here。

 let's monitor the processes system。Let me see here process open。

Let me put here processessses underline OpenFDS。Okay， I know you don't know。

 then you search for the description here in your space on Google。So you know what it is All right。

 so let's see here and run it。19， yes。Come on here， Wow， an average value。

 and with that we can find the average value of our description of R。Prometheus。

It's also a way for us to use， so we use here the maximum average sum value and you can also。

Work with the minimum value as well， depending on the metric you are going to use here well。

 now let's look at our counter， which is a counter and a type of metric used so that we can。

Track the count of events or occurrences of a particular event over time or over a period of time。

Certain time， it is very useful， for example， so you can monitor the amount of。

From numbers of results that increase progressively， progressively， for example。

 the number of web requests received by a server， then the value of its metrics。

 they are displayed there in the metrics and are the total since the beginning of our monitoring。

But this total value is not very useful because what we really need is how much it increases in a。

Certain time， for example， how much it increases per second or per minute anyway。

So it's important for us to know how much it increases。And for this we use our method calledrate。

 although the functions in crisis in the rate。You can also use rate or increase。

So these are also other metrics as well。We can use it， so let's start with an example。

 let's calculate the amount of network traffic received per second on a network interface anyway。

 by our host， so let's use the rate command here。No network brackets。Let's go to our network。

 the receiver。Bates total。This one right here in brackets。Five minutes。

 five minutes for people to see。And execute So here Look5 me it would be to provide the rate of five minutes of data。

 that is， the value returned as an average of the last。Five minutes。

 and the values here are not integers。So the rate generally she observes one。A sample， so to speak。

 is a sampling and it does not align perfectly with whole numbers。

So there may be an estimate and with that the value is broken， but that doesn't really matter。

The important thing is that we can more or less know what the most real value possible is。

 so to speak。The part of our graph you can also see that it remains stable here。

 the value because I'm not moving it。A lot on our server。

 so it stays stable with this kind of command。So our rate is a type of gauge， so to speak。

The aggregations that apply to are other meters。Okay。

 we use the metric here from our network receiver。It has a label here， let's go back here。Below。

 the is the name of your host network interfaces。So you can have more than one， you can have one。

  two， three， whatever if you want， so if you add them up。

 we will get the total received per machine Okay， so let's do the sum here。

So leave our command rate here。Let's leave it here and let's use the sum， that is 100。

Open parentheses here and use the word device， which is our network interfaces。Put it here。

Put it here in parentheses too。And close here， there are two。So with that。

 let's add up the total value of all the interfaces。Including the local interface。

 local and other network interfaces。If you have it。

 then you will be able to add up the amount of network bandwidth per machine itself that we。

Can do this kind of sum。So guys， that's it， okay， today's class was a basic class。Let's go。

 we work here with basically simple aggregations， with sums in short， simple using specifically。

The word without， that is excluding some types of labels。

Excluding some types of tags here in our metrics that we work with in our Prometheus。

So guys that's it， I hope you enjoyed it， we will continue talking about this in the next classes。

 it's just the basics really， and that's it， so see you later。



![](img/6d60515deae06f96ce7bb148892a3be1_1.png)

![](img/6d60515deae06f96ce7bb148892a3be1_2.png)