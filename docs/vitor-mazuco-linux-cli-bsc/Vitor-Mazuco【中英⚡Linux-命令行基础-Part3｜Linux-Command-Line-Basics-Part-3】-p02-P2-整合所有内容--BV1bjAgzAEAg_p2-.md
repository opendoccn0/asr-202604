# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p02-P2-整合所有内容--BV1bjAgzAEAg_p2-

Hello to all students。Well， in this class today， we are going to bring together everything we have done in previous classes。

 such as。Our container images will use NFS。We will also use live on social media。

Let's also use the hardware constraints and create our own you can leave it to him in practice。

 so let's see here create a new file， you can put whatever name you want， but it's full name。



![](img/254fbe33b701f2fd2d966a94ecd4b6bc_1.png)

It's more or less， and the name will be this one。The guard can complete。

It means here it will be complete。

![](img/254fbe33b701f2fd2d966a94ecd4b6bc_3.png)

Let's have everything completely complete here， our configuration， and we'll put our ours here。Cdes。

Let's start now with our NR NFS Vol type。So far we saw in the last class that this is the type of configuration we are going to use remembering that it has to be on the local server。

 there is a configuration that was not shown， but in the Linux section for you to leave your system online。

And leave it in the folder on the path， exports any type of other machine。Everything is fine here。

Our containers will use the guard image， even if there is no new feature and we will configure our。

Doors。Configured default container port 8080。The protocol is the name HTTP is our protocol and would be TCP。

So far we have seen and in the resources field， we will limit here what we have already seen as well that。

Hardware limitation， CPU and RA are the two main ones； let's configure our requests。

 which is our minimum value， so we can work。We see that too， that is， the least we can do here。

Our CPU containers have at least half a core。And at least 128 megabytes of memory。The least。

But there is no limit， it is not mandatory， we've already talked about this too。

 but it's always good to limit yourself， so as not to crash everything so as not to crash the whole machine。

 so it's always good to put the minimum value and the maximum value limit。

Then you put a single core CPU and 256 megabytes of memory here。We've already seen the basics。

Volume mounts， in other words， where does he go， it will persist to prevent data from being deleted。

 go to data in the data directory。Remembering that the root volume mounts， so to speak is this one。

Our NFS will be in the data directory， so we will give it a name of data and save all the data。

And let's configure ours so we can configure and view its status。

Monitor the part of whether or not it is working。Let's use the HTTP get function。

Let's see our Elf page here that we opened and did the tests。

Port 8080 and we will configure here the initial delay second 55 halves are timeout one second period。

T0 halves is the root trans， that is， the maximum failure we will tolerate is 3 and it will restart。

And the rednecks too， via HTTPHTTP get。This is the path you will use， it's ready on port 8080。Oops。

 it's the same initial delay 30 halves tolerance settings。

A maximum of one time out and a maximum period of 10 and three attempts。

 which is what we want to limit。3，3， three failures at most， then he goes and restarts our container。

 so let's see here。

![](img/254fbe33b701f2fd2d966a94ecd4b6bc_5.png)

If there is any kind of can delete it， people， I will have to create it again。Great。

 let's create our container here， use a CTL apply， and then a get to be able to view it。Restar zero。

 right， we didn't do anything， it was created six seconds ago。

And we can use our describe to see how we don't have ours。Our NFS will give an error here。

That he doesn't have it， but it's okay。The important thing is that you create the file and see how it was made。

Let's see here in our script we can see。Here we have our image， Port configured our settings。

Limits At most one core and 206 megabytes of memory。But at least half core。

It's at least 128 so we can test it。We will even use both of them on live。The original alavo is here。

V HTTP get here is the type of address。Here are the IPV4 IPV6 addresses that do not matter；

 the important thing is to show whether these two pages are working correctly。Delay of5 halves here。

 not maximum 30 halves； it is even tolerable at most a second period of 10 halves。

If you only have one successful one， that's great， and if not， three failures。

We defined three failures there， otherwise it will restart and it will be able to see everything fine。

The volumes they are reading。Here we have the data， we configured it in our date frame。

He has to read and he has to write and take the red light。

So you have to have at least these permissions， when you create an NFS server。

 you have to make sure that it actually。They have both these read and write permissions。

Here is part of the red right， the conditions are also important。Our setup here， the volume type。

We are going to use NFS in here as our server， IP address， or DNS。Anyway。

 it doesn't matter what pathth export is， where will each of our volume settings be configured？

And that's it， so here is everything configured in our configuration。

 so we put together all the content we saw in past classes into a single file so we could configure。

Remembering that this is just an example。We will have several other options。

 several other configurations that we will make throughout our classes。So guys， that's it。

 Have you enjoyed it and let's stop in the next class。



![](img/254fbe33b701f2fd2d966a94ecd4b6bc_7.png)