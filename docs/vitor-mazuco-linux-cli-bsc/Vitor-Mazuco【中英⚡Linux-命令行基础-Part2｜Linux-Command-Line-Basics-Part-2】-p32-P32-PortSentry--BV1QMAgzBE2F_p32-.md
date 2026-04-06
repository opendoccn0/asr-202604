# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p32-P32-PortSentry--BV1QMAgzBE2F_p32-

Hello everybody Well， in our class today， we are going to talk about a very interesting tool。

 a very good security tool。Even it is important， right。

 that it is a type of ideal for today called Port Cry， which it can。Detect attacks are so。

 or simply scans of any type of program that scans the port。Checks whether the port is open or not。

 checks the banners of that system， etc。And people， there's a lot。

Very few people know that they have this type of resource。So guys。

 it's a very important resource for you to protect your server。

To prevent programs from detecting open ports on your machine， even if they have。Open doors。

Then it can block that type of IP that used that one。The use of network scanners， computer scans。

 server scans， including the use of the powerful endMap。For those of you who don't know inM。

 we have already worked on some classes during this course。

 it is a powerful network scanning program。So we can use a counterattack right。

 from this program using port sentry。So we can even， write。

 make the interconnection with Facebook and even others。

Apps to further increase protection from threats coming over the network。

It can be on the local network， internet network， it doesn't matter。

 so my first part here is we're going to do an installation in the Midwest。



![](img/6fb2d7f6fdd55d30bc8577e947d2dc24_1.png)

Okay， it's a bit of a boring part too， we have to install it。

 we have to remember to compile it by hand。So let's follow the steps in our slide here。Okay。

 let's go first， let's first download our program。Let's install theW Get command here。

If you don't have it installed in your CSS， is it necessary to install it， All right guys。

 the command is with the command yum installed W get on your Ss。Do the installation here。

Here is aW get on the link that is there on our slide。Let's give it a tar because it's compressed。

Let's give him a tar here。Let's go guys into the directory， it's in beta right， version 1。2。

 but it will work fine。We just have one little mistake here。

 let's go into the directory here where we have our little problem。Let's configure the file in C。

 which is this file here。It has a little error people。In line 1584， it is easily corrected。

 because it is a simple line braked。In fact， there is。You can use the VIin command， the file name。

 but are the line you want to edit。

![](img/6fb2d7f6fdd55d30bc8577e947d2dc24_3.png)

So， in fact， what we have here is a line break。In this part here you delete it to pull the line。

Then it will stop being broken。The line here， Just that， there's just this little mistake here。

If you are using version3 or later， it is most likely already fixed。Your connection here。

Your file here。Guys， if there is this type of error here that we have。

 we just saw it is because there is no program。Compilation and C file。So to solve this。

 you can run the command group install development tools。Okay。

 it's a program that will install all the programs for you to compile programs in C all。

The compilers finally， this will help a lot that in this class for us everything is necessary， okay？

So just run this command and I'll even leave it on our slide。So if there are these errors。

 just edit and correct them。So once that's done， we can now run the Linux make command and do a bunch of things easily。

 easily， that has already run， we corrected it， we already made the configurations here and right。

 so we can edit here and make the configuration here。

We need to enter this little file here in the location so we can make the settings hear that。We want。

 so let's look at a directory here。Here comes Mr。 Loal。

 and we are going to do some kind of port configurations here。For example。

 the ports you must scan to block your scan。Remembering that this port must not be in use by any real service Okay。

 so you need to use other types of ports that are not in use。For example。

 you can see that he even left it here by default。So the TCP protocol ports port to port， port 11。

 port 15 anyway， these are ports people。You are not or that you are not using。Database ports。

 SSH connectionion ports。You can see they are not here In other words。

 these are ports that you should not be using for any type of program。

At the time of your configuration。Because you can't block that IP from the client application。😡。

So be careful， it's okay for you guys not to block IPs erroneously due to the misconfiguration of these ports。

So take due care here。So these are the ports we will be monitoring。

So if there is something scanning on these ports， it will automatically block that type of attacker's IP。

So you can even delete it here too， if you want， but by default， you can leave it here。

Configured even In fact， guys， we even have some files here for you to monitor that would be ours Lo files。

Here is the history log file。From the history。In fact。

 is a file of logs of IPs that have already been blocked， so you can even see it in this file here。

All right， so those are three interesting log files for you to look at and block。All good。

 then we have other types of interesting configurations， such as blocking the DP1， that is。

 we will block here people， the scanners， right， the UDP and TCP Scrs。Okay。

 so it would be cool if you used command number one， so we could block it too。Now guys。

 let's run our command here and when it is detected， what types of blocks will we？

People will use I will use IP tables by default。So actually this one is。I really like IP。

 but you can use other types of firewalls of your preference from your Linux Yes。

 I'm only going to use IP tables in this case， so we can use it when it's detected， right？

That scan IP tables goes there and activates the blocking， so we're going to give an input drop here。

 let's give one， let's。Drop， we will block that type of IP address that our program detected。

 that type of program。That was scanned， We will also work with TCP rappers as well， okay。

 we have to work with this type of program too。So let's go， I actually came here。

 let's enable this type of program and that the hosts deny and quotes our targets。Dni。

 how are you or just this one？If you want this here， then you can choose between one or the other。

This type of format is the oldest format。It's this format here， it's a newer format， let's say。

 but then you can choose which one you want to use so that。

Be worked with TCP Waters2 that's fine too， we also have the option to leave a banner if you wish。

Here look， in this part here， then you can run a banner， then you can choose a banner； for example。

 when the person scans you， you run this type of banner here， for example。Get out of here。

 you scoundrel， and an interesting banner that that scan is run。This banner runs at the same time。

Okay， so that's what's interesting All right， let's save。Let's go out。

 let's go inside the directory still and let's go。Now， guys， let's do it here。Let's start our demon。

Let's now run our scan and protect and monitor。In fact， the TCP port protocols are UDP ports。

All right， let's use these types of scanners in our program。Hey guys。

 you can even use IP tables so we can use less L lessN for you。

See here if any type of service has been blocked in your center。All right guys。

 and that's the main part。

![](img/6fb2d7f6fdd55d30bc8577e947d2dc24_5.png)

We have already finished in our centers， the monitoring is already done， it is ready。

Now let's move on to Uuntu on our system， which we will now install and configure。In Ubutu。

 we will run the command app to getinstall Party Center。Much easier， right。

 just do an app to get install and click OK。😡，So we can configure it and that's it， Guy。

 Are you ready yet， as already configured correctly， the configuration file is there and etc。

All good。 So you can even give an， etc。But the setup is the same We have the scan ports here， right？



![](img/6fb2d7f6fdd55d30bc8577e947d2dc24_7.png)

Of your system that you want to protect here are the advanced ports。

The ports you will delete the log files for you to see the history。Ignoorreed ports and blocked Is。

Here we will also configure here as blocklock UDP is1。We can block scans here。

We will not use routing， we will use our IP tables as well。I really enjoy working with IP tables。

 let's go here， it's in the same part here as the route。Let's use IP tables anyway， we can work。

 okay？And here you can also use the sneakers， which are already ready here too。

We don't need to configure our banner here， right？If you also want to use the banner， you can。

In case you want to。Then save and exit。You can， you can even see the settings also in the default bar to see the TCP mode as well。

How is it？The settings here are TCP mode， TCP， UDP mode。

 UDP2 OK if you want to configure it you can too。Okay， that's just you and if you want to ignore it。

The types of IP address are your local network， for example。

 just run the configure the ignorere file。Static So here guys。

 in this file you can make the settings so that some types are not blocked。Of IPs， for example。

 your local IP or your own IP。The IP of a machine， server， DNS， host name， etc。

 is here and you can enter it in several ways。Here， as per the example。

That IP address that you don't want to be blocked， which is fine with your IP tables。Then to finish。

 in Uuntu just run the Serviceport Century restart。You can give a status， including status。

 see if it is running and see if it is running here in the running。

And see if he's monitoring Look here， going to listen mode。So it's already being monitored here。

So it is already monitoring all ports。

![](img/6fb2d7f6fdd55d30bc8577e947d2dc24_9.png)

You can already see 1A1 and let's do a test here on our site。

Here we will take our 110 and try to use the IP。OIP ha。It's Ar Uuntu。

So let's take here the let's run the IP minus lowercase S， minus larger T。So press enter here。

With the lineup， you can see people who won't even be able to do the scan。

You can see that the scan has already blocked it， it was， Guys。

 this IP here from Stoos has already been completely blocked by Uuntu's IP tables。

You can see it here， yes， it's gone。It has already been blocked。

 you can even see it in the Sislog history。It's at until minus100。There in Uuntu here。

 let's take Uuntu here and tail here。You can see that it has already been blocked， here the O。

Here post 210， which is my 111 address， has already been blocked here that then was changed a long time ago。

 right？So all the doors here have already been blocked。

Just a simple scan and you won't even be able to ping。92， 1194。You can play ping。

 it didn't even work。And if you do it on Ubutu for Santoos2， you won't be able to do it either。

So if you come here on Ubutu 400，210， you won't be able to scan either。It will try to scan。

 but it won't even be able to ping。Another 90，210， which is my ass。

You can see that there is no more drip， right， the IP itself has already been blocked。

 it was already people， the whole thing Inep ran an inep。It was already people。

 it has already been properly dropped。With its central bearing， okay。

 you can even see it on your Uuntu。If you run the CA command there。

 it remembers that we used this in TCP wrappers， so you can。

Press enter and see if any type of IP address has been blocked here。Hey。

 so springs here in your Uuntu here。It has already been blocked here。

 it even blocks the IP address of your host on your Uuntu server。All right， guys， so that's it Okay。

 guys， it's an interesting class， he's not very well adapted to the Midwest， that's okay。

But you can see that it is properly blocked。In it， you can see that the ping no longer works。

Uubuntu's lineup for accents also doesn't work anymore either。

You can see it here You won't be able to run any scan and 102 for Uuntu you won't be able to run a scan either。

You won't be able to ping either anyway， okay guys， that's it。If something goes wrong。

 don't forget to run the IP tableables F command to clean it up。

There are your capital F rules All good， never forget this command， the meaning of Uuntu。

If you are going to use IP tables or 900。Then you restart the services of each of the programs。

How are you guys， so that's it， folks， our class today is quite interesting。

But you make the most of these programs？

![](img/6fb2d7f6fdd55d30bc8577e947d2dc24_11.png)

Hugt。