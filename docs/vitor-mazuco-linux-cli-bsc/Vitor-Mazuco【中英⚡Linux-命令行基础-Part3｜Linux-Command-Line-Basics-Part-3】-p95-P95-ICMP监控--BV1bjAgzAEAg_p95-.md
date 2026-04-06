# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p95-P95-ICMP监控--BV1bjAgzAEAg_p95-

Hello， everybody。Guys， another class that this time we are going to talk about Ping。

 but mainly about ICMP Ping。Which is very important for us to be able to monitor IP addresses。

 monitor and host name。Which is very important for our monitoring。IP address， IPV4。

 IPV6 or even a host name or DNS， in short， we can be anything monitoring him。

And it's a very important subject， but the Prometheus is native by default。

Let's go to the recording of this class， it doesn't have any kind of native metric for this。

It doesn't have a native feature for this， so we need to install a third party program。

You are here on GitHub， the most used as this Ping Explorer， it uses it works with our ICMP protocol。

 so we can do all types of monitoring。Of IP address， or by DNS host name。

 IPV4 or IPV6 and the Ping settings， its size， history， timeout。The interval and many other things。

So it's quite complete， it covers all the topics we need here for our monitoring。

 such as latency packet loss。Is active or not， which is our essential monitoring。So pay attention。

With the installation。It's a simple installation， but you need to follow what we're going to do here in this class。

This is important。So， no。Don't change things because I've tested them there to exhaustion。

So it works the way I said here。In this class， so let's do our installation here。

Let's see here in releases。Always download the latest version， maybe the version is not this one。

 but always download the latest version； I was unable to do the Deb or RPM installation on the De part。

There was a problem okay， I don't know why there's a problem， it must be some kind of bug。

 so their demons are， having problems， so I think I'll do the installation via GZ It is valid for all types of operating systems。

Anyone who comes to use Red Hat USB system or Debian， fedora Santos Linux， anyone？There's works。

So copy the link here so we can copy it here。

![](img/1239de0d4a694bef98b1ea58d59f0893_1.png)

Okay， let's download it here， runW， get and copy the link to our target on our GitHub。

It's just a single binary， it's here。We will unzip it， but it will only extract one binary。Okay。

 and with it we will throw binary there and create our configuration file and put it in ourCron tab。

 that's what we're going to do here， so let's create a directory for it here， MKDIR Ping Explorer。

 and where our file will be configured。Let's unzip TXF， which is the name of our program。

 which is Explorer， Run LS here。As I said， it will only extract one binary which is our ping Explorr。

Let's copy this binary to our location， right， then CPP Explorer。

They're in the place where our binaries are。So copy it there， copy this binary to our directory here。

And now let's create our configuration file。Take care， it is a configuration file of the type。

 so you need to be careful with the indentation。With the syntax， everything is fine。

 otherwise it will give an error， then I suggest you open an IDE for this。

 use an IDE regarding spaces everything is fine， so again， the same rule applies here as well。



![](img/1239de0d4a694bef98b1ea58d59f0893_3.png)

So let's see here our creation， are configd。Create a new file here。And let's open our file here。

 our text editor。

![](img/1239de0d4a694bef98b1ea58d59f0893_5.png)

Let's see here， then copy the same content exactly to all the necessary settings。So saving here。

 so let's go then， Is it there an explorer？So here is our target。This is mandatory。

Targetets are our targets that we want to monitor IP address， IPV4 or IPV6。

 any type of address or host name will show this to you。

The DNS part is important that you maintain the DNS OK， so the DNS part， it asks you to leave a but。

 it will use the system itself。But configure your own DNS server here to be able to find our host names。

Our refresh， which is the break part， so you put here the time you want in the ping that are ping options。

Our payload， which would be the size we're going to put here， our ping， our history。

Size the timeout is his monitoring interval。Two seconds， one second， finally， 10 seconds， one minute。

 it all depends on what range you want。

![](img/1239de0d4a694bef98b1ea58d59f0893_7.png)

All good。So saving here now let's test our binary。So， Mr。Let's open the SRC。Local， local bin。

Local bin Ping Explorer。It's like this， Config patchch。And put our TC path here， which is our file。

He needs to ping explorelorer Config。yMl。So this here is our complete command。Call us。

 first call our binary， and then we call our configuration file。

And press enter It will open here exactly like this。

 It will open a simple web port on port 9427 Okay， so this is the door Prometheus goes through。

We will index it there。And Prometheus is a web page just like Prometheus。

All our metrics will be there， okay， so it worked， it worked， let me close here。

Now let's let it run now， let's put it in our Chron tabab。

I tried to create a demon for it and failed， okay， I don't know why I did it here in different ways。

 it didn't work。Which would be ideal， a demon for him， but I'll leave our cron tabab in the crontab。

It will work perfectly too。Only when you edit your file， do you need to kill the application？

Ultimately， it kills the application in the process。And then it will restart itself。So let's go then。

So that's our command， then copy it all。Copy it all， it's all okay， everything that's here。

 copy it and let's go edit our crronab Crron tabab。Cron tabab Z。

 which is for us to be able to edit and let's go then。

 we have already put some configurations in the classes。Past。Let's put our ping here。

Our command here running in the background， Ping Explorer， the Pa tar binary is here。

Our configuration file that we just created and configured。Save and know。

Then the new crron tab will be placed。Reload your demon。Just to make it easier。

 here is the not least important one， let's open the door。

 what is the door 9427 in your nose from your Linux if you have are using again。

 like I am using a Linux or 101 red Hat system opens。Your firewall poured again。

The important thing is to reload here。All done。Now let's go then， so the door is door 9427 Okay。

 so this is the door to heaven here。

![](img/1239de0d4a694bef98b1ea58d59f0893_9.png)

Ay I said。I installed it on the same machine as my Prometheus， so here you go。9427。

 it's working already。And there's one here that's the default for the entire Prometheus system。

And that's it， it's working， look how cool！It is already monitoring the IPV6 address here。

Our target is our IPV4 address and our DNS， and we have all our metrics。Como oppinging La a。The best。

Lowest latency at the lowest latency， the average latency。

So here we have all the pink parameters and whether or not it is working。Our pinup。

 which is the simplest metric。So it's already working， look how wonderful。

 so now what are we going to have to do？We have to configure our target。



![](img/1239de0d4a694bef98b1ea58d59f0893_11.png)

We don't have it here。So let's put our target here。So open up， let's open our Prometheus file here。

The main file。It's true that it's Prometheus。YML and let's put the new target here。Then copy it here。

 you can put a new job name。No problem。I ping an IP address and the same local host if it has like me。

 if it has on some other machine。If you have any other instance。

 then you put the IP address and port correctly。So you put all the settings correctly。

 since I'm using localHost， it won't change anything。



![](img/1239de0d4a694bef98b1ea58d59f0893_13.png)

The port is a 9427。

![](img/1239de0d4a694bef98b1ea58d59f0893_15.png)

9，4，2，7。

![](img/1239de0d4a694bef98b1ea58d59f0893_17.png)

So this is the port for our Ping Explorer。

![](img/1239de0d4a694bef98b1ea58d59f0893_19.png)

What do you need to put by default？As I said， it will always look for metrics。

 if it's some other patch， some other path， as I said in the last class。

 you just need to configure it， but it's not necessary， it's really quite simple。



![](img/1239de0d4a694bef98b1ea58d59f0893_21.png)

Save the file here， saved。Let's take a look at our Prometheus demo and watch it。

You have CTL restart Prometheus， Prometheus， which is an agent updated the file。



![](img/1239de0d4a694bef98b1ea58d59f0893_23.png)

So you have to do a restart here， let's clear our target cache。Updated， all done。Look at him here。

 R ping。四。😊，The ping is working， here's the up status。See， Stay up， Ping instance， excellent。

 so it's already working now。Our monitoring is our scrap， our scanning is already working。

So that's it， no error of any kind Great， let's go then let's look at our goals。

 let's study our metrics， so we have their basics， which is pning up to see if it's working or not。

Oops， here you are or are not working here we have our job instance and the version is one。

 it's working。But let's go through the main ones， so let's go then ping underline。Hey， come on。

 let's start with response time。The latency time is let's say the round trip time in seconds。

 which is the Ping RRTT best seconds。RTT Best seconds is here。Since we only have two targets。

 it will only show the two of them。Here。😡，So here we have version 6 in the IPV6 version。

These are our tags on our labels， our labels so we can filter if we want。



![](img/1239de0d4a694bef98b1ea58d59f0893_25.png)

So here it is。Let's improve here， let's put other IP addresses。

 let's go dark Config fileile and let's put。Here at Google Ad， for example， Google。com。

Then it would be a host name。Save the file here OK change save， so it will be a host name。

 so it will monitor both its IPV4 and IPV6， if it does， then it's our host name。



![](img/1239de0d4a694bef98b1ea58d59f0893_27.png)

Here we will save it as it is in the crron tabab。We need to locate ours。

Let's say our binary that is running in the background。So use this command here to find it。

 the PS to the XpipeGP pipepe GrP is the name of our program which is Ping Explorer。Once that's done。

 let's kill what's running in our K tabab， the command that is running in our control。

 not our contact， but his command， which is this one here。So let's kill， here we have ID 3451。

 so kill 3451。Excellent。Then it will restart right after， because our crrontab is always active。

To see that he has already， in fact， already returned。



![](img/1239de0d4a694bef98b1ea58d59f0893_29.png)

Okay， so has it been updated yet， so it's really fast。

You just have to kill the application and it will update our file there。

So now it will monitor Google。com。He wasn't there until then。If we run the same command again。

 the same metric。It's already here， look， Google is already here being monitored so much IPV4。

As for the IPV6 version， that's fine。So it is already correctly monitoring our target here。

So our host name is already being monitored。There， as I said， you can put all the IP addresses。

 host name， whatever you need。So here we go， so let's see here。So here we have our best latency time。

 so to speak。We have the worst， which is the worst， We look for the best and sin for the worst。

So here's the time， I think it's a lot。It is a very complex numbering then。

 but it really doesn't change much，001001007 This one is the worst。And then make the comparisons。

 they use your tag， your ping， we also have our graphs here， that's the cool thing about Prometheus。

Because it is very simple， it helps a lot in our monitoring。So here we have our worst latency time。

Now let's look at the average time here。So we have the worst， we have the Min min。

 which is the average。There it is， a more interesting numbering because it excludes the extremes。

Sometimes it may cause problems， anyway， in a monitoring process。

 it is always good to use the average values so that you have a more realistic value。

Let's say it is necessary。Well， here we have the best， worst and average latency。

Now let's look at our standard deviation。Which is our RTTSTSTD3 seconds。Okay。

 it's another very important metric。You have all our values here。

Our standard deviation is the main one， which is our packet， our packet loss。

So you want our Ping Under loss ratio。Look here what our packet loss is see。

 it goes from  zero to 100，000， right？Until one， so this is our scale here。

So that's always our metric， people use it， so from zero to1。So it's just like that。Delic。

 let's put it this way， our monitoring， okay， so here are all our values that we have here。



![](img/1239de0d4a694bef98b1ea58d59f0893_31.png)

So our host name can be updated here， our DNS， which is important for it to be able to use on our face can also be used here among other settings and patterns。

All good， So guys that's it， okay， it's a simple lesson， but very important。



![](img/1239de0d4a694bef98b1ea58d59f0893_33.png)

Here you can monitor all your pings in a very practical and functional way。So that's it。

 if you have any questions or concerns， can you talk about them in our course， so that's even more。



![](img/1239de0d4a694bef98b1ea58d59f0893_35.png)

![](img/1239de0d4a694bef98b1ea58d59f0893_36.png)