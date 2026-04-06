# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p117-P117-在Prometheus中使用Grafana第二部分--BV1bjAgzAEAg_p117-

Hello to all students。Guys， another lesson here， let's continue with our graph with Prometheus。

We have installed and configured our data sources and now we are going to create our dashboard。So。

 just to be able to summarize the main dashboards， you can create many of them。

 so you can use thousands and thousands of graphics there。

There are a number of different configurations on the Graph dashboard。

It's obvious that we won't cover everything because there's a lot of stuff。If I let myself。

 I would talk here for hours and hours just to talk about this。

 but it's a tool that we're going to show you how to create here， step by step of our's dashboards。

Okay， so everything， basically everything that we have Protheus， you can create here for our Bfana。

 because it is interconnected， then there is no restriction here， basically。So let's see here。

 we did it too。When you install， when you configure your Prometheus。

 it automatically provides you with some dashboards by patterns。Which is Sta 2。0 and 1 in the matrix。

 you can enable these here if you want。And you can click on them。

 These are some types of standard dashboards that it provides with some types of data from our Prometheus。

You can even mark it as a favorite so you can find it later and or 2。0 that has A。

Little more resource click on the star here to add it as a favorite。

 but it will be easier to find later。So they are just precreated graphs of some Prometheus metrics。

As an activity， our scraper。Our monitoring， our active memory append our all corruption。

If there is some right type and some other metrics here， then these are pretty basic things。Okay。

 let's see here in dashashboard Meshboard is what we created here。

These are our dashboards that we can use， and let's create a new dashboard for us to create a new dashboard here。

New dashboard you can create of several types you can import， you can add a row or add。

One more view so for those of you who have already worked with graphs。

 I believe you should already understand how it works， but for those of you who don't know。

 no problem， it's very simple， let's add a new dashboard。Let's create from scratch。

 and let's put some monitoring metrics in there I'm going to leave a Windows system here that's also monitored。

 so we can also create some metrics for it。And I'll also leave a Linux machine that would be our own Prometheus server for this。

Okay， so let's come here and click on a new dashboard and it will always be our Prometheus server。

For now， you will always work with him。 It may seem a bit confusing， but it isn't。

So here we have our graph。We're going to put it in， it can be a graph， a bar graph， a pie chart。

 a bar graph that is one next to the other。So we have several types of graphs Time series is the most used。

 as I said， we have the bar chart， which is a little bar。

 On the other side we have the gauge which is also widely used in pie charts。

We talk among other graphics。We have many charts here， but Time series is the most used。

You can be sure。We have other charts here as well， so the time series is the main one。

 we will work with it for now in this class。Let's not go into too much detail， it's like I said。

 there's a lot， there are a lot of settings here， so it doesn't get confusing。

So the first thing is to know what we want to monitor what our metrics are。

We have already studied this in previous classes， it's about metrics。

 about how we may collect information， so we've already seen a lot about this。

 so let's come back here and we promised and we'll explain what metrics we want in this class。



![](img/f630b9c2362ce22a9e125a7a8b88175b_1.png)

Here we will take the main metrics， CPU， Me， RA， disk and bandwidth。Just that for now。

So let's start with a CPU for those of you who haven't seen it in these classes yet。

 go back to the metrics class and we'll see it for you I won't explain the metrics here all repeat the metrics you have already used in past classes。

So let's go then， let's take our average CPU usage rate in total for one minute， you can see。

That it will work。So here is the data and here is a graph。So let's take our metric here。

Which is the average CPU usage in the last minute？Copy here you can copy the entire metric。

 there's no problem in copying at all。

![](img/f630b9c2362ce22a9e125a7a8b88175b_3.png)

Come back here， Dard Ravana， we are here。Here is our data source， our Pro server。

 and here is our metric。

![](img/f630b9c2362ce22a9e125a7a8b88175b_5.png)

Our query is here， we will paste exactly the same metric that we are working with。

With this metric in this field here， the same thing。



![](img/f630b9c2362ce22a9e125a7a8b88175b_7.png)

So let's see here。He he it will give you some metrics about our server， but no， don't worry。

 come here and paste。The metric is all there and it's in。Do you see here？

No problem Just paste it here and then click on Run queryery That is search for this information。

 we saw that it already exists， it works and it will find a magic step here。

So the same data that is here， the same data that is here。



![](img/f630b9c2362ce22a9e125a7a8b88175b_9.png)

Okay， it's the same thing， but as I said， the graph looks much better。

 it looks much nicer visually than just working with Prometheus。



![](img/f630b9c2362ce22a9e125a7a8b88175b_11.png)

It's too simple， so a graph isn't useful for that， okay。

 so here we put it here and all our data is here， look。All of our metrics， instances。

 all of our CPU states。Idle per user per system。So here are all our metrics。There it is。

 you can create one here。A title， for example， CPU usage。No node。

 but you put the name of your server and the node server。Is that all okay guys。

 there's no need to change much more things， come up here， here on the upper right side， here。

Click applyly or Save to applyly。It's okay， no problem。Then you come here and save nothing。

 a Sa dashboard， it is important that you save。Here is the dashboard。

 but you can name it whatever you want， dozens， dozens， it's like I said。

 you can create thousands of dashboards， it will depend on how you want to monitor。

How many monitors you will use， you will use it on a very large monitor， on a large screen。

 on a small machine， etc。So all of this needs to be calculated by you。

 how will you want to access it， you're going to want to， you're going to create multiple dashboards。

 you will leave one monitor， one main dashboard and you will access the others one by one。

We don't know each one has a structure to use。So you put it here and createI don't know。

 panel main panel。Maine it's like I said， there are thousands and thousands of possible metrics。

We won't use all of them， but rather the main ones。We have a folder here。

 you can leave it as a general and save it。Then we saved our dashboard。If we come here。

 the board is here， the main panel you can come here in the field here， look in the。

Left side or left button。Our dashboards are here， look。Got it。

Main panel then the dashboard will open It is very customizable， you can come here， look。

 it is very customizable， that's why the graphic is cool。It is very practical， very simple。

 and very good to use。So here you can place as many graphics as you want， as I said。

 it depends on the size of the monitor you're going to use。

 it depends on how many monitors you will use of its resolution if you are going to use a big screen。

 so it all depends on how you want to handle it。Okay， it's you who will choose all of this。

So that really depends on the professionals's taste。So here I created a CPU node bar here。

Let's create another preview bar。Let's go then， so the same thing we created one for for node。

 let's create one for Windows， let's take the metric here。😡。



![](img/f630b9c2362ce22a9e125a7a8b88175b_13.png)

So this here is our node。Let's take a Windows Ser here。Here you have them all， okay？

All modes for the privileged user， among others。

![](img/f630b9c2362ce22a9e125a7a8b88175b_15.png)

So let's take this metric here and create a dashboard for it。Metric， let's paste it here。

Did you see that this is our metric and we are going to run it？It worked C。

 You are already looking for our information， our graphics here， C。Come here， create one。

CPU do Windows Server。Come here and save。Apply， then you leave everything nice and tidy here。

 one next to the other。If you want， it's the same size。

Then you choose how you want your dashboard to be created。And now you're creating。No secret at all。

 now you can create as many dashboards， as many windows as you want。Let's put one more here。

Then just create， "Let's now work with our notebooks disks。



![](img/f630b9c2362ce22a9e125a7a8b88175b_17.png)

Copy this metric of ours here， no disk I did it if it really exists。As I've seen all the tests work。

 so let's take this metric of ours here， copy it here， select。



![](img/f630b9c2362ce22a9e125a7a8b88175b_19.png)

Metric， pastete our Run metric here correctly to get the information to see how it is。

If there is no error or nothing， apply。Since it's cute， yes， the organized one。Here he put it here。

Our title。This is the yoyo use of the node disk。Disco AIO do note。

The disc with a stranger here in capital letters appears。Now， yes， it's organized。

Noe disc here we have the subtitles。Here it can be edited too， but we'll go into details later。

 there will be a lot of stuff。So here is the notebookbooks AIO disk。

 so it's basically the same thing for us to copy the metric， see which metric you want。

 and play here Okay， just copy exactly the same metric。



![](img/f630b9c2362ce22a9e125a7a8b88175b_21.png)

Now let's go to Windows for Windows it's the same thing。Windows Volume C do disco。

Now it's free space。Free bites。

![](img/f630b9c2362ce22a9e125a7a8b88175b_23.png)

So let's copy it here， create another one here， another view。Same thing here in Matrix。

Coola Run carries。There was an error here， but I don't know what it does that gives this error。

 but it works。And it should actually work。It worked here， This here is the free space。

Free disk space is not free space。Free disk C。Do Windows。Then you put it。The name of your server。

 anyway， there you go。He creates and kind of messes things up on his own。You will come to Pity。

 here you go， arranging 1A1 to stay organized。CPU says free disk space without Windows and notTA CPU usage is our right rate of the。

Disk if you want to。Let me see here， let's put this one here。Let's see here， look。

 let's put two metrics here。😡，Free disk， let's take here put another query here at the bottom left corner here。

Query performs a search。Come here， then another little window will open the A and B。

 and let's put another metric here， which is ours。Of course I found out that it is the right operations。

 the rate of disk right operations。O queries， does this save？Not even in the same。

 in the same little window。We have two metrics here， one is the free byte。

What is disk space monitoring？And the other is the。Our volume in C。

 which would be our right operation rate。If I'm using a database， for example。

 that uses a lot of disk， for example， or something that requires a lot of disk。

 this metric is interesting。And let's finish with the networks。

 Let's create here just two more windows with two metrics each。

Let's see here the network metrics visualization in our node。This would be it。

It would be recifi and our transmitter would be the incoming band and it would be the upload and download。

 right？There are two metrics A and B， which is our metric here。



![](img/f630b9c2362ce22a9e125a7a8b88175b_25.png)

You can copy and paste here what will work。😡。

![](img/f630b9c2362ce22a9e125a7a8b88175b_27.png)

The data here and the Prometheus graph。

![](img/f630b9c2362ce22a9e125a7a8b88175b_29.png)

The back and forth has to work。Here to Steve and transmits it。



![](img/f630b9c2362ce22a9e125a7a8b88175b_31.png)

Okay， so the node bandwidth fee applies。And finally， our windows， right？

Our last chart we're also going to put two medical metrics here。Shoes。

Windows 2 react in the blood of the envoy。What MAbe here is more of a quest。

To be able to search for information， have you already searched for the bank fee rate？

Taxa do Windows。And apply。All right， folks， our class for today is over。

 but look how cool it turned out， so here you can just adjust it here and make it prettier。

There you go， everything is organized， so here Windows bandwidth rate or Windows Server node CPU bandwidth rate tells that the space。

 free disk on C， among other metrics as well。As you can see here， all right， come here。

 Save your dashboard whenever you want， it's always saved and ready to use。You can mark his favorite。

And then you can visualize them， you can view them however you want， putting them on a screen。

 putting them on a machine and you can。Grab it here too。

 look the rate of data collection for the last few times， the last few hours， minutes， seconds。

So all of this can be adjusted by you or by time。

![](img/f630b9c2362ce22a9e125a7a8b88175b_33.png)

Your server time is also very important because it automatically adjusts itself。

Because our Prometheus works with our gridtime runtime。



![](img/f630b9c2362ce22a9e125a7a8b88175b_35.png)

Which is London Time and doesn't change that。No， Prometheus here is not written。

 it already adjusts for you to the time where you are。In this case， I'm in Brazil。

 currently it already adjusts for you。So that's what's cool that's why it's important to work with Grfana。

 with Prometheus is practically mandatory nowadays to work with both together。

 there is no way to work alone， so that's the basics， Okay guys。So we have many other settings。

 but the basics are this one， so it doesn't get too tiring， this is the class。So like I said。

 basically any metric you can use just come here to Prometheus to see if the metric really works。

 to see if it is really coherent。

![](img/f630b9c2362ce22a9e125a7a8b88175b_37.png)

![](img/f630b9c2362ce22a9e125a7a8b88175b_38.png)

Then you play it on your record player and see how you want it to look。So guys that's it， okay。

 let's stop here for now。But there will be more classes there， if you want。

 if you have any questions and a suggestion or request for a specific class。

 it's great that you don't have it。Feel free， so that's it folks， so if you have any questions。

 just ask，We are here to help and see you later。

![](img/f630b9c2362ce22a9e125a7a8b88175b_40.png)