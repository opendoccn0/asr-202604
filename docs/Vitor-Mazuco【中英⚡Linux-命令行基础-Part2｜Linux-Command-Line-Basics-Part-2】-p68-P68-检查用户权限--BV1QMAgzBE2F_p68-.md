# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p68-P68-检查用户权限--BV1QMAgzBE2F_p68-

Hello， everybody。Well， in our class today， we are going to talk about checking user permissions。

So one of the most basic things when we talk about database security， not just MySQL。

 but any type of database is to see the access permissions that each user has in their database。

So one of the good practices is to always keep a root user as the main user， the most inaccessible。

and unrestricted than other ordinary users， and each ordinary user has only access strictly to what is necessary。

It could be a table from some database， it can be access to the entire database。

So for all of this you need to create good access security policies for your users。

So first we have to do security from the inside out in our database。

So first let's list all the existing users。So for example。

 we have here we will use the select concrete command so we can do a concatenation。

User and host already with the assignedign。To make it more ready。

 all users are in the SQL user table。We have here some standard users likeRod user， My SQL session。

 Debian in this case for Uuntu。Here is the application that we worked on in the previous replication classes。

So we have some types of users here。In case you want to create a user，gu， very simple。

 we even did it in past classes。Create user Test at localhost。

So here we have another user that can only be accessed via local host。

If we want to give a type of access permission to a database， toa。Table anyway。

 some kind of specific setup。We always use the wordGant，Gant is to concession。

We give granting privileges to a type2 account。All right。

 so that's the word that we have here in our configuration。So for example， let's give， for example。

 show， grant， let's see all the permissions that are。Root user has the rootot user。

 he is a special user and a user with superpowers。He can do everything；

 He already has all the privileges。Imagine then we have several types of privileges， no more。



![](img/b2d72604dbb365f0fbcf9e17153b1788_1.png)

So if we go into the database， into the official MySQL website and look at the grant documentation。

 we have several。Types of privileges。We have database privileges。There are global privileges， tables。

 columns， proxies， users。So we have several types of access and privileges that we can give to a type of user。

Okay， so we actually have several and several types of access， such as Dele Drop， Even。File。

 index creation， user creation， View creation， Mo， Replication reload。

We also worked in the last class on replication in the cluster test。

Show database so you can even enable that as well， show views shut down super。

So it would be more or less a super user， an administrative user， let's say。Ultimately。

 we have several types of privileges that we can grant or revoke。We'll talk about this later too。

 when you can give Grant or you can give Hulk。All right。

 so this is the basics of the basics of user type security。



![](img/b2d72604dbb365f0fbcf9e17153b1788_3.png)

If you want to work， then， for example， let's create a common user。

Create user with a simple password test at Localhost help select there so we can see the。

User information test local hostst a regular user that we created， but it doesn't have any type。

Of Grant， if you are going to see the big ones here。

 just the grant of you to use the desire of you to log into it and nothing else。

So what are we going to do， let's give a file creation grant， for example， Grant file Create File。

Here we will read。Read or write files。For example， a very simple type of construction。

 the Grand finale。So he has a simple user who can view and write files。That's all， it's very simple。

 here we can also give other types of permissions to it or as many as you want。Okay。

 then you can give them all。Or privileges which is the rude one。

 it is not at all recommended that you do this obviously， as I said。

 security starts from the moment you create users with。Only what is necessary。

 only what is necessary for each user。Okay， so you come here and give a grant to create temporary tables lock tables。

 for example。So you can do it， also creating temporary tables is using the Lock Tables command。

 which is so you can lock the tables。Tables E create temporary tables。

Then you can give the permissions for that。Then you give the Gr， for example。

 here is Grant file create temporaryary tables lock tables。

 so we have here for all these types of permissions that this user， the test user has in R。Database。

So if you want to set an example， access permissions for any type of configuration to the bank。

Data test， for example， Grant or test。The test database。 All right， guys， we created the test user。

 okay？So you give all the privileges so he can do whatever he wants in the database。

Tests on all tables。Asster but you can specify whatever type of table you want， so there you can。

Then you specify after the period here。The name of the table that only the user can access。

So you can also give， for example， allow operations on the SQL user table as well。

So if you want to create an administrative user， you can also create other users as well。

Or something more specific。For example， select Use Update passwords。The SQL user table。

So you can also create these types of permissions here。



![](img/b2d72604dbb365f0fbcf9e17153b1788_5.png)

So we have a bunch of privileges here that you can give to a regular user， for example。



![](img/b2d72604dbb365f0fbcf9e17153b1788_7.png)

We know that the root user already has all the permissions， all of them。It's the same as Grant。

With Reoke you will revoke， you will revoke access to that user。So， for example。

So we have all this permissions given to the test user。If you want to remove the permissions。

 just use the word rock file from。User name here， okay？

Givesa file has already been removed from the user's permissions。Test speak is no longer allowed。

It looks like the same type of user you can do it with other types of permissions that it has。

 for example， create temporary tables gives a revoke。Revooke access to the grant。

 the table to the database， tests revealed that in the table。In the SQL user table。

 it gives the error in the test database table。You can do a select on the SQL table and see how it looks。

Give the show Grs。It went back to how it was before， we are back to square one for our user。

We have removed all the permissions we gave just now。



![](img/b2d72604dbb365f0fbcf9e17153b1788_9.png)

So just using the usage command， which is the most common is synonymous with privileges。

He can only log pretty much nothing anymore。In other words。

 it is the most common state that you have in your database。



![](img/b2d72604dbb365f0fbcf9e17153b1788_11.png)

If you want， for example， to rename an account。One type of command is also very common。

Test for test 2。Then you can rename it to test。Whatever name you want。Or even end this test account。

2 for example， it gives a drop user。Then the users are gone。

Then you can do a select there in the concatenation。

You can see that the user has been removed from your table All right guys that's it Very simple access the official website for you to see we have different types of permissions。

 different types of privileges。

![](img/b2d72604dbb365f0fbcf9e17153b1788_13.png)

![](img/b2d72604dbb365f0fbcf9e17153b1788_14.png)

You can read it here。So that's them， very simple， we have even worked with some of them in our course。

 but you need to read 1A1。So you can see the specific type of user you want to be created there for your database access。

So that's it， we have other classes to do， but I hope you enjoyed it。Doubts。

 questions only in the course forum， a hug to everyone。

