# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p06-P6-ReplicaSets--BV1bjAgzAEAg_p6-

Hello to all students。Well， in today's class， we're going to show you how to study a little more about the concept of reapplication set。

Here we are Kubernetes and here we are for you what is the purpose of creating replicas。

 we've already talked about it in previous classes， we've already shown some configurations。

 but we're going to focus on this one。Resource type Basically there are three topics that help us work with replicas。

The goal is redundancy。We have multiple instances running。We can have better fault tolerance。

We have the scale part there。So this affects many instances。With several replicas。

 this will increase our requests， which are handled by the application or the database。Anyway。

 for the Kubernetes that you for the image。What you are going to use and its distribution。

In other words， we can deal with it。If you have multiple replicas with multiple processing parts。

 then these are the three pillars。We can use replica 7 here in our Kubernetes。

And how this will make it much easier for us to use multiple replicas in our pods。

 because it is this that。Manaages the powders in our cluster。

And it also ensures that all types as well as their quantities are running throughout。



![](img/6c31ef44fe94b723a1c5d1b9153613e8_1.png)

The time。And how it basically works。Basically， it is defined in the fields in the selector command。

 which will specify how to identify the points he can acquire。

 the number of replicas we have already seen in past classes in relation to this。

So we can show a number indicating how many points he should maintain。

It's a template that is our manifest that specifies what newPod's data it should or shouldn't create。

So basically our replica can create and delete as needed the desired number。That is scale。

 scale general。So we can increase， we can decrease， and we will also show you how this works。

So basically we have to create a manifesto in the format。So that's exactly the basics。

So let's create a new file here， let's call it basicic replica。Here we can test here in our file。

 createate here in our file。So it will basically look the same。

What will change Let's change our API version and hear our kind。That is the replica set type。

 we've already seen some classes， but in this class we'll create a manifest with the replica configuration set。

Here you will have R， our metadata and that no difference has the lips。

The name you want to put and that are in the spec part specify。

Here's the news you're going to put as a replica。We already saw a replica in the last class。

 then you have to put the numbering you want to be used。You can see it here in my own archive。

On my ID， it already shows you here in a different color。But this one here。

 this replica business is the number of replicas we have。And the name is important too。

Our metadata here is a unique name that should be written correctly in our spec。

To know the number of pots， the number of replicas that we are going to use。

 so in this case it will be one。We'll change this layer to show you。

Then the rest will be the selector， it will be the image， it will be but our lips， after all。

 are different。News information。We've already seen this in relation to past classes。

So the most important part here is this part here replicate the number and name， so we can use it。

 so this has to be a unique name， if it's the same name， it will obviously make a difference。

 it will even an error when you go to create Kubernetes， then that's it。Now let's save it here。

 remembering to create it correctly。Regarding spacing， be careful， use an IDE for this。

 we always recommend it。So we're going to show you again， always use an IDE which is our terminal。

 press CTL， press applyly。

![](img/6c31ef44fe94b723a1c5d1b9153613e8_3.png)

Apply Mayos F， it is the name of our file which is basic。Reply we can cure here on Line 11。



![](img/6c31ef44fe94b723a1c5d1b9153613e8_5.png)

Our spec is a mistake here。Let me copy it here again it was a copy and paste error Is there any way to cause a problem it causes a lot of problems so let's see Now yes。

 I'm back here I created it's a copy and paste error， it's a spacing error， which is dangerous。

 as I said。

![](img/6c31ef44fe94b723a1c5d1b9153613e8_7.png)

![](img/6c31ef44fe94b723a1c5d1b9153613e8_8.png)

![](img/6c31ef44fe94b723a1c5d1b9153613e8_9.png)

So here we have your creation。It gives an apply minus F and is then created。

Remembering that with this we can see all of our controllers in our set and see if any。

Type of can be executed， so give us a club here， CTL。

 so we can see Getpots has also used this same command。We can execute。Look here。

 we have our guards arts here being created。I only created one。

 I think the other was created in the other； it must be some other type of configuration that I must have created here。

But anyway， I just created one here and we can see the details too。So if you want to see the details。

 use the cubeB CTL describe Command RS， which is our replica。And our name with art。

If we can visualize in more detail， that is also a very important part。Here we have our pot。

Here we have two pots being created in our configuration and replicas。We have two status spots。

We have two， two running， none。We have two and two children，000 ugly。We have our lips。

 which are our labels that we have already seen in previous classes， so here it's the same thing。

 here are the images of our container。The image that was used， port and volume conversions。

 we didn't do that， okay， we didn't do that because of our class。



![](img/6c31ef44fe94b723a1c5d1b9153613e8_11.png)

![](img/6c31ef44fe94b723a1c5d1b9153613e8_12.png)

So we are focusing on replicas。But it's the same thing， we did it in the past classes。

 so we can find ours。This， this our replica by command Peello by our label。Through the app。

 for example。Through our selector app。So what would it be like here？The command is our pod。

We could filter our app guard so we can filter it here。So with that we have all of ours。

So here we have our running status and everything， we also can't fight for our app。

And we can still change our scale。Something we also talked about。

 so the command is the CTL Club that we use command scale replicate sets。Name it whatever you want。

 in this case it is the court， so try filtering by name so we can scale or increase or decrease。

Therefore， replica is equal to 5， for example。So when you put that in。

 you increased the number of replicas； We no longer have just one， we now have five。



![](img/6c31ef44fe94b723a1c5d1b9153613e8_14.png)

![](img/6c31ef44fe94b723a1c5d1b9153613e8_15.png)

Let's see here in our Get pod。It increased to5。They are all running。If we look here in our describe。

 we can see that we have five here。Do you see the five forum， we've changed it to5 for our events。

So it's really important for us to visualize this too。

We have here all our successfully created replicas， R 512，345。

And here we can also reduce the time that was created， do you have that？

So we can come here and reapply for one， for example。But then we changed it from five to one here。

 it didn't decrease。Do you see just one？Let's see。If we can see how our replica is being rolled。

This is a way for us to show you what it would look like。



![](img/6c31ef44fe94b723a1c5d1b9153613e8_17.png)

Remembering that it is better for us to change here in our archive。

It is always important to make this type of change。😡。



![](img/6c31ef44fe94b723a1c5d1b9153613e8_19.png)

So， for example， instead of editing it yourself via the command line， which is faster？

But it's not the most ideal， let's say。

![](img/6c31ef44fe94b723a1c5d1b9153613e8_21.png)

As you change our file by our manifest。

![](img/6c31ef44fe94b723a1c5d1b9153613e8_23.png)

So you come here and edit 5， for example， save and apply。There's the apply。



![](img/6c31ef44fe94b723a1c5d1b9153613e8_25.png)

And with that we can view our posts 1，2，3，4，5。

![](img/6c31ef44fe94b723a1c5d1b9153613e8_27.png)

It was the numbering that we created。That's how we created it。So with this。

 we can also scale automatically using WP。HPA， which is a way of defining how much hardware we can use。

This is also a very cool definition that is even in a command called Autoscale。



![](img/6c31ef44fe94b723a1c5d1b9153613e8_29.png)

I'll show you here。Hey， this is the one， the high command here。

It is very interesting because with it we can use a high level climbing set。Of replication。

 so you can define the amount of CPU， the number of replicas you want， the minimum number。



![](img/6c31ef44fe94b723a1c5d1b9153613e8_31.png)

The maximum number So for example， let's use here， let's set the hardware to a defined CPUU utilization of 80%。

And the number of replicas between2 and5 as needed。So we use the KIB CTL command Loll。

So our quad replica， which would be our name， we define the minimum number here， for example。

2 and the maximum number， for example， 4 is the CPU percentage of， for example， 80%。

And we can create our own creations。I've already created it here before， but it's okay。

 We can visualize it with our get A WH PA。With that， we have our room here。Do you see here？

So we have one here， two at least。Maximum4 what I was raised with the maximum 5 maximum 5 replicas。

 so I've already created this type of high level replica here too， so we can visualize it。



![](img/6c31ef44fe94b723a1c5d1b9153613e8_33.png)

There are several other types of percentage here， but the main ones are these。

These are the main ones， which is the minimum maximum in the percentage CPU。

These are the most important parameters when working with high scare。But like I said。

 it's always good to work。Study the official documentation so we can deal with this from here。

 so now let's move on to the removal part。

![](img/6c31ef44fe94b723a1c5d1b9153613e8_35.png)

Very simple。I use the deletete command。Is the cowardly name。And if you want to see。

 you can use Getpots to see if it's gone。Here it's at the end， sometimes it takes a little while。

Until it disappears， so it takes a few seconds here or minutes。But it's already closing Okay。

 I'm not done， then in case you pick it up again now yes， now it's gone， see。

 sometimes it takes a little while， this is normal here。And we can also use Cascade。Orphan。

We can create， so let me create it again here。Let me get it from Getpots。So we use this option。

 our orphan cascade， because with it we can remove the replicas。Set， but do not remove the posts。

So it's a little bit easier way， then we leave our application with this type。

 which is easier to deal with， we can remove it。One is to filter the right part and not the pots。

All right， so guys， remember that this class here is very interesting。

 it is the summary again of our replica and show that the application is more robust and with the use of failover。

Autoomatically。So imagine how many nodes there are， we saw there in the first classes。

 our replica was also bigger， so they have to spread out， right？As you have more nodes there。

So this increases the security of your application is much more robust and much more secure okay。

 then guys， that's it， if you need anything， always go to the official website to you。



![](img/6c31ef44fe94b723a1c5d1b9153613e8_37.png)

![](img/6c31ef44fe94b723a1c5d1b9153613e8_38.png)

The link is there regarding the helmet， it's always good to study it and let's see other classes regarding this type of subject All right。

 so that's it down with everyone。

![](img/6c31ef44fe94b723a1c5d1b9153613e8_40.png)