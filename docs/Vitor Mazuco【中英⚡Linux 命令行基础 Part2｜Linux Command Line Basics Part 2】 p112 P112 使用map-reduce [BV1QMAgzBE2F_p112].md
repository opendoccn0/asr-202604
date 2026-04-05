# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p112 P112 使用map-reduce [BV1QMAgzBE2F_p112]

Well， guys， it's a very interesting and important class。 Let's talk about Mareduce。😊，In our Mongo DB。

 All right， so basically what does it do， what is it for？It is a mechanism。

 a data processing function here。So that we can condense large volumes of information。

 large volumes of metadata into results。Aggregates that were useful to us。

What strength can be useful to us？So a baby uses the MaRduce command。

 which is a mapreduce command to map， let's say and。Reduce our operations。

So it is very used for large data sets and in simple terms， for you to understand。

This command here from MapRduceI basically it uses two main inputs the Maper function and the map function here map of the map。

Is the Edmisssary function？Do you see here so it basically uses these two functions， we have others。

 obviously， but the mandatory way is to use these two here， at least。

And besides providing these results very similar to aggregation， which is actually very similar。Okay。

 it won't change much regarding aggregation operations。

What's the difference we have here and perhaps where we can perform operations in stages that use functions purely in？

Javascript So here is the most interesting part for us to be able to produce our results。

And obviously， if it gives us all the power that JavaScript gives us。

Then it gets much more interesting， okay， so basically it operates in a form of aggregation structure and its performance as。

It operates outside， it does not operate inside。Performance may be a little worse。

 but if there is a very high degree of consultation in your。Research anyway。

 MongoDB might be worth it and it might be worth you using this type of resource too。Otherwise。

 if you don't use a very advanced search， then it's really good to use it as。

The way we search our aggregation itself。All right， this is it folks。Also。

 this command here is very good for you to run in background processes， for example。

A preparation of some reports。If you need to cache some data， it is also very interesting。

So we can see here let's take a look at this image here， this example， so how does it work here。

 basically， so here we have the MapRduce query output， so how does it work， the Maper。

 which is the map， will start reading all the data and build a map with the necessary fields。

Which we then need to process and group into a matrix。

In this key value pair here we have the value of keys。It is fed into our Redr。

 which is here at the bottom， which transforms it into values。Okay。

 so mapRuces a framework and one is an element， let's say that allows us。

Paraleze the processing of large， extensive data queries across many physical servers or。

Even virtual servers。Anyway， it's the typical MaRduce program， which is this one here。

 which is this map and Reduce， it consists of two phases First we have the map phase。

 which is what basically does filtering and filtering。Transform， convert the data。

 and we have the judge phase that will perform our aggregations of our data and then we'll release our。

Final result， which you choose the name， which here is the alt Do you see here。

 the query is optional， we have here the alt total bias state。This one doesn't exist。

 but we are creating this through mapping and its reduction。So let's look at some examples here。

In our MongoDB so we have this one here too， and basically that would be our syntax we can do it in our commands here and in our MongoDB。

 but let's see how we can do it。

![](img/963ccb60d68f9addde857405d1c718bc_1.png)

So let's do a test here， let's run our command here。We will use our DB command for Mareduce here。

We are going to use a function that will make us filter。Here I will show you。

Here we will also use a function that will collect all of our customers。

Herear are are customs of our client， who is solely and exclusively from the United States Count。

That's it， that's fine， so this will be our customer by province， so to speak。

And we're going to take all the values， all the sales。

 all the sales that he brought us throughout our collection。

And a brief result will be released here in October。

And so we can do our total sum by states and by total sales。Of states within that country。

He will add state by state and see which state had the most sales。

Which state had the most sales in R&R orders？See here。Here in the collection。

So we're going to separate and in requests through all the parents of all the states of our country here。

That's it and let's do the sum of the total by state or province then。

 and the total of purchases within the。United States separated by state， so we can see it here。

 then he did it here， he generated our result here。You can see here， look。

So here we have the delay time that took and did not generate here Rs as a function， let's say。

He created a new function here that we didn't have until then。But he created it for us。

 so this part here is quite interesting， and let's generate it here so we can see it。

So total by Bay West End and here it is， look。Are values that were generated。So look how cool。



![](img/963ccb60d68f9addde857405d1c718bc_3.png)

So we have all of them， state sales data by state here at our feet， in our country。



![](img/963ccb60d68f9addde857405d1c718bc_5.png)

If it's just for the United States， that's fine， but you can do this for any other country as well。

 in case you need to use it too。So that's the coolest thing。So we filter， we first collect data。

Firstly， like we have here。And then we create a function outside。So here is our result。

Then he will show you here the time it was done。This data， this collection of information。

Then we use Find so we can find a name here that was created here look。C。

 so let's use a find and we can view all the information we want to be filtered。

Let's use another more interesting example here， let's use the command。

 let's use the test database so we can see。And let's look for other types of。

Let's create another database， let's take a blogging dice， for example。

 so let's look here and let's create， for example， a collection。

Of blogs and blogs so we can create a database here with blog names。Yeah。

 let's create a database collection here in our database named blogs and Lets。

Insert here several pieces of information about our posts on that blog。For example， let's look here。

Just copying is our responsibility， and we're going to use the Find pre function so we can see Look how cool the command looks here。



![](img/963ccb60d68f9addde857405d1c718bc_7.png)

认。We have some information about the posts on that blog， for example， the title of that post。



![](img/963ccb60d68f9addde857405d1c718bc_9.png)

The date， the date of that post， the authors of that post。We don't have the date， the description。

It is not necessary here for us to be able to do a test。

And the categories of that post that was made。So here we have some interesting information。

 so what are we going to do here？What do we want to use the map function to do？

Let's consult our entire collection of logs。And then we will map all the result documents to issue new key pairs。

Key values that would be our authors。All right， so let's compare the author's name as the name of the East name。

 which would be the first name in our last name。And with that， what are we going to do。

 let's make it so we can see how many publications。It's one of our authors with first and last name。

It's in each one。So let's come here and do our map produce so we can see and consult。

So it's quite interesting， let me see here for you our command here so we can see。So here it is。

 look， our command here， then run command。Remembering that you can run this one in the background。

 this mapRduce thing is really interesting。Our logs collection。

 let's map out what the function of our authors is， which would be the name。You can see it here。

Here the author's name Tudo Bm， our author's name or first name。Adding to last name。

 and let's do our account here and see how many there are。

And you can see here our a result of all our publications。We have only two authors。

Would it be Chris Seville and now？Here， So we have one， we only have one from Chris and two from now。

 is that really it？You can use the Find command so we can see how it looks。Let's go here then。

We have a 111 at the end and now。And that's it， exactly。

 so we have two posts from Chris and two from now。You can see it here， All right， so here's the time。

From that process that took so long。The number of inputs， the number of MT。

 the amount that was reduced and the output that would be our result。How many were made？Okay。

 so that's pretty interesting， guys， this kind of setup， imagine yourself。

You have a collection of a lot of data and this can help a lot。

This really makes our processing much easier。Although this will be a bit slower。

 depending on the size of your blog and the size of the items you will have。Okay。

 so this is a little bit tricky with big， huge volumes， because it really requires。

More processing requires more CPU， more RA and you have to do all the calculations and take。

 be careful when you use this All right guys， so that's it I hope you enjoyed this practical class。

 so do other tests see here in REE。

![](img/963ccb60d68f9addde857405d1c718bc_11.png)

Our documentation， so you can see how it works， so guys， that's it， hugs to all。



![](img/963ccb60d68f9addde857405d1c718bc_13.png)