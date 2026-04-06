# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p129-P129-使用输出变量--BV1bjAgzAEAg_p129-

Hello to all students Well guys， this time we're going to talk about how to deal with variables。

But a really cool variable is our output variables， which are the output variables that is。

These are the variables that we are going to show or use。At the end of our execution of our file。

From our App So， a part that is very useful or very used in our output variable is to show an address。

Of our subject， for example， it's annoying that we don't get it there， we have to go to our panel。

 get the IP address and test it。Okay， this is really annoying， so let's do something automated。

 let's make everything automated， so let's see how we can use。Use the output command， so， as I said。

 this output is a variable。It works as a variable in practice， but it is only used here。

Basically at the end of our files。It has the value here that we have today。His name。

 so it follows the same logic， but here we have the value and its settings。

The basic thing is to use the sensitive value， which is to set the parameter to true to change the shape。

Do not log as output at the end this is useful if the variable had secrets like passwords or private keys。

 as is the case here， OK， but we're going to use it a lot too， in some cases。

We also have our dependon， which is another type of configuration than terraform。

It automatically discovers your dependency graph based on references this also helps you see further ahead OK this is used a lot basically you just need to correctly configure a server。

 for example a firewall server the security part is also not the case in this class here in this case here we're just going to talk about a public IP。

Here we have how we can get the public IP address of our instance in an automated way。



![](img/4c1a46e31e80c2bda98f3e50afc353b4_1.png)

The average of seeing here， as we have already done in previous classes。

 of creating our instance hand。Come here to our studio and our panel and get the IP address and test our configuration。



![](img/4c1a46e31e80c2bda98f3e50afc353b4_3.png)

To see if it actually worked， so in this case everything is automated。

 so we're going to use our output。Let's put a name of public IP， the public IP。

 and let's give it a certain value in WS。The AWS Insance Test Ser here and our test server here。

To be able to test。If it is the name， here is the server example， right。

 that would be our example here， so let me copy it here。You can put it here。At the end of our file。

 server is the name。In this case， here is an example server。It's good to change here。

 but it's not difficult。This example tests public IP server。

This is a kind of standardized value from our terraform。

Then you have to look at the documentation for each one， each cloud has its own nomenclature。

Example server is this one R instance here we're going to be going up here。

 so it's going to get the IP address of our instance， ours here。

 and it will show its IP address at the end， we will upload it to our instance。

So that's basically it， changing our file for this class。

So let's continue using our variables that we defined in the last class。Are you going to stay here。

 I didn't change anything， I just added another block of code， which is our output here。

Then output variable。These are the output variables。

These are the variables that we use and show at the end of our apply instance。

And we also have another command that I will show our output。It's cool that he can do it。

We can see the output variables in our file。So this is also pretty cool for you guys here。So。

 as I said， since each instance takes a different IP， this will save us time and already get。

An I address of our instance。And I've already managed to test wanting this too， guys。Finally。

 it is very useful in scripts， working with certain types of scripts is also cool。

But that's another class。Another type of configuration， let's start with。

In stages very confusing So in this class here we just put our output here。

 which is our public IP to get a public IP address Let's go so let's save。Save our file。



![](img/4c1a46e31e80c2bda98f3e50afc353b4_5.png)

The important thing is that。If you have moved up to another instance， it is important。

Herear the output， this is our setup， our new thing here。

Look here what it will show after we apply it。As I said here， our IP audience。

 so it will show us what will be shown after our apply is finished。Let's go then， yes。And let's wait。

 upload everything and create our security group， our instance。And then when it shows our output。

 our output variable。Our output variable。Just wait a few seconds to bring up our instance and then do the curl test directly。

So we save time， we don't need to go to the platform and get the IP address for later。

See and test right here， it already gives you the IP address and not only that。

 it will stay in memory， so whenever， whenever， whenever， whenever you want to pull the output。

 it will show you， so let's go then。Finished here， right。

We were going this far now we have a new output output， our output here public IP。Look here。

 he already got our public IP address， look how cool it is 01522946，249。So you can stay like this。

 but if you missed it， no problem， you can do it again。

You can run the command as terraform output because it will stay in memory。Look here， the right IP。

It will show all the variables here on the way out。So just wait a little bit here。

Just wait a little bit， not ours， RAWS。Upload our server， install Apache。And upload our web server。



![](img/4c1a46e31e80c2bda98f3e50afc353b4_7.png)

So just wait a little bit here。

![](img/4c1a46e31e80c2bda98f3e50afc353b4_9.png)

Let me see if it's already running here。It's already initializing。Shall we do a test now。

 look here at the IP address。Then confidentially and ready， he returned successfully。

So it is already working successfully here is our output。



![](img/4c1a46e31e80c2bda98f3e50afc353b4_11.png)

15229 Let's see if this IP here really is the right one。1F522946249。



![](img/4c1a46e31e80c2bda98f3e50afc353b4_13.png)

So guys， that's it， so it's an important lesson that I made very clear。Few codes。

 but it makes a lot of difference imagine having to manage。

 several instances and having to get the IP of all of them， totally unfeasible。



![](img/4c1a46e31e80c2bda98f3e50afc353b4_15.png)

Besides， it can also work with other scripts。Because it stays in your memory， as I said， stored。

Whenever you callterraform output， it will show its IP address。

So don't worry about it This is another cool and important trick that is right there for you to use。



![](img/4c1a46e31e80c2bda98f3e50afc353b4_17.png)

So that's it and see you later。