# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p190-P190-设置Kubernetes集群--BV1QMAgzBE2F_p190-

Well guys， another lesson here， this time we are going to configure our Kubernetes cluster。



![](img/1532b1307321daddca9814e8ea9ca98e_1.png)

We will basically use the system itself， no longer the microAS。

This is the most suitable for use in production。These are really good practices and the most recommended for you to use。

So， as I said， we're going to work here with three virtual machines one will be the main one。

 calledMaster or I even left the name call Masterster here， which will be the main one。



![](img/1532b1307321daddca9814e8ea9ca98e_3.png)

This machine of ours has to have at least two gigabytes of RA， so set it up as。

By minus-2 gigabytes of RA， if you are going to use a virtual machine， you can also use a raspberry。

 if you also want to use it as our main cluster， as our master machine， it is also possible。

We have a raspberry course where we show you step by step。Basically。

 it's a microcomputer and you can install Ubutu server on it。

It is also important to always have the same type and version of the operating system on all three machines。

In that case， I'll use Uubuntu anyway， so if you want to work with a raspberry pie， for example。

If you don't have a very powerful machine or your machine can't handle it， you are using。A notebook。

 for example， and you don't have a lot of RA to share。

Then you might be doing this There's no problem at all。

 but in this class I'm going to use my own virtual box， my own。

Own machinech I have three virtual machines， so one will be the master and two will be slaves。

K8 Sla 1K8 Sla 2 will be our secondary machine servers and that's what we're going to do。

Making our cluster is， obviously if you want to use only raspberry。Ultimately。

 it's up to you to decide what type of environment configuration you want to be used。

So let's go here then。Remembering that our mass machine must have a fixed IP。

This is also important when we synchronize and configure our slaves。So let's first install Docker。

 so I've already talked about this step by step guide for the three machines， on the master Ma。

 and in the two slaves， so let's start with our Docker。There is a command that is faster than Docker。

Docker is a website， if you want to view it， it is a website where you have to find a very complete She script。



![](img/1532b1307321daddca9814e8ea9ca98e_5.png)

He already installs your machine himself。So it sees if your machine is a Ubuntu and a Debian Linux。

 a CMS， a fedora。It already does everything and automates everything too。

 so it can already see everything Uuntu， Debian or Raspberry too。Anyway。

 you can now visualize everything， so it automates a lot here in our installation。



![](img/1532b1307321daddca9814e8ea9ca98e_7.png)

Just run this command here in SSH in and it will do the full installation。

Let's copy it here and install it on all three machines at the same time。So we can install it。

Everyone will be able to do our installation and do the complete installation。

Then we will just test it and see if it is really working。Okay， so let's see here。

All done in the machine， though has already been installed。

 but take one also in the live2 it is installing， Are you done too？So after that。

 if you obviously want to use Docker without being a root user， you can use this。Command here。

 remember that we can use user mode here as a common user。We will work here as the root user。

 but you can start your work as the user。Common2， I'm going to do everything using the root user。

 which is more practical here， now let's adjust the demon in our Docker there in the J file。

This will also have to be done on all three machines， so let's edit the file in the Docker demon。

Jason， let's actually create our file here。These commands and contents are all in the downloadable file。

Here we have some configurations such as our CGI Drive Group Drive System D， which is。

The default boot mode for our Linux。We have Jason fileile， which is J F type。The log is ours。

 our maximum size is 100 MBbytes。Maximum size of our logs that we can configure here。

And obviously our driver， which is the overlay，2， let's save here。Let's do this edit on all machines。

It's in master and cluster too。Naw nah slave for us to set up our cluster correctly。

Installation here also saves。Until tell， now let's go to Sla2。If you want more than one。

 it's a slave。3 S4， you just have to keep replicating what we do here。Hey， let me put the code。

It is actually a file in JO format。Let's save， are we going to leave here now？Yes。

 now let's go basically we will configure our CTL， enable the network and IPV4 of our master。Okay。

 so let's edit here。It was already kind of talked about。Is he here？So come on， let's actually create。

Leave it like this so we can enable our IPV for forwarding。

Let's do this on the other machines as well on the slavela one。Let's enable Ford IPV4Ne here。

And also slave too， also the same thing always leave the machines with a different name。

 it is easy to locate。Since we are doing a lot of commands， you might get lost。

So here is the IPV4 For NetSave and exit。Okay， now let's reboot the three machines。

Just wait until they reboot。Here also reboot。Here we also have to wait a little。Okay。

 so it's going to reboot， it will upload all the configurations we made。

 and then we will actually test our Docker。Let's run our Docker tests on each machine。

Let's see if it has already gone up， it has already gone up all here， let's restart here。

 let's connect here through。Shell via SSH。And that's it， so here is Slave2， Sla1。

 and the master machine configured here。And now let's test our master Ma；

 Let's do a system CTL status Docker is up， is up and is up。I wrote two active slaves。

 one active on the master， also active， great， now let's test our famous hello world。

Let's do a Docker run here， we've already done this in past classes， remember back then。

 let's do it again so we can test it。Our Docker worked perfectly and we will also test it in the S Tutu let's test all。

Them to see if they are all actually working。Here indeed here。But okay。

 now what are we going to do in Kubernetes？Let's go back here to the master。

It cannot use virtual swap memory。Then on Linux。Both in Debian Linux Uuntu they use swap memorymory enabled。

 which is Vit Memory 4。Be able to manage if you have RAM memory spikes。

Then you will use virtualual memory， which is basically on your HD。So in this case here。

 we had to disable them for everyone。So that there is no type of container saturation。

Then give a swap off。Although nowadays， there are many machines with a lot of Ram。

But it needs to be removed。Is it disabled？So give a swap off less here to leave everything turned off。

Now， yes， this type of command is temporary。So if you want to make it permanent。

 just edit it with ViIm here to see if it is like this。Sp image swap image 000。

 it has to be exactly like this。Because if you reboot your machine。

 it is already saved and will no longer be used。No way， our swap Ram。Now yes。

 now let's install our Kubernetes on the three machines， both on the slave Ma and two。

So let's see here let's install our packages。First， let's install our key on all three machines。

So we can do our installation and we will now install our repositories in our Kubernetes。

If you need any updates， people in our files that I will leave will be updated。

If it depends on some system version configuration， command version， etc， this may。Happen。

 but in our file， everything will be configured and updated。😡，Follow our archive。

Maybe I'll leave an update there for you。Any kind of comment， let's give an update here too。

An update updated update OK， so now let's do our installation apppt installtCbe Admiral the CTL is。

The set list is this command here， so run a install。

This command on the three machines will point you here。Let's do our installation oops。

 I've already updated。Let's do the installation here too。

 the installation of our programs here is basically。Guys， just for you to recap。

Let me get back here to our command。This Siub A DM cube。

 it basically takes care of the initialization tools for our cluster。We have our CTL cluster。

 which provides the CLI command line， so to speak， our Kubernetes。

We can use it to interact with our cluster and manage our cluster。

It basically acts as an agent that facilitates communication between nodes， between our nodes。

Let's say， do you work with nodes？Okay， so let's bid here。Now let's go back to our master。

 now installed on the slaves and on Slave2 and Slave1。

Now let's go back to our master here in our master。

Remembering that you must have at least minus2 gigabyte of memory。

 see if you have at least2 gigabys of memory， I have2 and a2 GB。So give the command free freeM。

 it's 2。4， which I have here in memory。See that you really have more than two gigs of memory and your swap is turned off。

It at zero， It has to be exactly like this here， memory with more than two gigabytes is swap free。

Because otherwise it will be a problem， also remember to leave your IP address fixed on your master and with your host name configured。

 as we said at the beginning of this class。Now we are going to do our initialization on our master。

 so it's an important command。Let's declare to our Linux that it will be master。

So Admiral In it is our internal network here。It's an internal network。

 it's a network that only our Linuxes can use， our Kubernetes will have access。

It will not be accessible via the internet or Land network。

It will only be accessible through Kubernetes， so let's press enterter here。

It will do several types of configurations； it may take a little while。

 depending on the type of machine you have。Power， memory， RA， in short， all of that。

 it will do all the settings。So it will basically configure all of our settings。

He will do the configuration and declare himself to be the master。

It will be configured as if it were the master and the slave。We will make other configurations；

 for now， everything will be paused here， that part of the slaves。

So by doing the settings here it fixes。The IP address here he is 15。37。

It will create the certificates with the names。The IP address。Here is our name。

 so that's why it's important to set the name correctly。And it will do the settings。

It's ours from our master and then it will generate a join for us with a hash， which is a code。

This code， you can see that we have already finished this code here。That's what's very important。

 you need to save this code here。Because why through this code you will index our node machines。

Our slave machines to our cluster。Is our master okay so this code here that it generates down here what Admiral Joe has an IP address in this case it will be my IP address on your machine it will be different Port here is also the token。

This token already comes with all possible configurations。

 it's as if it were already a username and password， all in one command line。

So you obviously can't leave that out in the open； you have to store it in a safe place that only the administrator will have access to。



![](img/1532b1307321daddca9814e8ea9ca98e_9.png)

So save it， let's save it here。Let me open a new window here。So leave it safe。

 it's saved because this is important。It's a unique one， it's like two，5， 6， so it's a little along。

You cannot miss any type of character。

![](img/1532b1307321daddca9814e8ea9ca98e_11.png)

So leave it saved here and we will continue in the next class。We're going to take a short break。

 otherwise it's going to be too long。So see if you've reached that level here。

So we can continue in the next classes and remember， use at least two gigabytes of memory。

Disable your swap memory it will not give an error。

 it won't give an error and then you'll have to close everything again， do it all over again。

 so you can configure so guys that's it in the next class we will finish installing our Kubernetes and get it ready to run。

Hugs to everyone。

![](img/1532b1307321daddca9814e8ea9ca98e_13.png)