# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p51-P51-创建Playbook--BV1bjAgzAEAg_p51-

Hello to all students。Guys， another lesson here， this time an introductory class on the creation of our playbooks that we will use here throughout。

Of our classes， but in short， Playbook is a file in format， which contains our executions one。

One or more performances that we are going to do here in our ensemble。

It is very similar to the concept of Kubernetes， we create a file。

And within it are all the operations we want to execute。The logic is very similar。

 so if you've already seen our Kubernetes class， you'll find it very similar to what we've seen in。

We have done so far。So basically our playbooks are a list of tasks that we do to execute in that。

Is inside our file， and each task it basically uses a single module， the user module。

 the creation module of something。Module for installing something inside it。We do all our contexts。

 all our tasks。We can use variables to facilitate， among many other things。

 patterns and good practices for。We can do it here manually。

So the first thing you'll have to do is open your eye。



![](img/c65e51c9c551698408803e73f4169395_1.png)

Open your I， your preferred text editor。So that we can create our file here， it is a standard format。

Okay， then， in other words， it is a standard format。

 it is standardized and you need to use an IDE so that you can execute it here。



![](img/c65e51c9c551698408803e73f4169395_3.png)

Much better， but before that， let's get back hereDA command。

 we will use the ad hoc command so we can use it to create a user。

We've already done this in previous classes， but just to remember how it works or how it used to work。

This was a command that we created to create the web test user。Remember the current state。

In this case， it is not present， let's create the Web service， web and Web2 servers。

So this was the command we were running How can we translate this command here that we did when creating a file？



![](img/c65e51c9c551698408803e73f4169395_5.png)

So how would it work in this case， Let's open our eye here。

And let's also create the name of our file。

![](img/c65e51c9c551698408803e73f4169395_7.png)

Remembering that in the Ansible directory， then you have to create your file inside the directory。

Then give a PWD so you can locate it and know exactly where your directory is。

So the file has to be created inside the Ansible directory here。



![](img/c65e51c9c551698408803e73f4169395_9.png)

So you come here， let's create our file。But it already has a side page here so you can create your files。

 rename them。Finally， I'm here createreate User This is the name I created。

 but you can name it whatever you want。And let's always leave it commented so you can get your bearings。

What file are we creating？And here come the good practices so we can always start the file with three dashes so we can give。

Here is the start of our file， so he knows where our reading will be done。After that。

 we start with our name。Here everything will be in English；

 the only thing that can be translated is our description， which is done in the name parameters。

 which is the。Name， then name。Then you put here， for example， createate a user。On our server。

Here is a brief description。Web servers1 and web Sers 2。You can name it whatever you want Okay。

 this is just a description。It is also important to know how to position yourself in the spaces。

So you have to know the tabs。It's a bit like Python。So if you don't leave the right indentation。

 one or two spaces， it will give an error when running， this will show you。

So I created three little arrows here。3，3， three dashes， and put a dash here and put it here。

 name would be the name。Then you put the wordhoss below it， that is， which servers or which machines？

That we will want to manage， let's use the name of our Web servers group。

This is the group that we created here in our hosts file that we created at the beginning。Webservver。

So let's take this one and make it much easier than putting a web1 or web2。This is it right below。

Let's go like Beckckham now。Hey， Beckckham， everything here is in English。I can't be translated。

The only thing we can translate， as I said， is here in the no name part of the name， which is。

A description that we will use， and Cammis is remembering that our bunk bed is here so we can enable our privilege escalation。

We've already done it in past classes and below Beckckham。

Then you put our tasks in English and tasks。Two points， this is a hierarchy。So。

 remembering our hierarchy in our file， our format in our file。

 then there is a child item which is an indent。So this is our parent item， so to speak。Why。

 because we can have more than one task， we can have multiple tasks。

 so that's why we have a certain hierarchy here。So after our tasks。

 we're going to put our first hierarchy， which is the name name again。

A description here you can write whatever you want。

A brief description can be written in Portuguese 2， no problem， shallll we leave it in English then。

 neither， no problem， the language you want and put the word here。For example。

 create the Web user account。A brief description of why you are going to show this。

 it's time for us when we do the execution， this will be shown right below R。Name。😡。

Don't forget to use our tabulation correctly。So this is very important。Two dots here。

 you have to leave it in English， all in English。Below the user colon is another hierarchy。

So here are two tabs between the S and the E， as you can see here。

Why it is important for you to use an IDE， because the Id will be able to give you the correct format for your file。

Then you come here and write name， colon， web user， the name of the user you want to create。Okay。

 I'm going to create a different name here， the name of the user that will be created on our hosts。

 which is the web user or any other name you want。It's our state。What are we going to do。

 do you want to create it， you will want to do the removal， creation， and gift。Exactly。

That alone is enough。So this here， we did it， it's equivalent to the command we're executing just now。



![](img/c65e51c9c551698408803e73f4169395_11.png)

This command here， Look， we've already done this in previous classes。

 so you can see that it's very similar to the concept。Our hub of our Kubernetes。



![](img/c65e51c9c551698408803e73f4169395_13.png)

We create a file in the same format， includingWite that we were using。And here you put all our tasks。

 all our settings， in short， everything we。Want in our file， save it， it's in your eye。

And now what are we going to do， let's do our execution on our file。

So here is the name that we are going to use， its status， which we are going to create in。

As yes to enable our scaling。Which hosts will we manage。

 the web server and our tools we can have several OK， but let's start with the basics here。

 which is just creating our user here for hour。Format of our file。So having done that。

 let's see here， let's do our execution。

![](img/c65e51c9c551698408803e73f4169395_15.png)

First， check that our file is actually where it should be。Obviously。

 create the right user and let's run how to run。Let's call that。Playbook， sure。

And the name of our file， createate the user uses the tabab key to autocomplete to find it more practical。

Here is our creation。That alone is enough and you will do all the execution in just one single file。

If there is any kind of error， it will show you the error that occurred。

Then press enter and now just wait。He will see the play here。What will he do？

Create a user on our Web1 and Web2 task servers。It is important not to translate。

 not to translate from English， always leave English， get your effects。In other words。

 we will take which ones he will test on our servers。They are okay。If you are corresponding。

 are you active or not？Both are okay， one is working beauty， okay， okay。Then one more tool。

We didn't create this test here， but he already creates it implicitly because he needs to test it。

Communication to then do other tasks。Well then， that's why we didn't even create it。

 it creates it automatically。Now our tasks that we created， which is to create a web user account。

That's why you can translate here， you can put it in whatever language you want， like here。

 like here too， no， no， there's no problem at all， only the rest that isn't here。

Create the Web user account。Remembering that we are not creating with a password。

So you won't be able to log in remotely or locally。So。

 remembering that we are just creating the user itself。

 so create the Web user account which is equivalent， our tasks here。

 what the web user account will be right here on Web 1 Web2 that is， it was。



![](img/c65e51c9c551698408803e73f4169395_17.png)

![](img/c65e51c9c551698408803e73f4169395_18.png)

The change was made and we have our summary here， right？If everything went well， if it was changed。

 if it wasn't changed， if there was a failure。It is important for us to know what type of failure occurred。

If it was ignored， whether it was rewritten， whether it was rejected， finally。

 here we have our entire summary of our execution。This is very important。

 so you can see how practical it is， we create the file， run it。

 and it shows you everything that happened if it went wrong。If it didn't go wrong。

 if the communication was made or not。So this is a very simple and easy way for you to do the execution。

We can also do a removal。Let's do it here， let's create a file so we can remove the user then。



![](img/c65e51c9c551698408803e73f4169395_20.png)

Remembering that to remove it， just change the word present to the word abstract。

But let's create another file for that。Let's create another file that keeps everything separate。

So I'm going to create a new file in my Id remove the user， which is the name of my file in it。

It will be basically similar to speed up； here it will be almost the same thing。

Here are our tasks and are an insided。Here we will have all our parameters。

The one that will be changed is this one， look。These three lines Remove yes。

 force and we will force its removal。If there is any directory or any type of content。

 it will delete it。Remembering this。The rest is all the same。

 but you can see exactly the same thing from our createate user file。

 it will just change these3 to low here look， remove the force say stage and our extend。

In other words， we will abstain， we will remove it if he is right。

Leave the same name to do so that it can appear there， or else it won't amount to anything。

If you no longer have a web server， it's the same group， so the same thing。

And here is our description， deletete a specific user on all web servers。

Another description if you want， is here to delete the web user account that alone is enough。Exactly。

 be careful with tabs， spaces and indents。It is important that you know exactly。

 otherwise there will be an error when executing。It will give an identification error。

 so you have to be careful with this， otherwise it will give you an error。



![](img/c65e51c9c551698408803e73f4169395_22.png)

So having done that， let's now do the removal。Come on， do an LS here。

 see if the file is obviously in our terminal first。Let's run Ansible Playbook。

The name of our file remove Use OK。What is this file of ours here。

 use your keyboards tab to autocomplete to speed up the process。

So here is the name of our file and it runs。He will do the removal。As I said。

 first he will test the communication of our machines if everything is okay before starting the process and then it starts our task to the account。

Web user。So he deleted the account on our web server and Web2。And everything is fine， right。

 the result really worked right， so you can see here that our result was exactly the same as the creation。

 because it was done with。Success and everything went well， there's one， there's one。

There was only one change。If I have more than other changes， it will show you here。

And it was done successfully， you can also use it at the time of our removal。I already removed it。

 there won't be a problem。You can use a limit， in other words。

 I want to change the user group that I want to be removed from。😡。



![](img/c65e51c9c551698408803e73f4169395_24.png)

So I've already predefined my web hosts servers here。However。

 within our web server hosts I have a subgroup， which is A Uuntu， right？

So within our Ubutu operating system that is coupled within our web servers。

Basically equivalent to our Web1 system。So if you want to use a subgroup。

 you can exclude only the operating system users。Uubuntu or Debian。

 which is equivalent to a web server just a webho one。



![](img/c65e51c9c551698408803e73f4169395_26.png)

So what would it be like？We use the same Ansible Playbook command。

The file name removes the user and at the end uses2 dashes limit。As you can see here。

 it is from our Uuntu Group subgroup。

![](img/c65e51c9c551698408803e73f4169395_28.png)

In other words， I will only delete the user within the web server。

 which is equivalent to a Ubuunntu group。

![](img/c65e51c9c551698408803e73f4169395_30.png)

Which amounts to Web one only？Let's see then as I have already removed it。

 so the removal will not have any effect。In other words， it will be ignored。

But just so we can see how Uununtu so works here。He just performed our task in the group。

From the face of our web， just one。So here is our setup successfully done。So guys， that's it。

 it's very simple， you can see that it is a file， although it is a standardized format。

 it is also very calm。

![](img/c65e51c9c551698408803e73f4169395_32.png)

We are going to work a lot with our format so that we can carry out our execution and there is no。

Problem but always use an IDE Okay， this is practically mandatory for you to use I use a quality idea。

 the best ones available for you to use。This will help a lot when creating your tabs。

 spaces and everything else。And it already recognizes the formatting of our file。

 so this is also an additional convenience for us。

![](img/c65e51c9c551698408803e73f4169395_34.png)

So guys， that's it， so our class will end here， we will work much more with this type of file and with many more classes。

It's just the beginning， so let's move on to the next one。



![](img/c65e51c9c551698408803e73f4169395_36.png)

And see you later。