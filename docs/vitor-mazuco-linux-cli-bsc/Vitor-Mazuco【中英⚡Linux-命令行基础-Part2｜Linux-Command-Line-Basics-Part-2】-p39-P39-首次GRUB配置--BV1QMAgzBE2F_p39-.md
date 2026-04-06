# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p39-P39-首次GRUB配置--BV1QMAgzBE2F_p39-

Hello all students Today we have another class here。

 we are going to make some edits here on our blog， we are going to do some tests。

And as I said last time， always do it on a virtual machine。

 because if there is a problem with your real machine。

 it will be more difficult for you to recover and fix it anyway， so do this in a virtual machine。

Well， by default， we will now configure our file。He usually stays。

 I think it's in almost all distributions。This is the main file where we make our configurations。

 it's part of our group。Here we have some simple configurations that we can do。

The main thing is here。Time， time out style。Let's change it to menu so we can see。Our little menu。

So here are the options， if you want to know more， access the documentation link that I sent you。

In the last class， what about our timeout？When we turned on our Linux here。

 did you see that it loads directly by default？

![](img/dc0e6fd4a5e4ae2db4982ee455a5486e_1.png)

It doesn't show the grub， in other words， it does not have any type of time out， when you turn it on。

 it quickly boots up the system。

![](img/dc0e6fd4a5e4ae2db4982ee455a5486e_3.png)

So here you can do it in seconds。Okay， so let's leave it as default， like 10 halves。

So our time out1 halves。O default， leave it as it is。

 because this is where we configure our kernel to leave it in the next classes。

We will only change it here in the timeout style line。Menu is timeout 10 and 10 seconds。That's all。

 save the file and exit。And let's update our group。So every time you edit this grub file。

 every time you have to update grub。Orre that grub Command2 dash a void config that works for S Red Hat？

Finally， systems of the。From the Red Ha。Update grub or that grub command2 for you。

The command in the file， so every time you update the file， it updates the source。



![](img/dc0e6fd4a5e4ae2db4982ee455a5486e_5.png)

Let's say it's this one Okay， let's do the test here。I'm going to in it6 my machine。

Then it will reboot here in the virtual machine， and we will see Grub appearing to update here。Oh。

 the heat，6。

![](img/dc0e6fd4a5e4ae2db4982ee455a5486e_7.png)

Oh， do you see here， I don't know if you can see it。10 seconds， if I do any kind of command。

 then it stops counting。You can see that it stops counting and remains static until you choose what type of system you want。

Select。Not only that， but the systems are the advanced ones。If you have more than one kernel option。

 if you have updated your kernel， it will show all options here， I only have one。

 so I'm going to upload this kernel version， then it will start booting normally， loading everything。

The system's here normally。Okay， so that's our difference that we made here in this class。So guys。

 that's it， it's a simple configuration， here we have other configurations。



![](img/dc0e6fd4a5e4ae2db4982ee455a5486e_9.png)

Let me go into my system here so you can see。Let me SSH in here again。



![](img/dc0e6fd4a5e4ae2db4982ee455a5486e_11.png)

![](img/dc0e6fd4a5e4ae2db4982ee455a5486e_12.png)

So we can show you some settings here。So we have some configuration files here。

In addition to the default， in the Bo grub， we have a directory with some settings here that we can change。

In addition to the RTC itself， we have to。And this file of ours here， right。

 which we edited via default grub， right， which is our main file。And we also have grub， etc cea。

 grub。Here are other settings that we use， so it's a little more complex。

It has many scripts and modules， so if you don't have much knowledge。

 I don't recommend you mess with it。But basically the default grub。

 which is the file we created to be able to configure the appearance menu or hide or show a menu。

Choose what type of kernel we want to choose， what type of kernel we want to load。

On our machine and background images。We can also include this， themes， among other things。

 it's here at point D it supports the most complex configurations， such as the configuration parts。

More customized， so I don't really recommend you mess with that。😡，And in the boot grub。

 which is this one， we saw it。It stores image and theme files so we can customize the appearance of our grub。

We'll see that later， but just so you know， there are some sources here too。Fonnt size。

 that kind of thing too， we can update the Grub CFG here。

So we have some things here that we can change。And if you also want to deal with basically what is a little more complex。

 let's say。You can see his enumeration。In what order does he read the scripts。

 here is another curiosity。For example， Su LSC1， Can you see the header here？Then there's the theme。

 then he goes and makes the loading order here。Do not change these scripts。This is important， no。

 don't keep changing it， because otherwise it's kind of difficult to recover later。Okay。

 but that's it just for you to see as a matter of curiosity by number 005102030。

 then load one script at a time。Well， so that's basically the setup order。In the next classes。

 we will make some interesting edits here。So that's it， until later。



![](img/dc0e6fd4a5e4ae2db4982ee455a5486e_14.png)