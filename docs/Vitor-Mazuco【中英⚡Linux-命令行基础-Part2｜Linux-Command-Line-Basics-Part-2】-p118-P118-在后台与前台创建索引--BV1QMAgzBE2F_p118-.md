# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p118 P118 在后台与前台创建索引 [BV1QMAgzBE2F_p118]

Hello students In our class today， we will understand a little about the differences between indexes background would be background。

Is it foreground indexex Need foreground， so we have these two types of ways we can create the index in our MongoDB。



![](img/797eb83b069976b460d05a373e5c6eef_1.png)

All right， guys， they all obviously run with the Create indexex command and if you don't specify the。



![](img/797eb83b069976b460d05a373e5c6eef_3.png)

Type of index you create， it always creates in foreground mode。

 which is in the foreground and never Back unless you clearly specify this in your index。



![](img/797eb83b069976b460d05a373e5c6eef_5.png)

![](img/797eb83b069976b460d05a373e5c6eef_6.png)

When you are going to create some kind of collection in your Mongo DB。

 but for us to really understand the difference between one and the other。

 let's run a command for ourselves。

![](img/797eb83b069976b460d05a373e5c6eef_8.png)

![](img/797eb83b069976b460d05a373e5c6eef_9.png)

Be able to create more than 5 million documents in our MongoDB in other words。

 it's a lot of documents， so if you create the function call here so we can create 5 million documents here。

We can get a more realistic idea。In production， how does the creation of these indexes work Okay。

 I'm not going to press enter here Okay I had already created this before。

 because it takes a long time for you to create it on your machine。

 this obviously depends on your performance， your processor， memory， RA。

 all of these things make a difference from machine to machine， but here guys。

 run this command here it will run the commands with this text here and the value of that document will then go from 0 to 4999000。



![](img/797eb83b069976b460d05a373e5c6eef_11.png)

So it's almost the5 million documents that we're going to create in our MongoDB。

 and then we're going to work on。Here with the index， foreground and background。

Understand the difference between one and the other after you have created your 5 million documents in your MongoDB here。

 you can use the command。

![](img/797eb83b069976b460d05a373e5c6eef_13.png)

![](img/797eb83b069976b460d05a373e5c6eef_14.png)

Index finds so you can see if it was actually created。

So you can see here the text value and it shows you that the value of that document would be the ID value。

ID1 ID2 We don't use the object ID， that's fine， we use an ID that we created ourselves。Okay。

 so you might want to， you can always create your ID。

 so we have here 5 million documents with the same type of value， just so we can understand。

It seems to work， so when are you going to create your index here？

So when are you going to create when you don't specify what type， so what it is？



![](img/797eb83b069976b460d05a373e5c6eef_16.png)

For example， here the DB indexdex textt createreate indexdex， then you unify its value。

So you create only in foreground mode。Which is actually a type of standard index？

It is already standardized， so there is no difference whatsoever。But if you use the Find One command。

 then it will show you the first index here。If you change it to some kind of index of another value。

So if you look here for another type of document of another value， and then when you create it。

Let's even delete this index here。Here we will delete it and create it in background mode。

You can see that it takes longer， did you see the difference between one and the other here。

 so when you create an foreground mode， it was instants quick， we deleted it and created it。

Here in background mode， when you talk， when you make this very clear。

 hear the background two points。So let's see how it takes much longer for you to create。

Here is the index。In the background， it's our MongoDB2 folks， but therein lies the big difference。

 for you to see this， that when you create an index and background。

 it is when you create it in such a way。Background， it will be a little slower than foreground。

So this is the difference you have to be careful about when you are creating indexes with first or in the background in your MongoDB or in foreground mode。

 it will always be faster， but the background it's always slower。

 it's always slower and this can further hinder the development of your processor。From your MongoDb。

 so I imagined millions and millions of documents。We tested only 5 million。

 but imagine a collection with 20 million， 30 million，40。Millions of documents there。

So this will make a lot of difference in your Mongo DB。

So this is more for you to get an idea out of curiosity。

In the difference between one index and another。So there you can choose there。But like this。

 when you use another background。In relation to the first ground that the baby in the second plane that would be in the background。

 it is much more。Wide， so it takes up more memory， it takes up more space。It's the foreground one。

 what would become of the foreground， it is much more compact than the background。

 so this is the big difference in its processor。For the end user there is no difference whatsoever。

 this is more or less a processing performance。Database。

 so there is no difference in your day to day life， just for the performance of the。Your server。

 but for the end user， nothing changes you understand。

 so this is just another tip on administrative tips for databases。

We are going to have a session with all these tips or with the main tips for better performance。

From your database into your MongoDB， so this is a tip that we always give to our students in our courses。

So that's it， let's move on to the next class that you liked。Doubts。

 ask questions only on the course forum， hugs tall。

