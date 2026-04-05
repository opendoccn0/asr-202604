# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p109 P109 使用aggregate group [BV1QMAgzBE2F_p109]

Hello students Well guys， in another lesson here I'm going to talk about another very important aggregation which is the group issue。

 so it's basically passing a field ID， the group that defines how you want ours to be grouped。

Results in our pipeline and several other fields that work on all documents generating。

Some kind of end result。So it has this kind of syntax here， so here we have our fields。

It will be ours， our fields that we want to be worked on。So， for example。

 let's work on output documents， which may contain computed fields。

Added that we' have the values of some expression so we can add something like some and some。



![](img/82ba527eb92ae30e4e9239e1eb9da8a0_1.png)

Average and quantity， for example， of our orders。So let's come here and run our DB again。

 let's go in our requests here。Agreggate function and lets separate by groups。

 so let's take the group here that is customer name， let's take it by name。

 by the name of our orders， we will add them all up。

Let's take an average quantity here and add up how many times he ordered。Here at our orders。

So let's see here so here we have our total admin user at an average amount here of 50 and there are six orders。

Here we also have other clients who have also requested。Here is their total and an average。

And how many orders did they make I or they did， so we have here all an average。

 so we have here a sum of the total value， and average of quantity。

Is the request that each of them asked， how many times did they ask？So here we have it。

 you can see here he gave the total of 95 more than 95 because he only asked once， so here it is。

 you can see it here。So here you can see how many people spend more per person based on their average ticket。

So you can see here the average and how the value of 49-4051。

And here we have some with much lower values。Like here 37， who asked for much less in terms of value。

 right， in monetary terms， but asked for it quite often。So you can see here。

 so here we can know an average of how many customers we have， what values they bring us。

What are the monetary values they bring to us and how many orders they make here， on average。

 in that？In that time interval？So guys， this is really interesting for you to see our consultation of R。

 our classification。So we can group together different types of documents several times and create a mix。

Then do a sum， an average of our average ticket。Add up how many times you asked。

 so this is quite interesting， let's look at a practical example here in our system。

Let's get out of here， let's reenter our key from our MongoDB。Let's create another database。

Let's use the example， the test database， for example。

 it doesn't exist but we're going to create it from scratch and we're going to insert some items。

 like for example， some。Sales items。Here。😡，Let's insert some sales items that are basically what random values are。

Here is the item， the price， the quantity。From each one， from each one of them。

 just so you can see our content， what does it look like， Let's create a collection calledSa。

So here we have our ID， The item is just so we can define its price。And the quantity of it， okay。

 okay， that sale is the date。The date and time of that respective sale。

Now we will use the group function so we can add up the number of documents that is this ID here。

How many orders did we have to give a value of number8？Just so we can see。

I left it on purpose for you to see， so ID is here， ID1，2345678， so it will be a number 8。

 so let's add up the number of documents we have here in our MongoDB。

DB Sal integration Group ID Shall we use the value equal to 1。

 we will not define our ID and gave here the value equal to 8。Let's add up。In fact。

 if it were in SQL， just so you can understand， it would be more or less or something equivalent。

To this type of function here， or this kind of command here， so select count Scout from sales。

 so it would be more or less this type of command。If you were working with SQL in your MongoDB。

 that would be fine。So this is our function that we are using in our configuration tests here。Okay。

 surge。Now， if we want， for example， to use a stage to see the different values of R。

Item in our collection， for example， how many distinct values do we have？

Then you can see the items here， sorry and different items that we have。

Then the aggregate group I command。We use ours， our item field and see how many different ones we have。

We have the death。X， Y， Z， J， KL， and ABC only， so you can even see if you really only have this。

 run the F command and see that we have some。That repeats itself， look here。Do you see here。

So there are some items that are repeated there， do you want to see how many different items there are in all of them。

 then you use the aggregate group function to group and see how many are different。So we have one。

 two， three， four different items here in our document。Here it is in our sales collection here。

And we can also， as we have already worked on， also work with item1。

We can work with item1 and can calculate， for example， the total value of our sales。For example。

 the average quantity and count of all documents in our collection。Let's put it all together here。

So let's look at DB sales here。So let's open it here for group ID1。

 It basically doesn't matter what the ID is。Let's create a total function here in total sales accounts that we had。

 which is basically the。That the sum of all our prices multiplied by the quantity of each order。

That's basically what we're going to do and we're going to get our average sales ticket by the order number。

So， whether you got more value with less ordering or more orders with less value， anyway。

So here we have our average ticket。And here is our beloved result， so the ID doesn't matter here。

 and any kind of item， basically， and the total sales are the total sales are 425。

 the average quantity was7 in the count。Of items was eight。Just so you know。

 here is some very interesting information if you are going to work in E-commerce。For example。

 then you can refine your search using aggregation with group， separating by groups。All right then。

 groups， and this here is a group， that would basically be it， here is another group。

 and at the end we count how many items there are。We've seen this before， which actually gave8。

 so between eight items， we have a total value of 425 with an average。

Basically here an average ticket of seven， that's fine。So guys that's it。

 just so you can better understand how the group function or group aggregation works here。



![](img/82ba527eb92ae30e4e9239e1eb9da8a0_3.png)

In Ar Mongo Db。