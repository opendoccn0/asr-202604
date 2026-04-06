# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p40-P40-自定义GRUB第一部分--BV1QMAgzBE2F_p40-

Hello all students， Gu， another class， this time we're going to talk about our group。

We're going to talk step by step， and let's also start to be able to customize our group。

There are several types that we can use。So， not just some parts， we can move the images too。

A background image on the fonts， the kernel type or font size， their color， among other things。

So let's see here。Let's study our default file， so defaultult Gub， which is our main file。

So we did it in the last classes， we configured some things here， but we will talk。

A little more detail。Well， here we have our default Start with zero， What is it O default， O default。

 it is the default boot entry for our kernel。So our system itself， our Linux， it enumerates。So here。

 in this case， it starts with zero， not him， it doesn't start with a 0，1， 2， 3，4， and so on；

 it defines which kernel you will use Why did we talk about kernels at the beginning of our course？

They are highly updated。It is constantly updated to the website itself。

They're in the kernel and over time updating the system， whatever you are using all of them。

 with the。Time will update， some are faster， like Linux for example。It's really fast， right。

 a system that updates constantly and there are others that are slower， that take much longer。

For example， the Red Ha S system， so it takes a little longer to update。

So how does this work O default Grub Ze， he always defines it as the。

Basically the latest kernels that you forget you installed on your system。So let's see here。

 let's come back here quickly so we can see come back here。

 it's that sugar command so we can see the order it is。Ourlin sees our kernels， so run this command。

 since O is what you will see。It's normal for you to have more than one。

But you can only use one when you boot your system， only a single kernel type is chosen。

So this command is running here， whether you have it or not。So if you have。

 update your system more thoroughly with the upgrade or if you are。

Using upgrades so you can see the different kernel versions。So here we have zero here。

0 is always the last one in whatever you downloaded， but you can have more than one version。

So here it is， 01-2-0304。You can have five，6， seven， more， whatever。

 but it doesn't usually have many versions， then he will do the cleaning too。

It asks you to do the cleaning， so it stays here in the boot partition， the kernel part。

So here we have version 5 of our kernel。Version 5。4 is a very backward version， so to speak。

So you can choose what kind of thing you want， what you want your system to be given。

What kind of face does the system carry？Why is this important， I already mentioned it next time too。

 in the past classes， because sometimes you install a very recent kernel and we have problems。

Video card problems， hardware problems， video card problems， for example。

 is very common within NVIDIA or AMD， so it is very common to have video card problems。

Any virtualization issues or any other issues with any other type of system you use？

So when you install a very recent kernel system， right， it can happen， okay， it's not。

 it's not always， but it's not very rare either。Okay， so it's average if you are using a system。

 for example， a desktop， a desktop system， even the user。And Uuntu Linux Mint fedora anyway。Linux。

 which is a system that also updates the kernel a lot， may have a problem。If you have， for example。

 using NVIDdia using a video card。Why is this a problem because they update so fast that other systems and other programs take a while to catch up。

 let's say。Thus， and correct our mistakes。So that's the problem。

That's why he always leaves the older kernels here For example， we install kernelnel 5515。

 then I want to use it。And it causes problems， no program will boot， it doesn't work correctly。

The video card does not come up， I have a dedicated video card for example， and it doesn't go up。

 so all of this is very relevant， so you come here to grub and update to a previous version。

So you can leave， for example， here in version number 3， which is this 1 or 54。Which is the oldest？

Do not use the recovery mode part， this is a specific part。

In case you want to enter a part of recovery mode and try to recover。

 but I do not recommend you do that。Always use the part that is generic。So for example。

 I have two kernel versions here， just the 15 and the4。So either I would use zero。

 which is basically my last one that was installed， or I would use number one。

 which is the same thing， or number three， then I would use that kernel version。Okay。

 so this is the number he will choose， 0，1， 2，3，4， so editing here，0 is always last。

But you can put the number three if I'm not mistaken。We see an earlier colonel。3， version 3。

So you can come here and upload version number3。Then you save the Grub update and it will load this type of kernel。

But we have a problem， for example， if you pin the kernel and over time you will update your kernel constantly and。

It will download new kernels to your boot， which is your directory here， the boot。

 including it is a root directory。The DF here for you to be able to visualize is a specific directory and a dedicated directory。

 let's say。So for our kernels。If you fill it too much， it has a certain limit， all of them。

 no matter how big your HD is， it has a very small limit。

 if you fill it up too much and don't clean the old cars， it will give you a panic， so to speak。

So you have a slight problem let's say we have， so you only use this here when you really need it。

So you only use this type of grub change mechanism here when it is really necessary。

When it is really necessary， and be careful when you upgrade and download new kernels and don't clean the old ones。

Okay， so this is a tip that I'm passing on， it's very important for you to know。So continuing here。

 now let's go。Here we have part of our group， our timeout。We've already seen it。

 the time it takes for him， for you to choose here。But we have a change here， if you put minus1 here。

 we put it as 10 seconds。In other words， it will wait 10 seconds to boot； if you put minus1 on him。

 he basically has no time left。It doesn't let you set a time， so it will disable AutoStartt。😡。

So let's see here。Let's save， let's go ahead and update Gub here so we can update our system。



![](img/87c77256848d62e01890d6b4505f7e5c_1.png)

And let's give it an in at6 as it is very fast， there is no more time。Do you see here？

I don't know if you can see it， but there's no more time。So if I don't come here physically。

 press enter。It won't boot on its own。So you reboot for example， the machine。

 it will reboot and will stay stuck in grub， forever until you boot。



![](img/87c77256848d62e01890d6b4505f7e5c_3.png)

This is not recommended if you are going to use it remotely， so be careful。Don't do that。No， no。

 don't leave it static if you don't have physical access constantly， you can。

Do this if you have a notebook， for example， you take it up and down。

You switch operating systems constantly。For example， you use Linux and want to switch to Windows。

So I recommend you don't leave it at minus1 for servers， especially。

It is always important to leave it with automatic mounting so that if you are going to reboot or restart。

And he can climb it by himself。So this is very important， and you have to use it carefully。

Here we have other settings， we have our distributor， no need to change anything here。

 it's basically。We basically see what type we are using here， Rs， our kernel。R LB's release， OK。

 but the most interesting part here is the CDM line。Default。

This one is basically the options of our Linux kernel for all the entries in our menu。

So when you set it up here， we have some settings that you can use。Here we have the Q Sp version。

 which is very common； it is the default option if you are using Santos， for example。

 a red Ha system it disables。The verbose output of our boot displays a graphical splash screen。

So we have some optional options that we can change， as I am using Uuntu so I don't have this option。

 here it's a little different， OK， but you don't need to change anything either， practically。

 I don't see much need for you to change the Linux CDN。

I said if you add the kernel options to all our menu entries。But I don't think that's very cool。

 but you can do that too， no problem。But I think it's more interesting for you to use the default because it doesn't make much sense for you to keep switching。

Colonel all the time， because they are always constantly updated， so it doesn't make much sense。Well。

 continuing here， we have a slightly more interesting part。

Here we basically have the part of our time， of our terminal， our console can be left like that。Okay。

 I don't think it's interesting for you to disable this or change this here。Okay。

 but the most interesting part one find here is the graphic resolution part。



![](img/87c77256848d62e01890d6b4505f7e5c_5.png)

If you look here， it's very small。

![](img/87c77256848d62e01890d6b4505f7e5c_7.png)

So we can increase the size of our terminal， our grub， the resolution a little。

So you can change it from here， so， for example， let's change our XF mode here。

You can leave it in a static way。Some fixed resolution are in an automatic way。Using R。

 our word auto will automatically calculate。But before that。

 we have to know what kind of resolution it supports， so let's do an in at6 here。



![](img/87c77256848d62e01890d6b4505f7e5c_9.png)

This is very specific to each terminal， to each monitor。So let's go in here as it is as minus1。

 so it will stay here。Use the C key on your keyboard。Here look。

 the C key here lets you enter the grub Naaw。Do you see here？So here it's a little more advanced。

And with that， we have to visualize what type of and what type of screen our monitor supports。

So you can basically use the video info video。Write info。So we can see how much he adapts。

But I think there is a lot。Put the pager set here。Write set， pager。Equal to one。And video info。

 ready， better。As you can see here， I have these resolution options。I think 1024 by 768 is ideal；

 Pel height is an important one and here the height is 768 pixels which would be HD。

Then it would be a little bigger。But I think this one is the most interesting。

 so you have to see what type of monitor it supports。Nowadays。

 most monitors support a resolution of 600 pixels。If it is very old， then you have to keep it at 480。

But it supports it， it's good， we increase it a little。So 1024 by 768。

So this is the resolution I'm going to want， okay， and this skirt。Here。😡，If you boot from your ISO。

 restart your machine。To start from HD。

![](img/87c77256848d62e01890d6b4505f7e5c_11.png)

Okay， let's go， so it's 1024 by 700 and668， so let's come here and edit our Grub file again for us。

Enlarge a little of our terminal screen， which is too small。So let's edit our Gid GFX mode here。

So it's a little bigger 768 pixels。Wow， the difference now is a grub update。And at 26。Let's go。



![](img/87c77256848d62e01890d6b4505f7e5c_13.png)

6ix， now it's bigger。Do you see here？So it's improved a lot。

So that has already increased the size of our grub a lot， so it's already a little bigger。



![](img/87c77256848d62e01890d6b4505f7e5c_15.png)

What can help， it has the auto option。We update it， but it calculates automatically。

But I don't think it's cool， but it might help too。So folks that's it。

 we have other settings for our grub， but it's not interesting for us to change them。

I'll even show you here， the main thing is this。It has the Linux part and the ID。

I don't think it's cool for you to mess with that， there's the recovery part too。

It is not recommended that you disable the recovery mode of your kernel。

 because sometimes you may experience some kind of problem and you don't have that kind of resource。

 so no， don't touch it。What I think is cool is this one here。When grub starts， it beeps。

That same beep you get on your machine。If you usually have a notebook， you don't。

 but you have a desktop on servers。There's that little signal， that little beeping sound。

So you can comment here and heel sound like a little baby。Yes， it is legal。If you want。

 take the test so you can find out。I'll leave a comment。If you don't want to。

But I think it's interesting for you to see if you really want it or not。So guys， that's it， okay。

 that's the main thing， that's what I think。In Grub editions。

 we have other settings such as background image， font， among other things。But the main thing。

 the most important thing was said， which is the default part， here in the Timeout kernelel section。

 I think all of this is very important and all the precautions you should take。So guys， that's it。

 I hope you enjoyed this class if you have any questions or concerns。

 you can ask them in our course so that's it and see you later。



![](img/87c77256848d62e01890d6b4505f7e5c_17.png)