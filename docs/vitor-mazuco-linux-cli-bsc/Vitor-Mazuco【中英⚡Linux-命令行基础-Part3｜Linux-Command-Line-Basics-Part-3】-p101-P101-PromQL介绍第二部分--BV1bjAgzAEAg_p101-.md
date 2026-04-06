# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p101-P101-PromQL介绍第二部分--BV1bjAgzAEAg_p101-

Hello， all students。In this class today， we are going to talk about the summary metric in our Prometheus。

Basically， a summary metric is a type of metric that represents a sample of event observations。

Occurred in a given period of time。So it is often used， for example。

 to measure and track aggregate quantities， such as， for example。

 the duration of a request or the size of a response。So it usually contains the underlying metrics。

 which is the sum， and underlying count which are here， both are counters， Ie。

 we use a total count and a sum。The total count metric records the number of events collected。

While the sum metric shows the cumulative sum of our monitoring。So based on these two metrics。

 Prometheus can calculate the average， cantilever and other statistics。In a very summarized way。

 for the time interval you determine。We may also collect some valuable information about your system's performance and behavior。

Such as the average duration of an operation， the highest and lowest percentiles are even the complete distribution of response times。

Okay， here's our Prometheus we basically use the HTTP metric type HTTP underline， response size。

 by size， bytes。Here we basically have the total and some type of metric， such as sum。

 count and bucket。So， for example， this kind of oops， let me stop here。

This type of metric here shows the amount of data that some API has returned。

We're going to use count Prometheus here， which is the name underline。This is our metric。

 which would be the one we have here。Basically our handler， which would be where it is taken。

 so to speak in the part of our page。Web and basically contains。It tracks the number of requests。

Since it is just a counter， the number will always be higher and will always increase。

So you need to use a rate for that。What we use most is basically metrics。

As you can see here the metrics， so this is the one we use the most。So let's see here。

 let's do our sum here， sum without 100。Let's delete the key and our tag here。

Let's delete it and let's close it here。In parentheses here。

We can use one more parenthesis close here。So what's up here， so we need to use our rate， our fee。

 because then we can see how much。That it increases in a given time and not the pure value。

So let's take a minute here， Lowercase 1M。So this will be our execution。It's very low， 0，12。

 so it's not much， here's a graph。So it's not much， but it can determine the time of requests here。

 so this here is basically as I said， it gives you the total HTTP web request rate。For second。

 this is how our node Explorer also returns this metric， so we have basically two types of jobs here。

People use it。So we have count here， but we also have another type， which is some。

Which is the total number added together that we can use？

So let's use Sam and Chandler rate and let's let Sam。He hasn't changed much。

We removed our tag handler so we could get everything。Let's add up all your requests as well。Okay。

 this is a method we can use。And also the summary too。

 our summary it allows you to calculate the average size of an event， for example。

 the average amount of bytes being returned in each response。So can you measure this。

 so what are you going to do， you're going to divide our Sam by count。

After getting our rate to get an average in our period， then this is basically our。

Configuration that sharing with the other。Okay， so let's copy here or just copy here。Hey。

 copy this metric here， let's try it at the same time。It's one minute， five minutes， whatever。

 and just divide Sam by count。So come here and share it here。Let me separate it here。

Plow count underline count。Okay， so let's remove our underline。

Our tag of the two of us then obtains this division。It will match the time series with ours。

Our result so with the average length of our responses in the last one minute。

But it can take like five minutes， two， or 10 minutes， anyway， as long as you want。Here it is， look。

 the average time of requests。So this is cool here。😊，Important that when calculating an average。

 it is important that you first add to the sum and then count。Only after we do our division。

 this is important， then， otherwise you won't get an error， well， for example， if we want to get。

 for example， the average size of the responses across all， our instances of our jobs。

 what would it be like then？Would this be our out instance？

Rate let's find our Prometheus response size bytes rate added together。

 and let's also remove it here。Also， our instance。The other one doesn't rate either。

Same thing rate Prometheus rate without instance。And let's also put our handler here inside our Prometheus。

So it would be a brief， a really cool division。I think that。

Are you going to get it from the instance itself？Close here， open here， close here and close here。

So look how cool， so we will be able to obtain the average size of the responses in all our instances。

 no， only from our job， as we only have one。So it won't change。We only have one instance。

 but if you want to sum from all instances， you use the instance。But that won't change。

Why is only the Prometheus job left？Because I only have a single instance。

 but if you have more than one， two，3， etc， you can add them all at the same time， so this is cool。

So you can make a filter， so to speak， inside another filter。Well， well， folks， that's it。

So this is one of the ways we can use it here in our summary metric mode。And we promise all right。

 so that's it。If you have any questions or concerns。

 you can ask them about our course now everyone and see you later。



![](img/73a5a76e6216127dfc5da795cbff187f_1.png)

![](img/73a5a76e6216127dfc5da795cbff187f_2.png)