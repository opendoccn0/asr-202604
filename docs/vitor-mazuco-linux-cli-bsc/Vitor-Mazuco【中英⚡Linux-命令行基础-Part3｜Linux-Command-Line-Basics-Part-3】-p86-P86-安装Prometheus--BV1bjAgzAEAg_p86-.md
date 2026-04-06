# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p86-P86-安装Prometheus--BV1bjAgzAEAg_p86-

Hello to all students Guys， another class where we will do the step by step installation of Prometheus。

 a complete installation and efficient， Let's go to in addition to installing our system。

 we will create our system file， our demo。So we can better manage our Prometheus system。



![](img/05fdd1b58bec81506fb88c82549268b4_1.png)

So the first thing is let's open the download page here or Prometheus has several versions。He。

 furthermore， he is constantly released。Always opt for the LTS version Well。

 the part with greater support and longer support duration， so it will always be a little bit。Below。

 let's say the stable versions。Let's put it this way， or from the stable version。

 that the last version released， but it is the best because it has more bug fixes。

 it is more stable and also。There are not many changes the changes are not big changes from this version。

This one， so for production use， always choose， always use options on LTS， which is long support。

So that we can have a better guarantee of quality and stability here for our system and our。

Operating system obviously it will be Linux； I recommend you use any type of modern Linux system。

 but I personally recommend it。You use Uuntu Ser or Red Hat Linux system so you can do it。

I'm going to use Linux version 9 here。

![](img/05fdd1b58bec81506fb88c82549268b4_3.png)

It's already installed on my Linux system， but let's do some preparatory configurations here。



![](img/05fdd1b58bec81506fb88c82549268b4_5.png)

Since the installation is mostly via sources， then it's good。

So we're going to have to do everything manually。It's not that simple to do the installation。

We have to do everything manually， but it's not difficult。



![](img/05fdd1b58bec81506fb88c82549268b4_7.png)

But you need to pay attention and do it step by step correctly。

Remembering that all these commands that we will use here will be available to you。In a file。

 for you to follow step by step。Well， let's go then。

So first thing we're going to do is install Vim and RWGet。OPA DNF for VWJt。

These are the first systems and then we will install no less important our development。Tools， okay。

 it's important。There we will have all the installation programs so we can make our configurations correctly。

It will take a little while here to do here to be able to download the installation。

There are several packages and you will download and then install them。

I'm going to take a quick break here so as not to take too long。I'm finishing the installation here。

There are several programs， okay， this is important to leave here， of course。Let's go then。

 let's do it， let's add a Prometheus user just to be able to not log in。

 but just to be able to run the system。Then give a user at command。Our man is not here。

It's just a user so we can create a directory。E， finally。

 to be able to run and have permissions for our system， we will create a PTC where the。

A Prometheus configuration files。Let's also create a lib where all our libraries will be stored。

As I said， we're going to have to create everything from scratch。



![](img/05fdd1b58bec81506fb88c82549268b4_9.png)

Okay， now let's download it。Well， here's Prometheus， this is our system。

 then we will watch other programs， we have several other programs， here we have our Gway。

We have a MySQL database Explorer for our metrics。Anyway， we have other things。

 but let's start at the beginning， our start is to download our Prometheus。

Just so let's get down here。This one for Linux also has a version for Linux and Windows。

We will show for Windows system Linux system。It's here， downloadload ours here。



![](img/05fdd1b58bec81506fb88c82549268b4_11.png)

Copy the link you can see here， copy the link， copypy the link， and do aWGet。

Let's play there for our time。All right， in fact， the link is on GitHub。

 it's in the GitHub repository。Let's go then for our TMP， our temporary directory， look here。

 Prometheus。It will definitely be in a different version than ours here， but that's okay。

These are just minor settings。These are small changes and we will give it a Prometheus tar。

I'm going to put an asterisk here， let's unpack it。Then you will see our directory here。

 Prometheus C， you can even give an LS here， you'll see。Do you see this one here。

 Prometheus is the one here in green， these are our binaries。These two here are our binaries。

 we have to copy these two here and put them there in our binary directory of our operating system。

So we can call the direct command and this one is our ideal configuration file。Which is our format？

If you've already studied our Kubernetes， it's the same framework language， so to speak。

We use this one， let's play it in sea of our Prometheus。

The people we created and these other two here too。The console their libraries is our consoles。

 so that's basically what we're going to do。So let's go then， let's copy here，look。

 let's give it a CP。Let's copy the Prometheus binary and that's it for our binary directory。

 which in this case is on Linux。It is in USR local bin。Okay， let's copyG a CP。

 let's also copy our directories， which are our consoles and our console libraries。There at ITC。

 we created it in our Prometheus directory。All good。And last but not least。

 copy our configuration file。So this is it here， so we copy the binaries from our binary directory。

 we copy our settings file into the etc。Let's go then， let's design Prometheus。

Prometheus So we did it here， we copied the files and directories。The configuration file is this one。

Formetheus， ready， YML， let's edit it。Prometheus uses its vim nanotext editor anyway。

 here we have it。It's not very difficult， it is a small file。Here we have our global metrics。

 which are our scrap intervals， which in seconds。It's the default， but you can change it to 10。

 no problem， we'll see about the warning part， we'll see that later。We won't touch anything。

 basically in our file， we're just seeing how it works， we have here below our rules。

 our jobs and the most important part is here， which carries。That it runs Pro Etheus。

 it runs on Port 90 and 90 by default， but you can change that from here if there is any conflict with any other servicer on this port。

 you can come here and change it。No problem at all。So it will run on port 9090， but like I said。

 you can change that from here。I won't change anything， my decision。

 I'm just showing you how the file works， I'm going to leave， I just won't change anything。

And now let's do a little test now。Let's open， let's open our system on port 1990， right？

So let's give a CMD here， 90 TCP permanent， and let's give a reload to reload our rules。Firewall。

 here it is。And now what are we going to do， let's change the permissions we created a Prometheus user。

He is just a system user， not a login user。Why are we going， Let's give it a whirl。

 let's change the properties and group of ours。Our Prometheus directory for the Use for security reasons。

 it is taking the root user out of the hands of the root user and leaving only ours。

Prometheus user and group。It's a safety issue， not only the directory， but the binaries as well。

Right， both binaries too。Okay， and let's boot up。So how does the agent initialize。

 we need to call the Prometheus binary， let's go back to the Prometheus Ro directory。

It is already in our system because our binary is like this config file。Let's call it here。

 let's call our file that configured Prometheus Prometheus YML， which is our file。We set it up。

 right， we just copied， actually。So that's it， then you call the binary and the configuration file and press enter and that's it。

 it will show here。The logs。The part of our start of our user server， Linux。

With Linux running the kernel。Basically the Linux kernel anyway， and here it is， the server is ready。

 the server is ready to receive our requirements here。Ours， our requests。Then it's ready。

 just open your localhost browser on port 990。So let's go， let's go then。Our IP address here。

Let me show you it's A9-2015。 Wow， I'm going to close it here。

So you know that the IP address host name is capitalized， here it is。Just so you know。

 so you can access either IPV4 or IPV6 Okay， so here's the copy。



![](img/05fdd1b58bec81506fb88c82549268b4_13.png)

9090。There's nothing Let's roll here， look， let's upload our server here again。😡，Let's go in here。

All done。Is it working yet see so as you can see， it's a simple system， there's not much， many。

 many tabs。It's a very， very， very simple system， you can also open access via your IPV6 if you have IPV6 on your network。

Also， just leave it in brackets。IPV62， he's going to come in， leave it to me。IPV62。Do you see here。

Leaving it in square brackets also works。So guys， that's it Now let's create a system。

 let's create a demon。

![](img/05fdd1b58bec81506fb88c82549268b4_15.png)

Why to it， because doing this here is unfeasible， right people， there is no way to So let's go。

 let's make it more professional here， so like I said， we have to create everything from scratch。

 but that's okay， we have the solution Well let's create our Prometheus service file here。

 a service in it for our demo。Let's give it， let's give it a touch there， created there。

Our Prometheus service system。Let's create a system and a file here。

For those who haven't seen our classes on how to create。Then you guys look， okay？

Here is the creation of our service， our demo， our Prometheus， Prometheus user and group。

That's why it's important to create a user for it。Here are our files， our binaries。

 our configuration file。We also have our storage， this is where our database and data are stored。

Here and live among other things， like templates in our libraries in Pressent。

So we created our Prometheus service here。It looks really cool， it becomes easier to manage ours。

Our demo then just gives a demo reload and then gives a start， an enable actually， right？

We will enable it when your Linux server is restarted。A reboot， our Prometheus will work。

In our start and let's see its status。If it's running here， active running is working。

Then it becomes much easier， it looks much more professional， let's say。This here is our command。

Okay， so it's much better to make it work if you want to test the connection。Gives the SSL command。

 then port 90 is working 9090。

![](img/05fdd1b58bec81506fb88c82549268b4_17.png)

Let's run it again。It's working， Show our browser ICl here the。Okay， it's working。

Right so guys that's it， so in the next classes we will do the first tests here to see how it works。

The graphical interface let's get to know all of this， how does it work， that's fine。

 but the important thing is to leave it installed and configured correctly。



![](img/05fdd1b58bec81506fb88c82549268b4_19.png)

![](img/05fdd1b58bec81506fb88c82549268b4_20.png)

So guys， that's it， any doubts， questions in short， you can access the forum and ask your question。



![](img/05fdd1b58bec81506fb88c82549268b4_22.png)

![](img/05fdd1b58bec81506fb88c82549268b4_23.png)

Remembering that all these commands that we used， all this here， this creation file is all。

 there in our archive so you can follow it correctly。So that's it and see you later。



![](img/05fdd1b58bec81506fb88c82549268b4_25.png)