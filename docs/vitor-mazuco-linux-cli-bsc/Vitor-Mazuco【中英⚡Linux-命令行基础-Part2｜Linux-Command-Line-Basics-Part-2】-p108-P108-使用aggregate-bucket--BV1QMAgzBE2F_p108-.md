# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p108 P108 使用aggregate bucket [BV1QMAgzBE2F_p108]

Hello students， today we will give our brief introduction。In the last class。

 we will now start our structures， even aggregation structures in our MongoDB。Okay。

 it basically consists of collecting the migration function。



![](img/c6c369ba2899456b5bfa1dec96665c4c_1.png)

Okay， you can see here the DB migration that we are going to do。

 that we are going to aggregate a sequence of mentioned operations。

So we have several types of operations with。When you use the aggregate function in our MongoDB。

 which has several other types of commands。Let's say or internships， that's what we call them。

We have several stages in it， like our Headfields bucket Stad， which we're going to see now， count。

Which adds up to an account here， we also have the group， which is very important too。

 the limit our lookup。Our match We have several types， you can see it here。

 so let's use some of them that are very important for us to be able to use in our aggregations。

In our searches， in our MongoDB， it is one of them， what we're going to do today is study our budget。

So it's basically a step operator that allows you to split the output into a set of matrices。

Distinct， which are called budgets。So it has this function， here you can see。

So he uses here a group1， which would be the limits。We can see the limit we want。

The default that it basically is， it uses。A default value that must be less than the lowest value。

The limits and value must be higher or equal。In bucket to the limits that we made here。

And here we have our output that here you create other and other expressions。

So you can accumulate as many expressions as you want， All right， here is our Mongo DB。

So how can we do this here？How can we use this？

![](img/c6c369ba2899456b5bfa1dec96665c4c_3.png)

Let's go back here to R to our database。Here is what we are working on。Let's step it up a notch。

We have these three types of collections here， what is the custom， the products and the kits。

 which are the orders？Made by customers of products that we sell， for example。So let's find here。

 for example， let's do a find here， let's go， we've already done it。

A find in the last class of all our data， of our customers or of all our data。Of our orders。

 All right， orders here。So here we have the name of our customer， the product he purchased。

The date and quantity and total value of each。And also our products。We work here， it's okay。

So here we have our ID， RQU。Title right， what do we have on our product and a brief description in your price here。

 okay。And now let's do some research， so we can divide the query into ranges， for example。

 based on names， so let's create a boundary here， which means that multiple buckets will be formed with names。

Different with the names of our customers。And we will also use a stage called Project so we can produce a sum of values here。



![](img/c6c369ba2899456b5bfa1dec96665c4c_5.png)

Of these groups， of these customers。So， like ours， our syntax is this one。

 so we have to use it exactly as it is here。Just replace the values here， Okay， what do you want。

 as well as its expression？

![](img/c6c369ba2899456b5bfa1dec96665c4c_7.png)

The default is your output。So let's see here so you can see how it works here。So let's go。

So here we have our first aggregation function， which is the bucket， the costume name。So let's go。

Let's group them by the name of our customers separated by the letters A， G，M， say。

 the default and Y or Z。So here it is， so it has to be a value less than or equal to or greater than。

And here we are with our output， let's go and tell， let's add up all our orders by name。

How many times did that person make a request and how much value did those requests give to all of us？

All good， and finally we'll finish with our function called Project， which will do what？

What will add up， what will each of them count， and they will add them all up？So let's see here。

 So all our customers with the letter A came here in 2003 and gave a total of values。

This value here0441，000 with the value G and with our customers with the initials G325。

 with the total value of 51，000， the DM gave a 73。The total value here was this， a total value of 6。

000。It's not that way， a little bit of 6，000 and from Y to Z， which gave 18。I'm 27 and 2700。

 so it's normal that I have more people with the letter A， because our alphabet。What has more。

 so obviously the value here will be a little higher。Next we have the letter G and finally Y and Z。

So we worked with two different types of fields here and added ours to our search。

By joining our sound， we added together。So we filtered it。The names， the initials of our customs。

So we separate by name and by our initials of our letters and add up how many and how many they have。

How many names they have， then we add up all their orders。

So that's basically what we did here in our consultation。In a much more refined。

 much more advanced way here in our MongoDB。

![](img/c6c369ba2899456b5bfa1dec96665c4c_9.png)