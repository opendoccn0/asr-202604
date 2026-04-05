# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p114 P114 唯一索引 [BV1QMAgzBE2F_p114]

Hello to all students。Well， in our class today we are going to work with unique indexes or exclusive indexes anyway。

 in our Mongo DB， and let's see that we have some kind of difference to work with indexes。



![](img/67a2317a1c51a4ee631fad612905614d_1.png)

And let's start with the most basic of all， which is the unique index。

 which ensures that each value will appear。

![](img/67a2317a1c51a4ee631fad612905614d_3.png)

![](img/67a2317a1c51a4ee631fad612905614d_4.png)

At most once in your Mongo Db。

![](img/67a2317a1c51a4ee631fad612905614d_6.png)

Well guys， this guarantees a lot and will help a lot when searching for content in your MongoDB。



![](img/67a2317a1c51a4ee631fad612905614d_8.png)

Because you will be able to certify that type of field， No， we are not talking about object ID。

 All right guys， we're talking about key value fields。



![](img/67a2317a1c51a4ee631fad612905614d_10.png)

![](img/67a2317a1c51a4ee631fad612905614d_11.png)

So your key is your value。They have to be exactly unique in that collection in your entire database。

Well guys， then this will guarantee a lot that MongoDb can locate。



![](img/67a2317a1c51a4ee631fad612905614d_13.png)

This type of content is much faster。So if you want to make sure that no two documents can have the same type of value in the。



![](img/67a2317a1c51a4ee631fad612905614d_15.png)

Your key such as username， for example， can be email， CPF， etc。



![](img/67a2317a1c51a4ee631fad612905614d_17.png)

![](img/67a2317a1c51a4ee631fad612905614d_18.png)

So we created what are also users， let's create another type of collection here。

 create indexdex name must be a unique name。Increasing value here E true then you will be able to create an index that the name field cannot be equal。



![](img/67a2317a1c51a4ee631fad612905614d_20.png)

There can be no duplication okay， so here we create an index and if we do a test here。

 you can see that。There will be an error here， so let's do an insert， insertt， name Bob。

And then it will create normally， but if you call it again， it will give a duplicate error。

Because we created a type of index that we don't want names to be repeated。

This is very useful for you if you are developing a system。CF email。

 these things cannot be duplicated。There can be only one value type for this key。So there it is。

 how can you create some indexes？And what about our MongoDB now， guys。

 if we want to make a unique composite index type， for example， create two types of indexes？

So let's see here， let's remove our collection here。Let's see how to do the removal here。

So now what are we going to do？Shall we do an insert if we want to insert the name Bob here？



![](img/67a2317a1c51a4ee631fad612905614d_22.png)

We created Bob and 23 will give an error because the name cannot be。Equal， but here he is different。

So if we want to do it here， for example， if we are going to insert another type of code。

Name Freddie age 23， you can see the age was the same。Look here， age was the same， it was accepted。

 but the same names cannot be used， so if we want to create a type of index with the same age。

 then you come here。Age equal to1， and then you can create your type of index here with the same and unique age and name。

And people only in rare cases in case you just want to delete some type of document with duplicate values。

 and if you have already created your collection before。

 so in case you want to remove duplicate values， then you can use droprop dumpumps command for you use。

 but it is not very recommended that you use this for example。

 you come here and use the command drop dumps equal to true on a collection type。



![](img/67a2317a1c51a4ee631fad612905614d_24.png)

The People collection already created previously is dangerous because you don't know what it is and what types of documents that MongoDB will be。

They will remove it。So it doesn't hit， he will not give you any kind of recommendation。

 which documents were discarded， which documents were removed by your MongoDB。

 if you wanted or want to create an index before the collections。

 then this is why it is important that you always create an index always before you create a collection。



![](img/67a2317a1c51a4ee631fad612905614d_26.png)

So if you need to create it later， just run the Drops Dump command and you'll be able to do it。



![](img/67a2317a1c51a4ee631fad612905614d_28.png)

If there is any type of duplication， it will calmly clean up all the documents that。

Are there in duplicate？For example， here the name equals a then name an increasing value。

There can be no duplication of any kind， and if there is， right。

 then there can't be any kind of duplication。And if it does， it will remove it， so it will drop it。

 it will remove it from your database。Document that has the same names in your people collection。

All right guys， so this is our tip for today This is something you will rarely use， it's not very。

 let's say， recommended that you use this， but if you need to， there's a type of command here。

Which you need to use using the Drop Dumps command in our UniX indexex？



![](img/67a2317a1c51a4ee631fad612905614d_30.png)

Well guys， that's it， Hus to all。