# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p121-P121-使用Prometheus与Grafana监控第二部分--BV1bjAgzAEAg_p121-

Hello， everybody。Well， one more class Today we will talk about our creation with Grfana of our dashboards。

To improve our monitoring with our Prometheus and Postg even further。So there's Grfaa。Guys。

 I chose this one。It's a readymade board and what else fits with our post Exper？

We installed and worked on it in the last class。We have other dashboards；

 I saw that we have about three， but this one in particular is the one that adapted the most and had the best performance。

Compatibility， so to speak， you can already download it and it already has all the data right away。

 so that's really cool。So let's go then， let's install our rifana。First I'm going to。

 I'm going to give you this teaspoon in case you haven't already installed one。



![](img/ff8ad40561cf9525bf96e668f41e2ded_1.png)

Grifana， install it。I installed it on your own Prometheus。The ideal would be to install。

 but also install the part on another host。Anyway， that's up to you。Let's go then。So I'm using Linux。

So I'm going to use the Linux commands， but I'm also going to show you the command for Uunntu。

In case you are working with Uuntu， but I think it is better， so let's go then。

 so on my Prometheus system， let's install the Grfaa repositories hot first in。Install art rifana。

And our SQ Light then gives a DNF installed Grfana and our beloved SQ light。

 which is the database that。Riffana uses it， it's also important。That issue remained pending。

In some courses that I saw， some people didn't talk about this。

It is also important to be able to work correctly。So let's do our installation here， no。

 it doesn't take long。

![](img/ff8ad40561cf9525bf96e668f41e2ded_3.png)

We are going to install our graph here。It's very simple and very easy。

 even if you've never touched the graph。Okay， it's not difficult， it's not complex， it's pretty cool。

 although it's not quite like that， full， we have many parameters。

 you may even become lost or even desperate。So no problem it's very simple with few steps and few steps。

 with just a few clicks you can do all the really cool monitoring here。

 so I'm going to finish doing our installation here。



![](img/ff8ad40561cf9525bf96e668f41e2ded_5.png)

A graph runs on Port 3000。

![](img/ff8ad40561cf9525bf96e668f41e2ded_7.png)

Just so you guys are aware， so let's open our Prometheus here。So we have three tabs here。

 one Prometheus， another with our matrix， which would be our Postgres Explorer。

We have it on the same machine at the same IP address， but it behaves differently。

 Port 3000 is Arrifana port and the port it works on。



![](img/ff8ad40561cf9525bf96e668f41e2ded_9.png)

So let's go， then let's restart the Grfaa server and not actually enable NowW。

It is to give a start and enable at the time here too。If you need to start something， you can do it。

 is that okay？Just so you understand the status， just for curiosity purposes， okay。

So as it runs on port 3000， as you can see here， OK， it's Grfaa's default port， port 3000。



![](img/ff8ad40561cf9525bf96e668f41e2ded_11.png)

So here we are going to copy the same IP address here。



![](img/ff8ad40561cf9525bf96e668f41e2ded_13.png)

Let's open it here on Port 3000， which is the port that our GRAFANDO on the wheel has those initial settings of。

System Use is admin admin， password and login and password admin admin。

Then he asks you to change if you want， admin admin， is that okay？Just for youve hear admin admin。

 then it asks you to change the password， but I'll leave that for you later。

Then you change in here as our group， don't be scared， there's a lot of stuff， it's really complete。

And I think that if I'm not mistaken， it's the most used dashboard in the world by far。

A lot of it is also because it is free， but also because it is very good。

 so let's go then First we will configure our data sources。

 so you can see here click here that it is A Quick link or you can come here to the icon here on the left side we have our home here。

Here we have our connectionsions and Data sources。It's going to take you to the same place。

 it's okay for you to click here， it redirects faster， all as well then， Connect。

 connections and our data sources。Here we have it。We have some ready already。

The graph is widely used throughout the world。It is used to monitor and create dashboards。

 I think almost for everything in this world， so he has a lot of stuff。

 there's something for everything here， databases， systems for everything Okay， he's fine。

 he's pretty cool， we have one ready， which in this case is Prometheus， as it is also widely used。

 so here's one of them， so come here， click on them， a native pluginin。So it already comes installed。

As it is used a lot。So let's look at the data source here。A new data source by Prometheus。

 as I installed the graph on the same system as Prometheus， then it gets easier， here are the things。

 then you put the main Prometheus URL here， which is this one， the IP address。



![](img/ff8ad40561cf9525bf96e668f41e2ded_15.png)

![](img/ff8ad40561cf9525bf96e668f41e2ded_16.png)

So let's see here copying rightOops， I copied it exactly the same If it's HTTPS。

 if it has authentication， you put it， if it is our basic authentication， the username and password。

 if you have other settings， you also set it as off。

We usually only put basic authentication in Prometheus， but this is another matter， another topic。

Well， that's all just the URL， and if you have a username and password。

 let's see here if it is really correct。And save and test it has to stay green to know if the connection was actually made successfully。

 it has to look like this or something similar with this here， which is our little green one here。

And now let's create our dashboard。So let's go then。

 let's go back here to our initial menu here on our graph。😡，Let's go to Dashboard。

 click on the hyperlink here Quick Dashboard。And let's create our dashboard。

 but let's import an existing one， it makes our life easier， so。

Let's see here how to import our dashboard。So we have two methods， 3。

 or you can download the file from our database post here， you can download it here。



![](img/ff8ad40561cf9525bf96e668f41e2ded_18.png)

The download is a file in J format， it is a small file， not big。



![](img/ff8ad40561cf9525bf96e668f41e2ded_20.png)

Then you come here， import and play here， drag。

![](img/ff8ad40561cf9525bf96e668f41e2ded_22.png)

Or you can put the ID of that dashboard in this case here。



![](img/ff8ad40561cf9525bf96e668f41e2ded_24.png)

And this ID here 9628， you can paste it here。

![](img/ff8ad40561cf9525bf96e668f41e2ded_26.png)

And load， or you can open the J file and paste it here， it's also possible。

 but it's a little more annoying because。

![](img/ff8ad40561cf9525bf96e668f41e2ded_28.png)

It's kind of source code The most practical thing for you is this one， 22ion678226289，628。



![](img/ff8ad40561cf9525bf96e668f41e2ded_30.png)

So this is our code here。The graph itself has the various dashboards here。



![](img/ff8ad40561cf9525bf96e668f41e2ded_32.png)

And they all have an ID， so you come here， put it in and load it， it finds it quickly。

Very easy Here you have the folder， you can edit the name here。😡，The author， who created it here。

 and the last update date， here are our sources。We set it up so you come here and click on sort。

 which is our Prometheus Come here and import it and that's it magically we already have several dashboards。

 graphs， tables。Everything is already being monitored correctly based on the metrics we collected here。

It's really cool， there's a lot of stuff here， as I said， it is very complete。

 but you can create your dashboards freely， okay， right， you can come here to edit。

 add a new dashboard， a new parameter， a new metric。



![](img/ff8ad40561cf9525bf96e668f41e2ded_34.png)

Feel free to use it and it's good that you already have an idea of how it works。

So we have a lot here。As I said， these are the main monitoring metrics。As I said。

 there are a lot of metrics， it is impossible to monitor them all， but the main ones。

 the most critical ones are all there， they're all here， so it's pretty cool， so like I said， no。

 it doesn't owe much to ZabX， I've also worked with ZabX quite a bit， so it's not far behind。



![](img/ff8ad40561cf9525bf96e668f41e2ded_36.png)

Stay there， close to there。Well， it's pretty complete too， it's very easy too， it's beautiful。

 visually it is easier for us to understand。So here we have the main ones， the main metrics。

 which are memory， cache， and the amount of memory。Who is working on the files？

Here we have all our transactions and update Delete commitmit insertsert， select。

What are our searches， it has everything here buffers， conflicts， temporary files， our checkpoint。

Would it be our cleanups， sessions， users that are connected？

How many users are remotely connected to our database？Anyway。

 so it's pretty cool all the transaction data was that is removed inserted。So it's really cool here。

 see how much data is removed。All right guys， that's it。

 so all these parameters of ours are really cool， the version that is running here， Postgress。

 the time， everything， the amount of data that was inserted。

Updated the maximum number of connections allowed。It's all here， so guys， that's it。

 I hope you enjoyed our class。I won't even talk about the metrics because they're all here。

All the main metrics are here， so I don't even need to create them for you， because it's all here。

Already， so that's it。I hope you enjoyed this class。

 a very important class that will help you administrators to monitor correctly。

Your database are several databases you have。So that's it。

 I hope you enjoyed it and see you later guys， so in the next class if you have any questions。

 suggestions for new classes， new lessons， new。Content， then you can do it on our course forum。

 so that's it and see you later。

![](img/ff8ad40561cf9525bf96e668f41e2ded_38.png)