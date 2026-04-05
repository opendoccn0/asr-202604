# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p185-P185-在VirtualBox中创建本地Swarm--BV1QMAgzBE2F_p185-

Hello to all students。 How are you all Well， in this class， we will work with our Docker swarm。

But we will work locally， that is， we will create our own pool of。

Machines using the virtual box driver。We will not necessarily use virtual B on our machine。

 but rather the virtualization driver。On our Linux machine。

 so remember that you have to have virtual box installed on your Linux。



![](img/82516d0d5094acf8359e0b377b5a95cd_1.png)

In my case， it was Uuntu。To install， just runApp installs Virual box Okay， that's enough。

Then run the command on your Uuntu or Deian apppt installstall virtual box If you are in Santos。

 here are some documentation so you can install it on other types of devices。



![](img/82516d0d5094acf8359e0b377b5a95cd_3.png)

For example 908 can you download the RPM file and install it or just runYum install as well？

You can also install it using Inall Virtual box as well。



![](img/82516d0d5094acf8359e0b377b5a95cd_5.png)

So here is the step by step guide for you to do it if you want。

 and we won't necessarily use the virtual box desktop。As I said。

 we will only use the driver part of it， so once that is done， the installation。It's already done。

Also remembering how we will use several virtual machines。As we are going to use a lot of things。

 in my case， like Uuntu， which we are working on here， it is already in a virtual box that is。

 we will use virtual box inside another virtual box， which we call virtualization。



![](img/82516d0d5094acf8359e0b377b5a95cd_7.png)

So， in my case here， the real machine is myubuntu and inside it。How will I use it here？

Another virtual box， its's driver， then you need to come here to systems。

Here in the En processors section， it's a bit faded， but you can see the option here。

Enable VTX AMD aligned。To be able to enable virtualization here in the acceleration interface for virtualization you can use。

As standard as well in other words， it is one for virtualization， since the machine is virtualized。

 I will enable another virtualization within it if in case you are using a Linux machine on your real machine。

 even on your main machine here。From your system， then you won't need to do this。

 just install a virtual box itself and use it。Like the driver inside itself。And so do I。

 I was doing the tests here to work with our Docker machine。

It requires a bit of processing because let's face it， we're going to use several virtual machines。

 at the same time about four or5， so this requires more processing I did the math and it worked fine with eight gigabys of RA and at least four processing cores。

If it is less than that， it will start to cause conflict， it will freeze； anyway。

 you're going to try to climb a machine。We'll try to go up。A docker， so to speak。

And another one will automatically fall， so you really need to have a somewhat powerful machine。

 otherwise you won't be able to do it。Instlation are simply configuration。Leave our class here OK。

 what we really want is to simulate a pool of Docker machines on our Linux。



![](img/82516d0d5094acf8359e0b377b5a95cd_9.png)

Once that's done， let's now do our installation so we can now install our Docker machine with just a single command。

Okay， we're going to want to do our installation。So this is a command。

 just press Enter and it will download， it will perform several commands。It takes it from GitHub。

 makes a query based on your core， in short， on your machine type makes A。Transfer there to TMP。

 move it there to our local binary USR directory。It is a binary and makes it executable so we can create a command here in our Linux width。

The name of Docker machine， so that's basically it， but just this command is enough。

Remembering that you must obviously already have virtual box installed in the settings within it。

Once that's done， we have one more command here， which is our Docker machine and one more command here which is we have on our Linux system。

Here and now， we need to list all of our faces； that is。

 we need to define which are the purple ones that will。

Be running and so we first need to create a driver called Virual box defaultult so we can。

Use the virtual box driver， as I said before， so once that is done， he will make all creation here。

 it will create new certificates or certificates here in our keys and it will run here。Our ISO。

 which is our boot， all ISO。It might take a little while。

This step here may actually take a little while。Depending on your internet connection。

 I will pause briefly here， but this command may take a while。

A little bit here so it can be finished， so once this is done。

 it is already in the final stages and our createate machine will download the ISO。There on GitHub。

 you will make a copy tower smooth dock， you will create a virtual box here， right？

Through our driver we already have an SSH configured， so we can connect the machines。

And we'll start it up to start it and create an adapter here， which is the。Net。

 which is the same as Vi B， so far there's nothing new， it will wait for some IP。

 so you need to have an HTTP server on your machine or on your network。

To enable the delivery of a valid IP address。So this is also important for you to see from here。

And that's it， it goes up and down automatically。Using our Docker engine here。

It's okay if we can list them， you can use the Docker Ma command。

 which is our new LS command so we can list。So he's running his IP address here。And his door here。

 even the Docker version and everything else is not in swarm because we didn't put it here asSwarm。

 but it is running perfectly， that is， it is already working。If you want to leave it on or off。

 you can give the command Docker Ma start in the name。Of your machine。

 the name here is start Since it is already connected， it will give the ready running message here。

 that is， it is already here， connected， it is already running， if you want to stop。

 just press stop and it will stop。Let's see here， just give a stop command for it to stop and then list it again so you can see that it really does。

We stopped， remembering that these types of machines， as I said before， consume CPU and RAM memory。

So it's a kind of feature that requires a bit of a powerful machine to do it。So， as I said before。

 at least about 8 gigabytes， there is a need to do this， by default on every new VM。

With each new virtual box， it needs at least minus1 gigabyte of associated memory to be enough too。

Our machine In our machine。But from what I saw in my tests。

 it only worked with at least minus 8 gigabytes or 8 cores or even。More than that of CPU If not。

 we might get stuck when we go to bring our machines up here。So with our machine here turned off。

 you can leave it turned off， it's just to do some tests。Let's see now let's make our creation。

 let's create5 VMs at once for a swarm and five nodes。

 five nodes here to be able to create our network， so to make this easier。

 we will use a script to make our configuration easier。Using for in。

We saw this in our scripting class。We will use it here too， In other words， let's create a note here。

We can create from one to5， that is five nodes， and let's create a Docker machine。

Let's create five Docker machines here from one to5。So you know node node2。Here is the name。

Remembering that our variable is here， we put our sequence here。This variable， this one from1 to5。

 that it is， five times so we can create。So as I said here， you will create node1 here。

 then you will go up， wait for an IP address and you will let it run。

 then he will create a node number two， he will go up， he will create it， he will call it。

 he will get the address， IP， you'll leave it running here and all of this consumes a lot of CPU。

 a lot of CPU， a lot of RA， as I consistently emphasize this will not fail。

If you have a slightly older machine right there， maybe depending on your type of processing。

For RA memory， you may not be able to upload all the machines at once。

So you need to analyze this and see exactly what type of hardware you are using。In this process。

 it will also take a little while because everything is automatic， so he's going to go up one note。

 he's going to go up the other type。There are five machines at the same time， here's a brief pause。

Then when everything goes well， I'll come back here for the next steps。He created here， nodede1。

He sees if it is running with Docker， then see if it is running successfully。And from there。

 he goes to nodede2。So node 234 until number 5， so after a few minutes。It was done successfully。

Are you running my fifth machine？So there were five machines in total。And I said it again。

Then you can see on your machine that the CPU is a little high。It's Ram too。

So if you want to see your top， here it is， there we have more or less 8 gigabytes of RA。

I only have two gigs free there， and here we have all the virtual machines running at the same time。

You can also run the Docker Machine LS command to list it again， and you will have this result here。

We actually stop defaulting because you don't need it， we won't need it to do a test anyway。

And there are five machines here，1， two，3，4，5。It's running here correctly on ports with different IP addresses than the body。

 as well as on identical ports。But all the machines are running Now， yes， we can work with our sweat。

 We do our orchestration of machines here。So if it's not running， like in my case。

 it's already running。But if it is not running， or if you want to start the cycle all at once。

 run the Docker command start node 1， 2， 3， 4，5， 6 and so on， okay， but as mine already is。

 they are all already running okay， successful。So we'll have to promote the leader。

The main thing here of our sweat we will use as our node 1。Okay。

 let's show how our node1 as our main one here， how are we going to export it here？

And let's initialize it here。Let's leave it as leader and our node1 will enable ours here。

Makes a connection via SSH。You can see that we created a token here， you can see it here。

 we create a token， and we will add it to our sweat。Okay。

 so let's take our touch that we made here and let's export it here too。

Our configuration for our export。And what are we going to do now that we have our join。

 let's order the others。We write to the other nodes， we have them here so they can join our sweat。

We will also use a script there for the same thing for node and from 2 to5。

Because as the first one is already the leader， then the second and the fifth will join， so。

Please join。Join， so join 1， two， the second is the second， the third or fourth and the fifth。

So let's use a forum here； he's doing a loop here until the fifth member of our join。

Remembering that all five have to be running at the same time， otherwise it will give an error here。

So with this， we were able to list all of our configurations and we can promote， for example。

If you want node 2 or3 to become managers of our sweat， then you。

You can make an SSH connection from Donald1 so that node2 and node3 are promoted。

And you can list it too。Let's see how it turned out。So let's list it here with node LS， we can list。

Look how interesting it turned out， do we have our ID correct here？They all have a hashpath；

 Ashsh makes one ash the name he is the leader。So here it is， he is our leader。

All of them are active and ready to be used and we have our node too。A node 3 or4。

I know I left it out， but that's up to you， you can move things around， then change things， anyway。

 you can do all of that。If you want， okay， so here it is ready for our next class。

And in case you want to do it all over again。In case you missed some steps or didn't necessarily climb all five machines at once。

It has a very interesting script， you can basically put them all together， as I ran several scripts。

 I'll leave you with a script that automates everything。

He cancels everything and everything goes back to the way it was before。If you need to， do a restart。

 for example， and start removing our nodes。It will remove our nodes， it will reset。

 it will recreate the five machines again， and it will promote the。Machine 2， Maine three。

 So everything we did here， right， creating anyway， all of that。It will all be redone again。

 this makes it easier， this buys time， but anyway， if you follow it step by step correctly。

 everything will be here， they will all be there available and ready for our next class。

We are going to do some configuration tests here in the next classes。

So it is necessary that you have reached this state here so that in the next class we can do。

They're step by step without any kind of error， so guys， that's it。I hope you liked it。

Doubts you can ask questions on our course forum， hugs to everyone。



![](img/82516d0d5094acf8359e0b377b5a95cd_11.png)