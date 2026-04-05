# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p01-P1-使用持久卷--BV1bjAgzAEAg_p1-

Hello to all students。How are you guys？This time we're going to work a little。Volume is in R。

 in our code， in our containers here and by default。When you create a pod type。

 it automatically goes。It creates a file system， we saw it right in the last class。

 when we entered his key。However， when it is restarted。

 all files will be deleted and recreated again。So this is not maybe not interesting。

 except in some and some exceptions if you don't。Please leave no information whatsoever， anyway。

But the vast majority， we work with volumes in our Kubernetes。

 we need to work with our persistent volume， that is， leave。He saved， when he restarts。

 he doesn't lose everything， obviously。So here are these three。These three documentations。

 we will be here studying in the part that we work on， we will work on the Spock volumes。

We will declare where it will be stored。This is inside our， our machine， our Linux， our real machine。

And also the volume mounts， where will it be stored inside that volume， which directory will it be。

 and which one are we going to use we have several types of volumes as you can see here。

 obviously there's plenty too。To the cloud。For WS， for our Azure， in short， we have many。

 many clouds。What we will use in this class is our hostpat。Because it is a local machine。

 we will use it as a patch host here in our configuration okay。

 this will be our default configuration for us to use。



![](img/188590d201f8706193aa013b6158bbe7_1.png)

Let's create our file here so we can see how it will look。

Let's create a new file here called Fourth Volume。You can study about volumes。

Let me define my header here。Explanatory and let me do the initial configuration part API version。

 cardboard and nameguard。So far so good that we have already seen in past classes。

What will change now is the volume part。So we need to define here， write the volume part。

And where will our template be stored here？First， we need to define our name， so here the name。

 quarter date， whatever name you want。Okay， that doesn't really matter。

 you can give the name whatever you want。And here we define what type of configuration you want。

 what type I'm going to use ours。

![](img/188590d201f8706193aa013b6158bbe7_3.png)

Postpatch， like I said， this is it。But we have several others， let's use this one。But as I said。

 we have several others， they have examples and everything， but as I said， there are many others。

 as you can see here in the documentation itself， which is the most common。

 and let's define the path within our Linux。

![](img/188590d201f8706193aa013b6158bbe7_5.png)

It's there and live。So this will be ours。This directory here resembles a Docker directory。

So he will use more or less the same logic。This same directory here， we will use it。

 can be used on any other type of path。No problem at all。It's more by default， it will use the lib。



![](img/188590d201f8706193aa013b6158bbe7_7.png)

And where is it used， for example， here in our Docker？Liib is where our container is stored。

Our Docker， Our delete is also here。Among other Docker programs。四。So we will follow the same logic。

Sure， but you can use， obviously， as I said in other directories that you want。



![](img/188590d201f8706193aa013b6158bbe7_9.png)

And now let's use our container here， then it won't change container will define the image name here。

So far there is no difference。The image name is the same here。

What will change now is our mounts volume In other words。

 this is where he will set up inside our guard。It will create another folder， a。

 let's say another directory inside。So we call our volume mount。

And where will he ride within our path， path of our host path？This would be a hierarchy。

 this would be the root path， so to speak。This is where we are going to mount。

 so we need to create a certain mount path。Let's take the date， a directory that I created here。

 but you can put any other one， there is no problem and it works， a name for it。

 important date you can use the same name here。And there's no problem at all。

And then finish with the standard doors。Have you ever worked with doors？

Door 8080 TCP protocolcol in the name too。So this is important here。



![](img/188590d201f8706193aa013b6158bbe7_11.png)

That's what we used， remembering that if you are going to use one of the cloud servers。

 they are here， obviously for that。Azure AWS anyway。



![](img/188590d201f8706193aa013b6158bbe7_13.png)

So they have the configuration type here， there is also NFS， NFS。

 and also certain that it is a network file。

![](img/188590d201f8706193aa013b6158bbe7_15.png)

Also， he has here was very used。It also has network file system。So he has it too。

 this is where you have some other examples of how you can use it correctly in your Kubernetes。

It is also possible， and another， another way you are using it。

He's even creating some classes in the future， but so as not to make it too， too tiring。

 I'll leave this class for later。

![](img/188590d201f8706193aa013b6158bbe7_17.png)