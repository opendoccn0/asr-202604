# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p142-P142-使用分片区域--BV1QMAgzBE2F_p142-

Hello， all students。Well， one more class here and we will still work with our boss， our Mongo DB。

But let's include a very interesting type of configuration here， which is zone configurations。

So what would basically be these zone settings here？In our Mongo DB， it basically divides。

 it does in the distribution of our shared with。Basem tags。

Which would be more or less what all the reads and writes belonging to the documents in his zone would be。

They will be executed on corresponding shards in that specific zone。So for example。

 here we have a zone， a zone has the value equal to x equal to 8 for example。Or for example。

 an age from zero to 10。For example， in Zs A and B there is an age value， for example。In Zone B。

 there is a range of 10 to 20 and in Zone C， for example， in Zone D there is a range of。30 and up。

Then you can divide it into zones and thus create a much more interesting cluster， for example。

 an application that you have geographically distributed would require a front end that。

Data storage was closer to the user， for example， or a hardware architecture。Of several layers。

 for example， which are sought at the hardware level， which are the lowest layers。

Higher and low latency and other lower layer hardware， inducing high latency。

So you can split that up as well， it would be very interesting。

So how can we understand this much better？So let's work with ranges here with zones in our MongoDB。



![](img/93f3688287e495a6bfcb8d84135f8433_1.png)

Just so you can understand how this works。How does it work， Let's go。

Continue what we talked about in the last class when configuring the ages of our chunks。So。

 for example， we have here the char 0 and the char 002 OK， what about the tank。

 what about the shards 000 tank， he is here today our minimum age。

The minimum that is 1 up to 5000 is from the year 50。Age 50 the max sits on Shaard 002。

Shall we split or shall we？We will be able to create groups of characters through zones。

 so here we have the Charr 001 and 02 which has Mongo DB20304 for example， so they are all one state。

 here we will create zones for each of them， so shards 000 will be the zone， the char of。

001 will be zone B and the 02 cha will be zone C。Well， then we can do it， let's divide by zones。

 first of all， so let's see here。Tag your chart name is Zone。Well。

 the 0001 chart is Zone B and the 002 chart is Z C。Okay。

 let's go back here to our status so you can see how it turned out。Here is our chart。

 here is our Mongo State。All of them are in the same state as one in the。TagG Zona A。

 Zona B and Zona C。Now let's divide our range。So how do we do here as our minimum here is from 1 to 50。

 it goes in the zero AOO cha？At age， 50 here on the 50 axis up to the maximum goes to Char 002。

Let's create another zone now for another range， but here for Zone， right？

So let's go to the minimum age， the x of those up to050a zone， the zone corresponding to charge0。

Zero0， correct。Let's have another soup here。Age values between 50 and 54 years。Zone B。

 which is charge 0001。And let's end here with ours。Age 54 up to the maximum value。

From that age as Z C， OK， let's try to visualize again what it's like。

How did this status come about here？So look here how interesting it turned out now。

 then as we have our tags and our zones here， we have ours here， right？0001 and02 correct。

 and now what are we going to do， let's divide the tag here。So the zone a tag。

Then all the settings that have a number value equal to 1 up to 50。Between 1 and 50。

 go to zone A and the values here at age， from 50 to 54 go to zone B and 54 up to。

The maximum value goes to Zone C。All right， so here's a way to divide our loads。

That's pretty interesting。We divide our MongoDB into zones， right？So here's an idea。

But here's a really interesting tip so we can make our division between zones and the。

And each zone has a cartoon， but of course you can create， for example， charge 000 zones A and B OK。

 you can put as many tags as you want here。It's okay， no problem at all。

 you can do it as many times as you want， as many times as necessary here for your shared to work properly。

Very interesting way。So that's it。I hope you enjoyed it。



![](img/93f3688287e495a6bfcb8d84135f8433_3.png)

Doubts， questions only in the course forum， hugs tall。

