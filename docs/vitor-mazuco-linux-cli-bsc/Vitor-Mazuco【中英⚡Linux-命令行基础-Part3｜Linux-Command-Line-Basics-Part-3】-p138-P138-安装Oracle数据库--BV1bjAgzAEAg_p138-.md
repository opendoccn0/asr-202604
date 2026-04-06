# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p138-P138-安装Oracle数据库--BV1bjAgzAEAg_p138-

Hello to all students。Okay， one more lesson， this time I'm going to show you how we're going to install the Oracle database。

In our database。So the first thing we have to do is configure our setup and have at least。



![](img/5149db82b080a097f558af196613a04b_1.png)

This here is a minimum configuration， so we need to have at least 100 gigabytes of HD。

It can be on a virtual machine， no problem； 4 gigab of RA is a minimum and four cores。

Why do I say this？As I said， the Oracle database is heavy。It can't work with very， very weak systems。

 although it has other versions。But we're going to use the most complete version。

The Enterprise version， so it is necessary to take a certain type of care。

So use machines a little better， or the best machine you have， or at least these settings。

 and I'll tell you in advance that the installation takes time。

 it takes a while because there are a lot of things to do and it is very complex。

For those of you who have never installed an Oracle database。

 it is a bit complex and if you don't follow the instructions， exactly what we are going to do here。

 it could be a problem。Remembering that all these controls that we will use to download and everything else will be available for you to download。

 and also as I said， make one， create an account on the Oracle website which is necessary because。



![](img/5149db82b080a097f558af196613a04b_3.png)

You go people， they will immediately ask us to download that file so we can do our installation。

So the first thing I'm going to have to do is fix our system here first。

It is a newly installed system， I'm going to use Oracle Linux and for us to be able to use it。

 you can use a red hat。Can you use Ascentos， yes， but I'm going to use the Oracle system anyway。

 the image， the system that they themselves provide。So I will use it to avoid compatibility issues。

Anyway， anything that could cause problems is always best avoided。

So the first thing you have to do is let's edit our hosts， let's add our host name to our list。

 as this is very important。So let's edit the file here。

 are we going to use ViIm or some text editor that you want to edit there on the hosts？

So the first thing I'm going to have to do is put your host name here and your IP address。In my case。

 it is O192，815。82 and the name of my machine is Oracle， simpleimple as that。

 see what your IP address is， you need to see it before you put it in。

 you need to visualize it first。Let's save， let's get out。Let's see here exactly here。

One November 2008- 15。82， this is our IP address。So you need to see which one you are going to use。

After that， we will install our package。Our prepack。

 so to speak from Oracle is already in the repository， so the name Oracle database preinstall。

 these are the prerequisites， we will use C language， Java， finally， other libraries。Version 19 C。

 which is what we will use。In this installation here。

 then it will do all the necessary installation base。And he will do the whole installation。

 there are several packages， like I said。There are ten necessary packages that we will use。

 because it is a somewhat complex system， so。It is necessary that all installations are done beforehand。

The packages， then we download that zip package and install it。

Instlation is complete here now what are we going to do？Let's disable the firewall。

 which is good to avoid problems。Then we enable this， but we will stop it， disable it。

Since we have already installed the presal packages， it has already created the user。Orracle Use。

 that's what we're going to work with。In fact， we will work with both the root user and the Oracle user at the same time。

 so we're going to leave two，2， two terminals open here so we can work on one thing。Root user。

And then we will open an Oracle user here， but we need to create a password for it。

Then give it a WD pass， here Oracle user， which is the name it will send the password to a password of at least eight characters。

With upper or lower case letters， is there any password you know how to make？

So it's at least eight characters， it has to be upper and lowercase， and numbers。

 there have to be these types of requests， otherwise he won't let you。Exactly。

So just create an Oracle PWD here， and we do our installation here。

We can even try to log in here too， try to log in here。Let's give Oracle。Here， the password。

All right， just right。So now we have an Oracle terminal here。

 which is where we will do the installation。Give me a PWD here， the correct one is also root user。

So we will work on these two terminals at the same time， root user and Oracle user， when necessary。

 but for reasons of permissions， access and everything else。

 so that's why we're going to work with these two terminals connected here。

Let's go back to the Root Use terminal。Let's continue here we will now create our directory where our database will be installed。

Let's create an MKDIR， let's create a new directory， an Oracle product DB name app 1。

These are good practices okay， you are not obliged to use this name。

 but the good practices that you see out there， the documentation itself。And everything else。

 since you use this type of path to be more organized， why do you have version 19。

 there are other versions too， if you want or other Oracle products， if you want to use。

 then everything is more separate。It gets much better， so for us to be able to work here properly。

 okay， let's create another directory which is。O time date where our data will be stored。

 so we have two directories 0001 and 002。Okay， what are we going to do？

These two directories do not have the permission of the Oracle user， which is what I need。

If I type LS here minus L， they have root user permissions because I was the one who created the user。

Root it is rootot group。So we have to change these permissions for the Oracle user to have full access and there is no。

Type of problem。So let's give it， let's use here the R being minus R。Which is recursive。

 Use glasses and group or install。For these two directories here，001 and 02。

Let's review LS minus L here。Correct group and user directory reading， execution and writing。

All right， so this is very important and also leave 705 change permissions to leave a little bit。

Broadder for the group， I will be able to do our visualization here。So guys that's it。

 now let's go to what we have our Oracle terminal here。Okay。

 let's now create here basically two scripts that we are going to create。

Let's create our Oracle script here。Which we will use to reset our machine。O scripts the environment。

Bash Profile So we need to open these two files here。Let's go inside this directory here。

An Oracle user， pay attention， Gu， I'm only using Oracle here， the root user OK。

 this is very important。Give me a PWD here。So a user with a home bar， correct？

Now let's create some files here， there will be three files。Let's create a so called set environment。

 which is where we will configure our。Our BH profile this is very important because when we create our database。

 we will。Have several environments， it is important for us to know which is the main directory。

 the base directory， or the home directory， so all of this is very important。



![](img/5149db82b080a097f558af196613a04b_5.png)

Just run a cat command for those of you who haven't studied bash。



![](img/5149db82b080a097f558af196613a04b_7.png)

We have a course here that talks about Linux， which is our environment。For example。

 what is the temporary TMP directory？Our host name， Oracle， which is where I already left our name。

 our Oracle base， which is very important for our。For us， installing our database。

 what is the basis of our Oracle？So this is our directory that we installed， the Home directory。

What the Home directory is is also very important。And there in the product， we installed DB Home1。

So this is also very important， inventory is inventory too。At the time of installation。

 it will ask for this， so here is also the ID， the P and the PDM and the NaDier。

So these things are important here at the time of creation， and let's leave it there in the echo。



![](img/5149db82b080a097f558af196613a04b_9.png)

Let's take this file here， which is the environment and put it in our BH profile。



![](img/5149db82b080a097f558af196613a04b_11.png)

But he doesn't know Bsh profilefile， our users' settings or profiles。Our user is a hidden file。

You can even take a CAT here。You may be able to view。It calls our file here， the set environmentron。

 which is this little file of ours right here。We have to make it executable。But before that。

 let's create a start and stop script to start the database system。It's a stop this is important。

A start is a stop。And let's put on a show。We can do our permissions here。

To really make everything like our Oracle user。To avoid execution problems。This is important。

 and let's do everything in an executable way， it's not so executable， it even changes color。

 then press CH mode， and X to make everything green。C， now everything is executable。Well guys。

 there are several steps； you can now take a test of our profile。How can we do a test。

 we need to log out of our user and log in again。Okay， so let's take a guess here， I'm using my SSH。

 so it only gives one host， just log out and log in again， okay。

To be able to apply our profile settings。All right， we're in。

 let's see if it really made a difference， give it a cat and let's see what our home directory is。

Put a dollar sign here， Oracle home look here。It pulls it into the directory we created then。

 in other words， our Bsh profile is already working and what do we need？

Before we can install our database， okay。Now， what are we going to do？

Let's go to our directory and download a file。Okay， so you need to go to the official Oracle website。

 register there and then。To go down。So let's go， let's see how it works here。

 shallll we give a CD home？Look how cool shall we give a home CD， We are now in the home directory。

One gives a PWD here for you to view。So this is very important。

We will have to download our file here to do the installation。That zip file in our directory here。



![](img/5149db82b080a097f558af196613a04b_13.png)

But for that we need to enter our home on the website， so enter the Oracle user here。Then I'll go in。

In my terminal here in my Linux course and my Linux， Oracle Linux， right？

And let's go to the Oracle website and download our file。



![](img/5149db82b080a097f558af196613a04b_15.png)

Let's see here to download our file。

![](img/5149db82b080a097f558af196613a04b_17.png)

And it's there on the Oracle website。When you use Oracle Linux。

 you already kind of fall into the official website。So here we are going to log in here。Easy， easy。

 that's why it's good to use the Oracle system Okay， he comes straight in here， look， see。

In your account。So I created it here。Access your account here。It's your password。We can。

We can come here。And access。You will be able to get in。Now it worked here。I'm already logged in。

 now Im going to go to the Oracle website and use the link that will open this page here or something similar。

With this one， okay， let's download version 19。So we can use a 19 CA long term。

So there are many years of support there， and what we are going to use also has other versions。Okay。

 but I'm going to use the long support version just fine let's download this file here。

 Linux is all show it zipped， so there are more than four， there are almost。

 it's almost 3 gigabys in size， so you really need to have a 6 gigH。Okay， that's quite a lot。

It has a lot of content。So let's go to Linux， What we are working on in this installation you can use for Windows 2。

 no problem。For other types of solar systems， anyway。But I'm going to use Linux anyway， Come here。

 do you accept？Remembering that the software is paid If you are going to use it for commercial use。

 always remember this， but for educational use， for learning， there is no problem。

 it immediately releases the download， saves the file， and saves it in the user's downloads folder。

Oacle。

![](img/5149db82b080a097f558af196613a04b_19.png)

So if we look here， click LS here。Home Oracle downloads。It downloads to this folder here。

Do you see here？It's by default， so leave it in the downloads folder。

 then we will visit it here in our directory。

![](img/5149db82b080a097f558af196613a04b_21.png)

It's still downloading， there's still the park part here。



![](img/5149db82b080a097f558af196613a04b_23.png)

Just a minute， I'm just going to pause the video here so it doesn't get too long。

 but it's downloading pretty quickly， then we'll put some stickers on it。

 remembering that it is a giant file， almost more than three gigabytes。

 then we can start our installation。All done， it fits here， download it here。😡。

Part sum then fine this is our file， okay， we're going to use it。Now let's zip it。

Let's open this file， so that's our zip command。The name of our file。

Where is our Home Oracle Downs directory？In the Linux downloads folder of our archive。

We just downloaded it and hit Enter。Remembering that we have to be in the home directory。

 we will download this file directly here。In this directory of ours and as a giant directory。

 so it will take a little while， it will take a while longer， as I said。

 there are three gigabys of content for us to download and unzip。In this our directory。

 so I'll take another break here and come back when I'm done。So finishing here。

 you can even give an LS there so you can visualize。It takes a while， though。

Give me an LS here all Oracle permissions， right Oracle user。We have a lot of files here。

Executable files， directories， etc， so all of this here is what we are going to download and we are going to do our installation。

Now let's get into the installation part， remembering that it will take a long time。

It won't be that easy and fast。But just follow our installation correctly and everything will work out。

So let's run our command here before sport to assume that it is a version 7。

 there is a small bug here that it has。So here we basically have two types of installation one is that little Java window that does the installation。

Or by the command itself， right here。I think it's better to use the command right here。

 directly so as not to mess around with things， which can be a bit confusing。

So I'm going to show you a command here for the terminal itself。

 which already does the direct installation of all the parts we need， which is our command here。

It's a little big， but it's very calm。It will run the installer， which is a Java program， obviously。

 so we can do the installation。From our database， and here we have the options ready。

 such as what type of version we want to install。The groups he will want to configure are host name。

Our group name installs the Oracle Home inventory locations。

So all of this will make the installation tar installation。So guys。

 remember to use our command here as the sport first。

This will not give an error here and will not configure successfully。



![](img/5149db82b080a097f558af196613a04b_25.png)

Then just run this command here。We've already shown that our installer is there to make all configurations quick and practical。



![](img/5149db82b080a097f558af196613a04b_27.png)

Then it will ask you to run some commands as the root user， which will be two commands。

It's in the middle of the installation， there are two commands that it will ask you to install。

Before you continue， it will ask you to rotate， then he returns to the installation where he left off。

So here it is， look， our files here， O inventors are two commands。This one here。

This is ours here Okay， there are two scripts so we can use the root user。

Just copy and paste so we can finish。So that's it。Installation is complete。It here。

 we have the logs here if you want to see them。And after that， what are we going to have to do？

We will have to configure our tab。These are the configurations we have for Start， stop。

 and Home scripts。Well then， there is a directory called Tab， which is our little file here。

It is already created automatically。In it， what are we going to do。

 let's do our installation of our file。There are two files in which we have two scripts。

 which are start all， start and stop all。There are two shells that we created correctly。Well guys。

 now comes the part of installing our database。We have installed the system。

 and now we need to install our database。So our database configuration wzard has interactive mode too。

 but we'll use it。The terminal itself， we call it silent mode because it already has all the necessary settings and it already has a lot。

 a lot。Lots of configuration too， I'll show you this one。

These commands are also available for you to use， just take it from our file and paste it。

Let's put it this way， so this file of ours here， the DB。

So to be able to install or create a new database， create database silent mode， a silent mode。

So as not to keep opening that little window and going through a bunch of options。

But to give you a heads up here， right？We have our database here as general purpose。

This ID is what we defined in our Bsh profile。We have Oracle ID as well， which is the same name。

Here we have the name we used， which is the PDB name， we also configure the meSH profile。

If you want to see it， you can click here。You can test the CPP here first。

 are you seeing the Oracle ID too？It will show here what our CDBID is exactly。So these are ours。

 our environments， right， let's say。Let me copy the directory here。

The command is best for you to visualize。We also have other types of options to provide in advance。

 such as the date。O log file Total memory 2 gigabys。

 so that's why I had to use at least4 gigabys of RA to be able to use Create containertain here。

To use the six passwords later。Look here， the password from our system， this is important。

 here you can exchange。Then no problem， you can change it to any password you want。

Leave this default password right here。And that's it， now it will take a while。

 it will be the installation part。It will even show you the installation percentages here。Look here。

 it started here with 8%， and he is carrying out the operations。Will it really take long， okay。

 that's normal。Then I suggest you take a break， go do something else。

 because it will really take a little while and he will show the conclusions。And the percentages。

 I'm going to pause the video here and when it's almost ready I'll come back here so we can finish our installation。

So guys， continuing here our installation is finished and more or less this will appear herefo。



![](img/5149db82b080a097f558af196613a04b_29.png)

![](img/5149db82b080a097f558af196613a04b_30.png)

You the percentage of completion will appear。It will look like the database creation part from the instance after it completes。

Then confirmation of data and some post configuration actions。So that's the setup。

 then it finishes and then creates the database。Here are some details， in case you want to know。

 here is the directory path where it is located。Then he tells you the name of the global database。

 which is CDB1。Then your identifier in the ID system。And it's here too。If you want to see the logs。

 here is the page， the directory that has the log files to get。

More details Now the part we have to do， let's edit our tab。Leave it set to start when configuring。

Tab， I came here at the very end of the file。We configured the start stop scripts。

 another line was created， it created this line。Here automatically。

 let's change N to Y we can configure it here and leave it set to yes， right？

We will save our configuration and we will be ready to go。Now let's go in， okay。

 later we will talk about SQL+， but this SQL+ size DBA command runs this command here。

To see if our instance is configured correctly。Select Instance Na status versus instancest's open Inst name debug right。

So we get to where we want to go。And now let's go to our next class to do our continuation below for everyone。



![](img/5149db82b080a097f558af196613a04b_32.png)