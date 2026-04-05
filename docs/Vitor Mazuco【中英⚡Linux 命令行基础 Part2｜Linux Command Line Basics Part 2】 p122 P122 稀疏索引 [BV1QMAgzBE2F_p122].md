# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p122 P122 稀疏索引 [BV1QMAgzBE2F_p122]

Hello everyone， we will still work with indexes， but we will work with partial indexes in our MongoDB。

So what would be our advantage or what is the purpose of a partial index？He is very。

 is slightly similar， a little similar to the sparse index that we saw in the last class， but。

It has an additional advantage， it was introduced in MongoDB in version 3。

2 and it can use the dollar sign EQ in equivalent expressions。The GT。

 which are expressions that we have already used， and some operators like and or exist， among others。

And basically， that's the big difference。You may ask what would be the biggest benefit of this？

Say for example， if you have a large data set and you want to have an index on a field。For example。

 however scarce it may be， however scattered throughout these documents。

So if you're going to use the normal indexes and traditional indexes do with your entire collection。

Is indexed and may not be ideal。If we are to work， for example， on a subset of these documents。

This here is an example of that。So let's use a mock Data database and we can do a test like this one。

We worked on it last class， so what are we going to do？

Let's check basically Let's look again at the total number of documents in our collection。

And the total number of documents without the predefined language field。

We already did this in the last class， but we're going to do it again， so we can see， so we have 100。

000 here， documents and without any kind of language。We have approximately 12，700。

And let's create a partial index in the document， so remember to remove what already exists。

What we already created in the last class is this one，Look， shall we remove it。

 you just need to copy the same name。Copy the same name。

 put it here in the drop indexex with the same name。

It remains to be seen whether your index was actually successfully removed here。



![](img/0197ecb13bc8042a57746a017c30e960_1.png)

We only have one and let's go to the comparisons so we can see the performance。



![](img/0197ecb13bc8042a57746a017c30e960_3.png)

So， for example， let's run a fine command here。

![](img/0197ecb13bc8042a57746a017c30e960_5.png)

Let's look for all names that contain the word saw。The name。A Sarah's name， for example。

 as all of these here。You see all the names here， the first name。So the first name。

 so let's look for everyone who has the word Sarah here in our first name。

Then he will see line by line。No， no， no， we don't have any kind of index。

 so it's here and not the value of number equal to 7。What about the execution time， 57 milliseconds？

Let's create an index with our Create Inex， with our partial filter， which is the name。

And with the language line。So if language exists， then exists equals true。

So let's create an index with the word exists。

![](img/0197ecb13bc8042a57746a017c30e960_7.png)

And let's run the same command again so we can see。Look here。

So it gave the value equal to7 and our execution time was also more interesting， which fell to 29。So。

 compared to what it gave before， it gave a much higher value。

So you can see that actually the time itself， it is optimized in these cases here。So guys， that's it。

So this is a command for us to be able to find and use， so it's basically the same as Sparks indexex。

 but you can use the command， there is the end command。The end operators， the Ex operators。

So you can basically use this kind of advantage。These kind of expressions you can work with in your Mongo DB。

That's basically it， OK， there's not much more secret than not working with sparse indexes and partial indexes。



![](img/0197ecb13bc8042a57746a017c30e960_9.png)

Well， folks， that's it， hugs tall all。

![](img/0197ecb13bc8042a57746a017c30e960_11.png)

![](img/0197ecb13bc8042a57746a017c30e960_12.png)

![](img/0197ecb13bc8042a57746a017c30e960_13.png)

![](img/0197ecb13bc8042a57746a017c30e960_14.png)

![](img/0197ecb13bc8042a57746a017c30e960_15.png)

![](img/0197ecb13bc8042a57746a017c30e960_16.png)

![](img/0197ecb13bc8042a57746a017c30e960_17.png)

![](img/0197ecb13bc8042a57746a017c30e960_18.png)

![](img/0197ecb13bc8042a57746a017c30e960_19.png)

![](img/0197ecb13bc8042a57746a017c30e960_20.png)