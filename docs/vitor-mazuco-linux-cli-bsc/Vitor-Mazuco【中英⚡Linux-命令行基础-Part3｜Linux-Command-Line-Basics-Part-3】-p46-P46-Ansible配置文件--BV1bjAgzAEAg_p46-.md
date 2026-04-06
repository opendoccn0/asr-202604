# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p46-P46-Ansible配置文件--BV1bjAgzAEAg_p46-

Hello to all students Well， in the last class we did the installation and in this class you will do it with focus。

 we will study the configuration part of the file when you install it。

 which we did in the last class by default it will show you。File here this path。What is this CFG？

This extension here is standard， you can't change it， you can change the name。

 but you can't change the extension， so you won't see it， let's say。

 but you won't be able to recognize it， so here comes the question。

If you have multiple users on the same host， on the same server and have control of multiple machines。

And each one has a purpose， so， as I said， you have to keep everything separate。

 you have to leave everything configured and each user has their own configuration， their own file。

Configuration so that in the future， we won't have any problems。

So how does it work by default when you install the command in version。

 you will have more or less this default result here。

This CFG is the default configuration file it has If you are even going to give a CA command to view the file。

 give a CA command。You will see that here is an automatically generated file。

It is a file that the system itself generates automatically and which you can also use to study。

 obviously， for you to understand how it works， there are several explanations here。



![](img/7204dbe68ad14fc5ac995ec09badbea2_1.png)

![](img/7204dbe68ad14fc5ac995ec09badbea2_2.png)

Here is the code itself。

![](img/7204dbe68ad14fc5ac995ec09badbea2_4.png)

Here are all the explanations； it is important that you read the explanations。

 they all have a brief explanation of what those parameters are for。



![](img/7204dbe68ad14fc5ac995ec09badbea2_6.png)

![](img/7204dbe68ad14fc5ac995ec09badbea2_7.png)

So it's important not to erase that； it is important to save it for possible future reference。



![](img/7204dbe68ad14fc5ac995ec09badbea2_9.png)

But this is a next opportunity。What are we going to do here？What are we going to try to do。

 let's check the change in our file， that is， let's change its behavior creating。

A new configuration file located again in a new place for it， the new directory。

So the first thing you're going to have to do is create a home directory。Let's open it here。

 I remember that every root user is， I'm using the rootot user。

 so a PWD here I'm in the directoryRoot。If you have another user， a regular user， preview it first。

Give a PWD here so you can see which is your local directory where you are working。So in this case。

 root user no， no， it's okay if you are using another user。And let's create CFG。So here it is。

 if we run the Anible version command again， remembering that I ran a command here a while ago。



![](img/7204dbe68ad14fc5ac995ec09badbea2_11.png)

Look how it was before here。Let me see and before the command to and gave us this result here。



![](img/7204dbe68ad14fc5ac995ec09badbea2_13.png)

Et ce。If we run the same command here after creation， look here。

 it has already changed automatically。I didn't have to do anything； that is。

 the file has precedence over the global configuration file。So it is， let's say a hierarchy。

 so our user， in this case the root user， creates several projects within ours。So some of us need。

 for example， to manage other locations， others we need to manage hosts， of cloud and of cloud。

 so what do we need to do？We need to change this here。

 so we need to create a specific directory for this。So， so we can make a better organization。

So what are we going to do？Let's remove this file here that was created。

Give an RM and run this command here， it's empty， there's nothing。

Then he will ask you to give a yes here， give a yes command here。

 so we can remove it if we are going to run it。As a curiosity。

 the same version command will return it to the PC automatically。

So look here how it was before and how it is now， then we go back to the initial configuration stage。

 but we will create a new directory which is ideal okay， these are good practices， we use them。

 so let's see here。Let's create MKDIR Ansible， which means we can create a new directory within this directory。

Let's create a new file or give the touch command， run the To command and receive the CFG file。

Press enterter， press LS here， look at it here。See， let's go， let's go， let's sail inside it。

 all'll give it a go。Look at the file here。It is empty， yes， it is true。He has nothing right。

But what do we want， we want to make changes toward default path。

So let's run through this verse again and visualize it here。So how do we do it。

 we can rename our file and then change it here， possibly our file。If we want。So if it hasn't run。

 right， you might encounter this little bug， right， which I think I。I consider it a bug。

 but if you reload the system， it will load for you。But but basically， right。

 this feature can be very useful for us to configure our test。

Settings are make some kind of more interesting configuration， so what are we going to do？

Let's assume our configuration is another file name and another file type。So what would it be like。

 let's go in here with our Ansible directory。And let's change its name to test， for example。

 so what are you going to do？Then we will make the force change。In quote，"We say。

So we created a touch test file here。And answerible， but it didn't recognize here。

So we run this command here， the Config test， the file name and the Anible version。Look here。

 then you will be forcing， let's say the configuration of the file you want。

So you will be forcing the system to choose the file you want and only run that file。

Here the under config。Put the name of the file， in this case。

 the file I just created by the touch command is the command。

This universe will update exactly here as we want， as we want it to。Our configuration Okay。

 so that's one way to set it up。Remembering that the file on the PC is still there。No。

 nothing has changed， but it is good for you to use as a study file。

And it's good for us to create from scratch， because it has a lot of information。

 a lot of details at first， if you are a beginner， it can be very confusing。So。

 in the next class you will create something from scratch。

 recreate everything from scratch and show each one。Line by line， stage by stage。

 we don't get confused。But the important thing is this here。

 we learn the configuration files and create them in a summarized way。

 create an anible directory and configure the files we want inside it to make everything more。

Separate and organized， these are good practices that we showed in this class。

 so that's it and see you later。

![](img/7204dbe68ad14fc5ac995ec09badbea2_15.png)