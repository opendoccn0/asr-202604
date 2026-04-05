# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p120 P120 使用高级文本索引 [BV1QMAgzBE2F_p120]

Hello everyone， Well， let's continue our class with T indexdes here。

Here we will work and learn some advanced techniques in our searches。

So let's use for example a phrase search， that is， we can search for phrases like Smart。

Birds are any type of phrase that we have in our content here。So， for example。

 a whole sentence that you want to search for here in our Mongo DB。So here， for example。

 you don't need to change anything， we are using the test database， Vb。net， find textex and search。

You can search for an entire phrase We created our insert。

 so it will search for a general search and give you your score。

Obviously we are using our score here， so birds can cook。Look here， so。

 even the smart or the smart doesn't have it， but you can see that it's the closest we can get。

Is here in the field， subject here he even picked up and caught another one；

 it's possible that it could be similar to cook food。It's not exactly what I want。

 but he gave a low score here， obviously 0。6。Here the score gave a weight of value equal to 2。

 because we even found a word that was exactly the same。So the score is obviously higher。

So if you still want to perform an exact phrase， a search for a phrase， exactly that。This in a SQL。

 in our SQL database， the word end would be O。The final code， we would use it。

 so what would it be like here？Just give the command Find text search here it is between quotes。

It's the word you want cookie food。This here is very similar to Rex， the regular expression。

So you have a little familiarity with this。You will recognize this type of field Yes， then。

 that exact search phrase there I found here cookie food。Do you see here， and he gives a score。

ob a little high， there is no other type of search field。So that's it。

And we can also even use the negative sign。Okay， this is also quite interesting。

 because this excludes all documents that contain the term used。Obviously， after the negative word。

 so that's also pretty interesting， it is a term of negation。So how can we do this。

 we use the command let's use the same command， it's the same text， text， text search rats。

 minus birdsd， In other words， I'm going to look for one that searches for everything that has the word in it。

 except for the word birdsds。Let's see here。So he has the score here， it's not important。

 we have to use the score so we can watch cats and threats。 Are you seeing res not found here？

Then we have the word birds。And not here either。And here， Joe。

 and you can see the weight is exactly the same。Because there isn't much difference。

Didn't specify very well Use a somewhat generic term， we just removed the word birds。

 but you can see the weight here。You can see that the weight is relatively the same。

 if we used the word rats， maybe it would change something。Let's see our score here。No。

 it hasn't changed， our score here remains the same。So let me see here。

Here it is also in the singular。So our score remains the same。So。

 for us to be able to see here how something would change。So that's it。Now。

 another important shade as well。We use the Explain command so we can see all the detailed statistics on our searches here。

We've already used this in some classes in the past， but we can also use it here。So let's use it。

 for example， let's use the Find search command itself with the exact search for this phrase here。

For example， here minus the word friendsend and let's see here。This is the new thing。

 including a generic phrase。A sentence that can contain any type of content from that sentence。

An exact match。Here is the exact one， you see an exact match here， except for the word friends。

So we are excluding this type of search field， and here， at the end。

 we are using what the word explain is。In other words。

 we're going to want to do a more detailed explanation of our statistics here。

Let's analyze everything correctly， step by step， okay， so it's a little more complex， okay。

 he's a little more annoying。There's a lot of content， really。So press En so you can view it。

So it's very useful if you want to analyze， he is a little， it breaks here， a little here。

 let me go back， including reducing the terminal here so you can see it better。

 so it breaks down a little bit， but it gets a lot of information。



![](img/61bd48a03a119bc4a2aedb9eb6aa1f69_1.png)

The type of keys examined， the tests， the ones that were tested。

 the ones that were dropped are invalidated。So we have a lot of content here。

 here is the Wins Inex we looked for。Whether he is gay or not， whether he is gay or not。

 whether he is a foot person or not， in short， we are all。Here with our statistics and visualization。

So this is pretty interesting we see all our content here in our MongoDB see。

So here we have the execution time of each one， how much was returned？

So this research here is very interesting。

![](img/61bd48a03a119bc4a2aedb9eb6aa1f69_3.png)

All right now guys， what are we going to do Shall we use it here？Let's change our score。

We will work on that too our weight our score let's go because by default， guys。

 what type of indexed field or is our score equal to 1 through our score text。

 does it automatically increase that value or decrease it？But you can change this weight。

 this at the time of the search， change the field， change the weight of each field and our document。

So to be able to obviously assign different weights to the fields that are indexed， you can include。

A weighty option。When you use the Create indexex command， how can we do this， very simple to find？

Okay， it's the same thing here， it won't change anything， text， search， cooking， text score。

Here we can see， so you can see that it will be the same thing。

Here we will get a kit that is exactly the same so we can do the comparative test。Different weights。

 you can see that the weight is exactly 0。6 here in both。So。

 the word cookie he found here in two documents with the same type of score。But let's change that。

We need to remove our index here， which is this one。Let's remove it。

Our index is this one dollar sign here。There you go， the index。Okay。

 so just take that same name here。And let's create another one now。

 here is the secret to our creation a DB message Create indexdex。Or let's just use the Joker。

 the word text is here， Waat， which are the weights？Subject we have a weight of value 3 that is。

 it is more important and the weight is much greater。It's the contact。Which is another field。

 has a weight equal to one。Okay， it was created here， let's see it again。

Let's get Get indexded so see so we can see our result here。Look how interesting it turned out。

You can see that in the field itself， it has already changed。

You can see that in the field here it already has content1， right， which is less relevant。

And in the field equal to3， then it has a much greater weight， so let's do it here。

 let's run the same command。The same side I'm not even going to create it here I will use the same command exactly the same fine command we used。

 You can see that the weight has already changed， here the word。

The word cookie we are looking for is score。Here I value equal to 2。

And the bottom one gave a value of 0。6。So you can see the same， the same search field。The same thing。

 but the other one's score went up a lot and the one below went down a lot。So guys， that's it。

 it's so important that you use our indexes here in a very interesting way。

And so that we can finish using our indexes here， we will be able to partition the indexes of a text。

How does this work， this part of the parking lot as some application storage data？

Some software increase and increase a lot， our indexes will also increase proportionally。

So this kind of increase in indexes MongoB imagine you need to search all the entries that are indexed。

It's always a text search， it's done so it can keep a lot very inefficiently。As it will grow a lot。

So how can we do this， a technique？A very simple way for us to fix this is to search all posts。

For example， a blog or some topic for a certain type of month or year， month， year， day or hour。

Anyway， depending on the sensitivity in search or search all posts in a category or。Tag。

 this is very useful。This is very common， imagine you have to search all the texts。

 so it's a little heavy， it takes a little while。So that's our technique for now。We'll see。

 Let's search by month or year or by a category， for example， by year。So let's drop it here。

 we have the year here， so let's search for the year， for example， that。It's easier here。

So let's remove it。We created our index here。You'll see so we can recreate one again。Let's remove it。

 let's create it here again。And here's the secret， so here we go。

 the DB message Create Index the year is what we want。Okay。

 so let's partition our index with the subject text and create other types of indexes。

Just the comma and follow this tip， The column is OK。

 so now let's try to run a fine command so we can see。So let's take the year 2015。

And that's the text we want。Whether it is an accurate text or not， in short。

 this can also save a lot of time， so you can see here how it will work。Here is the score 0。58。

We created it here， we didn't change our score， so the year must be exactly the same as A21015 OK。

 there can't be any other type of year and the search is here。

So all the texts that all the subjects that have the word"cas or cat， let's see。

Here you will look for the word cat。Let me see here。

Let me do the test to see if the score will change。Score didn't change much。

 but just so we can see the word cat。And the year must be mandatory or 2015。

 so you must inform the year mandatory。So this is a very good way for you to optimize your searches in your MongoDB。

All right guys， so that's it。 I hope you enjoyed our index class。Context， doubts。

 questions only in the course forum， Hus to all。

![](img/61bd48a03a119bc4a2aedb9eb6aa1f69_5.png)