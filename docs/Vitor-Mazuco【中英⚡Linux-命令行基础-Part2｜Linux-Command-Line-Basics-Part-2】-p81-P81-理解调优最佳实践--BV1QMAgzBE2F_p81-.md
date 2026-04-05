# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p81-P81-理解调优最佳实践--BV1QMAgzBE2F_p81-

Hello to all students。 How are you guys Well， in our class today。

 we are going to talk about tuning in my SQL tuning You don't boost your database。

To avoid slowing down your database。If you are working with some type of application with larger loads。

 then this avoids it。So you need to make some adjustments to your application in your MySQL through additional connections。

All of this will obviously depend on memory。And dedicated to your database to the type of processing power that the server has。

And is this machine or is it not a database dedicated just for this。

 or is it sharing with other types of processes？So it will all depend on you。

What machines will you want to use so Gu， you can determine whether or not your database needs to be reconfigured。

 it's best to check your running resources before starting to do the updates。One of them very simple。

 is to run the echo command to see the type of processing。Then we can start with the memory type。

 so the processing power and memory of your MySQL。If you run the type of memory consumed by your MySQL here。

 which is this command here， it is at 20%。Here for consumption。

So we have other types of commands here， other types of systems like Apache， etc。

But the biggest one is by far， as you can see here。EO My SQL 20% memory consumption。

 and you can also see the processing type as well。Then we also have the processing power。Here， look。

 how many percentages does your MySQL consume？It's not enough。

You can see here that it doesn't even come into play here。

 basically in the highest processing memory consumption it is more。



![](img/9d4b3746ada137c149e8312ffcb44eb4_1.png)

Ram memory even though it consumes， and still people， what can we do， can we do a test too？



![](img/9d4b3746ada137c149e8312ffcb44eb4_3.png)

If you are going to enter here on the site， we even have an interesting tool before we enter。

On the official website itself， there are several types of cases。

 several types of links here for you to study。A little more about tuning， my SQL tuning。

I suggest you read it， including the same one in my SQL version 8。

There were several performance and tuning improvements。And we also have people。

 it is a type of configuration also which is mySQL Tner Pier。

Which is a pretty interesting type of system。Okay， it's a system that's on GitHub。

It is an excellent tool that will give you a quick diagnosis of your database and also。

Also works for Maria D B， okay， not just for my SQL。And it detects your Linux performance too。Also。

 check the security of your database。So look how cool。

 then it can check and give you a quick complete checkup of your database。In addition to security。

 security settings and your Linux， all right guys， so if you want to test it。

 get Linux and run it here， which is obviously available。



![](img/9d4b3746ada137c149e8312ffcb44eb4_5.png)

For you to do there and curl， but since he is in PL pair。

 he will do a complete check of your MySQL and we'll give you a checkup。

So if you go up here on top of the command here， all your settings， then it will do。

A check of all your settings， type of system you are running， what type of My SQL？Is running。

The type of log files here is all log files you have many log files and the engine will then show them to youveer。

With all the status of your engine's memories。O In Odb。What is the size here， 24 tables， 480k。

 or as your NODB does not have any fragmented tables？Your safety is recommended。

So he shows you here how your security is。You have some kind of known vulnerability。In your MySQL。

 then you need to upgrade your database to a more secure version。Update your performance metrics。

So we have all kinds of performances tested here。The type of physical memory。

 the maximum memory here in your MySQL， the type of processing， buffers cash。

So all of this is being configured successfully here。The one schemes is the MaiOm engine。

So it's being used here You can see there are some warnings about our buffer and 3 megabytes used out of 16 maximum。

So you have to be careful here with your sand。It is necessary to increase it a little bit。

 because we have almost nothing。We already have 18% usage there， so we'll look at NODB later。

 which is the most standard。How is it？You need to change the no。

Does the buffer need to be increased or not？Look how cool the engine is here。The size。

 another type of engine that we are not using。Application So look here。

 see how we are using a slave too。It shows you here that it is not activated。It really isn't。

 and finally we have a list of recommendations。What do you need to do， basically？

From log Security adjust your database values， your cache variations。Okay。

 NODB here is the same at 16 mebytes， but you can increase it a little more if you need to。

If possible， you can increase。So here's all the standard information for you， okay？And guys。

 let's see more about tuning。So guys， for you to change your tuning or see what your tuning settings are。

 they。Stay there in my SQL CFO。If you are working with the default file。

 if you go here to your default file when you install。You're MySQL。

 you will see here people down there This is in version 8。We have a fine tuning session here。

Here are all your MySQL tuning settings。Well， we basically have here some interesting types of parameters to be studied。

 such as the buffer。Size， which will basically be the memory used in your MySQL。

 so you can speed up substantially。Your database if you have more free memory。So guys。

 16 mega is too little for my machine， so if you have， for example。

 a 2 gig machine with a maximum of 70% of its memory， you can use。For you're your settings here。

 all right。Max packet will basically be the largest packet you can handle； that is a single line A。

Single SQL state。EOQL So in case you need more size， which is already a lot。

So you need to increase this here In that case， are you like I know or not？

Just see if there will be any kind of error in your logs。

A log is sent with an error that the packet is the maximum allowed。

 so just come here and increase it。The size of the output OK， we have the thread stack。

 which is a value that contains the value， the stack size for each thread。

Which considers a variable default value？It's usually enough。

 but if there's some kind of error in your log， right， it will show you。You。

 it will be registered and you will have to increase this value here。Okay。

 we have the cache size thread， which is another type of configuration。

 so it goes from0 to one value well。Bigger 2， zero is disabled and when a new connection type is being made。

 it needs to be a sufficient value。For her， so imagine a value judgment of 700， for example。

So if you are， for example， receiving hundreds of connections per minute。

 imagine a database with hundreds or why not， thousands of connections per minute。

So this greatly affects your candlestick trio， so you need to increase this Can you see this， guys？

I go， I'm going to leave here。I'm going to go into our configuration file into your MySQL key。

You can see how many tweets you currently have。Here is Twitter Connect， a very low value。

Here then you can find a much higher value of 700，000。Depending on your usage of your database。

 the value may be higher， so just increase your tweet here。Then， jumping here。

 we have the value of the maximum connection。What would it be， guys， for you to understand。

 understand。Set the maximum number of simultaneous connections but for example。

 this is not the maximum amount of users， for example， on your website at once， for example。And yes。

 it shows the maximum number of users making requests simultaneously OK， then。

 but you need to see how many simultaneous requests should be allowed。

So you have to increase or decrease， depending， we also have the table open cache here。

This value must be maintained。To determine your current value， you can view it here。Let me go too。

It's there in the kitchen； you can enter the value as show， status like Open AKA Open files。Here。😡。

Open table。So here we have a definition。Here so， if you need to increase。

 just come here to increase the opening's cache tables。Let's say。

So this is a basic way for you to understand about tuning。



![](img/9d4b3746ada137c149e8312ffcb44eb4_7.png)

It's okay for you to give your MySQL a boost。

![](img/9d4b3746ada137c149e8312ffcb44eb4_9.png)

So it will depend on your allocated RAM memory。Okay， at most。

 you can use a maximum of 70% of your RA for my SQL。More than that。

 it will start to affect other types of resources on your Linux。

Even if my SQL is dedicated only for this， that's fine。So guys， that's it， it's a very basic thing。

I left you some links about tuning on my SQL。Read some of the material that you find most interesting。



![](img/9d4b3746ada137c149e8312ffcb44eb4_11.png)

On the official website， it is also one of them。And here on the official website there are several types of content about tuning MySQL How are you guys。

 so that's it， so let's move on to the next lesson in our MySQL course。



![](img/9d4b3746ada137c149e8312ffcb44eb4_13.png)