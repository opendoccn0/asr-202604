# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p09 P9 创建用户与组并强制更改密码 [BV1QMAgzBE2F_p9]

Hello， everybody。Guys， another class where this time we're going to do the configuration。

 let's actually create a shell script so we can create users and groups and also create。

Mass group users through an Excel spreadsheet file， an SCV type spreadsheet。And in it。

 we will also make the force with the。When the user logs in。

 the first time they log into the machine， force them to be able to update or change。The password。

 this is important。The password should always be changed from time to time。

 but in this part we will create it。User and group in bulk and ask him to be able to change his password with the first login。

So that's cool， it is normal for us to create multiple users on Linux systems； this is normal here。

 let's make this much easier。So let's call the user SH here， our little file， file， our file。

 our new shell。He is not difficult to understand， quite simple， actually。

I'll even leave the structure of our CSV file here。

So you put the user in one column and so on in another。Okay， that's enough。

So he'll check it out from here。Let's create a block here that will check if the CSV file really exists。

So it will do our F command here and it will check if it really exists or not if it was provided。

Or not， let's create a variable here。Let's get our information from the file and let's do it one line at a time。

And for that， we need to adjust a delimiter。Our shell will use it to understand that the values are separate from our end。

Then we will read it as a matrix into a matrix using the right command。

 leaving it here in our memory。Okay， then we'll set up a comma here so we can separate them。

All right， so let's separate by character， using a comma here so we can configure our lines individually。

What is a password anyway， what is the user？Let's do an interaction there。

 let's get username and password and let's read and read and create。So let's take here。

 the user is ours and our spreadsheet。Let's read Save Here and Meory Use。

 and let's create our user here user add， and after that we will。To do what， let's go。

 in addition to creating， we have to do what we have to do， which is weight。

Let's make our password expire。So， in addition to defining a password。

 we have to create it with a command that can be executed separately。

So if you're going to create a user in your shell， you use a PWD。

So wait for the username and it will go。When user logs in for the first time via SSH via terminal。

 anyway， no matter how the system forces you to create a new password， it will ask for it like this。

And create Oblige， Act， create a new password。Okay。

 we're going to do this in our configuration and that's it。So we finish our file。

 so basically it will read the CSV file and leave it in memory。Let's break it down here。

As there are two lines， there are two columns， we will leave one as the user。

 let's create that user as user AT and then using the PWD command， we will leave our password。

Expired， when he goes to create it， it's very simple， there's not much here， no。

 there are a lot of lines too， but that's interesting。

You can also create this script to remove the user。So instead of using our user ad。

 you can use his user or user anyway， depending。Of its distribution， okay， so you can do that too。

 you can create and remove only here that you will no longer use。

Because otherwise you will remove the user， you won't set his password， obviously。

So if you want to reuse this code， feel free。Just remove the PWD part。

 then you will have one to create in a script for mass removal。So this is a cool thing for you to do。

So let's go then。We will have to create a CSV file。



![](img/4b221c8071d5e497a51f93d6714180e9_1.png)

So let me open it here。Let me update here， update here。That's shish。Perfect， let's create a CSV file。



![](img/4b221c8071d5e497a51f93d6714180e9_3.png)

![](img/4b221c8071d5e497a51f93d6714180e9_4.png)

So let's go then， let's create a new file。Users。CSV users。An Excel spreadsheet Okay。

 let's open it here， I will use Libra Office， you can use Excel with peace of mind。

The character code uses UTF8。It's the standard。Finally， we open an Excel spreadsheet。

 I use Libra Office CalC， then you put whatever name you want here， user 1 Pass1。

This is the password， you can even pull it here， look。To make it easier， Use 2345 password 123-45。

Just that， that's enough already， let's save it here。So let's create user 1 through5， write。

 and create the password。Password， password，1 to5。

![](img/4b221c8071d5e497a51f93d6714180e9_6.png)

Sure， remember that when you log in again， it will ask for the request。So here we goBsh users。

 let's call our CSV file here。Then you call our Shell script using here our Bsh and CSV users。

It will do the automatic creation， so it will create here you won't see anything。Just the password。

We'll update here。He will create the password， then we will use a WD， right， so that it expires。

So there are5，1，2，3，4，5， great， so they created five users here， let's do the test。

 let's let me turn it off here remotely。Let's log in again here，root user， let's go。

The name user one with an accent user， one， the password one right enter。Look how cool。

Let's see here that you are required。In other words， we need to change the password， OK。

 that's something the administrator asked for， so if you don't even have the option or can't even get into your shell。

If you don't want to change your password， then it's a protection mechanism that Linux has。

So let's go then。Will it ask for the current password？So current password， password1。

 and let's create a new password， 123，456， 123，456。Then he will log out。

 let's log in again as user 1， Pass 1， 2，3，4，5，6。All done。Now we enter Shell properly。

So this is also in all of them， Use1 user 2 Pass2。Will it ask for the password to change the password？

And immediately。Here we put the current password。Password 2 trillion 123456123，456。He will log out。

Let's go in again User 2 and put Pass， 1，2，3，4，5，6， the password we change。😡，All done。

 it worked successfully。PWD userr home。

![](img/4b221c8071d5e497a51f93d6714180e9_8.png)

So guys， that's it， I hope you enjoyed it， if you have any questions or concerns you can ask them on our course forum。

 so that's it until later。

![](img/4b221c8071d5e497a51f93d6714180e9_10.png)

![](img/4b221c8071d5e497a51f93d6714180e9_11.png)