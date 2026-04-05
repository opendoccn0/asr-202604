# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p200-P200-限制硬件使用--BV1QMAgzBE2F_p200-

Hello to all students。Well， in this class today， we are going to study about hardware limitations。

 or at least we are going to study about them。A minimum value and a maximum value for our containers。

And we work with hardware limitations。We are basically working with two types of resources that are most common。

 which are CPUU usage and usage of RAM memory， these two are the main ones that we use on our podium in our container。

 there are others too， like networks， but with bandwidth。But these two are the main ones。

 and what are we going to see today？So we basically have two types of， let's say， requests。

 two types of metrics。People use it， one is the request， that is。

 it is the minimum that is needed to be able to run that container。So if， for example， I define。

 then I need my application， which is the container to need。From 146 to 150 mebytes of memory。

So that's the bare minimum， so it would be in the requests part， and my limit， that is。

 it cannot exceed the same application， the same container cannot exceed。For example。

 here in our example， 256 megabytes。An example here， so we have a minimum value that it has to use。

 otherwise it won't work correctly。And we can also set a maximum value。It's the limit。

 the limit that is here in English， which is the maximum value。

You may or may not put it if you don't put it in， he'll use as much as that。That container of ours。

 as much as that one has。So it is recommended to do this because you can violate the efficiency and it can mess up and crash your machine。

So is it always good to always set a minimum value of how much。

 at least he has to use it is the maximum value， OK， so this is our X， this is our limit。

How would it look in the division？We usually use a lot in the same container。So， for example。

 we have here a container named XPTO。It goes around whatever he has at all。

 Our container has two CPU bodies， so he used two bodies in total and we have here a can。

 a can with a value of number one。Okay， he can do that。He has our breakfast are required， that is。

 it needs at least 05 course to run。But if he only has one， he can。In just one container。

 he will use everything。So he will use both bodies if he wants。If he doesn't have the limit。

 obviously。So he'll use it all if it only has a single pod。

 if I have two pods in the same container is not our same container。If he has both pots。

 then our container has the same amount of CPU， so this here will never happen。Will change。

So here are two pots and ours is one。When we require it， it continues to be 05 cores。

 but it will use or it can use a maximum of1。So here we have two he will divide one here into one here。

 so if he wants to use one， he uses up to a maximum of one and the other。

 also at most one they both have the same Minecraft 0505 with two pots in the same container。

 if you have more than that， if you have， for example， three pots， then you divide it again。

 divide it equally。At most 0006006h30 of color in each one， but the minimum still remains at 05。

Our container is the same， there are two bodies in total， and if I have four， it will be the limit。

So the requested 05 is the maximum， 05， so it won't exceed the value。So with two cuts here I use。

 if it's more than that， you won't be able to climb because division will not be able to increase the number of colors in your container as a whole。

 so this is a way for us to be able to limit and have a better guarantee of application here in our container。

And we can also use a limit to be able to limit here。



![](img/6b918d8d5035f9e30b9c437c2f7b4dd1_1.png)

So what would it look like， let's create a file here。So we can see and study。

Then open our official note。

![](img/6b918d8d5035f9e30b9c437c2f7b4dd1_3.png)

Here are all the examples we are going to use here。



![](img/6b918d8d5035f9e30b9c437c2f7b4dd1_5.png)

But let's create a new one here。I'm going to call it the run pod， which is the name of our pan。

 our pod that we're going to use。So I'll leave it as I created it here， so here we have our spec。

Let's call our container。It's our image。The same thing， we have our resources。

 this is where our resources come in。We will use it， so let's create a line here calledCashes。

And it doesn't need our identification， take care， so this name of ours is inside our container。

Remember this， So our crashes， that is， when we are going to request， there is CPUU 05 here。

It's our memory of minus 128。So this is it， folks， R crash。

 remembering that the crash is how much is required， that it is， how much at least I must have。

To be able to run my application， if you don't have this below， you won't be able to run it。😡。

A minimum guarantee that we have。Then we finish with our other configurations that we have already used in previous classes。

Nothing new is the door， our protocol。What matters is this， right？

So we defined our resources in our request， we do not place any type of limit， that is。

 it has no limitations， the limitation will be our Kubernetes in general。

 when he has it and we can do it。So this is a way for us to be able to limit it here and not guarantee it。

The minimum resource for us， so we take it and guarantee it。If you have some kind of resource limit。

 we will create another file here called Where You Can Save。"，Limit。

 just so we can learn what it would look like。Let me put ours here in our commented header so we can see it。

So we're going to request 12805 per core， and we're going to limit it to a maximum of 256。

 itss ACU core。Then we will have our limitation that we will want to use。

Let's go back here to our resources， which is where we left off until now。

The same thing is in the image core。It doesn't matter here。

 we've already studied the sources and the new features， so it'll be the same thing。

Our Warcraft here will be CPU 500。In other words， the same thing we did in the previous example and the 128 megamemory will be maintained。

No minimum。There's the news。We define our limit。It's the least， and the limit is the maximum， again。

 CPU， a core。Because Rcan is 256 megabytes of memory。So this is a way we can use it。

And we finish with ports and with the port the name of our protocol。So guys。

 this is our class for today。The minimum requests is the maximum it will use。

 so here is our hardware limitation that we have。So that's the main thing， Okay， it's CPU and memory。

 So these are the main ones of our containers； there are others that we can use。

 but we will study them later。

![](img/6b918d8d5035f9e30b9c437c2f7b4dd1_7.png)

About other types of subjects， but let's work with the basics。This is important。

Our pots C If you need to divide， it divides equally here， automatically。

 without going beyond our core here。

![](img/6b918d8d5035f9e30b9c437c2f7b4dd1_9.png)

![](img/6b918d8d5035f9e30b9c437c2f7b4dd1_10.png)

So guys， that's it， so I hope you liked it。In the next class。

 we will study another concept and we will bring together everything we saw on the subject。

And see and practice how it works or how everything will be okay， so that's it， hugs to everyone。



![](img/6b918d8d5035f9e30b9c437c2f7b4dd1_12.png)