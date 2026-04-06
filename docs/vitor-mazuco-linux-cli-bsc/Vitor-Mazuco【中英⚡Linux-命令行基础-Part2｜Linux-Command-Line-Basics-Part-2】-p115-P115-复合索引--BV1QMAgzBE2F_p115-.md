# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p115 P115 复合索引 [BV1QMAgzBE2F_p115]

Hello to all students。

![](img/ded657e481bc9c3984a422cb22ccd96d_1.png)

Okay， here we're going to create compound items in our database。In our MongoDB。

 and remember that for you to be able to create these compound indexes。

 they are very useful when you want to create an index with more than one field。

 how will you work on more than one field in your collection。

 so in order for us to be able to show you this type of index， let's pay attention here。

In our database， there at Suites complete our sheets collection。So in case you haven't created it。

 let's see the DBS show here。Let's use this database here that we worked on in previous sessions。

Okay， let's put it to use。Fill in the name of our database here。

And let's do a query here so we can see。So let's do it， okay。

 we will consult with all of our non US customers。So let's do a fine customer's country not。That is。

 let's look for all of our customers who are not from the United States， and let's see here the。



![](img/ded657e481bc9c3984a422cb22ccd96d_3.png)

Our result。

![](img/ded657e481bc9c3984a422cb22ccd96d_5.png)

Let me see here。So we came back here， 611，611 and our accountant here， all right。



![](img/ded657e481bc9c3984a422cb22ccd96d_7.png)

![](img/ded657e481bc9c3984a422cb22ccd96d_8.png)

And we saw that it took approximately5 seconds。

![](img/ded657e481bc9c3984a422cb22ccd96d_10.png)

Or five teams here in time。So when we So let's create a composite index and you'll see how it will greatly reduce this search time。

Andtel 0100 as our database is not very large。But imagine a database of millions and millions of item contents。

Here is our collection， so let's create a composite form index。

So we can create an index and our customers in the country items section。



![](img/ded657e481bc9c3984a422cb22ccd96d_12.png)

State province and by name。So you can actually see the time difference when we create a search。



![](img/ded657e481bc9c3984a422cb22ccd96d_14.png)

So let's give DB createate Create Index here。It's here， you open the keys here。

And put yours in the indexes you want here。There is not much difference in creating a unique index from just one。

So what are you going to do are you going to put the name of the fields and items you want here？

Do you see here the value equal to1？So let's create three types of indexes here in our database for you to see。

So here we go， we create the index number before and after2 here and click OK here。

So let's run the same content again， the same bank， the same fine search。

Remember to use Explain so we can see our results， our statistics。

Execution Let's press Enter to get the same result。



![](img/ded657e481bc9c3984a422cb22ccd96d_16.png)

Okay， so the output will be the same， but here's how to reduce our time。



![](img/ded657e481bc9c3984a422cb22ccd96d_18.png)

![](img/ded657e481bc9c3984a422cb22ccd96d_19.png)

Look here。So the team gave me three hours of three and again of the value of five。So what do we do。

 we reduced it by two。The number here， then this is very interesting。

 you can see that the reduction was quite a lot for a very small database。So imagine a huge database。

So this really saves time and greatly improves our search speed。

So it's always a good idea to use indexes， so you use index not only on one item。



![](img/ded657e481bc9c3984a422cb22ccd96d_21.png)

But you have to use indexes on all fields that will be searched。



![](img/ded657e481bc9c3984a422cb22ccd96d_23.png)

So this is very important for you to have a very interesting performance increase in your MongoDB。

So this is our class for today。I hope you enjoyed it， and so that you can see the results。

 do the tests。

![](img/ded657e481bc9c3984a422cb22ccd96d_25.png)

So that's it， Hus tall。