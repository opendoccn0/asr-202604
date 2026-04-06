# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p102-P102-PromQL介绍第三部分--BV1bjAgzAEAg_p102-

Hello， all students。Guys， in this class today， we are going to talk about the histogram here in our Prometheus。

It is a type of metric basically used so that we can collect and store information about the distribution of values of a given metric over time。

If you look at the histogram here， here we basically use our little corner。So basically it allows。

 as I said， you to collect data about the frequency of an occurrence。

 of values within a specific range known as a bucket or bound。

If you're going to translate over a time window， then these histograms of ours are a way to collect information。

On the distribution of values， such as the duration of web requests， latency。

From a database among other things， and here we define the limits of our buckets。

 which represent the value ranges。So based on our accountants， our budgets。

R Prometheus here it can calculate for example， automatically various statistics。

 such as the total sum， of observed values， the mean， the median， the percentiles， among others。

So these， all， these statistics， all these metrics， they are useful to understand the distribution。

Of values over time and thus possibly identify some kind of anomaly or some。

Type of trend in our data。So， a metric that we use a lot， as I said there in our histogram。

 it is our TSB compact duration。This one here， this metric， Prometheus。

 Prometheusline DB underline Compact。Compact， compact duration。For example。

 let's use this1 or Rs and we have the bucket and we have everything。So basically， if you hit Enter。

 it will grab everything。It will track how many seconds the compression takes for our database in time series。

So we have several types of Eley here， which would be another little label here。

So we have here several types of our second here of our bucket。Okay， so we have our kind of。

 let's say， bucket suffix， but we also have the cell。Which already adds up to everything。

And we also have another one， which is our count。They are also similar numbers。60。

They all look very similar， it is 0。62。 What about budget？It's also the same value 6。Okay， so guys。

 remembering that this type of research here takes approximately two hours。

So we can use it with our history quantity command that takes care of being able to calculate the canteens here。

In our metric， for those who don't know， Cantel has a very good article on Wikipedia。

It's kind of an interesting theory in the statistical part。

 but it's a little long for you to understand。So I won't be able to talk to you about all of this here。

 so read this Wikipedia article。It is already well done。

And so you can understand what a canteen is in ours， which we basically use in statistics。

So there are the formulas， there are the calculations here。

How does it work and some examples so you can understand， OK， this is more of a statistics class。

 but you understand how it works。So let's find the canteen here in our Prometheus。

So how does it work， let's calculate， for example， the canteen latency。

So let's get to know the also known as percentile。Chance 09。

Let's get to know what the 90th percentile is， so let's use our history here。Our history。

Let's put it at 0。9。Rate。In parentheses here。So this is the metric we use bouquet for a day。

Remembering that it takes two hours to collect， so if your machine has less than。Two hours， won。

 you won't be able to do that kind of search。

![](img/f167f95a71d4c77fa5ead9a42fd207b4_1.png)

So check your uptime here in the sky of your server。Make sure it's at least two hours。

 it's here on mine， it's 0324， so I already have some results here okay。

 so let's always try to stay here for a day。

![](img/f167f95a71d4c77fa5ead9a42fd207b4_3.png)

Then。Let's go like 90，0-9 rate。And let's leave here our metric that we used in press enter here so we can search here。

Ours， R value。I think a comma is missing here， sorry。Guys， I can use it here。So here's our 0。

90 rate so that our Prometheus goal for one day。Here I can say 0。9。Our result then。This is a counter。

That's it， and that is our value so our compression it usually only occurs every two hours， usually。

 then you will see， once connected， you will see different values， at least there。Sometime there。

 or a few times here in our result， it gave 0。9。Here， that is。

 our latency for our 90th percentile of our comparisons is about 0。9 seconds。

So this is the time we calculated here。Okay， so that's our value。So， just with comparisons per day。

 two hours or so。What about our 90th percentile here？0，9 or 90。

 it says that 10% of our comparisons take longer than that。So it's an interesting value。

You can work with 0。999。You can work with another type of calculation。

 then you will find a slightly different value。If you want to work with a slightly more precise canteen。

 let's say。So you'll have several thousand data points to work with。If you really want to have。

 as I said， greater precision。So， similar to averaging。

Our grain or canteen should be the last step of our consultation。So the points。

 they cannot be aggregated or have any kind of arithmetic performed on them from the point of view。

Statistical So this is the last one we can use。So when you want， for example。

 to get a histogram of an aggregate。First aggregate with the sum。

 and then we use our contained history。How does it work here？So let's use our zero here。90 standard。

Let's use here the sound sum sum without sum 100 in our tag an instance。

Close parentheses here and we use our rate。Open parentheses rate。And let's close here， find one then。

One， two，3， just right。So it will stay like this here。

So when we work with a histogram again in an aggregated way， first we。

Add it to the sum and then we use our canteen。And here is our result， ready to go。

So that's how it works， so we calculated here the compression duration again at 0。

90 candle across all our servers。I only have one sound， so basically the value will be the same。

 but if you have more than one， we can do this， and we can basically measure the general average of your servers if you have more than one okay。

 we can also work too。Without it， we can work with histograms without our child histogram。

But it's a little more boring， but you can work So what would it be more or less。

 how would it be like that Do you use the sum？Here and then we use the sum here and then count。

The same thing we did in the last class， so it won't be much different from what we did。Work there。

All right， so let's use the without instanceance rate option with the sum。It's our account。All done。

So we have this value here。Instead of being able to work with Buck， we can work this way too。So guys。

 that's it， I hope you enjoyed it， so we work here a little。

 we understand a little about our Instagram， but it is necessary that。You read。

 in case you don't know what it is。Oh， right？So you can see it here， give it a read。

 it's quite interesting here。How are you guys， so that's it， you liked it。Any questions or queries。

 can you take a picture of our course？

![](img/f167f95a71d4c77fa5ead9a42fd207b4_5.png)

Look everyone and see you later。