# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p198-P198-访问命令与复制--BV1QMAgzBE2F_p198-

Hello to all students。Another lesson here， this time we are going to study a little about the accesses that we can access。

In the next class we will see in practice how this works。

 some interesting commands that we can execute inside our container。

And how can we make a copy from our real machine， you can stop， you can stop our real machine。

 How can we do this Well， the first thing is when we go up。How can it be。

 we need to enable a port for it。How are we going to be able to access that system？

So we have to give a port and with that we use the port forward in command。

 and with that we will also create。A secure tunnel between our local host and our local machine。

What about our Kubernetes mapp node， so how do you do it， how do you do that？We use the CTL command。

Then we use the command here， port forwarding。So we write here as a strong part。From our instance。

 from R， from our port， which is port 8000 that will be redirected。It's just an example， okay。

 this will be the door you will access。This is the door we will enter， which we will copy。

 for example， and access through our browser。For now we are working as local host， it's 127001。

 it's not working。With external access， the IP address is valid for example for both IPV4 and IPV6 as well。

 so it is already enabled for both of these usage protocols。But in the next class。

 we will learn how to access it。These are two types of systems， so the portfolio serves this purpose。

But we can also view our logs。Are events that we will also see in the next class， but in practice。

 how does this work， so I use the CTL Command logs command。It is the name of our instance。



![](img/f50acf5f958290f89a4c785ed030077b_1.png)

So here we have some， some events， right， that are here and all the logs are here。



![](img/f50acf5f958290f89a4c785ed030077b_3.png)

We have， we have access。

![](img/f50acf5f958290f89a4c785ed030077b_5.png)

So that's it， in the address part， we have the debug， the part of our configuration。

 but what really matters most。

![](img/f50acf5f958290f89a4c785ed030077b_7.png)

![](img/f50acf5f958290f89a4c785ed030077b_8.png)

Is the part of of the Even Right， which you will also see in the next class how it works。

 but already being aware。

![](img/f50acf5f958290f89a4c785ed030077b_10.png)

That the command to view the logs is this one with CTL logs。We can visualize。



![](img/f50acf5f958290f89a4c785ed030077b_12.png)

We also have the minus F option so we can show it continuously O streaming。

 we then call it less F and it will always be there。



![](img/f50acf5f958290f89a4c785ed030077b_14.png)

So when a new event is generated。When a new log is generated， it will appear here immediately。

 automatically。But remember that this type of method is again not the most recommended when you go to work。

In production。If you have several people and several instances of our Kubernetes。

 then we have to use， for example， a log system that gathers all of this and does all the analysis。

For example， elasticasticsearch can have or manage a large volume of logs。A large storage。

Which is Elasticsearch， which is also an excellent system for saving images。

You have several pots there， multiple instances， so you need a good system to be able to manage this。

And send an alert if something goes wrong or there is a restart， anyway。

So all of this is another system that we can be working together with here with our Kubernetes。



![](img/f50acf5f958290f89a4c785ed030077b_16.png)

Additionally， we can also execute commands within our Kubernetes， so we。

You don't just need to use it。So， for example， we use the Exec command and call our guard instance。

 for example。So1 dash， two dashes is the command we want to execute。

 these commands are Linux commands， right？So uptime so we can see how long it has been on。

That instance of ours then has to be connected for about a minute。From the current time。

And we also have an interactive session right， where we go inside Shell from our Kubernetes too。

 so the command is more or less the same， it will only change the final part here。

 so we have the exzaet command like this。Minus the name of our instance。So just wash too。

And we are in our BC， Look here， so we joined Shell。We enter the terminal of our pot。So。

 here inside we can see， for example， giving a PWD， giving an LS， you can see it here。

 I'm inside our system。I'm inside the system， Rs ourP， and here we can execute it in our files。

Use the command here so you can exit the shell， your instance， your Kubernetes， and let's do it。

A test test which is let's make a copy， let's copy our real machine to our Kubernetes。

And then vice versa our Kubernetes to our real machine， What would that be like。

 Let's create any file。Let's create a file called Test just so we can test it。It's in。

 let's make one， let's put， for example， this is a test。Just so we can attest to the copy。

To see if it really was or not， we will save it。We will create a simple test file。

Little fileile TXT Ss Now let's copy it from our real machine to our local machine to our instance。

It's not for our pot， so what would it be like here， like CTL， okay？The CP command。

 which is the same Linux command as in the test TXT file copy part。

It's the file we have if you don't have it in your way。What do you have here。

 use the full path for example， I'm in the root directory。

 so the ideal is to always use the full root path， for example， Test。

 show the full path to where that file is。It is our instance Now it's ours the name of our instance。

 our our po is where we are going to play。Two points。

As we do not have permission to use TMP and TMP in the name of the TXT file。Let's keep the same name。

So that's the way。So let's play there in MP， as I said， to get permission to use it。

 let's see how it turned out， let's go back there for our little show。

 let's go for our ex Zeced Guard。Find a PWD in the root directory。Give it LS。

Let's assume that this directory here is TMP。Okay， let's go then LS look at it right here。

 let's open a test to hear it doesn't have it。Just listen。That's it。

I don't think there is an accent here， test， but there is no character problem。

Let's put the letter2 here。So we can confirm our copy。Let's save， you can see number two again there。

So it's a changed file。And now let's play， now let's do the reverse。

 let's dump a file of our size to our real machine。So what would it be like here？

Let's get out of here， shall we？Now let's do an LS。

Let's listen to our test here so we can see this is a test。

 there is no number2 now let's do it or vice versa。

 so this is what the CTL separated from our distance between two points。OTMP and where is it located？

Text Txt。Where is it located？Online RPoT Where we wanted to be copied。

 let's go over what we already have here。Then go to root。Bar att Txt。So we can play our file here。

Let me see， I think it was copied。Let's visualize here， give a cat the right one。



![](img/f50acf5f958290f89a4c785ed030077b_18.png)

![](img/f50acf5f958290f89a4c785ed030077b_19.png)

It was copied successfully C So the way to be able to copy。

 from our podium to our real machine and from the machine to our sport， All right guys， that's it。

 I hope you liked it In the next class we will practice more about our containers and we will create another file and also。

Do the sanity tests too we're going to work with the logs too we're going to work with a portfolio anyway。

 we're going to use a lot of interesting stuff here， so that's it， if you liked it。

 if you have any questions， just ask on our course forum Hus to everyone。



![](img/f50acf5f958290f89a4c785ed030077b_21.png)

![](img/f50acf5f958290f89a4c785ed030077b_22.png)