# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p38-P38-GRUB介绍--BV1QMAgzBE2F_p38-

Hello， everybody。Guys， another class， this time an introductory class to talk about a very important software。

 which is our grub， which is basically when we install an operating system， whatever it may be。

And Windows Linux they all need a bootloader。The bios。

 your motherboard of your machine needs a bootloader， not only your computer， your cell phone。

Tablet2， they also need this type of system， which is basically a bootloader。

 which is software that loads the operating system， then when you turn on your computer。

 after you turn on your machine， it's on Linux。We use what is calledGub， which is our boot manager。

So this little system here， what's here， you must have seen it somewhere。

Maybe when you boot your system， it is a system that is there available to everyone。

Linux systems that we use most red hat， Linux， Uuntu， Debian， Linux， Mint， fedora， etc。

They all have the same type of system， completely free。It is also a platform because if you want。

 for example， to use another operating system together。With Linux on the same HD。

 on your same hard drive， you can use it and useGub。

So we can know what type of system you want to use。You'll want to use Windows。

 you will want to use a Linux and not only that， but you can also make partitions of different。

Types of Linux， different types of windows anyway， depending on how much your hard drive can handle。

And not only that， it can also edit configurations， programmable interfaces。

And also the recovery modules too， which is quite interesting。The Grub recovery module。

 in case of any type of failure or any type of problem related to， to your Linux system， that's fine。

So he is the main one， today we use Grub version 2 in the stable version。

Version 1 is a legacy version， no longer used。But basically， it is the system that we use natively。

When you install your Linux， it already installs grub by default。

Some Linux distributions don't let you see it right away。For example。

 let me restart the system here just so you can see。When you boot。

You can see here what grub hasn't even shown yet。Some systems such as Uubuntu and other desktop systems。

 such as Fiora。Also， among others。If you don't have any other different operating system on your HD in the same partition。

 it won't show the。Gruub is by default， so when you boot it goes straight。

If you have any other partition from any other system， it could be Windows 2。

Then it pauses and automatically shows you grub so you can choose which system you want。

You want to boot into your computer and it's just a bootloader， it won't change。

 it won't change anything on your computer。For example， if you have been using Windows。

 it will not change anything in Windows， as I said。

 it's just a piece of software that loads the operating system。When you turn it on。

 then it's basically a boot system。So if you want， for example， to choose Windows。

 it starts with Grub and then it plays there is the Windows system and it loads normally。

Do you use Windows normally without needing the group？So that's how it works， basically。

Here is an example from my Uuntu system， I can't see it very well。

 but I think you can see it more or less when you start it up。As I showed now。

 it already loaded directly。If you are having this same type of problem on your virtual machine or on your real machine。

 you。You can come here to restart your system and press the left Shi key on your keyboard。

I'll show you here that pressing Shi is very fast here。And here's grub。This here is our grub。

If we had some other different operating system， for example， Windows。

 then it would be here for you showing the Windows system on Linux。

It also has the recovery mode system as well so， for example， if you have installed a kernel。

 we will see that later。In case you have installed a kernel， it's that kernel， there's some problem。

 a kernel panic， any kind of problem with yours in your system。You can go up in recovery mode。

 not just in system。Video card system 2。Video card system is also common walking。

 so you can use recovery mode and maybe do some kind of maintenance before。

Some kind of command before loading the full system。When you load the chosen system or kernel。

So it already goes up quickly here our system， let me show you here on my terminal。

It would be easier。So here we have it basically。Run these commands in root mode when you edit a command。

 it is very easy for you to load the updates。We usually use this type of command here when you load our grub。

The Grub2 config， This is for Sos and red Ha systems for Ubutu and Debian。

The command is more or less similar， it just changes a little， the grub is this one。

So every time you make an edit in Grub， it will show you。

In the next class we will edit the RGub every time you need to recharge it。

 so this command here is MK configurefigre specifically for Uuntu。

This command here is only for Uuntu which is the updatedate grub， which is the same thing；

 you can see that it's the same thing here， but only the name of our command changes here。



![](img/3ad0f6a4a35e265b67046c171693ee01_1.png)

So guys， that's it。And also see in the manual。I know it's a bit boring but it's important to read the manual there are a lot of things there for us to see。

 it's a simple system but it has a lot of stuff， as I said， there are many， many things。

 there are many commands， many parameters here that we will see we will have other classes on this。

 about grub， how we can configure and make some customization source， images the kernel。

This is also important when you upgrade your Linux system。

Normally you install a new kernel and you end up with more than one kernel normally installed on yours。

In your version of your boot， this is also important for us to be able to see。

 because sometimes a kernel can cause problems， so we。

 you can use an old kernel from a previous version anyway。

 so we can manage all of this through grub here。So let's have some lessons。Read also as I said。

 because this is where we will generate our classes。

 so if you have any questions or want to know something more in depth， just click on the link here。

Of the manual， which is very complete。

![](img/3ad0f6a4a35e265b67046c171693ee01_3.png)

Oh， and most importantly， don't take this class or the classes you're going to take about grub on your real machine。

Please take these classes。These are the commands that we will show you in the next classes in a virtual machine。

 because Grub is a boot system and it is not good for you。If you don't have experience， use yours。

 no no grub on your real machine。Use a virtual machine， a virtual box， a VM， etc。

 use a virtual machine for this， because if there is a problem。

 you won't be holding onto your machine， it will be intact， so that's why it's important。

Do not edit or do these grub classes that we are going to do on your real machine。

Use a virtual box do it in your virtual box， so guys that's it。

 so the announcement was given and we will continue in the next classes。Until later。



![](img/3ad0f6a4a35e265b67046c171693ee01_5.png)