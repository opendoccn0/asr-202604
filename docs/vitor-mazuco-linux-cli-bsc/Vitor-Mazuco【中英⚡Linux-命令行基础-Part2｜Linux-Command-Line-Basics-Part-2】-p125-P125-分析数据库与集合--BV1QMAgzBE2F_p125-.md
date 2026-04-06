# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p125 P125 分析数据库与集合 [BV1QMAgzBE2F_p125]

Hello， everybody。Well， today's top lesson is a very interesting one。

Does every database administrator have to predict people？How much space that type of database has。

 how much it will need in the future。Space and also guys， we need to calculate the memory metric too。

 so we need to know how much。Of memory needed on our server for our database。

 even more if we are working。With cloud database data。So with cloud systems。

 it is even more important to know the size limit of each database。So guys。

 let's do a database analysis here and in our MongoDB in our collections。

So let's do this kind of analysis。So guys， the first thing we're going to work on here is importing spreadsheets。

Of Excel of the CSV type， which basically has zip codes of a country and we will format it in our database。

In our MongoDB， so let's first download this file。So let's the W get here。

Let's download our file here。Remembering that these commands are all there in our complimentary file。

 run LS and see if this file。Here is the CSV， which is an Excel spreadsheet file。

And now what are we going to have to do We're going to have to import this spreadsheet。

 We're going to have to import it， we're going to have to format it for us。

 be able to insert into our database， so in our goodDB so we're going to basically use this command here。

 the Mongo import Okay guys， it's a very interesting type of MongoDB command for you to import data and for your。

MonggoDB databasease remembering that if you have authentication。

 you need to use the username and password here， including the authentication method from the database。

It goes to the file type you want to be inserted。😡，The original file is a CSV minus D。

The database you will want to insert into it is the name of the collection that will be inserted。

And here is our CSV pincodes file。So let's actually turn all of this content into P codes。

They must be separated by a comma， which is what you'll see。

 will Mongo DB itself separate by key value， OK， so here it is。It makes the connection here。

 it drops the test if it already has one， so if it already has a file it。

Drop it and it will automatically import the documents here。So we have here basically 3，939，000。

Documents here will be imported， that is， it is a very relevant type of document here。Let's insert。

 let's go into our MongoDB， let's use the Test candidate。You can even give a DB to C。

 you can give me a chocolate here so you can see if it was really imported or not。You're here。

 it's important。It can even be a count for you to see or even a find。

And for you to see how it is here， there are the contents。We use the object ID for objects。

By default， the name of the code is here， which would actually be the zip code of each place。

Here we insert。Let's create an index so that we can make it more practical for you to use the PIN code。

 which is a code。Unique， so you can't have two zip codes in the same place in a country and a unique zip code。

 so here it is， the location is ready。So here it is at our index。Now we can see people our stats。

So the secret to seeing the statistics for this type of collection is to use the stats command。Okay。

 guys， it's a very interesting command for you to view the most varied statistics possible。

Statistics in your collection It's used to see collection。

 it's also used to see database as the name here， guys。

The nomenclature 1024 is used so that you can divide bytes into kbys。

So when you don't define the size， there is the size of greatness。

So it passes here by default through 1024， which in fact it will pass from byte to by。

So here we have the size of your collection。How many objects have the average size of each object the size of the storage？

What and how many kbys of storage are being used？We have several other types of statistics for us to see here。

So we have several types of very interesting information。Here we have the total number of indexes。

 the total maximum size of the indexes here。We also have here what are the index？We have then。

 we have the ID。And we have the pin code。So we actually have two indexes， right， in fact。

 there will always be an index， which is the index ID， which is by default。

 it must always exist We created another type of highlight is the pin code。

So we have some interesting information here。We may have some kind of conflict。

We can also see if there is any kind of data understanding as well。

 Cursor also has it too here also some types of information about the cache。His size， too。

Remembering that you can use it on a hangar。When you use the temperature 1024 or as a megabyte to use as a megabyte。

 you just multiply。By 1024 again， so you come here， multiply it by 1024。

 which is all your results are going to be in the order of megabytes guys。

 you can see that it has decreased， including here from 55，500 to 5200。

Let's see the other one here for just five。So it would actually only be5 megabytes in size that this collection has here。

So to give you an idea， you can divide it more times to gigabyte。If you want。

So this is a different kind of statistic。It's very interesting to see here。

And we can also see the database statistics as well。Then you use DB stats。

 it will show you the current database。So if you are using DB databasease， here we are using Test。

 so DB stats will show。The statistics of this test database only。

So you can see here the test database。The number of collections， how many views does it have。

 how many objects it has， the average size of each object， the total size of this database。

 the storage。That it has the number of extensions， the number of index 19， the size of these index。

So we have here some basic kind of information now about your MongoDB database。Okay。

 test database is the name here you can multiply by 1024 by 1024 to give you the。Values in megabytes。

 right， which I find more interesting。Because seeing everything in Bte would be very large values。

 so you can see here the size in bytes。So you can see it's decreased quite a bit here。

Here is the size， but it gives more or less an idea in megabytes that would be more interesting here。

The order of magnitude， All right guys， so you can see here。The numbers are different。

 but they are the same thing。These are ways for you to show the different order of magnitude。

But they are the same thing， so you decide how you want to see and visualize your statistics。

 both from the bank。Of data and collections， which I find very interesting。

 we also have another type of more general statistics for your MongoDB。

 which we will see next time class， which is MongoDB Top Okay so that's another very interesting type of statistic for you to see it's even more complex so that's it our tip class for today I hope you enjoyed it questions and doubts only on the course forum Hus to all。



![](img/09e56b43a21225f075f3949707e6d864_1.png)

![](img/09e56b43a21225f075f3949707e6d864_2.png)