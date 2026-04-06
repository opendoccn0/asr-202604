# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p151-P151-测量MongoDB性能--BV1QMAgzBE2F_p151-

Hello everybody。 How are you guys。 Well， today's class is where we're going to do some analysis and our performance。

Let's look at some important metrics and what they mean for our MongoDB here。In our database。

 so basically in this class we will analyze the following most important areas；

 let's look at the blocking performance on transactions。

We will also visualize the memory usage in our MongoDB and we will be able to see and analyze the manipulations。

Of connections in our database so basically our MongoDB。

 it operates in an environment that consists of several types of transactions including reads。

 rights and updates， so any type of client can access one of our activities。

Clients can be our adversarial applications and they are usually not sequential in any way。

And they often use data that another request is in the middle of our update， for example。

So that you can understand better if a client tries to read a document from another client that is。

Updating this may generate some kind of conflict， OK。

 this can also cause data loss or even unexpected changes。So for our MongoDB， in order to solve this。

 it operates with a year of log， so。It will lock certain documents or collections in order to maintain our consistency。

So if， for example， a RE operation is waiting for completion， for example。Of a right operation。

And the right operation is taking too long to be done， additional operations will be。

Other operations will also be，" I will have to wait for this right operation to complete。Generally。

 when writing a single or very large read， this alone may be enough to。

 the grade specifies the performance of our database。

So if the server is unresponsive for a long time， it may cause a change in the state of your replica。

Also， if you have a DB with our replicas as well， this can also cause the replicas。

And create a slightly unpleasant domino effect。So we provide MongoDB It provides some very interesting and useful metrics for you to help determine if the blocked。

Is affecting our database performance or not？So let's examine。Our database are Mongo DB。

Let's give the command。Status。Okay， overall。So let's global lock。You can increase it here。

 no problem。Put two dots so we can finish。Sorry。Without a colon， the semico。

Let me see here server statusus Global Lock。Okay， so we have some very interesting information。

 for example here we have。Some several， but the main ones for you to see is what I am。So here he is。

Basically， it is a number that can indicate a simultaneity problem and if it is too much。

High this value in total so if this value is a very high value， it might be a bit of a problem。

And this can happen if， for example， several requests are waiting for a release。Blocking。

 so this is a queuee。A current cu， so this line can't be too long， if it is too long。

 then there really could be some kind of problem。And we also have the total time here Look here。

This total team， he's basically him。If it is greater than the total uptime of our database。

 the database it can。Be in a blocked state for a very long time， so this here too。

 it can't be much older than the time in our database， so you have to be careful。



![](img/e99df92d0b37c278cc0d49fba7c45e81_1.png)

Here are our clients activities， so you can view all the activities here。



![](img/e99df92d0b37c278cc0d49fba7c45e81_3.png)

Made by our customers。And besides that， we also have another one too。

 which is the status logs for you to see there， here we have more information。

Here so we can see here we have much more， but the most important thing here is the meat。

In the Global tab， the Me is here， not only globally， but also by database， collection and metadata。



![](img/e99df92d0b37c278cc0d49fba7c45e81_5.png)

![](img/e99df92d0b37c278cc0d49fba7c45e81_6.png)

But the main thing here is global So， here at Globalbo it talks more or less about the number of times the block was requested。

 here is the number of times it was requested， both for reading， writing and recording。



![](img/e99df92d0b37c278cc0d49fba7c45e81_8.png)

![](img/e99df92d0b37c278cc0d49fba7c45e81_9.png)

Okay， so we have these two types of settings here in the Aquarium Watch account。

This little guy here he has， he has the number， it shows the number of times the meetup here waits due to conflicting blocks。

In this case， there was only one， there was only one， then we also have the team。Here。

 this micro here is the waiting time。Which is natively cumulative for lock acquisitions。

This in microseconds， Okay， so our world isn't very high here either。



![](img/e99df92d0b37c278cc0d49fba7c45e81_11.png)

And now this。You can see everything globally in the form of a database or even a specific collection。

And now we can also check our memory usage。Then we can see the memory metrics in our MongoDB。

So the DB here server status。The point here is not a problem； there we have it， so of these fields。

 the most important is this field here。Resistant which would be this one here。

 which would basically be what a value is。Approximately it is roughly equivalent to a value the amount of RA memory in megabytes。

That your database process USA。So it's basically 143 megabytes This is more or less a value here equivalent to we have our map here。

 which is the amount of。Memory that the database maps。This in megabytes。We don't have any。

 we can change that。And we can also check if it has exceeded our system capacity。

So we can compare the resistor value here with the memory quota of our system。

To see if you can increase or not。If this field here exceeds the system memory value and there is a large amount of data。

For example， not map to disk here we probably exceeded the capacity of our system and some changes must be made。

Let's get a more powerful server， better processor， more RA， use a cluster， etc。

So this is also something we have to take a look at。Now we are going to adjust our cache。

So another subject， right， which is our driver。Our engine。We did it here， so by default MongoDB。

 it will always reserve 50% of our RAM memory OK， available for wirereshark data caching。

So you have there， for example，8 gigabytes of RA， at least4 gigabytes it will be used by White tiger。

So one important thing is that this tag size serves to ensure that our system works。

In a very appropriate way， so it's worth taking a look to see if it's really worth changing or not。



![](img/e99df92d0b37c278cc0d49fba7c45e81_13.png)

So the command is this 1DB server status， we have a lot of information here， as you can see。



![](img/e99df92d0b37c278cc0d49fba7c45e81_15.png)

Among this huge list， we have some important things such as maximum bytes configuration。



![](img/e99df92d0b37c278cc0d49fba7c45e81_17.png)

![](img/e99df92d0b37c278cc0d49fba7c45e81_18.png)

I think it's down here， here's the maximum configured bys。You can see this in Bte。

This is the maximum size of our cache。This in bytes， OK。

 so you have to divide this value here into megabytes so you can see the value correctly。

To find out how many bites you have here， which is more or less half of your RAM。

So if your machine has8 gigabtes， for example， of RA，4 gigabytes will be reserved for your fee。

You can increase this okay， you can increase it to a value that is more or less， obviously。

 it cannot exceed 70% of your RAM。There we also have another one which is the current by in cash。

 which is up here， here。This value here， this is in bytes。



![](img/e99df92d0b37c278cc0d49fba7c45e81_20.png)

That's the value； basically it is the current size of the cached data。

This should obviously not be larger than the maximum bytes configuration， as you can see here。

So it must be much smaller if there can be no problems， but we have another field。

 which is the cached bys trick。It's down here， here。Here this little guy here。

 it is the size of the data， let's say dirty in the cache。And this value must be smaller。

 much smaller than the bytes in use。In cash， which are the tricks that must have given some kind of problem？

Anyway， the word dirty here。And by looking at these values。

 we can determine whether or not we need to increase our cash。Instance， additionally。

 we can see that the value of the bytes read into Ca field。You can see it here， let's go here again。

 here the bytes read cache。It serves to increase if， for example。

 your application uses a lot of reading， then you。You can come here and enlarge this little guy here。

 or even if there is a lot of writing。So you can come here and increase this fee here too。

If you have very high writing too。So that's pretty interesting too， we can change everything， okay。

 we'll change that in the next classes。

![](img/e99df92d0b37c278cc0d49fba7c45e81_22.png)

These things here there we have another field too， we can see that it is the monitoring of current connections。

So what do you mean， the model is basically it has no limits， which obviously limits the server。

 its HD， processor， RA memory， in short for the connections。From the start。

And then we have some kind of problem。Often， the large number of connections between the application and our database can overload。

Our database， this will limit， depending on yours， we may limit our capacity。

With the extra connections， because you're better off having 10 connections in yours。

An example 1010 connections in your MongoDB is working correctly than 120 connections。

And everything falls， so you can limit that until you finally decide to improve your infrastructure。

So how can we see let's find these metrics here， which is the connection status， for example。

There you see， here we have a slightly high value。Or there will be 51，000 connections。Almost 50。

 2000 connections， I have created a total of seven and only one is active。This is very important。

 so this is one of the very important fields。So check if your application has a lot of connections or how many there are。

If that's really what you need to use， and if you have a lot， if there are a lot of requests。

 then you really need to distribute the load。Distribute everything so that there are no problems。

Distribute the load with a cluster key， in short， all the schemes that we have already learned over the years。

Of our class。So this is it， It's a simple class for you to visualize and show the main metrics of your world and。

See if it is too high or not， your connections are the cache of your RAM memory on your time。

So all of this is a lesson here， more for you to be aware of how tuning works in。



![](img/e99df92d0b37c278cc0d49fba7c45e81_24.png)

Your' Mongo Db。