# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p144-P144-删除表空间--BV1bjAgzAEAg_p144-

Hello， everybody。

![](img/03ba0ad78b6ef4ec11736f8c35809e73_1.png)

Well， one more lesson where we will show you how we can use the Drop database command。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_3.png)

Table space here in our Oracle database。So now we're going to show you how its syntax works。

How does it work， so the first thing you have to do is use the D table Space command。

 its name as if it has some kind of content in it， some kind of object， you need to put this。

Option whether you want to keep it or not。Whether you want to delete it or not。

 and if it has any kind of constraint， for example， a foreign key。An FK that we also call。

  you need to put this option。Otherwise， it will give an error。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_5.png)

If you are setting up some kind of cis space times， you won't be able to do this。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_7.png)

Okay， you can't do elimination on tablespace if it is in the system right， only in the SYS table。

 but it's not very good to do that， it's not very good to keep messing with it。

But let's do our tests here at the CC itself。

![](img/03ba0ad78b6ef4ec11736f8c35809e73_9.png)

For now， so the first thing you have to do， let's do a test here。

 let's create a new table space and then remove it here。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_11.png)

Sometime later， empty with nothing。

![](img/03ba0ad78b6ef4ec11736f8c35809e73_13.png)

Create space underline 1 is our file size 10 megabyte。Something really simple。

 create our creation here， and then create the space。Then do ours， our removal。Okay， let's remove it。

 just give a drop space command。But it's obvious， right， you will never find an empty thing。

 so you need to know。Now， let's create another space number two。

Space underline2 and let's put some kind of object in it， for example， some table。

 you don't even need to insert it inside。Within this table you can just create just for the simple fact that you create a table。

 it will already count。As an object。So let's do the Create table here， let's call it table2。

Let's do it in space too。What we just created and then we're going to drop it。

Hoping to do our creation here。Table created， excellent， clean up here and drop。😡。

Let's see if it will give an error； obviously it will give an error。

 we have a table here and it is not empty。There is even a character error here。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_15.png)

It is not empty， so you need to set the Inlude Conts option。

 whether or not you want it to be deleted。

![](img/03ba0ad78b6ef4ec11736f8c35809e73_17.png)

So by default， it will be deleted。Then you give a drop space command and put the optional no in that syntax that we showed for。

You， including let's do elimination， including your objects， then it will eliminate successfully。

Exactly right。We also have our restrictions， we'll show you how it works with restrictions。

For example， a foreign key。So let's use the command createreate tableablespace， here Space 3。

Then we will create the fourspace4。

![](img/03ba0ad78b6ef4ec11736f8c35809e73_19.png)

Why， let's create a foreign key， which is a type of restriction that we use a lot。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_21.png)

So with that， what are we going to do， let's create a table， a new table。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_23.png)

Table 3， create table table 3。Next， we're going to create a new table in Space 4。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_25.png)

A table3 is only for easy questions， quoteT 3 and Space 3。Then we will create another table。

 number table name， table 4。

![](img/03ba0ad78b6ef4ec11736f8c35809e73_27.png)

Space4。

![](img/03ba0ad78b6ef4ec11736f8c35809e73_29.png)

But here will be the news。Let's put a restriction that is a formula。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_31.png)

It is not a foreign key that we must have already studied in other classes in other banks。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_33.png)

![](img/03ba0ad78b6ef4ec11736f8c35809e73_34.png)

Of nonorkle dice， it's the same thing， the concept of a foreign key is the same thing。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_36.png)

We will reference another column。In column 2， we will reference column1。In table 3。Do you see here？

So that's the logic。It's the same thing here Sure， we're going to take this column here。

One let's reference it as if it were column2 of table 4。So it's one。

 it's a type of restriction that we're going to configure。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_38.png)

And if we do or try to do the removal， it will give an error。

What do we need that cascade of constraints， so if you have any kind of restrictions， any？



![](img/03ba0ad78b6ef4ec11736f8c35809e73_40.png)

Not only for those who have any type of restrictions such as clearing the screen。

 it will give an error。

![](img/03ba0ad78b6ef4ec11736f8c35809e73_42.png)

So using the Inlude Contents command will give an error。Unique primary keys by other keys。

 that is our restriction。

![](img/03ba0ad78b6ef4ec11736f8c35809e73_44.png)

So what we're going to have to do is use the Cascade Constraints command。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_46.png)

Including include contents， obviously。

![](img/03ba0ad78b6ef4ec11736f8c35809e73_48.png)

We can't do that either。You can't forget， and that's it， it was then successfully eliminated。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_50.png)

So that's it。This is a simple way to use the D command， so be careful。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_52.png)

Do you have any kind of object， are there any restrictions。

 it is important to visualize before removing。So that's it， let's move on to our next class。



![](img/03ba0ad78b6ef4ec11736f8c35809e73_54.png)