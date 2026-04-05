# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p115-P115-警报规则第三部分--BV1bjAgzAEAg_p115-

Hello to all students。Guys， another class this time here we are going to talk about。

 still about rules and warnings， and as it is in the recording rules。

 we can use the label Lis for an alert rule。Use of labels Our lips with recording rules is very rare。

 we didn't even use it much， but in alert rules it is very common。

So it's common for you to have a severity level label there， indicating whether an alert has any。

Objective of calling a professional to solve a problem。

If that problem is a potentially harmful problem that can cause some kind of harm。

For the company and whether it needs urgency or not， or less urgency。Just a heads up。

 so you have to put here the levels you want to want。So， for example。

 the downtime of a single simple machine is not that important。Obviously， to be called an emergency。

But for example， the fall of half of your machines。Even if it is simple machines。

 but a considerable amount， and yes， one requires more urgent attention or the server crashes。

 for example。So it's also really very important。So this is it， it's very simple。

Let's work here with our own， our own alert， and let's put it here。Let's switchitch。

 you can also change it to the name of our job here， T metric， like 05。Then you come here below ours。

Let's put the fur here that we didn't put。Five minutes， which is the average standard we use。

And we use our lips too。Here is the level of severity。The level of severity， actually severity。

Here you put whatever name you want， there is no standard， there is no rule for names。

The name of gravity， the name of this severity， so to speak。It's up to you to choose。

 so you have to make it very intuitive， very serious， not very important， important。

 unimportant information。So here we are defining what more than half of our Windows hosts。

It can be desktop or server， in short anything， whether they are down or native。

So it could be something really serious， it felt， it burned a switch， for example， anyway。

 it caused a problem in general。So you put it here as serious or as an emergency。Anyway。

 the name doesn't matter here。As I said， it has to be consistent with the type of alert。

I have to be consistent with the type of gravity that causes it to be generated。

 if you really need human attention， if you really need professional attention for this。Or not So。

 regarding this here， the name is up to you to choose。So let's continue， here is our instance here。

Let's reuse this little rule that we made at the beginning， from our subject， from our course。

Of Prometheus make about a change。Let's put just a single node here， for example， a single。

 a single host。The node just this host goes down。It's not important， put the 0100 here。

Here is our labels。Let's define it here。Severity at the severity level of severity。

But how unimportant， unimportant？What really matters？So when you can and when you can fix it。

 then you request a repair。Anyway， he requested professional attention regarding this machine here。

So here it is serious， with our labels， avoid serious， and here it is not very important。



![](img/566767bc536c33700fef31fe46e95bfd_1.png)

Let's see here， give a restart system， CTL， restart Prometheus。Change our file here to restart Damon。

If you want to see after the restart， you really configured it correctly。



![](img/566767bc536c33700fef31fe46e95bfd_3.png)

Let's see here， let's clear the cash， it's important that the fee here was paid correctly。

Serious severity。Do you see here？It's here， severity is of little importance。As I said。

 you can filter by severity， and then you can define exactly how you want to configure your levels here。



![](img/566767bc536c33700fef31fe46e95bfd_5.png)

Rravity。So that's what's important。Well， another cool thing is a particularity of Prometheus。

 which is that it doesn't allow。That an alert has multiple thresholds。

 but you can define multiple alerts with different thresholds and labels。Our lips Let's see here。

 let me copy it here so that it's a little quicker for us to understand。

Let's work with our weekend here to the limit。I don't have any， do I。

They would be ours from our Prometheus。So here， for example。

 here we put that if you have above 95% of the limit of our processes。

FDS opened here above 995% of limit， both alerts will trigger here at 80 and 95。Why am I doing this。

 Because if only one of them would trigger a simple oscillation， then it is not that important？

So you can put， for example， with different times here， you can leave it as one minute and here as5。

Minutes here like 10 minutes and here with 1 minutes too。Anyway。

 the time you want will be able to manage， because if only one person reaches it in quickly。Fall。

 then the alert will not go off。But if both reach seriousness， then yes。

 it is really necessary to demand a professional who can give。A look。

 pay attention to the problem there， if we really have some kind of problem， it's here。

When it reaches 80%， you can place the tag important。The important thing here is how serious。

So you can also put that as well。

![](img/566767bc536c33700fef31fe46e95bfd_7.png)

Saaved here， restart。

![](img/566767bc536c33700fef31fe46e95bfd_9.png)

And see the status， check if you really configured it correctly， people be very careful with spaces。

With temptations。Use an IDE for this， because it really does give a lot。

 it causes a lot of problems if you don't do it correctly， many of my students report problems。

 but in fact it is a problem with the identification of our file。

I say this constantly to be careful with copy and paste。Be careful with the indentation of your file。

It has to be all millimetrically correct and at the same level。



![](img/566767bc536c33700fef31fe46e95bfd_11.png)

So this one here， come on， let's clean up our weekend here， it's all right。

So the important tag is the tag。We didn't reach that。So our alert， no， it didn't work here。

Our process has not reached our limit here。So guys， that's it。Okay， so I hope you enjoyed our class。

A more important class for you to know how you can configure correctly herewith。Our alert level。

 so that's it， let's move on to our next class。

![](img/566767bc536c33700fef31fe46e95bfd_13.png)

And see you later。