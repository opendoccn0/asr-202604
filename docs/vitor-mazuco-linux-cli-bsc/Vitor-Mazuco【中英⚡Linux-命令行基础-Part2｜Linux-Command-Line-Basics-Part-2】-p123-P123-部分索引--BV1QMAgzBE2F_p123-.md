# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p123 P123 部分索引 [BV1QMAgzBE2F_p123]

Hello everyone， we will still work with indexes， but we will work with partial indexes in our MongoDB。



![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_1.png)

So what would be our advantage or what is the purpose of a partial index？He is very。

 is slightly similar， a little similar to the sparse index that we saw in the last class， but。

It has an additional advantage， it was introduced in MongoDB in version 3。

2 and it can use the dollar sign EQ in equivalent expressions。The GT。

 which are expressions that we have already used， and some operators like and or exist， among others。

And basically， that's the big difference。You may ask what would be the biggest benefit of this。

 say for example， if you have a large data set and you want to have an index on a field。For example。

 however scarce it may be， however scattered throughout these documents。

So if you're going to use the normal indexes and traditional indexes do with your entire collection。

Is indexed and may not be ideal。If we are to work， for example， on a subset of these documents。

This here is an example of that。So let's use a mock Data database and we can do a test like this one。

We worked on it last class， so what are we going to do？

Let's check basically Let's look again at the total number of documents in our collection。

And the total number of documents without the predefined language field。

We already did this in the last class， but we're going to do it again， so we can see， so we have 100。

000 here， documents and without any kind of language。



![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_3.png)

![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_4.png)

We have approximately 12，700。And let's create a partial index in the document。

 so remember to remove what already exists。

![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_6.png)

What we already created in the last class is this one， Look， shallll we remove it。

 you just need to copy the same name。

![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_8.png)

Copy the same name， put it here in the drop index with the same name。



![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_10.png)

It remains to be seen whether your index was actually successfully removed here。



![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_12.png)

We only have one and let's go to the comparison so we can see the performance。So， for example。

 let's run a fine command here。Let's look for all names that contain the word saw。The name。

A Sarah's name， for example， as all of these here。You see all the names here， the first name。

So the first name， so let's look for everyone who has the word Sarah here in our first name。

Then he will see line by line。

![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_14.png)

No， no， no， we don't have any kind of index， so it's here and not the value of number equal to7。

What about the execution time， 57 milliseconds？

![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_16.png)

Let's create an index with our Create Inex with our partial filter， which is the name。

And with the language line。So if language exists， then exists equals true。

So let's create an index with the word exists。And let's run the same command again so we can see。



![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_18.png)

Look here。

![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_20.png)

So it gave the value equal to7 and our execution time was also more interesting， which fell to 29。



![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_22.png)

![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_23.png)

So compared to what it gave before， it gave a much higher value。



![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_25.png)

So you can see that actually the time itself， it is optimized in these cases here。



![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_27.png)

So guys， that's it， so this is a command for us to be able to find and use。



![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_29.png)

![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_30.png)

So it's basically the same as Sparks indexdex， but you can use the command， there is the end command。

The end operators， the Ex operators。So you can basically use this kind of advantage。

These kind of expressions you can work with in your Mongo DB。



![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_32.png)

That's basically it okay， there's not much more secret than not working with sparse indexes and partial indexes。



![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_34.png)

Well， folks， that's it， Hus tall。

![](img/a80a2fe00a91e66b8ce13aed4b3d7b71_36.png)