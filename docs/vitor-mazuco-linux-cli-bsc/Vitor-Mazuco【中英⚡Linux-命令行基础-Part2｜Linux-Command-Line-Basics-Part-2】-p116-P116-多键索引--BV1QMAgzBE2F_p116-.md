# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p116 P116 多键索引 [BV1QMAgzBE2F_p116]

Well guys， we're going to have another class here Now let's work on indexes with one or more keys。

Here they are only needed if you are dealing with documents that have a matrix within an item。

So it's just for Matri only。Okay， it's interesting that you work with an index。

Here in our documentation， it is not very well informed， but here you can understand more more。

Except here how a collection works。It's within the ADR item， which would be the address。

We have two other items here， which would be this in a matrix。You can see it here， this is a matrix。

 and when we want to work with indexes that have a matrix， then we need to work with indexex。

So that we can work on our MongoDB， which way you will obviously be able to have a。

Much more interesting type of performance Okay， but let's do our example here。



![](img/f7c3697fa957947acafd4c38684514eb_1.png)

Let's work with a new database。Let's watch the DBS show here。We have this database。

 here we will create another one， let's download another one from our GitHub。So here we go。

 let's take a clone， Have you ever cloned， give it again， a clone。

 no problem let's go here in MongoDB in the directory and let's run this key。

Herear the switch with two。Why a new database， because it will contain an item that we will have several collections of。

 several and several other items that will be。A Ma within this database。

 then give a bash command that is in shellll here。Complete SSH。Beauty， see if you went up here。813。

830 documents There is no type of index so we can be sure that no type of index has gone up。

To be able to create， let's go back to our little key and put on a show here。

Show DBS so we can see if the invitation was actually created here， too， do you see here。

 Let's use this database here。😡，It's okay for us to see， and to be able to see how it works。

 let's give a DB here。So we can see the difference。

If I followed our course there in the last session， you can see that it is the same here。



![](img/f7c3697fa957947acafd4c38684514eb_3.png)

Nothing has changed What changed was this year， which was basically each customer's purchase history。

 the date。Day， month and year of each purchase by each customer。



![](img/f7c3697fa957947acafd4c38684514eb_5.png)

And we added a new one。

![](img/f7c3697fa957947acafd4c38684514eb_7.png)

A new item。And you can see it here， we have a matrix Look here， see。

 so this here is an array that has several items。

![](img/f7c3697fa957947acafd4c38684514eb_9.png)

Multiple items within one item。So for you to be able to work with indexes in this case here。



![](img/f7c3697fa957947acafd4c38684514eb_11.png)

So here we need to work with our beloved multikey indexes。



![](img/f7c3697fa957947acafd4c38684514eb_13.png)

What about our MongoDB， so let's create these indexes here for this type of MongoDB。

Remembering that our query will always be of the element match type。So let's see here customers find。

Let's do a fine push push history here。And let's look for all the orders that were made。For example。

 in month6 of the year 2018， we're going to use a Regx here， which is a regular expression。

Let's do a count， let's count。We have 39 orders here， you can use them here in other months。

Even in other years。In 2019， for example， we had 26 here。But you can exchange a month here too。

For example， month7， for example， 27 orders， and so it goes， it's just so we can see how it works。

We have several dates and several years， and let's create an index here now so we can see。

So he's very simple， he's very calm。Customers create Inex。Do you see here。

 it's the name of that element。And that's it， it has been successfully created。

Just run it again and the values will be the same again。

But the consultation will also be much faster， here for you to see。Do you see here？

So this is our difference in our creation of indexes here in this part of history。



![](img/f7c3697fa957947acafd4c38684514eb_15.png)