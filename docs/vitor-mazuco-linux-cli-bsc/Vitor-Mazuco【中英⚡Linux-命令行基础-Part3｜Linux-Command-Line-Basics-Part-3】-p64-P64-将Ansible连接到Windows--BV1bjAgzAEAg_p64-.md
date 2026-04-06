# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p64-P64-将Ansible连接到Windows--BV1bjAgzAEAg_p64-

Hello， everybody。Guys， another class， this time we are going to install and configure our anible for our windows。

So let's do the interconnection and remote management of our AnsIible program here。With Windows。

 so we need to take some steps first。We have to install some programs。

 do some configurations before we can do it right， it's not as simple as it is on Linux。

So the first thing we have to do is install PowerShell on our Windows machine。

 I am using Windows Server， install PowerShell version 7。

Here on Microsoft's official website you can find the versions right， so at least version 7 OK。

 so I'm going to install version 7。2， so after version 7。

The version it was released to open source by GitHub。So there are many other resources。

 well important ones， so at the very least， install version 7 on your machine。

Also remember to configure the firewall on your Windows machine， configure the firewall correctly。

 release the necessary ports or even use a VPN。If you are going to use your Windows via the cloud or somewhere else。

 use a VPN for that。So we can have a direct connection without having any kind of firewall problem or any problem of antivirus。

 and all of this has to be observed by you beforehand。So first thing is to install PowerShell here。

Check if PowerShell version 7 is actually installed。

Because it is through him that we will make all our commands for our football。



![](img/090712e16d31ce4a681cb8a7abe3b300_1.png)

Well that done， now let's go back here to our Linux， our teaching， our node， let's do our setup。

Here we also have some prerequisite libraries。But before that。

 let's create a directory for Windows here so we can make a basic connection。

 let's create a file so we can do just a connection test。For now。Then in the next classes。

 we will make other configurations。Indeed here， so let's go into the Windows directory。

Let's update our PP。We have to install some packages so we can configure theirs in my package。Well。

 we have to do it right。It will do all our configuration from our anible to our to our windows and we will。

Install the Winarm Par， which is Windows remoteote management， which is this one。

We also install Kbuus 2， in case you come to configure it on an addon。

So we're going to configure and install these two programs here。

 so it basically tries to connect via SSH to a remote machine。But in Windows we use another program。

 which is Windows remoteote management， which is In， which we call。

 which is a protocol based on soap over HTTPS created by Microsoft。

This is basically what we use to connect our teaching to our system， our windows。

Also remembering that your machine's IP address or host name must be configured here on your Linux。

Windows Server So for example， I've already configured it here on my hosts， Ping Server 2019。

 which is my machine here。IP address。It is important to leave our host name here as well。

 but you can use it as a host name， you can use it as direct IPV4， you can use it via IPV6。

 so it doesn't matter how you want to make the connection。Our machine。

 so the first thing is our Windows folder， let's create it here， we have nothing certain。

Let's create our authentication file。We have to create our authentication file。I will create。

" I'm going to call it any any， but you can name it whatever you want。I'm going to name him Vor。

 because it is my username on my Windows that is authenticated。

And let's configure my IP address here。Let's start here。This is a file that is there for you to use。

But then we will change that later in the next classes。So here we're going to add all of our windows。

 our IP addresses。If you have more than one Windows， but anyway， managing 34。

56 Windows puts all your IP address listings here。Host name here below our Windows Association session。

It is important that they all have the same username and password so we can create just one variable。

 a single authentication， this is important too。

![](img/090712e16d31ce4a681cb8a7abe3b300_3.png)

So all machines on Windows， if there is more than one。



![](img/090712e16d31ce4a681cb8a7abe3b300_5.png)

Have just one。Having the same username and password to facilitate our variables is like putting authentication here。

What is this here， my Windows user？Remembering that he must be an administrator user。

We can make the settings His password is 12，3456 OK， my user and my password is my Windows password。

The connection type is an urm。And ours here is the validate。

Ignore so we can ignore the validation certificate in this case。

The default port it runs on is a 5986。So if you need to release the port on your windows。

 release the port somewhere。Firewall anyway， something and Do 5986。

 this by default you can change to port 5985， but it is not the port that is encrypted。

So I don't think it's very advisable to change the port。Port 5986， which is his default port。

 that's fine， but by default， as it's on the same network。That's why it's good to use a VPN for this。

So you already have better security for that， so once that's done， let's save it here。

 saving it here。We have our file here。And now let's go back to our windows and let's enable our modules for our anible。



![](img/090712e16d31ce4a681cb8a7abe3b300_7.png)

Let's enable our settings here。So let's go back here to our Windows。

 remember that you have already installed PowerShell version 7。

 it is already installed and configured on your windows。It's easy， easy。

 just download and install a simple executable file。Come here and open your shell。

 run it as administrator。One detail is run as administrator。

 so always run it as an administrator to have all permissions。And all possible configurations。

Is it in system？Then go to the system 32 folder。So that's important too。Otherwise。

 the settings will not be made。And now let's enable a configuration script for Ansible。

 for our Ansible configurations， R and our system。So just run these commands here that are available to you。

Let me put it here。I don't think he allows it here。Let me just copy it here to a better file。

So the first thing we can do is confirm our version。

You can run this command here PS version table to show the version of PowerShell version 7。

This is already more than guaranteed。There's also the part here。

 it's also nice that it's compatible with previous versions of our Powerhell。



![](img/090712e16d31ce4a681cb8a7abe3b300_9.png)

So this part here is also important Okay， now that we've done that， let's go back here。

 but we have to run these commands here。We can enable our ansible to be able to use our configurations in this little file here。

In truth， go download it from our GitHub to configure it so we can connect our soccer team。



![](img/090712e16d31ce4a681cb8a7abe3b300_11.png)

With our system。So just run this command here， these four， five commands here。

 so we can do them here in the settings。

![](img/090712e16d31ce4a681cb8a7abe3b300_13.png)

![](img/090712e16d31ce4a681cb8a7abe3b300_14.png)

Next to our file on our GitHub。Let me stop here， paste the file here。😡。



![](img/090712e16d31ce4a681cb8a7abe3b300_16.png)

Let's go hearar another。Another variable， file， file。



![](img/090712e16d31ce4a681cb8a7abe3b300_18.png)

You can copy one by one， no problem。We can do our configuration here。



![](img/090712e16d31ce4a681cb8a7abe3b300_20.png)

![](img/090712e16d31ce4a681cb8a7abe3b300_21.png)

Just run this command here。

![](img/090712e16d31ce4a681cb8a7abe3b300_23.png)

Then we will run PowerShell here。

![](img/090712e16d31ce4a681cb8a7abe3b300_25.png)

Then sign up for ours here。From our archive。It will download our file from our GitHub。

 which is a ready made file。For our blog to be able to do our configuration。

 it will be enabled immediately here in our system。So this file will fall here。This is our result。

If you have any questions， just run this file here。These commands are here。

 Are you looking at our GitHub？First， you run this one。Then this one and then this one。

 this one and then this one。There is no mistake， just do these executions and our anible on our windows is ready for us。

Be able to make our settings。Well， now let's do the Ping test。



![](img/090712e16d31ce4a681cb8a7abe3b300_27.png)

So let's go back here to our Linux here and let's do our ping test。So we're going to use the module。

 the module and Ping， which is the Facebook module already installed。So the command is this one。

 we will use Ansible。Let's call our variable windows here。



![](img/090712e16d31ce4a681cb8a7abe3b300_29.png)

Which is our file here Windows。

![](img/090712e16d31ce4a681cb8a7abe3b300_31.png)

Let's call our file that we created， which is in and minus for module。WinPing module。

 which is this here the specific module for Windows and press enter and see if the response。

Look here， you see here the response was made successfully， that is， our communication is now ready。

From our ensemble T windows， right R。Communication between our Linux is vital to our windows and from there。

 we can now do it。Continue our settings and most importantly we don't need to install any kind of agent。

 it's our Windows， so that's what's cool， so we don't need to install an agent， updated or just that。

 it's enough。So we can make our settings remotely。So we will show it in the next classes and remember。

 right people again， be careful with your antivirus firewall settings， port settings， certain。

Settings， other settings you need regarding security。As I said。

 use a VPN if you are on different networks， it is important that it makes our communication more secure。

So， regarding security， you have to be very careful。If you need to release the door。

 the door specifically。So this is very important， so that's it。Any doubts or questions。

 follow exactly the commands that are in our file。Any kind of correction is also important；

 whatever comes， whatever I do， it will be in our archive。The correct commands。

 If any link on our GitHub has changed， changed， etc。

So it's important that you follow our configuration file。

All the corrections will be there and our video may have some other type of command with some。

Type of another URL link， but in our file everything is updated correctly， okay？So guys that's it。

 so if you got there and that's it， I also for you two other links also from the documentation itself for you to read。

 it is important that you read this so that you can understand how other types of configurations work。

 so that's it until later。

![](img/090712e16d31ce4a681cb8a7abe3b300_33.png)