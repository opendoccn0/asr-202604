# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p90-P90-监控Windows系统--BV1bjAgzAEAg_p90-

Hello all students， How are you Guys， Another class here This time we are going to do our monitoring on Windows systems in our Prometheus。



![](img/b21a41283bb193a7f66b5c85eda59883_1.png)

So it's a simple little system， we're going to install it in inexecutable。

And it allows us to get metrics on our Windows system。It works for any type of system。

 Windows server or desktop system OK， it works for everyone， there are all these metrics here。

 what we can get is， everything that's here on this little list here。

 on GitHub itself you'll be able to see。Active directory database system and other systems that use the virtual machine part as well。

Networks， disks， CPU OK， so you can monitor all of this correctly。

 so it's quite a lot of things and many。Metrics even， and like I said， it's pretty simple。

 it is inexecutable。You don't even need to configure anything and it will open a page， a web server。

It's the same thing we have in Linux， it will open a page on the specific port there which is port 9182 and it will be able to。

Get the metrics and we will index them here in our Prometheus on our server。So here we go。

 so let's do the installation here， open your GitHub link。😡。

The link is here in the releaselease releases section。Let's open here， open all the releases。

 the versions of the program。You can download the latest version。No problem。

 you can download the latest version， which is usually a version that has the bugs fixed。Anyway。

 those things。Here is the version。You will definitely download a different version than mine。

Because updates are not concurrent， so there is a large community behind it， always updating。

But not that， no problem， you can download the latest version there， here are the links， look here。

There's MSI， it's 64 bit。I'm going to download the executable version here， but it's very simple。

Just click on it， download it and click on it， and that's it， it's already running。It's very simple。

 you don't need it。Configure nothing， you don't need to edit any type of file。

 you don't need anything。😡，The only thing you will need to do is configure your firewall。

You need to open it on your Windows server。If you are using an antivirus or any firewall。

 you need to open the port。From the sky of your windows are configured correctly in the sky。

 in your antivirus。Finally， you need to release port 9182 for your Prometheus so the server can see the metrics。

This is important， you can configure it later on your windows；

 I don't know if you are using an antivirus， usually when you use an antivirus you open the door。

Right there anyway， so you have to do this on your Windows machine。

So it's important that you open Do 91820 I downloaded it here。

 here as Windows Explorer and just run it。You can double click on it， run it How。How to root。

As a user， administrator。To run。And it will run， it is basically very similar to the Linux system。

He goes here， he will turn the little door and it will open。So it will open here。

You can come here at localHost。Local host 9182 Here it is， Look， see。It's the same thing as in Linux。

 here we have the matrixtri part， which are the metrics that we will look for in Prometheus。

Do you see here？It's the metrics， it is， that's a lot of metrics， you can see it's a lot。

 it's a a lot， so it will monitor a lot of things on your Windows system。So all this year。

 was he going to throw there in Prometheus？Well， you can also download the MS version to run in the background too。

 if you want。MS version I find it more practical， he double clicks on it and it runs in the background。

Let me give you run permissions。And they will create a services。

You can even view it in your services。I think it's already running。Let me see here why it's a wheel。

It's already running， so I prefer MS because it will run in the background。

 it will create a service on top of the services。From your Windows。

 in case you want to stop your little system， in case you want to stop anyway。

 here Windows Explorer is looking here and I prefer MS。Which has the little file right here？

It's all here already。In case you want to stop。Stop here， start stop， there is the log part here。

I think a log file too。Event log2 Anyway So here it is Look， I prefer this one。

 it runs in the background if you prefer to stop this case。

 you can come here on your Windows server and edit。But it's the same thing。

So you download here either the version itself， which is the one I prefer， or the executable itself。

 you have to let it run there visibly。As we showed in our little window。

So download one or the other of your choice。But anyway， once this is done。

 it is important that you open port 9182 on your firewall， etc。Okay。

 so you need to visualize if you are using an antivirus in the firewall section。

 you are configuring your internet network。And you need to configure and see all of this correctly。

 whether or not it is released to your door。Okay， now that we've done that。

 let's find our IP address， so let's go then， so find your Windows Ser IP address。

I'm using a Windows Ser here 192171 Come on then bar the。It's accessible。So that's great。

 so you need to access it externally。And see if your metrics are accessible here。

 the matrix is the part he will use， and it is available here。

 so it's ready for our Prometheus to collect all this data here， look。It's say a lot。

So he's definitely going to pick up a lot of stuff， it's a good thing you didn't promise。

 you don't need to configure the IP address part， configure， do aynchronization。

From our Windows with Prometheus Ser。Unlike Zabs， for example， installing the agent。

 configuring it in short， a lot of things， here you can already get him to kind of work alone。

 he goes there， Prometheus goes there， gets the data and that's it。Very simple。

 so they are independent， so to speak， so that's the cool part。



![](img/b21a41283bb193a7f66b5c85eda59883_3.png)

Well， let's go then， so we have to edit our target。Just like we did in the other configurations。

It's the same thing here。Let's see， here in Prometheus。

 Prometheus and ML be very careful with spaces。Be very careful， Okay， it's case sensitive。

 this will not give an error。Be very careful， do you have the identification too？Come on。

 then let me copy it here， the code is exactly another job name。Here it is， look be very careful。

 okay， guys， one， two， one， two， two little spaces， one， two， yes， be very careful one two， yes。

 it won't give an error， all good。Put your server name here， I'm going to hunt for Server 2022。

 which is the name of my machine。Or whatever name you want for your Windows， anyway。

 you are free to choose the job name。You can put any name you want Okay。

 it's just so you can identify。And it has to be the unique name， there cannot be repeated names。

 obviously it has to have a unique name， so here you put the IP address of your windows。

IPV4 IPV6 address anyway， it has to be accessible， your Prometheus must be accessible。

9182 at the door。

![](img/b21a41283bb193a7f66b5c85eda59883_5.png)

Exactly like it is here， look。

![](img/b21a41283bb193a7f66b5c85eda59883_7.png)

You don't need to put it， as I said he， automatically the view itself automatically searches for this。

 for this URL， let's say。So that way， you don't just need to configure Port 9182 in the IP address of your Windows Ser。

 just that。Good， save and know。This is how we edit a file， we have to restart our demon。

 our Prometheus。Then restart and see if it's running。See here in the status。

If it is not active running but failed， it is because you edited the wrong file in the indentation part。

I had， as someone who is more experienced， I had a problem with this， because it is annoying。

 I can say it's very annoying because it's invisible， you can't get any clearer， so be careful。



![](img/b21a41283bb193a7f66b5c85eda59883_9.png)

All good and let's see here in our Prometheus status that the server is already being monitored here。

So it's working。So here we have the configuration part of the scan scraping， so to speak。

What's up guys， the matrix is here， our windows is already being monitored by Prometheus。

 and here we can open it。A lot of metrics。Here Windows CPU clock since I only have one Windows Ser。

 if I put any one it will look for the only one that。We have to be Server 2022， so here it is。

We have four cores。01234 I'm on my virtual machine， I put it as four cores and here it is， look。

 it's use or if you want to filter。Then you have all the metrics we're going to study right now。

 host name here。😡，Here you have the IP address， instance or if you have more， you can filter here。

And he already gives you the same job。2022 is already fine， right， if you have more than one。

 since we don't have more than one， then it's the only one， well， folks， that's it。

 it is already being monitored and is working perfectly。Ours。Ours。A monitoring。So guys that's it。

 I hope you enjoyed it， it's very simple， download the version you want from your Prometheus here。

 as I said， I prefer to use MSI。It runs in the background and has a service file for you to edit。

 or if you want to see yours in。Your little window。

 both will work fine and you don't even need to release the firewall， the antivirus port， etc。

 all that so that's it， if you have any questions， you can ask them on our course forum and see you later in the next class。



![](img/b21a41283bb193a7f66b5c85eda59883_11.png)