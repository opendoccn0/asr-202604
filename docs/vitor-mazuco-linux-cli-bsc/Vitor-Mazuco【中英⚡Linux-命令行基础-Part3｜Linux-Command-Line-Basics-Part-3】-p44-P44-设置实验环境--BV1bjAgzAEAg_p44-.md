# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p44-P44-设置实验环境--BV1bjAgzAEAg_p44-

Hello to all students。This time we will talk about the initial configuration of our setup。

 the configuration of our laboratory。And our machines。And we need to use several machines for this。

 obviously， so the simplest method for us to be able to work and work with the virtual machine。

 that's why we always recommend that you work with virtual machines or if you have another one。

Alternative， for example， if you already have access to some cloud machine， some machine and then a。

Cloud Server that you can use is also very welcome。So with that。

 you need to have at least five machines。1， two，3，4。

5 machines Why would I run some let's say machines to be able to do our management today。



![](img/af531e6b7d84ce25b2d2428df164dc14_1.png)

So I'll be here with our scenario。I will be with my node。

 which is the Anible server that will have a Linux or Sos on it。It's a red hat machine anyway。

 if you want， we also have other machines here that will manage Web 1 and Web 2， always alternating。

Between Ubuntu and Linux that is equivalent to 110 and database machines 1 and 2。

Let's call DB1 and DB2 as web machine as Web1 is Web 2。Just the name is fine。

 whatever name you want to give it， you can change it， no problem。

 and here are my IP addresses for each one。I'm going to work everything with an internal network。

 but in this case， do you have any cloud， any cloud？Only you then configure it with your IP address。

 in your cloud， everything is fine。So from that we need five machines， 1，2，3。

45 nodede will be the main one， so he will be the one who will manage the server， the other machines。

As I said in previous classes， I don't need to install an agent， but I need it to be。

Ready to make power to do remote configuration。So we need to configure the SSH setup here。

 so we can do what？Make direct connection from our server machine to all other machines。

So this is just a small lab。If it's really a larger environment， just increase it here。

But the configuration part is the same。So these machines here that we are going to manage。

 I will leave them separate here， these machines here that we will manage。

 they must have SSH configured and installed correctly。If you don't know how to configure it。

 there is a class in our course about SSH， so go back there。I start there where we talk in detail。

 and all of them also have to have Python installed in version。Latest。

It is not mandatory that Python is also installed。Additionally。

 you also need to have set up a common user to make things easier。

I created a user with the same name as the host machine of the Webhost Mach 1。

I created the username Web1。Webhost Mach 2。I created the username web too， and so on。

And I also configured VU， that is for that user， for example。

 Webb a common web user has pseudo permissions。Because this way we don't need to configure or pass a password。

So this will also make our configuration easier。Here I left the IP addresses of my machines just so you can see how it will look right。



![](img/af531e6b7d84ce25b2d2428df164dc14_3.png)

And they all have the name here and already configured， so for example。

 my node machine is my main machine， there is a rock Linux running here and it will be configured。

Our love， mainly I have the web machine here and another machine that I also have configured。

Web 2 DB1 that a database machine is DB2 machinech。

It's fine an example could use here which machines you want to use here。

 which servers you want the names， whatever you want。

 and so as long as you have SSH access configured correctly and Python installed on each。

 one of them so for example， here， let me see the machine here， I think it's a newbuuntu。



![](img/af531e6b7d84ce25b2d2428df164dc14_5.png)

![](img/af531e6b7d84ce25b2d2428df164dc14_6.png)

So see if you have Python Python 3， see if it's configured here， which is my latest version Great。

 so Python 3 is configured here too。Let's see， here's Python 3， if you don't have Python 3。

 then you install it。If it is Sos in one install Python 3。

If it's Uuntu or Debian apt install only changes that。So if you need to， install each of them。

I'll do the installation here then。Python 3 configured here， Python 3 not configured。Let's go。

 we will generally install Sos machines； there is no minimum version。

 generally if it is a complete installation， it may be possible。Otherwise。

 just installing Python is a three part process。Or if it is Uuntu or Debian app。

 replace Yum with apt。By the letters apt to do the installation。

 this alone will install Python for each person。Let's go back here to Python 3。Configured here。

I also finished doing the installation。Important， this is Python 3 configured here。

 it's also configured， right？And here Python 3 also configured correctly as I said。

 the core of our ansible is Python， so obviously this type of configuration is necessary。In advance。

Once that's done， let's exit our little key， our Python， and then we'll do the configuration。

From RSSH。So they all have to be configured， SSH will try to configure it correctly， open。

So if you have any doubts， just go back to the SSH class and I will show you step by step。

Step by step how to configure how to install， etc， so all of this is also important that you already know how to do it correctly。

 he also directly of ourDeaf ear， OK Rod， with this command here on all machines and see if you really。



![](img/af531e6b7d84ce25b2d2428df164dc14_8.png)

![](img/af531e6b7d84ce25b2d2428df164dc14_9.png)

Have already created a user， for example， web user1， I have here our web user one that I created。

Okay， so I have here web user won my Mach web1， to facilitate our configuration。Okay， Web2。

 I have to user our web 2， web2， web2， and so on。That's fine too and DB22 Now what are we going to have to do there visually？

We need to provide the pseudo command permission to the common user， which is Web1。

So you'll have to go back to each machine with the visual and put it here。For example。

 web user one who is from the web machine， one with this type of code here in the PSWD， that is。

No password when you are going to execute a command that requires， for example， root privileges。

So this will make things much easier later on in the next classes when we run the scripts on the node machine。

Okay， then do this on all of them too。So Web Mach1 web user one here too。I did everything。

 everything， everything here too。Web 2。Web user2 also down here。Web Duo all know PSWD。

 so you just change the username here and so on。On all machines， they are like this。

Exactly the same thing， the debug is also here。Exactly。And here too。Web2， and then this。Here too。

Exactly， so that's it， you have to do it in all of them。Well， that's done。

Now what are we going to do？We need to go back to our node machine and configure the hosts for each one。



![](img/af531e6b7d84ce25b2d2428df164dc14_11.png)

I have each person's IP address here。If it is an external IP address， obviously。

 preferably a fixed IP。So it is always important for all servers to have a fixed IP if it's an external IP and you can use a VPN。

 even better。Why don't you lose local access on your machine？So if you have a VPN。

 I recommend you do it first， if not， use an external IP address。

 but remember that it has to be fixed， otherwise you will lose communication from that machine。

 so this here is my IP address report。1593， 15102。Of course， your network may be different。

No problem。The important thing is that you always leave the IPs fixed， always in each one。

 so once that's done， let's go back here at our machine， note that it is our main machine。

 which is where our ansible will be installed and we will edit the。



![](img/af531e6b7d84ce25b2d2428df164dc14_13.png)

Our hosts then open your text editor， Vim Nano。Anyway， whatever you want。Let's edit the hosts here。

And let's configure here in our IP address network。Then just copy and paste。

 this command here is 127001， which will be our node machine which is local host IP addresses。



![](img/af531e6b7d84ce25b2d2428df164dc14_15.png)

Here 102 is Web1 and as it is here in my document， always leave it documented。

This is important web too。

![](img/af531e6b7d84ce25b2d2428df164dc14_17.png)

Finally， there is a certain web2 here。Finally a DB260 and its final 103 DB1 a little matters that changes。

 as I said， the important thing is that you leave it fixed here on your host， why。

 because we are not going to work with IP addresses， not with numbers， but with names because that。

 it also makes things much easier when it comes to configuring our script and our connections， so we。

 human beings， remember names better than numbers。And if you need to change， for example， the number。

 just come here and change the names and it will remain the same。That is。

 you don't need to make any changes in the scripts， so this is another facility。

So always leave your name here so we can know and if we need it， just come here in the future。

And change the IP address， IP address， internal， external anyway， if you have a VPN， as I said。

Even better。All right， then that's all。Let's save here and let's exit Let's ping now。

 how will it ping？We need to ping the names then， for example， it gets your machine ping。

 but not IP address。But as a web ping， look here， it's responding correctly。

 the web equivalent to the IP address here。Web2 also has are you responding？

It is important that you check first if they all have communication。No Russian slow down。

You have to do it step by step， without skipping steps， the debug is RDB2。

 all of them are responding successfully。No package is lost， calmly， just right。

So with all our communications done。Now comes the part you have to pay attention to we need to enable SSH for our communication via SSH in a direct way and for that we need。

Duke Key based authentication。So how does it work？We basically need to create our key and our server。

 which would be our node， which would be。Our main machine and create a key。

It is through this key that we will make a copy and republish it on the machines that we will manage。



![](img/af531e6b7d84ce25b2d2428df164dc14_19.png)

So here is our server machine and we will create our key on it。

And then we will replicate and copy to all of our machines that we will manage。Why this。

 because we can have secure communication without needing to use a password， because instead of。

We work with passwords， we work with keys。That's basically it。

 the difference is that communication will be direct。So when we want to access our machine remotely。

 we need to set a password， it goes straight away because our key was the key of our server。

 it was shared with our。Machines that we will manage。So it might sound a little boring。

 but she'll only do it once， so the other times you won't do it and it will be easier。

That's why we're creating this lab setup class here。



![](img/af531e6b7d84ce25b2d2428df164dc14_21.png)

So it's a bit annoying， but later it will become very practical。So let's go then。

 let's go back here to our server machine， our node machinech and。

Let's create our key The system itself creates it automatically。

 just run this SSH Keegan command and it will create it for you automatically。

But before that he will ask some questions。No need to answer。

 Just press enter The first question is where will your key be located？Look in the default directory。

 even though it is a hidden directory。Sish is the name of our key for each user。

If I am working with the root user， which is in my case， it will create in your user。

If you are working as a regular user， it will create a directory under your user。

Then just press enter OK， are you going to point out a phrase to me， no phrase neededed。

 no password needed， Just press enter。😡，And that's it， see if you've reached this page here。

In this part here。

![](img/af531e6b7d84ce25b2d2428df164dc14_23.png)

So we created a key here。One key here is yours， our identification。We have our fingerprint。

And the image that is a random image that was created a random image， that is an image here。

Random There are billions here for us to create and we are working with two，5，6 more。

 which it's a very strong photograph with T and our 3072 rupees。In other words。

 it is a very long key， very difficult to break。So super powerful machines will take a little while to break this down。

 so it's very peaceful and very safe， because the whole world uses it， then you have no problem。

 for now you can continue using it correctly and a random image that they create。

So every time you create a kegan， a different image will appear in your case。

You are viewing it will definitely be different from mine here， this little image here。Well。

 that's it then it has already been created Remember the location of our important key， Here it is。

 look， the location of each one and with that， now what do we need to do？

We need to copy these keys and put them on the machines we are going to manage。

So let's SSH into each machine with the copy。So how does it work。

 I just followed this command SSH copy EdZ find where the public key is。Okay。

 it's not private and public。Then we will do an SSH Look how easy it will be Web1 at Web1 web1 and my username is web and my address。

IP， which would be our host name， How we edited on the hosts， so look how much simpler it becomes。

 Web1 web 1 Just that。Press enterter if it is the first connection， which is in my case here。

 it will tell you。If you want the connection to be continued。Yes。

 it will ask for the password only the first time， the first and only time it will ask。

So all my users Web1， Web2， DB1 and DB2 have the same password which I put here 123456。

 this is my password， obviously don't use weak passwords， 123456。That alone is enough， okay。

 but he'll only ask once。First and only time。So we can make our connection once this is done。

 you can read here that it already shows you that in the future you no longer need it。Okay。

 you can get it here， copy this code here correctly between double quotes。CopyI'm here on my user。

Note how you can see， I'm going to delete it here and let's paste it。For example。

 given an SSH web1 at Web1， exactly as it is here， press enter。It goes straight into our machine。

 in this case， it is a Ubuntu machine。

![](img/af531e6b7d84ce25b2d2428df164dc14_25.png)

Oh there， so I entered my machine directly without a password and without bureaucracy。



![](img/af531e6b7d84ce25b2d2428df164dc14_27.png)

So this is what we need to do for our anible。This is how he will manage all of our machines。

So that's why it's important to configure our initial setup correctly。

And it is like this with all and will be like this with all our other machines。

So let's get out of here XD， let's go back to our node machine。And now， so we can finish。

 let's repeat on other machines， so we did it with Web 1， let's do it with our Web 2。Same thing。

 it's the same command， you just have to follow the file I left， all the commands。

That we are using here in our classes so you can follow step by step。Web2 is also the same thing。

 it will ask for the password only， first and only time。So  one，2，3，4，5。

6 all done test the web connection too。It's important to get this right。We connect here。

 in this case， a rock Linux。Let's go to our DB1 for our database machine， one same thing DB1 at DB1。

It will ask for the password only once， and then you can take the test directly without a password。

Db1 same thing。Db1。Connected successfully。And finally， DB2 is also the same thing。DB2 at DB2。

 it will ask for the password only once，12，3456。So we can do our configuration。

And let's test it here now。SSHDb2 DB2 DB2 fine。Herear the connected。So that's it。

 we configured it and were able to access it， all our communications， they are okay。

So they have Python installed and SSH configured。So we've finished our lab set part。

In the next classes we will return to our Ansible， let's do our setup， let's do our installation。

 and we'll continue with our classes here。In the next classes we will do。

 we will now focus on our teaching。So it's important that you do do it step by step。

 if you have any difficulties， you can send a question。

Just follow exactly what we do in our class and there won't be any problems。

There won't be any problems if you follow our classes correctly。So I hope you enjoyed it。

 if you have any questions， just ask you can do it on our course forum。😡。



![](img/af531e6b7d84ce25b2d2428df164dc14_29.png)

Hugs to everyone。