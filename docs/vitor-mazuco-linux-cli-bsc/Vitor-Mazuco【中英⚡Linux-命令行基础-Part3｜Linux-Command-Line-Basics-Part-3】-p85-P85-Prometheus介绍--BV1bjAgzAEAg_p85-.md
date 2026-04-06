# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p85-P85-Prometheus介绍--BV1bjAgzAEAg_p85-

Hello， all students。Guys， another introductory class here。

Let's talk about a very important topic that is increasingly gaining ground in the market。

Monitoring system called Prometheus Well， what is he， a system is a monitoring system。

 it is 100% open source， it is 100% free， it is also maintained by the community。

There is no company behind it controlling it。It is 100% community， it has sponsorships， etc。

 but it is a company， it is a project of a project， standalone， open source。

That's basically how it works， it works for monitoring， so it collects and stores your metrics。

 like series data。TemporaryIn other words， it is the metric information that is stored as date and time data in which it was。

Registered， which were collected together with pairs calledkey value pairs， which are optional。

Which we call labels， don't worry， we'll go through this step by step， it seems to work。



![](img/e98a06fbde754c6c94b4eb9bcf5601a6_1.png)

So what are the main features？What is it for， basically it uses multidimensional data that is。

 with time series information。Identified by metric and key pairs。

Rightrite value It uses QL language which is a flexible query language to take advantage of this。

This function functionality that it allows。Certain servers and nodes are autonomous and have no dependency on distributed storage and are used。

It is used as a single server， where its nodes are autonomous， that is。

 it does not depend on storage。Network or any other remote services。Then it works by itself。

It also has a collection that we call Time series collection。

It occurs through a pool model over HTTP or web model as we call it。

It also has a time series submission through an intermediate gateway。We'll see its architecture soon。

Targetets are discovered via network services or static configuration， which we will also look at。

That too and it also has graphical support， it also has its graphical interface。

 the web interface is very simple， when we do the installation it is very simple。

 its graphical interface， but you can use other monitoring systems like a graph， for example。

To make the collected data more beautiful。Well， let's take a look at your metrics here。O Prometheus。

 he works with metrics， What is metric， How are we going to talk about this a lot throughout these classes using this Prometheus system？

In layman's terms， for us to understand， metrics are numerical measurements。For example。

 a time series means that changes are recorded over time。So as time goes by， the minutes， seconds。

 milliseconds， the data can。Interfer data is collected there according to time； that is users want。

 for example， to basically measure an application。He will be able to do this through our system。

For example， a web server can be the time of request of our request， for example2。A database。

 it can be a number of active connections， also a metric or the number of active queries as well。

Another metric， so there are several metrics that we can be analyzing。What about these metrics。

 they play a very important role in understanding why your application or why the？

Your system is working in a certain way。So there are several metrics that we can look at and study。

So， for example， let's say you're listening to a common web application。

And I find that it is very slow， people access the website very slowly。

Talent for searching for information in short， so you would need some data to figure out what is going on with your application。

What is happening with your web page？So for example。

 the application may become slow when the number of requests is high。

 which is very common as more requests can overload your server。

And if you have a request count metric， you can identify why and increase the number。

Of servers to handle the load。Then you can increase the bandwidth processing capacity。Anyway。

 all of this must be analyzed， so most of the Prometheus components are written in the go language。

It is a recent language that is gaining many followers。It's a simple language。

 even nice to type and work with。And it's not difficult。Well。

 let's see how its architecture works here， it may seem a little confusing， but it isn't。Here we are。

 our Promattu server is where we will install NOSSA。Our server is so basically Prometheus。

It is in instrumented job metrics directly or through some intermediate gateway。

So here we have the Gateway post， which we can work on。It stores all these collected samples locally。

 so it has our HD here and executes the rules。On this data to aggregate and record new time series from existing data。

Or we can also generate alerts using our graph。It is very useful。

 so we can visualize the data in a more beautiful way， so to speak。Then it looks beautiful， the data。

 because looking at data and numbers alone is ugly， is more difficult， anyway。

 with the help of the graph that we are going to see， it will look pretty cool。

You will see the images here， here it will get much more interesting。But don't worry。

We'll look at this step by step， how does it work， so here we have our Prometheus server。

We have an alert system which is where we send our alerts。

We have Push gateways and we have our Prometheus web， which is our graph。

We also have our discoveryy server that we will also look at already now how does this work too。

 but it's okay， I'm not worried about what we're seeing。It may seem a little confusing， but it isn't。

 it's a very simple system for us to use。When you go to do the installation。

 you will see that it is not a big deal， but it's a really cool system。

 it's a very cool monitoring system。So why is he recommended。

 it is very good for you to be able to record any type of time series， it's not purely numerical。

 so it suits both machine centric monitoring。As for monitoring highly dynamic service oriented architectures。

 for example， the microservices world is its support for data collection and querying and a very strong point。

O， sometheus is designed to be very reliable to be a system that can be used to actually monitor everything you want in the important part and that you can diagnose。

Quickly troubleshoot and fix OK， so a standalone server， as I said。

 it doesn't depend on any type of storage。Network or other remote services。

So we have all the important parts here， and we have our page here， the useful links。



![](img/e98a06fbde754c6c94b4eb9bcf5601a6_3.png)

Like the official page。The community page is the documentation itself。So just some community support。

 the homeage is Doc It is important that you read the DOC here is the documentation section。

 there are a lot of interesting things you can do， we have good practices。

 it's interesting that you are beautiful also has some tutorials， guides。

 among other things from the community， we have IRC chat here， we have some media that you can see。

 we have Twitter， we have GitHub itself。

![](img/e98a06fbde754c6c94b4eb9bcf5601a6_5.png)

In case there is any kind of bug anyway， you can also work there on GitHub。

There's their repository here， here's the link。So here's the home page， but as I said。

 it's very simple， but it's very useful for monitoring metrics， so guys that's it。

 any doubts or questions， you can ask them in our course， so we're going to have several classes。

 we're going to do the installations， we're going to understand how it works， we're going to。



![](img/e98a06fbde754c6c94b4eb9bcf5601a6_7.png)

Do the tests anyway， we'll do everything step by step so you can have the best class on Prometheus。

 so guys that's it， have you enjoyed it and let's continue our class and see you later。



![](img/e98a06fbde754c6c94b4eb9bcf5601a6_9.png)