# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p65-P65-创建首个Playbook--BV1bjAgzAEAg_p65-

Hello to all students， Gu， another lesson here。After we did our ping tests and it worked。

 we now have many options for us。Be able to configure our windows for hour Well。

 just to give you an idea we can do a lot of things between installing or uninstalling them。

 executable packages， enable or disable some type of features of our windows。All this remotely。Start。

 stop or manage services we can also create or manage local users and groups on our windows that's cool too。

 we can manage install updates for our windows， we can search for files from remote sites。

We can send and execute any type of scripts that run obviously in PowerShell that you want。

So that's also amazing。And we also have a manager that we will see in the next class。

 which is chocolatelate witch。This is our little program here， it's really cool。

 you will see this in the next class， but just to let you know that it basically works as a program repository。

It's a specific management command that we use in Linux。We use Apttor Yum or DF。

Here we use the Choko command， we will see more about this in the next classes。But it's amazing。

 the platform works very well and makes things much easier， okay， but continuing here。

 the Windows modules for the blog already have a lot。So we have a lot of configuration options here。

I think the most interesting thing is that we can update remotely and configure the firewall。

 we can enable or disable the firewall， people， we can configure it as users。

 we can configure our hosts， we can also update our system as well， we can also reboot our system。

Here the reboot sometimes needs to restart the system anyway。And you don't have to do it locally。

Send a command through teaching and it updates our system， we'll see about that soon。

 how does this work in practice？In services too， you can update and disable a service。

 restart a service remotely。It's like I said， many other things， how to run a powerhe too。

This is also possible， among other things， okay， so here it is。

The Powerhell command we also have here as well。If you want to remove， update， etc， it's quite a lot。

 we used it in the last class， we used Winpinging， I remember we used this right at the end。

 so here it is look he also has it here look so you have all the documentation here。

 we won't use all of them obviously let's use some of them in this class we will configure the update。

Let's update Windows updatedate。Okay， let's download and install our Windows update。

Open a file here and then we will use the reboot command to reboot our windows。Everything is here。

 our documentation。Let's start our update。So here we have some categories of updates。

Here we have the updates， the critical ones， and the updates。

So we use this to install and update all security updates， updates。Updates， reviews。

 no appointment type。You can also separate this。If you just want the security ones。

 you want to upgrade。You want to give， basically， you want to filter even the update type based on KB and update number。

You can put a delay when will it start， basically， so you can do this， but let's use the most basic。

 the simplest thing here。

![](img/6346ba0222eb03c68ec1e7d11d9a088e_1.png)

Let's go back here to our Linux system。Let's use it here， let's actually configure our host file。



![](img/6346ba0222eb03c68ec1e7d11d9a088e_3.png)

Let's take it out of our editor and let's update our hosts。Let's go here to our hosts file。

Remembering that here are the configurations of our Linux servers that we used until。So。

 but now let's configure one for our windows， so let's put our file up here。

Let's copy and paste the same code we used in the last class。Our Windows are Windows vs here。

 IP address， among other things Okay， so let's set it up here exactly。

 just copy and paste and drop it into our hosts file， okay， that's important。Now let's did， okay。

 let's now configure our playbook。Let's start now to create our system。

So let's create a Windows updateate playbook here so we can update our file here。

Windows update in our file。Let's now create a script to be able to update our windows。All remotely。

 then you just need to copy the file that is there。Is there really no secret？Copy。

Let's update what is here in the Security Update Roups。

 which is what is here in the documentation itself。



![](img/6346ba0222eb03c68ec1e7d11d9a088e_5.png)

We're not even going to create anything beyond that， so we're going to use this one。



![](img/6346ba0222eb03c68ec1e7d11d9a088e_7.png)

Just copy and paste or copy our files there。Everything is complete。

Two important things we can do in our configuration is to use the correct backup method， which is。

Run S and use it as the user， that is， we will escalate the privileges。

 so we will run at system level。This is important。We log in as VTOR like we did in the last class we log in as VTR right。

 like the initial login， but to do the execution， we need a higher level， and administrator level。

 so to speak。So we put these two configurations here。

 like S and runners and with which user and user that。We choose the system， which is a user。

 let's say， system administratorist。So we can make our settings， that's fine。

And we're going to use it in pretty much all of our files。

The module we are going to use here is the name of our module and updates。

It is a module that is already in our football。We don't need to install anything。

 it comes preconfigured， and that's it。And now just run the right file here in the Windows hosts hosts。

 then it will fall here in our hosts。If you have more than one IP address or host name or IPV6 address that works too。

Anyway， whatever it is it will hit them all， just like it was done in Windows in ours。

Linux system It's the same thing， the logic is the same， okay， so that's it。

Just be careful with temptations。Okay， there's also another warning about indentation spaces or if you use the T key。

 it changes。So be very careful with temptations and spaces。Oh。

 not that there aren't any errors of some kind； Now let's run it。



![](img/6346ba0222eb03c68ec1e7d11d9a088e_9.png)

Let's go now let's go to our Ansible directory and run our file here Windows Update。Do you see here。

 let's run it now。It's very simple， just give the command Anible Playbook and Windows update。

Name of our file， that's all， and press enter here so we can update。So here's our update。

 it might take a little while， it's like an update， but it's already been done。See here。



![](img/6346ba0222eb03c68ec1e7d11d9a088e_11.png)

And it already worked。Let's see our update here。Let me see a Windows update here。Here。😡。

Our configuration has already been done here。Our Windows update here， our setup。Sure。

Now let's reboot， let's use the reboot module， which is this one here， a reboot。From our windows。

 so the reboot is very simple， just use this file here。Call the module。

 you can click here in a reboot timeout。You can reboot here， a delay if you want。

Are you already rebooted right now？So let's create this other file here。

So we can do our configuration。

![](img/6346ba0222eb03c68ec1e7d11d9a088e_13.png)

Let's create a file here that is a reboot。Windows rebootnet， the header will be basically the same。

 as I said。It will only change here in our tests Let's call it a reboot here， Just that How are you。

 how are you exactlyactly here in our file we will now run our file and our command here。



![](img/6346ba0222eb03c68ec1e7d11d9a088e_15.png)

The same Windows reboot command。Now let's watch him reboot， automatically press enter。



![](img/6346ba0222eb03c68ec1e7d11d9a088e_17.png)

Let's see here， see here， it's rebooting on its own， See here。



![](img/6346ba0222eb03c68ec1e7d11d9a088e_19.png)

It already worked on the machine remotely， the reboot is quick as you can see。



![](img/6346ba0222eb03c68ec1e7d11d9a088e_21.png)

And here。Since the task is not finished yet， but it is working fine。

 I will log in here and enter my password。

![](img/6346ba0222eb03c68ec1e7d11d9a088e_23.png)

All done， the reboot was successful。

![](img/6346ba0222eb03c68ec1e7d11d9a088e_25.png)

Let's see here with our good， look here。Done successfully， how are you Well guys。

 that's it then our group's communication for our Windows is now ready。

 it is already fully implemented and configured。In the next class， we will use Cholate。

 which is a very cool management program to install a。Lots of programs。

 installing and removing lots of stuff is much more practical。So guys， that's it。

If you also want to see the modules， the modules， we have many other modules for us to manage。

And configure here， so that's even more。

![](img/6346ba0222eb03c68ec1e7d11d9a088e_27.png)