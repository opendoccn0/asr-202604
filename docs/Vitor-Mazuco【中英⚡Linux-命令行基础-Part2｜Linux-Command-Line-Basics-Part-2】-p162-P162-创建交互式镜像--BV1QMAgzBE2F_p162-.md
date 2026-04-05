# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p162-P162-创建交互式镜像--BV1QMAgzBE2F_p162-

Well， everyone， we're continuing our class。 Let's work on creating interactive images。In our docker。

So the first thing we do when we create a custom image is to build a container in a way。

More interactive again。We create a base image that we want to use as a model and then run a container inside it。

So how does it work here？Let's work with our Alpine Linux that we saw earlier。

So we can create a version， as we already said。We also have a specific version if we want version 3。

10， we can rename the name or sample here and enter the line of that Docker。

So we're going to tapap containertain where we're going to download it。

We don't have it here as a download。So here we downloaded a specific version of that image。

In this case， it was version 3。10， and then we went into his kitchen。

Sish so we ran our container interactively and our TTU our terminal。

Using the minus parameter we configured here。So we renamed it sample。And our name parameter。

 and then we enter our configuration here。If you want to run some type of command inside its shell。

 we are inside it。Use an APK update， which is the default updateate command。



![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_1.png)

You can see that it will work。Here it is working correctly and it can run normally。



![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_3.png)

If you want to ping as well， the normal p command will also work here。



![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_5.png)

Also correct， and to exit， just make an edit， All right， we've exited our Docker。

If we want to list all our Docker containers， we can also do that。The SLS minus the GP。

People can filter remembering that we use this for regular expressions， simple commands。

 so here's our setup。We can visualize in case we want to see what has changed in our container in relation to。

In the image of the base， so to speak， we can use the DF command that we can use our Docker simpleple command。



![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_7.png)

![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_8.png)

And we have here some options and some letters， as you can see here。

The letter C is a letter from Change， right， which was change。



![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_10.png)

We have it here too， we also have， possibly you can find a letter A which would be deleted files as well。



![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_12.png)

And the A stands for added。So here we don't even have a letter D here。

 but we have the letter A and C。

![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_14.png)

So C becomes change In other words， there is a changed file； OM means an added file in the letter D。

 if it appears is a deleted file。

![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_16.png)

![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_17.png)

![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_18.png)

A file removed。And with that， we can also use our Docker community so we can persist these changes。

And create a new image from it。So how does it work here in our Docker container commitm command？



![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_20.png)

Okay， here's the difference。And here is the name of our sample， Alpine。

This command specifies that a new image will be called。We're actually going to rename it。

We even have one of these here。Wow， this transaction of ours， right， let's put it that way。

 what does the image of the newly generated image correspond to？If you want to view it。

 run the Docker imageage list command again。

![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_22.png)

You can see it listed here。

![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_24.png)

Including his size。Knowing that our greatest of all is the master himself。

The others are lighter and calmer。

![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_26.png)

So this is our image here。Our ID here change。

![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_28.png)

We can visualize everything well if we want to use， for example。

 our personalized image that was built， we can use our history， if you want to see his history。

 you can view it here。

![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_30.png)

![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_31.png)

Here is our image。Ours are hash and are created by。How was it created and where was he raised？

It is also another configuration option， also our doc。So guys， I hope you liked this。

So this is some history here， a simple one， a very simple manipulation lesson。

 creating interactive images so we can change and modify， in short， our Docker and any other。



![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_33.png)

What type of question can you ask on our course forum？



![](img/9fb4ce90e185144b3955aaa6eb6c6fb1_35.png)

Hugs to everyone。