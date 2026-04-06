# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p14-P14-在Kubernetes中创建与管理用户--BV1bjAgzAEAg_p14-

Hello to all students。 How are you guys。This time I will show you how we can work with users and groups and then more on that later。

Front with permissions So we're now entering the authentication part。

 an authentication and authorization system through which users can create some type of content。

This is our Kubernetes， so this is already getting into the security part。

And here an authentication system and authentication authorization are different。

Kubernetes does not manage users itself。But it has native tools to be able to manage this。

 we have the role commands that we are going to study。

 we even have the cluster role and the roll bind。These are three types of permissions we'll see later。

That is， we have user authentication to know who it is。

Your authorization to know what he can and cannot do。

 as well as your tools to find everything separately， in other words， we have each one。

 let's say each one in their own square。Each one has its own settings and permissions。

This is good for you to manage a team， the development team。A team only manages， for example。

 a database， another team only manages the front end， another team only manages the backend， etc。

 so you can make Team， make hierarchies， so you can do all of this through an API。

The components it exposes this API， RE and API， we can control everything in our Kubernetes。

By default， Kubernetes adopts the denial only practice。Of denial of everything。

 so he denies everything。So he can already work with this type of practice， the standard。

Then the permissions will be set， permissions will be rolled out gradually。



![](img/0f56a1f054ca5b378148549acc2b99a1_1.png)

So， for example， I'm here in my Kubernetes and if we want to run a check for。

See if we have some kind of permission， so for example， give an authentication CTL。The word Kenai。

" that is， if I can in Portuguese create pods， choose the namespace， that is your space。"，Work。

 for example， production does。Yes， I can Excel that is， if you are an administrator。

 you can combine this command with a flag and we can customize it。

Some kind of user then use the same command as CTL。Authentication Alt can A create pods。

The N word productions are the N。Same as the Space S， for example。Victor。

 the user Victor does not have， so I'm going to show you the negative here。How not。So we can do it。

 createate users， we have several types of methods for creating users。



![](img/0f56a1f054ca5b378148549acc2b99a1_3.png)

Okay， I don't think so here， it may not be written in our documentation， but we have some variables；

 for example， we can use the Po。For an authentication key， an X509 certificate。

Or even create a token， which is a simpler and easier way to do it。We will create it using tokens。

 which is the easiest method； we create a user， then we work with this rolling and cluster rolling business。



![](img/0f56a1f054ca5b378148549acc2b99a1_5.png)

So the way we create tokens， I think it's more practical， is because they're easier because。

He is a certificate， so when you remove the certificate。

 you automatically remove the user and you can't do the creation OK too。

 we will create a new secret with the token， which is also valid outside of our cluster。

 so it's not just within our cluster itself。So how do we work， let's go back to the basics。

 then I'll configure the role， the bind， etc。Then the CTL create command。

Then you put the service account command。Two scenes。A vior for example， whatever name you want， Sure。

 let's get the saw and see what the name of the secret you made is。So give me A kilo。

 CTL gets saw Victor saw。Our username and email format so we can configure it here。

Sorry about the sun。So here's our version here。You can see here we have our service account。

 which is an account service and we have our metadata， which is the creation。Date and time， the name。

 the namespace for you here in namespace。I think that in the next class we will create other namespaces and other workspaces。

Let's say they are work environments。And with that， we can obtain permissions。It gets much easier。

 you create the namespace， for example， DevOs Namespace， database namespace。

 operating system namespace。Anyway， so you can create a different namespace here。So。

 by default Kubernetes always works on default Okay， he always works on default。

 if you don't specify which namespace you're going to use， it always defaults to the default。

 it has the ID， but the most important thing here is our secret， which is our token。

And for you who were created there， for you who executed this command。

 you will create more or less this type of nomenclature that in secret name， Vdor。

Token is a code in the middle2xATTF。Now， if you want to search for this code。

 you can search for this token。This secret was created here， so I'm going to use the command here。

It's a bit of a long command。It's actually a variable in bash。

You put here in capital letters that you tell a secret。

Put here the name of our secret that we extracted minus the。And let's leave it in J format。

Data token So we created a variable， so we're going to have to call this variable here。So。

 for us to be able to create a user with our token that we just created， we need。To do what。

 create our CTL script。Seven mention credentials。Vdor Talk's call is right， and with him。

 we will call our talking。Our talking variable that we extract from here。If you want。

 you can pick it up later。We will run this command separately。

Then we will configure it in our context。And then configure it in our cluster。

 then you configure the node of our cluster； this is for external access。

Give us some space here so we can continue our command and the user。

So our user Victor talking has been successfully created here。Our context。

 if we are going to use a killll CTL ConfigVi。Look how interesting。

 we have our cluster here that we configured at the beginning of our course， which was the。

Kubernetes O Kubernetes， admin and blah， blah blah Here we have another one。

 with another configuration， which is we created another cluster。If we are going to create a cluster。

 we create our user， Victor Sa look how cool we created a specific user for our cluster。

 so we have another user and authentication here。And here we have our certificates in our token。

So this is just one of the parts of us being able to create this here， it's more for external access。

Our setup in our cluster what are we going to do in the next class。

 let's share the creation of roles， then we'll create a cluster role and see the difference between one。

To another and then see the permissions with bind。So guys， that's it。

 so it's just a small start of creation here。But if you liked it， if you have any questions。

 ask us in our course。

![](img/0f56a1f054ca5b378148549acc2b99a1_7.png)

Hugs to everyone。