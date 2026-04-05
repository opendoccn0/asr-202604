# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p107 P107 理解聚合框架 [BV1QMAgzBE2F_p107]

Hello， everybody。Well， today we're going to talk about aggregations in our MongoDB。

 which is basically us。And it allows us to perform a much more complex query in our MongoDB system。

So this type of resource allows us database developers to return subsets。

Of data grouped and sorted or filtered or infiltrated into our database in our query。Basically。

 our objective in our operations is also to refine our results。Are queries。

 grouping values from various other document types and then executing。One or more changes in them。

So the use of our aggregation itself is very simple。

It is very simple because it makes a type of query of one or more fields and of several levels。

 dividing。The output in various types of budgets and performs operations on each of them。

 such as sum and average。Anyway， it's very similar。This type of operation can be compared with SQL。

 with clauses with limit group by order by n functions。Like AVG， which is the average。

 the sum that adds count wants you to count and John and so on。So it's basically a consultation。

 so we have here， for example， an example of aggregation here itself。

In the official MongoDB documentation， we have here a type of collection and it queries others。

Types of documents， so take one from here， take another from here， another from here。

 another from here and join them with these two here。

 so you can see that it does a little bit more different type of query。

Then he consults one or two collections， makes a grouping。Today。

 another type of consultation comes out。Okay， so that's really cool。

 you do this as one of the most complex forms of aggregation。

 but you can use it to manipulate documents。That includes embedded shape objects or arrays and optimize our results。

In this case， we are operating on a shared cluster， this is also very important too。

 so let's see how this works。

![](img/b81ee06c7ca579620f9899a9e83a96e1_1.png)

What are we going to do， Let's first download a database here。And our Mongo DB is amazing here DBS。

 we don't have it here， let's create a database here from scratch。

 let's import a database here so we can work with it。

So let's download it here and clone ourweed into our GitHub。Then give a clone in our Mongo Db。

Here is the MongoDB section。It's a double， let's do a double， let's restore our database here。

 so let's restore。I'm going to wear a Mongo top anyway， no type of any type of username and password。

We found this here in our database。And we have three types of documents， customers。

 fish and products。Okay， so that's basically what our customers， our products and our requests are。

Products and customers。So let's see here， let's enter our key and our Mongo here again。Put on a show。

 DBS here。Show DBS。Here our database is this one。Let's create others。

As examples here in this section， come on， use it， let's give it a compliant switch and let's see how we do it。

So let's， for example， find some kind of interesting information here。Let's take a DB customers。

Just so we can see what feedback is like。Just so we can see how it will work。Let me close here。

So here it is。So here we have some interesting information that we will see here。

This here is our information from RE。From our customers， so customers。

 we have all the information like password， email or phone， country， post box。Finally。

 various information about the ID itself。And we have other， other collections that are also here。

 like our requests。So here we have products that were ordered by the customer。And the date。

 the quantity， the monetary value of it， so we have three types of columns here and we also have our products here。

Let me see here， here are our products， which is what our HDI R SU。Title。

A brief description and the price then So they are。

 there are three collections here that we want to bring together and refine the search for。

Each one of them， so， for example， let's find， for example。

 all of our customers from a certain country。So here we go，Custom。Find and let's find here， find。

Let's close here。Country。Two dots and let's filter here， OK， it's all countries。

Close here and let's close here。Let's count。Semico I'm 22， so we're going。

 let's count how many customers from a country we have， which is 22 and we will have， for example。

 a list of different countries that we have in our collection， so that's the point of customers。

Ticket point， then we'll get into one。Let's count how many different countries we have。Country。

Close double quotesCl here。So here we have the rights of Canada， the United States， Australia。

 and the United Kingdom。So how many clients from different countries do we have？

And we also have email。Is it a costume， ticket email too？

Then we have to extract a list of all our customers' emails。



![](img/b81ee06c7ca579620f9899a9e83a96e1_3.png)

Look at them all here， so it's a kind of filtering something like this we're going to work on this one。

 it's a very simple way just to give a brief introduction here。



![](img/b81ee06c7ca579620f9899a9e83a96e1_5.png)

What we want to do and change in our collections here in our database。

So this is a simple way for us to find out。Let's extract them and join them together。

Let's also do the operations of sum， average， count， well， limit as well。

Let's also work on our more advanced searches here。



![](img/b81ee06c7ca579620f9899a9e83a96e1_7.png)

In our Mongo Db。