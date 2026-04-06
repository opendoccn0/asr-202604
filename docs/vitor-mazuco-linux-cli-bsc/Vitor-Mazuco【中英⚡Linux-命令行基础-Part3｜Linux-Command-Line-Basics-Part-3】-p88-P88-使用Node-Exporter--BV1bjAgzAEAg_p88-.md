# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p88-P88-使用Node-Exporter--BV1bjAgzAEAg_p88-

Hello to all students。This time we will use a separate system so we can monitor our Linux system。

Its name is Note Explorer。We can use it on our Prometheus downloads page。

We downloaded Prometheus here。Then we have several other systems。

 several other programs that we can use let's download this program of ours here in this class。

 go down this one， the Note Explorer。Why is it useful。

 basically it allows us to monitor our Linux system。

Then it will monitor your Linux system as a whole。So it will give you metrics right of CPUU， CPUU。

 and disk consumption。Or free disk space。Network bandwidth consumption RAM memoryory。Anyway。

 these are the standard metrics that he will give you。

And it will also provide you with numerous additional metrics through the kernel from the board temperature。

Mother， your GPU sky temperature， your processor temperature， and several other things。

Lots and lots of metrics There is a lot of data that it will provide you。

So when we install our Prometheus， it doesn't come with this information， it just monitors。

U Prometheus Ser itself。So we really want to monitor a Linux server。

Then you have to install this node Explorer。You can install it on any Linux system。

 it's not just us installing it on it， so you install it。Which Linux systems do you want to monitor？

Okay， whatever your system is。And then you'll have to run its demon。It will run on port 9100。

 if I'm not mistaken， then you can index this metric here in our Prometheus and it will get this information。

But for ease of use， we will install this node Explorer inside R Inside R。

Same server where our Prometheus server is running。But it's just for convenience reasons。All good。

So let's go then， so let's do， the installation is very similar to Prometheus， we have to do A。

We have to download on zipip， get the binaries and put them in our binaries directory。

We have to open the firewall door。We have to create a service， a demo so we can run it constantly。

Anyway， everything we did at the time of our Prometheus， we have to do exactly the same thing。

With Note Explorer， Okay， so let's go then， let's get started here。First， let's copy the link here。

 you can come here and copy the link， if you want， come here and copy the link。



![](img/859dcc9f5a6a935dd3e02c94a27abf39_1.png)

Let me copy the link here and let's do a famous WGet Let's copy the link and download our program here。

Note Explorer 1。5， but it doesn't matter the version， the version can be any。Let's get set up here。

Our little system here。Unziip it actually。And here it is， our directory。If we do an LS here。

 we only have a single binary。Do you see here， this is our binary that we are going to put in the USR local B directory。

Exactly as we did with our Prometheus system let's do exactly the same thing with these。

 with this little problem。Then give a CP。Give a copy。Our node Explorer and our binary。

 and we're going to drop it in there to our specific directory there， the B location。

And let's give it a whirl， let's change its properties， our owner， group and user。

The Prometheus user and group， you can even give an LS here。Oh， sir， local bin。Here。😡。

So we have three commands here， Note Explorer， Prometheus and Promor。

Both are with the same owner and group。This is important。

 then you can call it anywhere in your system。So note Explorer， it's very simple。

You just have to call it and run it and it will give you the data。Then it will do the initialization。

Here he will collect information。It's here， it goes to Explorer， it will start running。

Here he will collect a lot of information。It's CPUU like I said， CPUU information， Dis information。

 network information， information here about your system。Operational in short of everything。

 it will get elins。The team， anyway。Everything the kernel and many other things。So all this here。

 look， he will get information。So we will increase the number of metrics。

We are going to increase the amount of data here that our Prometheus can collect。Okay， here it is。

 look。He has a book， so he is active。It is running on Port 9，100。Okay。

 so this is the port we have to use so we can configure it。Okay， but let's pause here。Let's create。

What are we going to do， let's now configure our file in our Prometheus。

 there in our server or Prometheus file。YML and let's put this target of Rs。

 then edit our Prometheus file， Prometheus YML。Here below。

 we will put another new target here because this is important。Here。😡，As I said。

 you can install our node in our node Explorer on any Linux system。



![](img/859dcc9f5a6a935dd3e02c94a27abf39_3.png)

From your network。

![](img/859dcc9f5a6a935dd3e02c94a27abf39_5.png)

So here we need to index， so to speak。We need to configure it so that our Prometheus can get the information。

Okay so let's go then as such how， how are you， how local host so we will use the same local host nomenclature if you had another Linux machine on some other Well some other server you would put the number。

Their IP。And at the door it's okay if it's on different networks， if it's in some other location。

 then you need to work with VPN for that， there you have it， I suggest you work with VPN finally。

 regarding security， and it's the best for you。But anyway， continuing here。

 let's put another target here。This one will be our job Jo name node Okay。

 you can put whatever name you want node you can put the name of the specific server。

 the network server， disk server， server， backup。Finally。

 you can put whatever name you want for the web server here。

I'm just using node just so I can know it's the right node。

And our statistician with configs as targetrg local host 9，100。So as I said。

 if it is any other IP address， IPV4， IPV6 anyway， you put the address here， full IP a 92008 anyway。

 those things there。And it's the door at Do 9100， but as I said。

 since we are installing it on our own Prometheus server， then I will show you how。

Local host is also okay。And be careful people， be very careful with spaces。

It has to be exactly on the same line。The dash， the space here， it's here too， the space here。

 so everything has to be exactly right。Same， otherwise it will give an error。

 so it's more or less the identification， so to speak， same as Python， if it is not exactly the same。

 it will give an error。So be very careful with the spaces here， right？This is very。

 very important otherwise it will give an error Well that's it。

 so you'll have to leave it like this here。Let's save， let's go out。Okay。

 now let's continue Now let's open the door 9100， so you are already using ones one Linux and the firewall。

If you are already using Uuntu， you can use FW， among other systems with various IP tables。Anyway。

 that's another matter， here we do a reload， let's open port 9，100。But it's not running。

 so what are we going to do？We keep calling him。The command。Is not professional。

Let's create a service， let's create a system， a demo for it， the same thing we did。So here we go。

 so let's give it a touch。Here we will create a file here， clean it here in the terminal。

The same thing， let's give it a try， let's create a demo on the system node server。

So the name node underline export services， and let's create our file here。Oops， here it is。

Show do not copy。Here's the cat then。Here is our file。

It's basically the same thing as our Prometheus file， it's just going to change here， look。

Let me just pull it over here。Oh oh， it's going to change here， Oh， at the start。

I'll give it to you here， just look， this one， look， then it will call the binary， just that。Sure。

 that's all it does to make it work。And that's it。You can visualize it too， again。

 click here if you want to edit later。But here it is， so it will just call the binary， that's all。

 so it's quite simple。And now let's go then， let's take a break， let's recharge our demos。

Unable it right away， it gives you a ready status。Oh， it's working。And it's much better。

You have more guarantee， let's visualize our connection。

 give an SSL command there so we can see if it's working。



![](img/859dcc9f5a6a935dd3e02c94a27abf39_7.png)

Perfect。So you can take the test now， then。You can come here， look， run on port 9，100。Look here。

 look。😡，Here are our metrics， look。Just like I told you， these are CPUU metrics。

 CPUU kernel temperature RA memory。You can see here how much CPU is being used， how much is idle。

CPU or network。From a record anyway， so there are several metrics。Colonnel metrics。

 so that's all there is to it What are we going to add， Are you seeing it in our system？

We can monitor。Hear from the colonel。The name of our colonel。Anyway， it's a lot。

So there's a lot of information here。It's good to index at tarar Prometheus。



![](img/859dcc9f5a6a935dd3e02c94a27abf39_9.png)

So we need to restart our Prometheus2， right guys， change the file， right， always， always when。

 whenever we change the file there from Prometheus YML， we have to restart it too。Prometheus。



![](img/859dcc9f5a6a935dd3e02c94a27abf39_11.png)

It is also important to restart to apply the updates made。There you go， Runner is here。

If you edited the file and restarted it and it didn't show as active runner done。

 you should definitely。Have configured the spaces in our file incorrectly。Then review again。

 this is important。Okay， now let's see here， now Prometheus is working perfectly。

Now let's see our target here， the statusus target statusus， and click on it。Look here at our note。

Do you see our De node here？So that's why it's important that you include your full address if you have one。

 if you are on another network or some other location。What about our metrics。

 you can see that it will take the same link， the same URL。

 let's say from the page here on this page here。So look here。So you're already working， it is being。

So we are already monitoring here our scraper is monitoring。And how long has he been monitoring this？

If there is any kind of error， it also marks it。So guys， that's it， so let's say indexing。

A note here is our Prometheus， which is very simple。You can see it's not difficult。

 it's not complicated， it's very simple， and now we have a bunch of new metrics， we can play there。

 so we have a bunch of new metrics， so let's see， so let's go。Let's monitor RAM memoryory。

Let's go then， so here we go processes。😡，Underline resident。Memory bites， sure。Now we have a new job。

Our beloved job is equal to node。No no， you can see that it will kind of autocomplete for you。

It is important to use our autocomp。😡，All done， so let's go， let's go then。Let's give an example。

 we already have our result。Then node is called our marker， then you can change that here， as I said。

 you can put the server name which is more appropriate， so you can put web server， server， Apache。

 server， etc， Yes， Python does， you can put whatever name you want here。

 it's important for you to identify our processes here look。Let's see here via graph。

Look here at the amount of memory here in Bte。Look here。

 so we can visualize it in one hour in 30 minutes in 15 minutes。Back。So here is our data working。

 so it's already interestingly very cool。Let's use another one， now let's use our React command。

Let's see here I change here。Let's copy it here to make it faster。Let's use our React。

The amount of bandwidth received。In a minute。Look here。We already have our network interface here。

Like I said， if it has the network interfaces， it will monitor all of them； It's here。

 the name of the network interface， it NP0 S3。How much received bandwidth can you yell at me to turn off here。

 look？Our local host， local host， local host。And yes， what matters is our board itself。

 what you see here is the other one with the received band。This invites。Always in byte。

 so 237 megabys see here。So here we have our bandwidthand network monitoring。This is a band。

Band that received it right， not the one that sent it。So here's the right thing， our metrics here。

And as I said， you can also use this together with a separate API， a graph for this。

To make it prettier， here are our network interfaces。Okay。

 then you can have everything related to the CPU network and video card， temperature in short kernel。

All good， many things， we have grown a lot here。It's all these metrics here， in fact。

 you can be there monitoring， it already shows you everything there for you。All good。

So guys that's it I hope you enjoyed it， so in the next lesson we're going to create alerts Okay。

 let's see how it works， a warning， because it's cool for us to be able to list everything our networks here and our。

 our monitoring system。

![](img/859dcc9f5a6a935dd3e02c94a27abf39_13.png)

So guys that's it， I hope you enjoyed it and let's move on to our next class。



![](img/859dcc9f5a6a935dd3e02c94a27abf39_15.png)