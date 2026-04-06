# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p87-P87-使用表达式字段--BV1bjAgzAEAg_p87-

Hello， all students。 How are you all？Well， wow， where are we going to learn how we can use expressions here？

Here in our Prometheus system。So expressions are very simple。

 we pull a metric here and it gives us the right result。So let's go here to the expressions part。

As you can see， we can get our metrics here， we have many expressions。There are several expressions。

 that's why it's important to enable autocomplete， I think it's also interesting to open query history and use local time。

 so you know the exact time。It will use your server time， so enable all of these here。

I find it interesting。And here the expression field you use。

It's an expression you want to use for example， if you want to know if our Prometheus server is up。

 you are。Online， for example， so we can use the app。Do you see here？We have several。

 but the most basic thing is like this， the so called hello world here in our configuration is the one called up。

 come here and execute。Look， I'll give you our app result here， our instance here， our local host。

 that is。Our own Prometheus Jo Ser， this job here。

![](img/acbc48a92ad1f52d3be01d19fc21338b_1.png)

And the same job there in our file， I'll show you here。Go see Prometheus， Prometheus YMLS Jobs here。

 O Jobs。

![](img/acbc48a92ad1f52d3be01d19fc21338b_3.png)

Do you see here？See， so it's this little name here。What appears here， look？If you change it here。

 you will change it here too。So that's basically it， so that's the basics。

And since it's kind of binary。Either he's active or he's not， but there is no other term。

 so here you go。On our right side， the value equal to1。You can view it here。

 we can also visualize it via graph。But since there are only two options， he will either hit1 or0。

Here， and here's the timeline。Is our team watching？So we have it here via graph， it's via table。

V line itself。Furthermore， in addition to these expressions， we have other metrics as well。

 as you can see for example let's see here。And the word metrics。Access here。

 the site puts a metrics and presses enter。You will see several metrics here from our server。

 metrics that you can see。And memory metrics from our own server， from our own Prometheus。

 right servers。Here is the HTTP part。Anyway， we have several metrics here。We'll see about that soon。

 but there are several， they are all here for us to view。Well。

 these are the metrics that we use and can use here in our expressions。Okay。

 so we use the up command here so we can see how our server is doing。It is active。

Let's test another expression， now let's see how much memory our Prometheus is using on our server。

So here we go then processes。Wear resident and resident memory bys。

 which is this here and give one and execute。In other words。

 let's see how much memory our Prometheus is using。

Remembering people that we are not monitoring the RA， CPU， processor of R。Linux Server OK。

 we'll leave that for the next class， here it is and we'll monitor our process。Let's say。

 from our Prometheus service on our system。We will see how that works in the next class。

 so what is our result here， this expression of ours here， we will see how much。Our process。

 Prometheus is consuming memory and our system looks at the right value here。Here。

 in the right corner。We have here a value of 87 million， which would be 87bys。

 87 mebys here is usable， right？It will never give you the readable value， so to speak。

87 capital M So for that you need to use a graph。An extra API to make the values prettier。

 but you will let it， it will work in seconds， you will work in and invites。

Then you need to use another system to be able to convert this data。So let's see here on our graph。

 here our graph will show in historical time。Look here at how much processing time has already been consumed。

 we accomplished it。E3 mega， then it went to 80， mega85 mega。The peak here was 91 MBbytes from now。

So he is consuming here as all this memory and our Linux system。

So that's all it consumes here in our metrics。So everything here is being monitored every second。

So it varies here from 70 mebys， 80 mebys， sometimes it drops a little bit in 5 megamega。

And so it goes，So this is a graph of our results， of this metric of ours here specifically。

We also have other metrics too， we call them gauges too。We can use it， we have our doctor here。

And we also have another value which is called a counter， which is this one here， look。

Let's call another expression Prometheus here。欧巴。Underline， let's call them ETs。Underline head。Like。

 simple。This one here， just total and execute。So this here is the number of samples that Prometheus has consumed。

There's a graph here too， see。You can see that it is always growing。

And on the right side it shows how much rs consumed， then the consumed value always goes down。

And goes down， but this isn't interesting because you'll always see it facing up and to the right。

So how can we do this The interesting thing here is not to see values， so to speak。

 absolute values and yes， see what the rate of increase is per second。We call it rate。

 because it will always be this way， the curvature will always be this way。

 and as a result we cannot actually see what we need。So we come here， use the command rate。

 which would be the rate。In English。Put in parentheses。

Let's see in a minute how much he consumed or increased。Close parentheses here， Oah。

Close parentheses here。So we have a fee， let's now execute Now。

 the interesting thing is that OO has gone from 25。Then the rate increased to 36。

 then it dropped from 7 to 25。Then it stabilized at 39。

This here is a witch is more interesting because it will calculate the speed at which a computer。

Which is the data that we saw increases per second？So that's really our data。Interesting。

So it will basically calculate how many samples our Prometheus server is consuming per。Second。

 on average in one minute。So here are our results。You can change it one minute， 30 minutes。

We have several parameters here， we have a parameter here， in case you want it。Day hour， second。

So we have several parameters here for us to consume。So guys， that's it。We have several expressions。

 don't worry about knowing them all， We will study them several times。But that's the important thing。

 you know we have several expressions here， it won't give us a result。

 so it will be stored here in memory。And then， as I said。

 we can export this information to an API to a graph， for example。For example， to create the graphs。

 create all the metrics， create the alerts。We will do all of this step by step Well guys。

 another interesting part that I want to show you is the adhere status。Do you see here。

 our app here is our server connected？😡，It's working here。In the next class。

 we will create another target here so we can view the memory data。

RAam CPUU Network of our Linux server for now we are only monitoring Prometheus itself。

 so in the next class we will expand our monitoring here。

So that's it I hope you enjoyed it If you have any questions or concerns。

 you can ask them on our course forum， so see you later。



![](img/acbc48a92ad1f52d3be01d19fc21338b_5.png)

![](img/acbc48a92ad1f52d3be01d19fc21338b_6.png)