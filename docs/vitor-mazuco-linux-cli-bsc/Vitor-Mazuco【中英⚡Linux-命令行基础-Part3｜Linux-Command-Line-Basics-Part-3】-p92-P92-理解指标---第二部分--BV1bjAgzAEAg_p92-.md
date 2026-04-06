# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p92-P92-理解指标---第二部分--BV1bjAgzAEAg_p92-

Hello to all students。Guys， another lesson here， this time we will continue talking about metrics。

 let's study a little about disks， the file systems are the disks here in our system。

 so I have here a Linux system on a Windows being monitored， so I'll use these too。

These two types of system So in Linux we will start with our file system。

 the metric they use fileile system， the name itself says， We have some interesting metrics here。

 let me find it here， here。

![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_1.png)

![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_2.png)

It starts here and goes all the way to here。We have our file system， I only have a single disk。

 it's a virtual machine， so if you have more than one， it will show you all of their types。

 the main ones are the disks you run， for example lot R，1， lot R，2， SDB， SDC， etc。



![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_4.png)

These are the discs you have， the rest are root partitions， mood partitions。Anyway。

 the main thing is the root partition， let's say。This is where most of the entire album is concentrated。

So here's the part where we have all these metrics here。



![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_6.png)

A lot of metrics。So we can see， but let's see the main thing here。

 let's go back here to our Prometheus in the expressions part。The main thing， for example。

 let's see what the difference is with our record。Let's see the full size， so let's see。

Here we will use the Note file system available bytes。Let's see the total value here。

But like I told you。The part is the most important， the S1。

And the most important part here is the root partition， which is this one here， the root partition。

We have the Bo partition and the run partition。Okay， the root partition。We have here about 40 gigs。

 44 gigabs our total value。Which is our main album？But you can exchange it for a for free。

 which is what is available。Mbys。Then press enterter here。Not much has changed；

 I have 44 gigabs of root partition available space here。

We also have it in Uni systemss in Linux we also have a reserved space， right。

 which is our root user that we have here。Which is this part here of our boot user？Sorry。

 from the boot partition。So it's a type of device that's also important。

 but it's always much smaller here。You can see it here Our number here is much smaller Well。

 continuing here we have other types of metrics too， which is available bytes or how much。

Is available okay， it's our files。We have the files which are basically the same thing。

It has the partitions and here are also our partitions。I only have one record， so I won't have much。

But you can also view it here in the free section as well。Can you visualize it too。

 not much has changed either， but there you go， that's okay。So let's also look at the discs。



![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_8.png)

We saw about the file system， let's see about disks， the records， people， it's called disk。



![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_10.png)

Go up a little bit more there， we also have a ton of metrics here。



![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_12.png)

It will end here， basically it starts here and ends here。



![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_14.png)

![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_15.png)

Here， basically， OK， there's a lot of stuff and I'm going to talk about everything here。

 about these metrics。

![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_17.png)

Okay， but the important thing is， for example， to visualize the number of input outputs in progress。

 right on our records， then he will show everyone here， for example。

 this one is one of the main ones， disc IoT Time second To。That's the main thing。The rest are discs。

 they are other types of partitions。So here 21 is the total value and disk is the number of IO。

We also have the number of bytes， if you want to see it in number of bytes。

 we can use this metric here， disc right time second， that is how much is written。

On disk per second here。So 29 there we have Ridge swapping R for Ridge， which is reading。

There is only one other value here。So I have more listening than reading and reading。

I'm 29 and I only have five readings。You can also use more interesting metrics for our records。

 for example， you can use it to calculate the disk input output usage also in rate mode。

An interesting metric per minute is here we have one or 10 minutes。See the graphs here。

 interesting to see from the graphs in 10 minutes。What has changed is that it has increased。

 it has decreased， you must have accessed here， set something up anyway。

 you can change it to two hours， but it's pretty low， right guys。No， it's no more than three。Okay。

 so there's a lot here。And we also have to calculate the average time for a reading input output。

For example， you can do this too， you can use it here。This metric here。

 the type of reading and writing。You can also later switch to writing as well。Here the。

All separate lot R here， but the rest isn't really important。Here our differentiation diminishes。

 hear the time。We don't have much。But it's here， look， the values。

For 10 minutes I don't have much data， it only improved for 60 minutes to see if it improves here。

So here it is， I just filter the value here by SA。So here it is， look。Isn't it？

It won't increase much if it doesn't exceed three。Okay， guys， that's it。On Windows systems。

 it is also a little different。

![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_19.png)

The name is logical disks， which he uses here。

![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_21.png)

This metric here is logical disk。

![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_23.png)

Do you see here？But the logic is the same， we will see the input output here， number of bytes。

 how much writing and reading， that kind of thing。O volume total。



![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_25.png)

O volume total， the amount of space available。It's basically the same thing， the logic is the same。

 then， in Windows for example， we will see the total size of the disks。

 then you use the logical disk bytes。In Windows， everything is in Windows， let's use C。

 which is the main thing in our Windows。Here you are， look at you。The C disk。

 if I have another record， you can put it here too。If you have other discs here。

 you can filter them as well， so I have 64 gigabytes here。Let me see here， look。

64 gigabtes Let's look at the graphs。 I don't think it will ever change。

 the disk is the same What really changes is the space。Let's separate disc C here， Volume C。

So here it is， look， it already gives you the metric， 64 gigabtes here。

 almost 65 gigs of disk is good。The size and free space。Free size then it changes。

 as you add more stuff， you will download more as the weather changes。We have 50 gigabytes here。

 so there's quite a lot， there is plenty of space available。

 so that's cool if you also want to filter the volume and volume decrease it here。

It seems to have decreased a lot， but it wasn't 50。35 for 50。33。It's not much， but it is decreasing。

 it usually decreases， how are you going to download downloading stuff if you have a database。

 these things， then it will always be。Decreasing trend and always decreasing。

It's a more interesting metric， for example， you can look for the average read and write requests on the disk as well。

It's also interesting。So you come here now， let's do some calculations here。

 AVG red on page red on disk。So you can see if the reading is too loud or writing。You can see it too。

Is this an average value or for example， C milk， which is the rate of right operations on the disk？

Hey， this one here you can see the peaks here。000 it gives a peak here， it gives another peak here。

 I think when I turn on the machine， when you turn on the machine。

 it gives some reading spikes and then everything is fine。And finally。

 let's try to calculate the total input output per second rate on the disk。So this part。

 this metric is also very interesting。It takes the total volume reading volume in the last two minutes。

And divide the sum here by the writing volume because you can read and write to a disk at the same time。

So this is， let's say the total operation that we call input output per seconds。

And the part that actually uses the most disk， so here you can see that the metric is very high。

 that I turned on the machine because it became unstable， if it is too high。

 if it is constantly high， you can tell which disk is being used the most or the least。

Used from reading and writing generally if you are using a database， generally。

 uses a lot of databases and uses a lot of reading and writing that is always writing anyway or。

Some kind of bank backup images， anyway， these things also consume a lot of reading and。HD writing。



![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_27.png)

So guys， that's it。These are simple metrics that we can use， but we have many others。

 you can view it here， you won't use all of them， most likely because there are so many。



![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_29.png)

![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_30.png)

You use the most important metrics and filter the part you need。



![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_32.png)

So guys， that's it， if you liked it， any questions or queries， you can ask them on the forum。

Of our course， so that's it， see you later。

![](img/d8ba963b0ce3a888220e4ee4f2d7f13d_34.png)