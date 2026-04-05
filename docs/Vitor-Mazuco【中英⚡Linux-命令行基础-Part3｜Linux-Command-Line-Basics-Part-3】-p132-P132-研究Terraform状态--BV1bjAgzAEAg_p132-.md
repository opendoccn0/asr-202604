# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p132-P132-研究Terraform状态--BV1bjAgzAEAg_p132-

Hello to all students Guys， Another class here today。

 Let's study Now let's take a brief break from terraform and its applications。Let's study the state。

 O terraform state， here in our course。So we created， updated。

 and removed resources from our cloud using Terraform。Okay。

 but this time we're going to try to see how we can try to study a little more about how it works。

Terraform， how it manages these resources and how we can have a type of infrastructure。From our。

 from our cloud， from our account implemented by various mechanisms。

Since terraform knows which structure it is responsible for， we will study our configuration。

All right， here are some topics to be studied。In our class， then。

 one of the first topics to understand is how the file， what is a file？State。

 what works and how it works。Let's also quickly study about our most secure shared storage for the。

Our state file What problems and solutions do we have when working with local files from our terraform？

And how can we work with our file isolation？How does this work。

 so the first thing is to try to understand how our state file works。What would it be。

 so every time  Terraform records some kind of information it has to our little file。

Terraform You must have seen it already； we must have also shown you theterraform stage。

 which is our state here。

![](img/7276bd9f3f3cd5a8d8d2a192f61785ff_1.png)

So this is our file in this file。It is a J format file。So it uses JO type synyntax。

 which is key value。It's very simple， and it can map all of our terraform resources that we use to our configurations via。

Cud。So it's a specific configuration here that we use。

So each file type in the main file has a specific file for it。

So each one in its specific file has some instance codes。Terrform version。

Some other types of configuration， so every time you run terraform。

 it can fetch the latest status of our instance。And compare it to the settings you need to change。

Then he makes a before and after comparison， OK， so this is the output of our planned command。

 which shows the difference between one and the other。

We have already shown this in classes several times， how does it show the file。

 how do you show the difference between one and the other？So this is quite common。

 here is our state file。Basically， if a private API is intended only for our terraform internals。

 we will never。Must edit it。You should never edit what you have here， including a backup。

The right way to manipulate this type of file is not via the Id， so to speak， but rather a command。

Terraform specific calledterraform import or state。We'll see that later Okay。

 so we use  Terraform for our personal project to store in just one single file。

Which is our case here， what we are studying so far doesn't have that many problems。

But imagine if you use our terraform in a production file of a large company that has A。

IT team behind it， which has several people there。Has several departments。So how does it work。

 how do you solve it so we need to make our shared storage for our state files。



![](img/7276bd9f3f3cd5a8d8d2a192f61785ff_3.png)

So we need to store it in a shared way。In other words， many people cannot access that type of file。

So， many people must have access all the time and in a secure way。

We also have to lock down the state files， so just as they are shared， you。

Should also see him must have some kind of lock。For example。

 if two team members are runningterraform at the same time， you will have two。

Get in touch with him or there will be some kind of conflict。

Because several terraform processes do it simultaneously and the state file is the same， then。

Conflicts will occur or even data loss。And worst of all， corruption of our file。

So these are the problems， how can we lock these state files so that there is no problem？

And how can we isolate it？So when making changes to our structure。

 how can we isolate in different environments？For example， changes in a beta test production。

So you're creating more infrastructure， but it's not production， it's just for testing。

 which is very common and obviously highly recommended that you test before releasing it to production。

So you want to make sure that there is no way to interrupt production。

So you have to generate a safe mode in isolation。So how can we do this？

So some of the solutions we can do to solve this problem in our storage。Sharing would be。

 the most common technique is to put the controls over GiT that we have already studied。

But Gi is not cool。The state versioning part because it can have power。

 because we can have errors like4 Ex manualual error， which is very common。

 because sometimes people may forget to download Git We've already used it in class。

 we have to download update and then change。Okay， but it's only a matter of time before someone forgets to update our state file。

And make some kind of change or even duplication or some kind of misconfiguration。

So the manual error here will be very isolated， it's going to be very boring。

So there is no way for us to use Git， even though we have been using it until now。

We also have our locking。That is， most of our version control systems do not provide any kind of locking that。

 prevent two members from executing at the same time， so how does this work？And we have our secrets。

All data is stored via plain text。

![](img/7276bd9f3f3cd5a8d8d2a192f61785ff_5.png)

As we can see here， but what if it has some kind of cool feature？Some kind of resource。

 username and password， sensitive。Some kind of database access， for example。How to solve this。

 Because everything is open。If you have any kind of sensitive information， it will all be exposed。

And instead of using our Git next with version control。

 it's better to use support for remote backends。

![](img/7276bd9f3f3cd5a8d8d2a192f61785ff_7.png)

So， the ideal way to solve all these problems is not to use Git， but to use version control。And yes。

 use a remote backend and the right local backend by default。

And we are already working with a local backend that stores on our local disc。As you can see。

 this is basically a local backend， but the remote backend allows you to store the state file on a remote shared storage。

It's safe。We will see this in the next classes， how does this work？

Multiple remote backends are supported by the clouds， by the big clouds， so they all basically。

 support Azure。Amazon and S3。There is also Google Cloud Stage。Anyway， they all have it。

EO backend Reto It solves these manual error problems because when setting up a remote backend or terraform it。

We' automatically load the state file from the backend。Whenever we run a command， for example。

terraform plan or apply。All of this will be done automatically， so that already mitigates it a lot。

It greatly reduces the chance of manual error。So this is very important； a party do locking。

 most remote backkens provide native support for locking。So when you run， for example。

 the terraform apply command， it will automatically。

Will acquire a lock if someone else is running at the same time concurrently。

 then someone will be blocked。We don't know who， but when executing automatically， simultaneously。

 automatically。We'll suffer a block。So you will have to wait for that completion to then update again and view it。

So this also solves this type of problem。It's one of the main ones， which is our secret。

Confidential files， sensitive data such as username， password， etc。So this has to be encrypted。

 there is no secret。Okay， so encryption。She is also in native support。

 all of these clouds provide Amazon Azure。They provide it's okay that we can make our data very secure。

So our encryption is done remotely in transit。So if someone comes to try to intercept。

 that is very difficult。If I'm not mistaken， Amazon uses O256， so it's the safest thing there is。

Sure， there are also some other types of blocking as well， in short。

 we may be using the cheapest option more。Therefore。

 our conditions for using AWS allow us to use it in a more affordable way。So they are errors。

 they are problems and solutions， but the solution is here and we will study it in the next classes。

Our terraform stage， which is a use of the remote backend。

It will basically replace Git and as Git said， it is very good。

 if only one person comes to use just one person， literally。If it is an IT team with two。

 three or four people， and especially if there is a lot of turnover。

So the remote backend is really recommended in these cases。All right guys， so that's it。

 an introductory class I had to create this class to explain to you how it works。

 what are the problems of working？

![](img/7276bd9f3f3cd5a8d8d2a192f61785ff_9.png)

With our stage file， with our state file， and what are their problems and solutions？So guys。

 that's it， I hope you liked it In the next class we will start with the practical part。

 so that's it and see you later。

![](img/7276bd9f3f3cd5a8d8d2a192f61785ff_11.png)