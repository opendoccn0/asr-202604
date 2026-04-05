# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p187-P187-实现多服务--BV1QMAgzBE2F_p187-

Hello to all students。Well， in this class we are going to implement a multiservice。

 but this time with green。Machine， we did this very similarly to our Docker compose。In past classes。

 but this time we will use basically the same logic， only our Docker machine with all。

Our swarm in short， with all our pools， with ours for the machines running here。So we can continue。

 see if you are really configured here in the leader part， if the leader is in our node 1， C。

If we have other managers， such as node 2 and node 3， so we can configure them here。

And we're going to set up a database for our volume and several web applications so we can create them。

Three replicas in fact web applications so we can actually create 1H1 more powerful configuration。

By Docker So， having done that， we did this in the previous classes。

 let's go into our node1 here and create one more type of file， a stack file。

So let's SSH into a Docker Mach SSH node1 so we can enter it or enter inside it。

Let's create a file here called PaStack1。Be careful with indentation。

Be careful with your copy and paste， I will make the download available for you。To get this right。

 we're going to use Path Vim Text editorit。Let's give it here， let's insert it here。Be very careful。

 because one more space， one less space， he won't be able to configure it。Okay。

 so here there have to be three spaces， here there have to be two。

Here you also have to have two spaces， anyway， be careful with your identification。

Blank spaces otherwise it will give an error。You won't be able to configure it。

 much less implement it。It's very simple， basically we have a rule of three here。

 we have three configurations here for our web configuration， and one for our DB for our bank。

Of data here is an image so we can do some simpler tests here。

The database is here for our PT Network web Networks application。The same network。

 obviously Port 3000 it will run on port 3000； here our volume is data。

We will work with this type of volume， here we are going to work with a post， actually。

So our database here will be Postgress and our web will be our E manualual engine。

If I'm not mistaken， it is being used okay， so once that's done， we can work with any image。

I'm going to work with this image here because it's a ready image。

 we've already worked on this version in previous classes， so here we're going to do the same thing。

So there's no secret here。Just save and exit again。Before you go out。

 be very careful with your temptations， look carefully， open my file in an IDE that you like。

 a visual studio in short， an IDE。Your preference and let's roll。



![](img/f08f9d868cdfc6754f86a8631cf657da_1.png)

Let's do a deployment Docker stack deployment is let's run our file so we can create it。

It will create our DB and not on our web。He will create it or he will overlay it if it already exists。



![](img/f08f9d868cdfc6754f86a8631cf657da_3.png)

So if he already has an update， he will create it for us。



![](img/f08f9d868cdfc6754f86a8631cf657da_5.png)

If you want a list， you can use the same Docker PS command and we will change our paths， so see。



![](img/f08f9d868cdfc6754f86a8631cf657da_7.png)

If it is running successfully， there are 6， so1，2，3，4，5，5，23。So it's  one， two，3，4，5，6。

So to be able to create our deployment， to be able to configure it as I already had another one。

 so we have here just1，2，3， for running which would be3， a database and4。

We can configure it here so that our web application is also running smoothly。

So guys that's it Now let's do a test here to see how it works so we can see if it's really working。

As expected， test our application， which is a simulation of a browser， it's like Port 3000。

See if it's working here。Our HTML header is actually working。

 and we have here a call message with Tner that。Is being delivered。

Since we have three containers or replicas， then you can see the ID。



![](img/f08f9d868cdfc6754f86a8631cf657da_9.png)

If you run it again， it will probably be different。Do you see here。

 so your container swarm is now fully operational。It is already being delivered。

 this is where our balancing is done on our network。



![](img/f08f9d868cdfc6754f86a8631cf657da_11.png)

You can see here which container was delivered by ID。27， take a look at our setup here。



![](img/f08f9d868cdfc6754f86a8631cf657da_13.png)

Let me see what it is。So here we have our container， but it's one of those that were delivered。



![](img/f08f9d868cdfc6754f86a8631cf657da_15.png)

Okay， you can see that it was different before， that it has changed here too。

 our ID and every time you release a kill， a different container will appear here。



![](img/f08f9d868cdfc6754f86a8631cf657da_17.png)

Okay， so you can see here。

![](img/f08f9d868cdfc6754f86a8631cf657da_19.png)

It was repeated here， 27D Fi 27D here and 99 and 99 here。So it's well balanced。



![](img/f08f9d868cdfc6754f86a8631cf657da_21.png)

It's very different， and if configured successfully。If you want to remove Rs。

 our creation can run theEm Pas command。

![](img/f08f9d868cdfc6754f86a8631cf657da_23.png)

It will remove everything， remove the services， the database， both web and your network。

 we created everything well。So guys， that's it。I hope you enjoyed it。

 so it's quite simple in order for us to create our entire configuration is already fully operational。

 so you can create your applications， configure yours， your images and everything else， that's fine。

 so that's it Hus to everyone。

![](img/f08f9d868cdfc6754f86a8631cf657da_25.png)