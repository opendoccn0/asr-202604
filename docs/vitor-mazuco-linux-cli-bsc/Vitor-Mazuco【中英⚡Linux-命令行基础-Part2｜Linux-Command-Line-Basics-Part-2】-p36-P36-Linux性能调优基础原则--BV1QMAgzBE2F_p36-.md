# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p36-P36-Linux性能调优基础原则--BV1QMAgzBE2F_p36-

Hello， how are you Well， in our class today we are going to talk about optimizing our Linux kernel。

 which is basically people， and for you to optimize your Linux kernel for general purposes。

 most red had distributions work。Very well in the Linux kernel is extremely stable。

 as is the entire Midwest operating system。They are stable and obviously the kernel is one of them Okay。

 but if you get the best possible performance from your Red hat， for example。

 you might want to apply。Here are some system optimization skills to get the best day to day performance。

It is possible to do this， you can change and greatly improve your performance and that of your Linux。

 but it must be done。Very carefully， okay guys， because any kind of error， the smallest one。

 you can literally break your system， you can leave。It is totally nonfunctional。

 so we have some rules for you to be successful and one of them is never test configurations。

Servers In production This is kind of obvious， kind of logical， but a lot of people do it。

Change it there， change one line and let's see what happens。Never do this okay。

 always test on systems that are not in production。

 so that you can at least put them into practice later。In production at least three tests。

So you change the line in your kernel， do at least three tests， then at least you can put。

For production， is that okay and at the end of it， always make a plan。Okay guys， before you start。

 make a plan of what you want to get done， what optimization you want to do。Want to arrive？

A good plan prevents fatalities from happening in your production system。So enough talking。

 the interesting part is hands on。So from the main directory to make the changes。

 it is there in CD Proc。

![](img/f8cb37094d03beb37dc5920f0860e4b8_1.png)

All right， guys， this is where we have here， which is the directory where the details of your kernel are located。

So if you do an LS on this directory， here we have several types of information， among them Rs。

IDs Look how cool， So these are the ones here in blue， the countless ones are theIDs。

 they are the processes that we are executing。Remember they in the top command， for example。

 so each of them has an ID。The numbering。This numbering and these are the ones here。

Then you can get details of those idDs。Other than that。

 we have some other types of commands here on this side here it is like for example UMedline。

 for example， which shows the kernel line that。Was used for your current Linux image。

We have the info here， which is the detail of your memory use。

Here is some information about your hardware。Very interesting This is very interesting for you to find out。

 for example， how much CPU you are consuming information or。

 the word itself tells you CPU information about your machine。

We also have the partitions part as well， the Partition letter P Let's see where it is。

 here is partition， which is also really cool because it will list all the storage devices on your。

Linux and Partitions too， we also have the modules as well。Herear the word modules。

 the modules of all kernels for use， okay， we also have the core that。

It's very interesting core which points to the current state of the system。

And several other types of systems such as VM， startup， timetimer， stats， in short。

 we have several types； here is some interesting information。And as I said in the beginning。

 these IDs here you can get information in detail。Look how cool， for example。

 if you come to give a CD 947， for example。

![](img/f8cb37094d03beb37dc5920f0860e4b8_3.png)

It gives a CD947 a number here， it will get some information， it gives you a status。



![](img/f8cb37094d03beb37dc5920f0860e4b8_5.png)

Be able to view status。Then you will get all the information in great detail about that type of system。



![](img/f8cb37094d03beb37dc5920f0860e4b8_7.png)

In this case， here is the SSH system， look how cool， so we take this ID 947 here。

 remembering that they are random numbers， Okay guys。

 so it's not exactly a fixed number for all systems。Okay， even though they use the same system。

 they are random numbers。So here we have the ID 1947， its status is with the name of the SSH service。



![](img/f8cb37094d03beb37dc5920f0860e4b8_9.png)

We have some interesting information， like how much memory it has， what it is using memory。



![](img/f8cb37094d03beb37dc5920f0860e4b8_11.png)

The swap， we also have some information here about how many CPUs are allowed。



![](img/f8cb37094d03beb37dc5920f0860e4b8_13.png)

Ll's USACP use allowedloud 3 at most Okay， you can use another allowed memory as well。

 which you can use anyway。

![](img/f8cb37094d03beb37dc5920f0860e4b8_15.png)

![](img/f8cb37094d03beb37dc5920f0860e4b8_16.png)

So we have some interesting information here about that specific process。

So this part of the processes is very interesting。So guys。

 finding ways to optimize your Linux performance is on CDProc。Passes okay。

 this is where the important part of your system is。So we have some important details like this API。

 which is a binary interface of your application， but we will never use this part here since the encryption part provides encryption。

Commoippsig DMmCrypt。It's very difficult for us to change this。

But it changed Bang Look how cool this is in case you want to change the debug directories。

 if they are enabled， you can obviously change that from here， but it's not very common either。

In addition to the debug part， we also have the dev part， which is used for some device adjustments。

 we also have the FS， which is the interface to the virtual file system。

It can also change the file Max as well， which is， for example， the maximum number of files。

That can be opened simultaneously， so if you give an FS here in the example in File Max， for example。

 you can change the maximum number of。Open files simultaneously， so we have here approximately 98。

000 files open simultaneously。You can change this if you want。So it's just an interesting example。

We have it here， continuing here in the kernelel part， yes。Here changes are made to the Linux kernel。

 which are many， we have many， many variants。Here to be changed， we have the。Net networks。

 so you can change networks。We have SunNRPC， which is the NFS files。

 user which is the user and finally VM， which is the memory interface。Virtual all right guys。

 so let's go over some areas here for you to change in your file。And for you to change。

 we have two types of commands， here we have the echo command for you to actually send a type of change to some type of file。

And also the SYS。STL also minus W。Which serves for you to write the type of command or STL that you are？



![](img/f8cb37094d03beb37dc5920f0860e4b8_18.png)

It has all kinds of changes to your kernel。

![](img/f8cb37094d03beb37dc5920f0860e4b8_20.png)

So it's a you， what makes the changes？We have some types of options。

 such as the one that shows all the variables in your kernel。



![](img/f8cb37094d03beb37dc5920f0860e4b8_22.png)

![](img/f8cb37094d03beb37dc5920f0860e4b8_23.png)

They are not； there are many variables and a lot of content for you to see。



![](img/f8cb37094d03beb37dc5920f0860e4b8_25.png)

Okay， so you can see that we have many interesting areas like kernel Network Perance。



![](img/f8cb37094d03beb37dc5920f0860e4b8_27.png)

![](img/f8cb37094d03beb37dc5920f0860e4b8_28.png)

CDRM devices。Do you see when it turns on the drivers or not？



![](img/f8cb37094d03beb37dc5920f0860e4b8_30.png)

We have a lot of stuff here from XFS。

![](img/f8cb37094d03beb37dc5920f0860e4b8_32.png)

From the kernel too， hear all kernel power off changes。



![](img/f8cb37094d03beb37dc5920f0860e4b8_34.png)

Here is the command to turn off。

![](img/f8cb37094d03beb37dc5920f0860e4b8_36.png)

Anyway， quite a lot and many variables， there are many commands here so you can change and optimize the watchdog as well。



![](img/f8cb37094d03beb37dc5920f0860e4b8_38.png)

It is also interesting that you can use the IPV4 internet watchdog for networks so that you can change。



![](img/f8cb37094d03beb37dc5920f0860e4b8_40.png)

![](img/f8cb37094d03beb37dc5920f0860e4b8_41.png)

IPV6 IPV62 it also has a lot of net stuff filter Finally， users finally directories。

 there are a lot of things that go into it， so let's make a simple change to our kernel for you。



![](img/f8cb37094d03beb37dc5920f0860e4b8_43.png)

![](img/f8cb37094d03beb37dc5920f0860e4b8_44.png)

Be able to see good， very basic， let's give it a name， how do you give it a name？

You will see all the information about your Linux kernel， your host name， your kernel version。

Your kernelel version。Let's for example， change， as host name， we will go here。

Cat process Col host name， for example。The kernel information is being。

We will change this type of name using Echo Echo。No Colel host name。

Let's go one less name you can see here we changed it， correct？We take out 110 and put it in。

We just made a simple change here in our kernelel。Okay。

 now we can edit our kernel in a more consistent way。Let's go in the CDCCLD directory， we have some。

Some interesting words， like for example， some files。In case you want to configure。

 they all end with。Conference All right Conferenceence is where you will change your kernel file permanently here。

So for example， if you want to， for example， use an idea of all the parameters， for example。

 for example， you can change the kernel there in system CTL。



![](img/f8cb37094d03beb37dc5920f0860e4b8_46.png)

![](img/f8cb37094d03beb37dc5920f0860e4b8_47.png)

Then you come here， take a type of parameter that you want to change， for example， here in IPV4N。



![](img/f8cb37094d03beb37dc5920f0860e4b8_49.png)

Change for example， hear the connection part， for example， ping， for example， Ping connection。



![](img/f8cb37094d03beb37dc5920f0860e4b8_51.png)

NAT IPV4 ICMP Ping or ignorere if you want to change this。

 from here you can change this line or you send an echo command or you change it permanently。



![](img/f8cb37094d03beb37dc5920f0860e4b8_53.png)

So we want to be able to change these parameters here， so let's see here。



![](img/f8cb37094d03beb37dc5920f0860e4b8_55.png)

Let's， for example， do a test， let's ping our machine ping local host， Is it pinging？Great。

 why is it dripping， Because our parameter in our fileNet IPV4， we'll do a grip here so you can。

Visualize it is here as zero or ignore or if we are going to allow it， this allows it， right？

This parameter can be used to ignore all ping requests， so you can ignore all。

Ping requests into our machine。So how can you do this or the echocho command？How did we do it。

 the E command， so you you send variable 1 in place of0， then it is binary， one is0。

 and one is either yes or no。There in the Prac。Net IPV4 ECMP ignorere。

Or each of them is a different file type。Then you get an echo of the ping again。C。

 no longer it doesn't drip anymore。 Okay， there's no way to ping anymore because we changed the proed part in the kernel。

And if you want in any way。But if you restart your system， you reboot， you can see that it will。

 that it。Go continue pinging， let's reboot here and at6。

 let's wait for it to reboot again and see how it goes。With ping。Let's ping here。

 doping worked again。屎。So I mean， it wasn't a permanent change for you to permanently leave this。

Change and you need to create a conference file there and etc。😡，So in this case， for example。

 we will create a file in the P command。Conference All right， so you come here。

 create a file and copy that entire command or that entire variable with the value that。

You wantNe IPPV4 ICMPline underline ignore when value equal to1。All good。

 the same command as Echo okay， so saving reboots once more。

Now you will save it permanently in your kernel。All good， so every time the kernel goes up。

 now you will permanently change your change。Let's go back into our machine here。

Let's ping local host。Does it ping。No， no， it's not working anymore。

 so it is already automatically recorded in your kernel。All right guys。

 so this is a simple way for you to make changes too。

You're kernel in a very practical way and right at the root of your system。So always be very careful。

 do more machine testing before putting it into production。This is just a small example。

 and whenever you want to make a change， test it once， twice， three times， four times， five times。

 to see if it really won't affect any kind of problem on your machine All right。

 so what's the way you learned how to update and tweak your Linux kernel？



![](img/f8cb37094d03beb37dc5920f0860e4b8_57.png)

All right， guys， that's it， Hus tall all。