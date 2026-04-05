# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p113-P113-警报规则--BV1bjAgzAEAg_p113-

Hello， all students。But this time we're going to talk about alerts。

 more specifically about alert rules。It will be very similar to the rules class on our record rules。

Rules that we use recording rules so that we can use them in the last class。

 and you can combine I'm going to open our file here。



![](img/b17eb12569df61b37112c58b0436cedb_1.png)

You can combine our agreement rules with our alert rules together， say you。

You can combine as you see fit。So the normal thing is to have all our rules and alerts in just one group。

It's common， so let's create a new rule。Let me separate it here above to make it easier。

So let's use our rules here， which is our file that we were already using here。So we have our rules。

 let's create our rule record。I'll leave it here nice and clear。Our expression here。

Perfectly correct in the identification part This is important， so this is new so far。

 something we already saw in the last class， we have a job name here at VG。

 remembering that you can give the name whatever you want， but it has to be very intuitive。

So he has to have the job tag， he has to be up。Let's monitor whether it's active or not。

 and let's take an average on that。That's more or less it。

 so we're going to take an average of our instance from our from our node， on our host。

 note whether it is active or not。And with that， we create an alert rule。

So it's also very similar to our alert class that we did。If you haven't seen it， go back。

 some classes where we talk about details about alerts。

So we have an alert here called Too Many inactive hosts。We put our expression here。

 it could be this one。We're going to reuse it。Ours is certainly this expression here。

Remember in the last class that we can reuse metrics。The name we have here to facilitate the job。

Let's filter our node0 here。Let it be a value here less than 0。5 In other words。

 we create an alert here with the name too many inactive faces that will be triggered if more than half of the。

More than half of your node Explorer or node are down or inactive。



![](img/b17eb12569df61b37112c58b0436cedb_3.png)

So come here and see your status and targets。Here we have some Jobs note。I think just one。

 but then I'll test it with windows。

![](img/b17eb12569df61b37112c58b0436cedb_5.png)

Let's work with Windows so we can see。So that's it。A very simple way to mix an alert with our record。

 with our recording rules。So we are mixing one with the other。

So it's a very simple rule remembering that we call this our record， we always filter。

 it is important that we always filter so that we can have an idea of a specific alert otherwise。

It will be very empty， otherwise it will remain vacant。

 so it's important that our filtering is placed here。Our job。

So this is very important to create a shot， right？So this is very important。

And here is our 05 save here。

![](img/b17eb12569df61b37112c58b0436cedb_7.png)

Let's update our system CTL restart Command。Our demo Prometheus。



![](img/b17eb12569df61b37112c58b0436cedb_9.png)

Check if everything is okay。Beware of temptations。This is important。

 be careful with the temptations you use。

![](img/b17eb12569df61b37112c58b0436cedb_11.png)

This is important。

![](img/b17eb12569df61b37112c58b0436cedb_13.png)

You can see anything here in status， see if it was actually implemented here。

Active running and let's clean up here with our cash。Clear cache here， the alert was created here。

A new alert is like fire， it's already activating here， look。Our rule。Job note。

We also have here in the status rules field， our example of an alert node。Look here， okay。

 so his condition is being monitored， so it's important for you to check what our alerts are like here。

Here is our alert that we created in our rule， our metric， reusing it as well。The metric up here。

We saw this in the last class so we can make it much easier than having to get all of this here。

 and putting it on is more boring； this makes it easier to create our metrics。

So it was pretty simple。Let's improve here。So let's go here， a warning。



![](img/b17eb12569df61b37112c58b0436cedb_15.png)

Our alert is working here。Let's improve this here， let's put it here。

 let's use the time functions that would be time functions we use as minute。



![](img/b17eb12569df61b37112c58b0436cedb_17.png)

Now。Days of week， these are the functions here， look。You can edit the hour。Ourour day function。

Then we have Day of month， which is the day of days of the month。They are functions。

 three days in the month， day of the year， day of the week and day of the month。

So we have several here for various functions， we can use it here in our rules。



![](img/b17eb12569df61b37112c58b0436cedb_19.png)

So for example， we're going to create an alert here。

Let's change this alert here and she's just going to fire， in other words。

 it is an alert that will only work from 8 a to 6 pm。Let's filter if you have one。

 if there is a trigger outside of these hours， it will not work。

Because you don't want to receive an alert because， for example。

 the machines are going to be turned off， your workday is over。This time， for example。

 from 8 to 18 or any other time。So there is no point in sending out alerts because your company's machines will shut down anyway。

So there is no point in issuing alerts unnecessarily。So let's change our schedule here then。Zero Sco。

 I'm going to change here， take an average。Instance。Let's change it here。U。

 it's going to be a little simpler here so we can reuse it。So here we keep our job up。

AVGR expression， R metric， the average， AVG Disance Up jobb job node。

Our AVG too many inactive hosts alert okay？Let's go for an average， without instance。

Let's filter the up jobb Note 05 OKN。In other words， it has to fulfill these two functions。

 it has to be below trying more than half and it has to keep to the schedule from8 to 6。

 this time is always the UTC time zone of our Prometheus。



![](img/b17eb12569df61b37112c58b0436cedb_21.png)

There is no way you can change this， so you need to look here at the runtime status and see what the current time of your Prometheus is。

So you need to know for sure now。

![](img/b17eb12569df61b37112c58b0436cedb_23.png)

In my recording it's 712 pm， so this rule won't apply。From 8 to 18， so it won't work。

But let's test it here anyway， so we can see， so try between 8 and 18 hours。Okay。

 so let's use our hands on here。You already have to be on time from eight to6。That's our change here。

So we reuse our metric from above。Basically， it's the same thing。And we put our function here。

 05 between 8 and 18。

![](img/b17eb12569df61b37112c58b0436cedb_25.png)

Shall we restart Promodus？

![](img/b17eb12569df61b37112c58b0436cedb_27.png)

Oh okay， so it's 7 pm， so it won't work。The alert has already been fixed here。

 is already updated and everything is fine。It's not because it doesn't fulfill its function。

 let me clean up here then。It will always stay green。Our job node。

But if we're going to change it here， we're going to change it here to the time。

 let me see what time it is， our system that I forgot。



![](img/b17eb12569df61b37112c58b0436cedb_29.png)

718 pm。 let's put it here for 20 hours。

![](img/b17eb12569df61b37112c58b0436cedb_31.png)

Save the file again。Again， a restart on the demon and we update the file。



![](img/b17eb12569df61b37112c58b0436cedb_33.png)

Restar our Prometheus demon。Clear the cache here on my browser。Now it works。

You see 8 pm because it's the right time。They are in the system。1919， So the time is right。



![](img/b17eb12569df61b37112c58b0436cedb_35.png)

Look here。Okay， so it's working。If you want to change for fear of changing instances。

 put Windows here， put Windows here， put it here。

![](img/b17eb12569df61b37112c58b0436cedb_37.png)

Windows change the file here。

![](img/b17eb12569df61b37112c58b0436cedb_39.png)

To be able to monitor and restart our Prometheus。Clear your browser cache Windows。

Here we have our lips。So it's working。

![](img/b17eb12569df61b37112c58b0436cedb_41.png)

Let's change it here again at 6 pm。

![](img/b17eb12569df61b37112c58b0436cedb_43.png)

Save the file， restart the demo。And clear the cache。It won't， it won't， it won't trigger the alert。

 although we don't really have windows not working， but the。Schedule does not comply。

Because the time is 720 a now， then the alert will not， will not go off this time。So guys， that's it。

It's very simple， let's talk about more alerts， rules， warnings。There are still some others。

 some other matters to deal with。So study。Any questions you can ask questions on our course forum。



![](img/b17eb12569df61b37112c58b0436cedb_45.png)

So that's even more。