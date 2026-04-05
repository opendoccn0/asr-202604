# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p169-P169-在容器中演进与测试代码--BV1QMAgzBE2F_p169-

Hello to all students。 How are you guys Well， in this class that we are going to work on。

 we can execute a code in our。In our Docker， this in a slow manner and working with other types of programming languages such as。

Example node which is a program that interprets JavaScript， which is a programming language。

Programming is widely used， so we're going to work on this class so we can try to simulate an application in Docker here。

As if it were a development using it。So let's create a specific folder for this。It will stay there。

 we will not create a folder called nodeMKDIR node here we go to work。

 we will even install a node which is our NPM。If you are going to run here on Ubuuntu。

 you can install App install。If you run the same command。

 it will already perform the installation by default OK so let's install Note here in Aubutu if it is normal it will ask you to install。

You already install it automatically。Remembering that I have a node JS course， it's here to stay。

 but if you want to understand a little。But how does this type of programming language work。

 which is really cool with it you can？To do， create websites， create systems， create applications。

 in short， create various types of programs。Anyway， so it's very complete and it's really。

 really cool that we can work with node。So the installation doesn't take long。So if you're using it。

 then it's easy， easy。Our installation is almost finished。So finishing here。

 let's run the same command again， which is NPM in it， so we can。Create our J file。

I'm not going to talk in detail about node Anyway， I'm just going to show you guys here。

 but remember that I have a course that talks specifically and in detail。How does node work Okay。

 but just follow our step by step and press enter here so we can create our file。

It will ask you several questions， just type enter here。

This is where our package J file was created and we will install our Express as well， which is A。

Utility to facilitate the creation of websites here。

Give NPM Express a Sa and then we will create our first page here。Let's give an index JS。

And let's create our first page here so we can do our tests here in a page。

Simple web It goes on Port 3，300 or whatever port you want。

 so the door you want him to be and you want him to turn to。You define the port you want。

It will just show us a simple message here。This message right here， okay， let's save it。

 let's go out and run our node。Remembering that I'm not using Docker yet。

I'm just doing some preparation so that later we can mix Docker with note here。

So node DJs is already working。It's on Port 3300； Just call our machine here。



![](img/19016f4ac44e9f6c227a85b99c3021d4_1.png)

Our IP address here I think is 1920。t。3300。So here it is。Successfully in our browser。

 so just so we can see if it's actually working， if it is really working our note。



![](img/19016f4ac44e9f6c227a85b99c3021d4_3.png)

Now， let's create a Docker file so we can build a container image。Starting from our Docker file。

 let's create our Docker file here inside our directory and create a Docker file。

Let's insert it here now， yes， our parameters are our Docker configurations。Let's insert it here。

 I'll leave it to you， remembering that these files here are available for you to download。

All of our commands， all of our files are there， step by step for you。

Jason is the file we are going to copy Since we've already created it。

 we won't need to recreate it from scratch， Okay guys， let's reuse it， remembering our copy command。

 then it will copy， it will reuse an existing file that we have already created。

 which is why we didn't create one。Docker， for example， with node directly。

We will do an interleaving between the real machine and Docker at the same time。

So that's our logic for our class today。We will work on both things at the same time。

Since this is pretty cool， especially if you are a website and app developer， let's use。

Noode which is where we will use our node， but with our files already installed previously。

Let's save， let's go out。And let's run our build， let's build our Docker here based on the note image。

So imagine build， let's make it simpler， it might take a little while， because as it is a node。

 it is a little bit。Like this， heavy。And then it might take a little while， but here it is ready。

 so it's already done here it is already。Running in our directory， people define no app。We copied it。

 including our JasonO， and ran NPM install。Once this is done。

 we have already managed to create our image。Now let's run our application。

So let's call our command Docker container runermit。Our name that we created and on Port 3，300。

 we can run it， our application。

![](img/19016f4ac44e9f6c227a85b99c3021d4_5.png)

Basically the same thing， if you refresh our browser here。

 we will have the same image only this time it is。

![](img/19016f4ac44e9f6c227a85b99c3021d4_7.png)

Running through our Docker So look， it's running on our real machine。On our Linux， it is running。

Through Docker， it is the same application。Because we use the copy command， that is。

 reusing our same file。So let's get out of here， press control C We can stop our machine and let's add some other settings。

That that is our Jason。But let's go Dar In。First， we will add index JS here at the end of our file。

These other two variables here are our Os， our directory。

Note let's create a new directory that will have the get function here， that is。

 the function of retrieving information。Through the browser。

 remembering that we talk about all of this step by step in our node course， okay？

To understand a little better， let's save， exit and rebuild again。On our machine。

 let's build again and call our Docker again。Run it on Port 3。

300 because it will copy our close to Jason again and press enter。



![](img/19016f4ac44e9f6c227a85b99c3021d4_9.png)

It hasn't changed at all， but let's go to the directory in the folder。Note so let's come here folder。

Look here at the name successful， do you see it here？So we got a J file。Swimming diving。

 cooking Ewing。So here it is， so the settings are working correctly。So that's how it works。



![](img/19016f4ac44e9f6c227a85b99c3021d4_11.png)

You are using Docker or sharing the same file using the copy function。

So with this we can reuse a Docker and use our node at the same time， thus reusing。

There are some file types if you want。So guys， that's it。So this is a test evolution。

 in the next classes we will work with other things， with other logic， other tricks here。

Interesting things with Docker。

![](img/19016f4ac44e9f6c227a85b99c3021d4_13.png)

So that's it， down with everyone。