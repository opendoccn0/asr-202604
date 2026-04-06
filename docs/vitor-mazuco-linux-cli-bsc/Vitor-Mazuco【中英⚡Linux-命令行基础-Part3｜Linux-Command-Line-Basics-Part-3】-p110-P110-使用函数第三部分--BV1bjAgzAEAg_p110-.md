# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p110-P110-使用函数第三部分--BV1bjAgzAEAg_p110-

Hello everybody This time we are going to study about functions。

 but we are going to study specifically about the gauges that。Would be our meters。

So the values of our meters， they are useful to be able to use as binary operators in。

Aggregators directly on them， so sometimes you'll want to， for example。

 analyze the history of a meter。And there are several functions for this purpose。

 let's take a look at this class here。As the counter function also has the function of counting our gauge function。

These are basically functions that take an interval vector and return an instantaneous vector with it most。

A sample for each time series of your input。So let's understand here and practice how it works。

Let's take the main ones here， the main functions for this。

So one of the main functions I consider to be changes， which is this one changes。



![](img/2ed4c79ec313f220dc5a6d41ed500786_1.png)

It basically allows us to look for the change。So it allows us to count how many times a gauge。

A meter has changed value。So， for example， let's show you how many times your process has been restarted in the last hour。

Here we promise then change process。Hashtag here is the start time seconds。



![](img/2ed4c79ec313f220dc5a6d41ed500786_3.png)

Let's take it from the last one HOO， but it won't change if it's more than that。

Close parentheses So here it will show how many times our process has been restarted in the last hour。

Not once。If it's 10 o'clock， once， if it's6， 20 o'clock， it will continue。I think just once。

So here the system allows us to identify how many would allow us to identify if the programs。

We're in an eternal crash loop。That would be great， because you always have to restart， for example。

 some kind of process， so it's good for us to know why。If the machine is stable。

 if it was only turned on once and continued。

![](img/2ed4c79ec313f220dc5a6d41ed500786_5.png)

So that's good。So what is this function for here？So basically it's to show how many times there were。

How many times has there been a change in value in a given period of time？

So that's what our changes function is for Okay， we also have another cool function。

 which is derived， which is this one。

![](img/2ed4c79ec313f220dc5a6d41ed500786_7.png)

So if you want， for example， to know how fast a gold or a meter is changing。For example。

 how quickly a backlog is growing and if it is growing at all。



![](img/2ed4c79ec313f220dc5a6d41ed500786_9.png)

He also uses this function that derives， she uses the so called least squares method。

 which is this subject here， it's a bit complex。

![](img/2ed4c79ec313f220dc5a6d41ed500786_11.png)

So you can understand how it works。

![](img/2ed4c79ec313f220dc5a6d41ed500786_13.png)

It's a very long subject， it has all the formulas， functions， etc。

 for you to understand how the least squares method or ordinary least works。



![](img/2ed4c79ec313f220dc5a6d41ed500786_15.png)

Squares of Mq Tom minimum or ordinary least squares as well。Some authors also name it as well。



![](img/2ed4c79ec313f220dc5a6d41ed500786_17.png)

So he uses this kind of。By method， so we can estimate the slope of each of the time series in an interval vector。

So for example， let's calculate how fast our machine's resident memory is。

Resident memory for those of you who don't remember the memory part is RAM memory， right。

 the process that corresponds to memory， physics that is actually in use in your operation。

So we're going to use this one。Let's calculate how fast our resident memory is changing per second based on。

 samples from the last hour or the last minute of the last day， the last month in short。

 for as long as you want。So what would it be like here？Let's use our derived function。

 let's call our resident processes metric memory bytes。Let's look here from the last two hours。

 for example。And press enter。Let's look at the graph that I find most interesting。So， like I said。

 it's basically based on the future。So there's a fall here。Here is our node。A Prometheus。

 he has a slight fall， here， see。In the last two hours。And then there's a slight climb here。

So here we have our derived function in action。Okay， so you can change it to 0100。One minute anyway。

 as long as you want。So this feature is also pretty cool。We also have another cool function。

 which is our linear predict。The name itself says it all；

 it basically predicts what the value of a gauge will be in the future based on interval data。



![](img/2ed4c79ec313f220dc5a6d41ed500786_19.png)

Provided， which is this one here， the linear predict， this function here。



![](img/2ed4c79ec313f220dc5a6d41ed500786_21.png)

So that's pretty cool， for example， let's predict how much free space would be left on each file system in R。



![](img/2ed4c79ec313f220dc5a6d41ed500786_23.png)

Disk at 0400， based on the last hour of samples。

![](img/2ed4c79ec313f220dc5a6d41ed500786_25.png)

So let's call our function predictd linearar。Let's call our file System node underline fileile system。



![](img/2ed4c79ec313f220dc5a6d41ed500786_27.png)

File system for bytes， what is this？Let's filter by our job， we have two right job。

Just like we will show through our node。And let's take this as a basis。Let's try。

Based on the last hour， so 100 is right。And we're going to predict in the next few years at 0400。

 basically。So it would be four。Times 3，600。Let me see 0100 is right here， so there is no mistake。

So that's it So what does this mean It's like I said。

 we'll want to predict how much free space here in our free bys would be。



![](img/2ed4c79ec313f220dc5a6d41ed500786_29.png)

Left in each system of our file， of our node， of our node here， of our system。At 0400。

 based on the last sample hour， you can increase this here。No problem， We will execute。

Let's see here， judging by the graphics here， it would be more interesting here。



![](img/2ed4c79ec313f220dc5a6d41ed500786_31.png)

Based on the value here， it remains around 44 gigs， so it's very stable， there's not much change。

 and in other systems too。

![](img/2ed4c79ec313f220dc5a6d41ed500786_33.png)

![](img/2ed4c79ec313f220dc5a6d41ed500786_34.png)

So you can come here and change it， it's as long as you want here based on。



![](img/2ed4c79ec313f220dc5a6d41ed500786_36.png)

Since there aren't many changes， I don't use the system much。

 it would be good for you to take a system， for example， that uses a lot of disks。

 that uses a lot of backup。

![](img/2ed4c79ec313f220dc5a6d41ed500786_38.png)

For example， which uses a lot of storage database for。

 so it would be nice for you to have an idea of how much space you will need to use in the future。

 so it is。Cool to do that， so get a host that uses a lot of stuff。

 let's say that populates your HD a lot。

![](img/2ed4c79ec313f220dc5a6d41ed500786_40.png)

A database in short， something here that uses a lot of space and keeps growing。

 so you can use our linear predictor for that。

![](img/2ed4c79ec313f220dc5a6d41ed500786_42.png)

Then you will see the weather trend here。So here it is really cool。

 it's quite interesting that our linear forecast is nothing more。



![](img/2ed4c79ec313f220dc5a6d41ed500786_44.png)

And last but not least， we have a feature called out of Winters， which touches on another topic。



![](img/2ed4c79ec313f220dc5a6d41ed500786_46.png)

Basically， it's about smoothing it out。Exponential smoothing。And use the right algorithm。

Our Winters algorithm， which is this one called out Winters。



![](img/2ed4c79ec313f220dc5a6d41ed500786_48.png)

You see this function here。Then he implements exponential smoothing using this algorithm。



![](img/2ed4c79ec313f220dc5a6d41ed500786_50.png)

So， for example， sometimes some types of gauges can be very difficult for humans to read。



![](img/2ed4c79ec313f220dc5a6d41ed500786_52.png)

So this smoothing， after you read it， is also a very complex subject。



![](img/2ed4c79ec313f220dc5a6d41ed500786_54.png)

Anyway， there's a lot of stuff。This is a theory so that we can facilitate the data so that we can smooth the data for us。



![](img/2ed4c79ec313f220dc5a6d41ed500786_56.png)

We read， Then it works with samples from a time series。

Tracking the smooth value to the time you want and thus providing an estimate of the trend。



![](img/2ed4c79ec313f220dc5a6d41ed500786_58.png)

In future data。So， for example， each new sample is considered based on the smoothing factor。

 which indicates how much old data。

![](img/2ed4c79ec313f220dc5a6d41ed500786_60.png)

Are important in relation to new data and the trend factor， which controls its importance。

So for example， let's smooth out the resident memory usage。

We worked there at the beginning of the class， the use of resident memory and the memory we actually use。

 in our physical memory in production with a smoothing factor of 0。1 at a bias factor of 05。

 remembering that the factors must be between 0 and 1。

So let's use our Out of Winters process function here。Or even the same metric as memory Bs resident。

Let's pick up here from our last hour。Last minute， as a basis。Karma。Let's go here。

 Let's try a smoothing factor of 0。1。0，1。And it is 0。50。5。It's always between zero and 1。

 then you should read it。How does this work， this logic， and how does it work？

It's important that you read。How does it work then here you have everything here is the part explaining how it works and everything Okay。

 so here it is。

![](img/2ed4c79ec313f220dc5a6d41ed500786_62.png)

Let's run it here。I think it's missing here， I think that's the point。And comma and period， sorry。

 here。

![](img/2ed4c79ec313f220dc5a6d41ed500786_64.png)

Now， yes。So here is our result， so we smoothed the data。



![](img/2ed4c79ec313f220dc5a6d41ed500786_66.png)

Resident memory usage with 0。1 smoothing and 32。0。5。 so here it is， look at the factor here。

 it's around 100100 megaRA usage。

![](img/2ed4c79ec313f220dc5a6d41ed500786_68.png)

100 megabytes of RA usage。

![](img/2ed4c79ec313f220dc5a6d41ed500786_70.png)

So guys， that's it。So I hope you enjoyed our class We use a lot of theory here in statistics。

 so it's important that you read it and understand the theory part。



![](img/2ed4c79ec313f220dc5a6d41ed500786_72.png)

![](img/2ed4c79ec313f220dc5a6d41ed500786_73.png)

That we are talking about here and get other readings。

I'm going to be reading here and that's not the purpose of our class。

 but if you read about these theories。That we used here in practice to show you how cool it is to let go of theory。



![](img/2ed4c79ec313f220dc5a6d41ed500786_75.png)

Of what we learn， use in our practice， and in our daily lives。

 so here is the link for you to study the subject that we implemented herein。



![](img/2ed4c79ec313f220dc5a6d41ed500786_77.png)

![](img/2ed4c79ec313f220dc5a6d41ed500786_78.png)

![](img/2ed4c79ec313f220dc5a6d41ed500786_79.png)

Of the functions that Prometheus uses in its system for our daily lives， for our benefit。



![](img/2ed4c79ec313f220dc5a6d41ed500786_81.png)

So guys， that's it If you have any questions， can you take a photo of our course？

So that's it and see you later。

![](img/2ed4c79ec313f220dc5a6d41ed500786_83.png)