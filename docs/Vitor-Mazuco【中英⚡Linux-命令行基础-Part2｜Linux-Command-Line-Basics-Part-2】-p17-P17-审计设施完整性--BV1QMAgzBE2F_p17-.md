# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p17-P17-审计设施完整性--BV1QMAgzBE2F_p17-

Hello everybody Well， in our class today， we are going to take a practical class here。

So let's start with ISO。So when you download an ISO， when you go to install a Linux system。

 the first thing。Thing you have to do is see your integrity。Okay。

 so you need to see if that ISO is not corrupted or if that ISO is not compromised。It's okay guys。

 because this has happened a few times， including a recent case with Linux Mint。

You can see that there was a time when her ISO was compromised by hackers。So guys。

 this is a very important part， because if you install a compromised ISO。Hey guys。

 there's no point in you doing later security， because that whole image， all that。

That system is compromised。So how can we verify or even authenticate？

Whether or not that ISO is compromised。A simple check and you will see the sum of the MD5 hash of the downloaded ISO and the hash that is being displayed。

On the official site， so how can we do this when you download an ISO， it could be it。

What is the ISOtype， Linux OK， guys， any type of it， it could be Ubutu， fedora， Debian。

 Linux Mint anyway， when you download its ISO for example， let's take one of Ubutu version 16。04。2。

When you download an ISO of it， you have the MD5 hash sum here。So they all have it。They all have it。

IO M5 sum。They all have it for you， for example， the ISO of 1067 here。

 so you can see it's checkum here。Then you can check what the hash some is。

Let me get a mirror here so we can see it here。They all have the MD5 hash sum here。All ISOs have it。

 they all have it， so you can check the sum of this type of system。So let's take it here。

 for example， here from Mariu Buntu Ser。So let's go here， go to this website here， so if so。

 I want to download it here。Uubuntu Ser ISO for X for Ar。

Would 64 be this ISO here So in case you want， you download it。

 I've even downloaded it here on my machine before， because it's a little heavier。

 so it can take a long time。Then I opened it through the terminal。So I entered their directory。

 opened it through a Linux terminal。

![](img/384bca95703d12ae997ee41526eb97e1_1.png)

Okay， we can run and check if the MD5 sum is correctly displayed by the skies。



![](img/384bca95703d12ae997ee41526eb97e1_3.png)

Official website so how can they do this， we can take a Linux and run the MD5 sum command。

This is the command that will be able to verify the authenticity of the ISO you downloaded。



![](img/384bca95703d12ae997ee41526eb97e1_5.png)

And obviously the numbering must be the same。So let's run here。

 the MD5 sum command is the command here in Aubuntu。

Let's use the server command our Uuntu Ser and see what is the MD5 sum that will be shown to us。

So I downloaded it， so you download your ISO and run this command called MD5 sum on your own Linux。

It could be in CSS， Debiian Uuntu， fedora， Red Hat， whatever。So here you go。

This is our network in M5。And this here is our ISO。



![](img/384bca95703d12ae997ee41526eb97e1_7.png)

Okay， we downloaded it now， as you can see， we can go here to the official website that you downloaded。

Oh， that's all， they all have the MD5 sum here。Okay， either MD5 or SSH。But let's use MD5。

Let's open it here。Here we have all the MD5 hashes。Here we can see。



![](img/384bca95703d12ae997ee41526eb97e1_9.png)

Then we can get it here。Are resolved by our terminal copy。



![](img/384bca95703d12ae997ee41526eb97e1_11.png)

And let's press C F in our browser to see if we can find it here， here， here。

Our MD5 matched correctly with the ISO image。You can see that these two here are the same。

So here the MD5 hash matched correctly。

![](img/384bca95703d12ae997ee41526eb97e1_13.png)

You can see here， you can make the comparison。

![](img/384bca95703d12ae997ee41526eb97e1_15.png)

So this is an image that is not tampered with。And obviously。

 there have been cases of ISOos being corrupted。Okay， so this is a very serious flaw。

 because when you use and install a corrupt ISO， then。You can no longer provide any kind of security。

 really okay， so this one is one over one of you already installing it before you install it。

Before you use a Linux， whatever it may be， it is important to check its authenticity first。

To be installed。So this is a precious and super important tip for you to start doing other types of security。

On your Linux， so here's our tip， let's move on to the next class。



![](img/384bca95703d12ae997ee41526eb97e1_17.png)