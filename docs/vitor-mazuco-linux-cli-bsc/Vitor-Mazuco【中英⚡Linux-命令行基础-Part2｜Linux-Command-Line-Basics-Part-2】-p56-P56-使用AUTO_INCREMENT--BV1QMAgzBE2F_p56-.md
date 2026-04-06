# Vitor-Mazuco【中英⚡Linux-命令行基础-Part2｜Linux-Command-Line-Basics-Part-2】-p56-P56-使用AUTO_INCREMENT--BV1QMAgzBE2F_p56-

Hello everybody。 How are you guys。 Well guys， our class today is an interesting class。

 but very basic， but very usual。So guys， let's work with auto increment or with sequences。

 which are frequently used。In our databases， this is why many applications and systems require that each row in a table contain a unique value。

A primary key is a unique value。So the ID is the easiest way for us to generate and use auto increment。

So we can create a table from this and then insert some rows where they are not needed。

And give the record ID because it is auto incremented by MySQL itself， OK。

 so it's a very simple and easy thing to do on the official website itself。If you enter here。

 the ID itself is already highly created than many people when they go to work with。

Tables already place the primary key in this type of column because it is automatically created。

You can create other types of columns like date， time， and all that。

But the ID can also be created easily。So let's go ahead and create a table in our database。



![](img/3133ede31f5ec23fdb5b47fba291fe4e_1.png)

So let's first create a table here is a simple table like insect， for example。

An example with ID columns contains auto increment。

The primary key will automatically be the ID name vcher， the date， the date it was created in the。

Origin of it Let's insert some values here。Okay， the it here will be null。

You don't need to put any kind of ID because it is auto incremented， that it is。

 someone generates the。ID and my SQL itself。If you give a select from。An In。

 the table you will see its ID here。Id123， then it is automatically created by my SQL itself。

So here we have the date it was generated in the origin as well。So guys。

 there may be a table with a few thousand or why not millions？

The IDs and you want to resequence all the records as you want and reset the records。

The IDs from scratch， so you have to do this。Be careful that this table has joins with another table。

So be careful with that， but you can， for example， if you want to reset the ID。

 you can come here and change that。So you can determine an action， let's say。

 for this type of column， the auto increment。So we need to first remove this type of column。

So it gives us an altar table so we can manipulate it， let's drop ID into the insect table。

Let's remove it， here you can see that there is no longer even the column。

 but the table still exists OK， so what are we going to do， let's do an altar table again。

 a type delete here。Let me give you an alar table alterar table In。Let's give。

 let's add a column atID with the same value type。The value is unsigned integers， right， N null。

 non null values and auto increment first。So you're going to reset， so to speak the table key。

Insect table you give a select again， it will be created there automatically， then all the all。

The other columns remain。It doesn't get lost， so it's very useful for you to do this kind of configuration。

For example， if you need to， for example， create a temporary password system， for example。

So it's interesting that you do this。So imagine that you don't have a type of parking system。

 for example， a self service system。A service system that needs a queue。

So you take this type of system， change it， delete the column and generate one again with the same idDS。

This type of case is very useful if you delete the ID here and generate another sequence。

So this is how it works in our MySQL。So guys， if you also want to start with another one。

 another type of number that is not necessarily。Number one， for example， you can do that too。

So you can， for example， do an alar table， an Altar table insert， for example。

So you change it to start at 1000， for example。You will insert more content， for example。

 then you insert more content。So you come here， select All done。So for all the inserts you generate。

 do one more insert here， do a select。You can see that it will reset to the number you wanted。

So look how cool here in our little table。So it was created successfully。

 so if you want to know about column changes， you can come here on the official website。



![](img/3133ede31f5ec23fdb5b47fba291fe4e_3.png)

There are some interesting tips here。How does it work， widely used。

 including in many types of databases and people？Guys， that's it， I hope you liked it。

 let's move on to the next lesson in our MySQL course。



![](img/3133ede31f5ec23fdb5b47fba291fe4e_5.png)