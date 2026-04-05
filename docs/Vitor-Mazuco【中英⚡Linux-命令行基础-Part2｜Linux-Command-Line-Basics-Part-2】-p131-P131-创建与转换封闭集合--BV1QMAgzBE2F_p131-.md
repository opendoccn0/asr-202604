# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p131-P131-创建与转换封闭集合--BV1QMAgzBE2F_p131-

Hello， how are you guys Well， in our class today we are going to work with the concept。

 Let's first understand what a closed collections concept is in our MongoDB and how it serves。



![](img/9c3638cf1c9311a737e1f335567cbfa5_1.png)

![](img/9c3638cf1c9311a737e1f335567cbfa5_2.png)

So guys， let's work with closed collections。This means that when we insert documents into a MongoDB collection that does not have a size。

 fixed， so guysise， over time， this can cause performance issues on your server。During creation。

 reading or even deletion operations due to lack of space in MongoDB。All right guys。

 so this is very useful when you set up a Mongo DB with closed collections。Let's say。

 which are circular collections of fixed size that can follow insertion orders that？

Help support very high performance for C， read， and delete operations。In your Mongo Db， why。

 because when it's full， when the？When you reach the fixed and circular size of your MongoDB。

The database itself， it will start deleting the oldest document in the collection。

From the closed collection， we created the carpet collection。In English。

 when the collection size is at its limit。

![](img/9c3638cf1c9311a737e1f335567cbfa5_4.png)

So， folks， none of the delete commands need to be used explicitly in your Mongo DB。So for example。

 let's use the TestBa and database here。Let's create a closed collection here then。

So how do you flag this type of closed collection， suppose the Cate Collects function names your collection and flags it is closed as true。



![](img/9c3638cf1c9311a737e1f335567cbfa5_6.png)

And her size， size， 20。000 bys， well guys， so he always works and bytes。

 then you will limit your collection。Then you come in here and create。

 or if you want to create a collection here with a closed size of documents， up to a maximum of 3。

000。There won't be， it's not going to be like creating here， or creating a name here closed 10 or0。

So when you create the collection with the document limit here， the maximum 3000。

So you will be limiting your collection to the sky， which has a maximum of 3，000 documents。

Older documents will be removed automatically。So this is a really interesting way for you to create a collection。

And you can even check whether or not it is a closed collection。This document here， the DB。

 the name of your collection that you want to query， whether or not it is closed。

And the script command will give the value equal to true。Then you give the value equal to true；

 Does this mean that the function here is true？But we can also convert a closed collection to closed if you want。



![](img/9c3638cf1c9311a737e1f335567cbfa5_8.png)

But it's also a very interesting part too， so let's create a collection here with some documents。



![](img/9c3638cf1c9311a737e1f335567cbfa5_10.png)

Let's call it here， Farria here， let's create a normal collection here。Press enter。

 let's insert without documents， simpleimple thing really， we could do a test here。Run find。

 use the Skype command to see if it really is fake or not。



![](img/9c3638cf1c9311a737e1f335567cbfa5_12.png)

![](img/9c3638cf1c9311a737e1f335567cbfa5_13.png)

So normal collection script value equal to false。Now we can do what we're going to test is let's convert this type of collection now。

Here we will give a debug command convert to， that is， we will convert an unclosed collection to。

Enclose the name of your collection in single quotes and the size you want。

The document you want doesn't give an OK either。Check if it is and before it was false。

 now it is equal to true。All right guys， so this is really interesting here。

 if you want to convert a normal collection to a closed collection and enjoy the benefits of deletion。

Automatically remove the oldest documents in your MongoDB。Hugs tall。

 questions questions only on the course forum， Hu。