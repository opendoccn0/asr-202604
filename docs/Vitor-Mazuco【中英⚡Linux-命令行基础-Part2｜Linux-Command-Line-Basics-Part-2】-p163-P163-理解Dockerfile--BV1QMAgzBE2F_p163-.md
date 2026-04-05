# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p163-P163-理解Dockerfile--BV1QMAgzBE2F_p163-

Hello everybody。 How are you guys。 Well， one more class this time we will study。

 Let's understand how our Docker file works and how it is useful for us to create a。

Personalized image as we show in this class here。Over several types of commands。

 so basically our Docker file， it is a file that can have all our instructions。

How to create an image， a container， how it is made， how the commands are made。



![](img/4d42c9cc418788dd323ffaf92951c9f8_1.png)

Anyway， I'm going to show you how a Docker file syntax works。

We will then create this in practice and how does it work Well， basically the Docker file。

 it has to have more or less these types of lines which will be 1，2，345。

 there are six lines and in total， there may be a little more， a little less。

 but by default it contains this。Number of lines in a Docker file file。

There we have some commands that we call keywords。They are from one work， copypy 1 and C。

So what would this be， so we have some key words？It is the basis of our configuration。

So the base layer is the lowest layer in our stack and it goes up。So here we have R from。

 which are files， they are keyword， that is， they are words that cannot be repeated throughout the。

Our file and they represent a specific function These are words called reserved words too。

 we can also translate with that way， so basically every Docker file it always starts with a keyword from。

Like this， it defines which base image we want to start building our image from in a customized way。

Remembering that the image can be any type of system， it can be a system， it can be a Python file。

A node， a database， a specific Linux distribution， among any other things。

So if you want to build an image， for example， starting from Sos for example。

 then it would be more or less like this from here from 108。

 you have to put the version you want here。So in this case here， we have R from here。

 which is Python 2。7， remember that we don't have some official images there that we can use。



![](img/4d42c9cc418788dd323ffaf92951c9f8_3.png)

Let me show you the Dock website itself， which has several completely free images。

You can choose as B， as database， MongoDB， Opera systems， languages。

Notode programming today we have Linux in short， we have many other systems。Here you can choose。

 here we have a lot。Countless and countless images available。Okay。

 so this would be our base image here。

![](img/4d42c9cc418788dd323ffaf92951c9f8_5.png)

Okay， we also have our command here。In our case， if you want， for example。

 a minimal image context you can use， for example， R from scratchratch or scratchratch。

 which would be more or less like this。In case you really want to start from scratch。

 your image in your Docker。This is very useful， for example。

 in the context of minimal image constructions， which， for example。

 has a single binary file or just an executable like our hellello world。

We did it at the beginning of our course。So this kind of image here using Scratch。

 it's literally an empty image。It's empty。So it's basically an image that basically has nothing。

 that is null。Okay， so let's continue with our run command。

 which is another keyword it is also very important， he's basically he Wel。

 the name itself says it all， it runs any valid Linux command。For example， the MKDIR command。

 which allows you to create a directory， so for those of you who don't know MKDIR。

 we've already studied this in our MKDIR course so you can。

 create a directory less P to create subdirecties automatically as well。

This is where we will create an app。So I'm going to take this command here。

 copy the exact same thing， and paste it here。

![](img/4d42c9cc418788dd323ffaf92951c9f8_7.png)

You will be able to run our command successfully on our Linux。

So this is a way for us to create a command in Linux。



![](img/4d42c9cc418788dd323ffaf92951c9f8_9.png)

So this is our run command， this is our run keyword and any type of command in Linux。

We also have another type of command here。If you want， for example， to run many commands。

Since we have a simple command here， it is easier to understand， but a very long command。

So then it would be good for you to use inverts so you can break the line without having to break the command。

So we use this， for example， an apppt install command to install a certificate into the libraries。

So you can run this type of command here with the inverted always。

To be able to show our command that all of this here is a single command。And also uses a command。

 and it's also very important to define these commands here。Okay， it's a way for you to roll。

It is usually normal for us to have several commands in our configuration until our copy command。

Also that is another type of keyword。They are， we have the， we also have Edge。

 which is our E command。He is not here， but we will show him to you later。This is our copy command。

 they are important because they allow you to add some type of content to a base image。

Already existing to make customization even more flag。So， for example， cases。

 these are some source files， so a web application or some binary files， a compiled application。

 for example， so this copy command of Rs is for that。

So we can use and run some kind of try to customize this type of configuration。

The edge command that we will also show later。It also allows me to copy and unzip， for example。

 TAR files。Remember our tarAR file so we can compress and decompress files and directories in Linux 2。

It serves this purpose， not only for this， but also for URLs， also links， URLs of sources to be。

 copied too， we can do that too。So here we have some different examples of copy and E that we can use。

For example， copying from our app directory two files and adding two files。

Or even a link to any website。To the data directory。

So forget about the optional features we have so we can use these types of commands。

So continuing here， we have another type of command here， which is our York work。Very easy。

 it defines the working directory or context that will be used from that custom image。So。

 for example， our work app。So from this point on， the subsequent commands will always be worked on in RA。

Here in our archive。So here we have a logic at work。We have MKDIR。

 so first we will create the app directory and then we will move it to our working girl。

That is all subsequent commands。It is now done in the directory that we just created in the app。

But remember that you can， it's also not very cool。

 it's not very good practice for you to do this from here to run for example。

 or run MKDIR command and then a CD command， which means we can change the directory change directory。

 so we can change the app directory。So this type of command wouldn't be interesting here。

Because good configuration practices really define you。Now。

 work directly on the directory you want to configure in a direct and practical way。

So this is just one way we can work。And finally， we also have other commands which is CMD。

 we also have another command that we use， which is our endpoint， which are these two commands。

Here are other keywords， basically these types of commands。

They are used to tell Docker that it is a startup process and how to start it。Some kind of process。

 So the difference， for example， from our CMD command our entry point。They are subtle。

 but if you don't want to use CMD， you can switch to our endpoint。

There's no need for so much trouble。But the command。

MD so we can initialize the how to initialize a file type here。In our case， we have a Python command。

 it is a main file which is the main file， so how will it be initialized there in our main file？

So this is a way for us to work。It's our setup， as for our point。

 it is used more so that we can define an expression command。

So we want to use an entry point command， for example。We can use more or less in this context here。

 look， let me show you here something like this。So here we have a word front or entry point and the CMD。

So our entry point it will be used to define an expression command。

 and CMD is used to set the command parameters。So we have a main command here， which is ping， right？

And here we have your options， which would be less than youvoor count， right？

Option 3 count that is three ping attempts。IP address So at the beginning of Google in this case here it's an 888。

 so that's pretty much it， and it works， but I want to replace it with the rumM command。

You can replace it， here you can see that our MKDIR would be in quote  equivalent to ping or less P。

"，It would be equivalent to minus C and it would be equivalent here too。888， the directory。

 finally that we are going to configure，Okay， but these two here are good practices， at least。

They say you have to work like this here。So the main command and the optional ones， finally。

 the following entries in the CMD command。So this is just a basis for us to understand how it works。

 only one Docker file would work， so all files follow this pattern。They follow this type of process。

So we managed to understand quite well how it works here in the next class we will go into practice step by step on how this type of file would look in R。

Linux。

![](img/4d42c9cc418788dd323ffaf92951c9f8_11.png)

So I hope you enjoyed it and let's move on to our next class。



![](img/4d42c9cc418788dd323ffaf92951c9f8_13.png)