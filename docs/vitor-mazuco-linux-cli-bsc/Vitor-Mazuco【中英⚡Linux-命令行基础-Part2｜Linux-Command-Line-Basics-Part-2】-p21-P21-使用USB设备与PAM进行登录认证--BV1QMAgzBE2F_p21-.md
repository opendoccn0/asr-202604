# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p21-P21-使用USB设备与PAM进行登录认证--BV1QMAgzBE2F_p21-

Hello everybody How are you guys Well， in our class today。

 we are going to talk about how you can do login authentication using a pendrive。

An external HD in short， you authenticate and use the penDrive as a token。So。

 instead of using the login and password， using the standard method that Linux brings you。

 you can use aUSB device， then you will be able to log in again and use your password。

Through this pen drive， everything is already preconfigured， encrypted and with passwords stored。

Much safer All right guys， so this is an interesting way for you to use it because you leave it in a way。

More interesting to access by some types of users， for example。

So you don't necessarily need to leave all the users on a penDrive for you to log in as。

Token and yes， some of your choice。So this is quite interesting。

 we will work mainly with the Ubutu and Debian server， but it is not ready yet。

Or is not fully compatible。According to my tests for Sanos， fedora， Red Hat， among others。Okay。

 that's it， I'll check out the new packages and if there are new updates。

 I'll leave the link for you， then I'll pass it on。I'll give you a step to work on。

 but the logic will be the same。So guys so we can get started。

 I'm here with my virtual box If you don't have a virtual box， you're working on a machine directly。

 then there's no problem just plug in your penDri， it can be any type of penDri Okay guys one gigabyte is already enough。

 but if you are going to work in virtual box you can come here to the settings tab。

Then it will give you all the settings for your system。USB Tab USB 2。0 controller。

Then you come here so we can add your penDri。I have a sandisk here of 16 gigabytes。



![](img/df47c3cd4bca027d219448ec2dd8b28f_1.png)

Just turn on your machine and it will start assembling right away。

The pen drive in your virtual machine。So guys， you need to use a pen drive， okay。

 there's no way you can use a virtual partition。

![](img/df47c3cd4bca027d219448ec2dd8b28f_3.png)

![](img/df47c3cd4bca027d219448ec2dd8b28f_4.png)

That's right， the system itself doesn't accept it。Here we are using Uuntu。

But there we have some types of differences for us to work with。



![](img/df47c3cd4bca027d219448ec2dd8b28f_6.png)

If you have been working with Uuntu or Debian from previous versions， version 16 is a Debian 76。

 Uuntu 14， finally。So just use this command here， the app get installed Pam USB tools releases SBT。

 but in versions of Uuntu Ser 16。04 onwards and Debian。8，9。Next。

 we have to add the repositories in the country。

![](img/df47c3cd4bca027d219448ec2dd8b28f_8.png)

In our system here， everything is fine。So let's add the AS we need here。

Because without it by default， it is no longer in the official Uuntu repositories in this version。

So we need to be able to work here with the repositories on our machine。

Then we can install both programs。Remembering that we are working with Uuntu Ser Okay guys。

 when you are ready to feel the ones I did the tests and still didn't。

 it didn't work out due to problems， of Python， incompatibility of some systems。

 I will release the step by step slide for you。It kind of does at least the installation part。

Now we will have to install disk 2。0。And that's it， now we can configure our Uuntu here。

How can we do it So guys， we need to know where your penDri is， then you can use the FD L command。

You can see that my PennDri is located here in SDB。

It is approximately 16 gigabytes for use here in our system。So let's use this penDri here Okay。

 so we can do that， how do you configure your USB for a touch type？

Just run the USB Tracing Conference a device command and we will add a device in its name。

That you want to give， and in this case I'm naming it USB tracing your device。Then he will see。

 it will do a full scan of your system to see if that device is a pen drive。Or not。

 so we have here a Sandisk cruise blade， and here we have the only option we have that is。

A single pen drive that we have here on our machine， if you have other types of pen drive。

 it will ask you which one you want， its's serial number。

Or the PenDri serial number or the brand or model in short， the name we created。

 the USB device and yours。The ID， which is your unique identification for your Ubutu system。

Then it tells you to save it to the file here。Remembering that this is the save mode。

 it is in XML type format。Let's press yes here。But beauty confirmation has been made。

 if you want to see how the configuration turned out， you can go to Japan USB Conference。

Here you can see that the file is all in XML format， right？So if you go down the file here。

 you can see all the file settings that we made。The device ID， its name。

 which would be our ID is the USB device。If you want to use another type of USB。

 you have to put the model brand as a different name。Anyway。

 its manufacturing serial number is the ID that the Linux system itself provides you。

So that's some information。Now， guys， we will have to define which user we will choose for this authentication to be done。

V USB。So if you want to know， just run the command for USB tracing。

Conference Add user is the name of your user that you want。For example。

 the motto of user1 is user One， we created it in previous classes， we can reuse it。

 but if you want to use other types of user， feel free。In this case here we will use it。

User here the white device would like authentication will be the USB device that we configured previously。

Give me a yes， okay？It was saved here， ah， the user to be able to authenticate the file via the penDrive。

Then if you go back to Japan USB Conference again， you can see that under your configuration it will be。

Your user configuration。Look here， all format in XML。Id user1 that would be the name of your user。

 it can be root， it can be any type of user you want， Okay， it's the。

The pen drive for authentication in this case is the USB device， which is the same as here。

 which is this configuration here。Okay， then you can leave now。Now。

 for you to do the tests now on your Linux system， we can check if that user。

Is in USB authentication mode， so how do you verify this。

 just run the command USB dash check and the username in this case user 1。

You can see here that authentication will be required by the Penn Drive via USB mode。

As it is only in remote remote access， that is not because it is only local configuration。

We are working on this session for local authentication and not remote authentication。

And since I'm in SSH mode， it won't have any value in this case。



![](img/df47c3cd4bca027d219448ec2dd8b28f_10.png)

So let's exit SSH mode and let's go here to my father's terminal， which was the user that。

We modified press En it will stay here， look， Use authentication login check if the penDri。

If our stock is connected， then it gives the word good and it gives here the verification performance。

There， great， he enters directly。Why direct， because our USB would be our token？So。

 if you want to enter another type of user， for example， userr2， he himself already warned you。

 there is no type of configuration， no type of device configured for this type of user。

Then authentication has to be via standard even on your Linux。

And if you want to test to see if it is really working or not， you can disconnect your。

PenDrive from your system and try to log in again as user1。

User1 will see that there will be an error and will ask for the password to log in。

 so let's see here how to turn off our virtual machine， we're going to open it here。



![](img/df47c3cd4bca027d219448ec2dd8b28f_12.png)

![](img/df47c3cd4bca027d219448ec2dd8b28f_13.png)

Our virtual box so we can remove it from our configuration。Let's see here in the Settings tab。

 let's now remove our penDri here。

![](img/df47c3cd4bca027d219448ec2dd8b28f_15.png)

Let's start it again without our penri， which would be our token。

Then we will log in again as user1 to see what the result will be。At that time。

User 1001 can see here that the device is no longer connected。So access was denied by the token。

Now it will ask you for the password that you previously registered on your Linux。

By now my password was for user1。

![](img/df47c3cd4bca027d219448ec2dd8b28f_17.png)

So guys， this is how our system configuration works here。Well。

 if you want to leave it in a better configured way， for example， if you use the。

Bus as desktop panel。Either Noome or KDE itself， it has some kind of settings that I will leave here for you here。



![](img/df47c3cd4bca027d219448ec2dd8b28f_19.png)

What you need to do is put these types of settings in XML there in the USB conference file。

Then you need to leave， for example， if you use a graphical interface on your Debian on your Uuntu。

 you can do this kind of setup and you can use these kind of codes here。

Depending on your environment， your environment there。And in case you want to do Noome or KDE。

 there is some kind of compatibility。With the type of system you use it fine， but by default。

 as a server it doesn't use a graphical interface， then you can use it without these types of settings。



![](img/df47c3cd4bca027d219448ec2dd8b28f_21.png)

So that's it， that's our class for today， an interesting class， and I'm going to do the tests here。

It is not currently available， but if there is something out there for fedora and Red Hat。

I'll pass it on to you in the slide with the step by step updates。

It has been tested fully configured for 0。1604 and Deian as well。



![](img/df47c3cd4bca027d219448ec2dd8b28f_23.png)

So guys， let's go to the next class。