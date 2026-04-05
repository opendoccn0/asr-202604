# Vitor Mazuco【中英⚡Linux 命令行基础 Part2｜Linux Command Line Basics Part 2】 p119 P119 创建文本索引 [BV1QMAgzBE2F_p119]

Hello， everybody。Well， another lesson here and this time we are going to work with text indexes in our MongoDB。

It is very similar to the way we work with indexes on a regular basis， except for the fact that。

We need to specify the keyword and the use of the term text。

 instead of specifying an ascending order。Are decreasing in our index。

 so using their a complete search in our world， we can define an index of texts in any。

Field type In our document whose value is a sequence or an array of sequences we have already seen。

Also in past classes， so let's go to the example， let's create a test collection here that stores。

 then let's run the test command。So the test is just so we can do a check here。

Let's insert some interesting content here， just so we can have text， obviously。

So our content will have a subject。And our body， the content we have in it。

And let's do a quick search here to see how it turned out in our world。

So send us a message so we can see how our fields look。

Here we have the ID that was created automatically， the subject， the content。How many likes。

 it's basically a blog post， for example。Some comments Now let's create an index for this；

 It's very simple， just run the DB command， the name of the collection messages create index and the text function。

Subject text What is the text， so basically it has a text， so let's create an index here。

 it's a text。So this time we create our own， our index， very similar to a common index but four。

We can also see it in a very interesting way。We have to use it。It is not mandatory。

 but there is an expression called MeText score that provides information about the。

Text operator processing in which we will see what text is like。So。

 T has several types of search variations， we have a score inside it。

I'm going to show you how the find command works。So far， there's nothing new。For example。

 let's look for the worddo and we have a score here。

It's a score that we'll use to define how close we find that word。With a word we wantdog， so you can。

 the word dog may have other words attached to it or very similar to it。

We use the text score command， which is a score that is closest to the text we are looking for。

Is looking for， so let's hit Enter。How did it turn out？We don't exactly have the word dogs here。

You can see we have the word dog， this in our text。In our search。We found the word dogs。Dogs。

 it's dog， here in the plural and in the singular。But you can also see it here if you want to see it。

Our score is an important part， so the score will give you an index， a burden， so to speak。

 which one do you most likely want to see？So， here in the subject， there is the worddo。Okay。

 and there's no word dogs here。That's why his score dropped a lot and here he found the score equal to one。

 right？So we found exactly the word dogsg in our context here in our subject。

So that's basically the logic of how it works。Now let's see how we can create an index for multiple fields in our MongoDB。

Very simple too， folks， very similar also to an irregular gives the command DB Cre index subject colon and text。

So， always separating between commas， if you want more than one field in your own index。

 if you want the test context if you give。An error， you will see an error。Of conflict。

 because we work with Tt index and you need to remove the existing ones too。Be able to create others。

 he doesn't give， he has this limitation here。When will we work with text indexes？Okay。

 so it will give a conflict ranking。Index Op conflict it is important that you always see what type of indexes you have in the text part。

And remove them all。Okay， you can't leave it， there is no way you can create one over the other。

 you have to see， remove and create from scratch， so how can we do this？

Let's run the debug Get indexex command here so we can see our indexes。

How we created a database from scratch In a collection from scratch， we don't just have two。

 which is one in the ID， which is a mandatory form that would be our primary key。



![](img/b4bd7a8c3759c7613d7572fcaa81ec17_1.png)

And our second index that we created here our second index。



![](img/b4bd7a8c3759c7613d7572fcaa81ec17_3.png)

Here we have our keys， our name and the values we have， including our weights。You will see later。

 later on， our wait at lunchtime when creating our indexes。But you'll get better。

 step by step so how can we remove our index， just always search for it by name。

 do you know the name so let's remove it and always by name you remove it。The index。

 so let's drop index here。And the name in the index， see if you can give an OK here。

 and let's create a new index， then we go there and create a new index， which is the subject test。

So let's create an index for our subject， which will be our subject， our content， our body。

 here would be the text。Now yes， it's okay Now let's do our queries and try to search for all the words that contain the keyword。

Cat， for example， let's do a find。Let's use the score so we can see the score。

 the score he will give。So let's go， I'm Jack， here's the C contest for you， okay？

So let's see here then how we can see here。So we look for two， two types of。From Fields。

 one is the subject and we are working with our contact as well。

You can see that the score here was different also because it uses the wordca。Let me see here。

 here we have the word。Let me see， no， no， no， we don't even have it here， not a word cat。Just cat。

And here。Why did he give a lower score， Why doesn't it count here， it does not have the word cat。

Only here in the subject， hear the wordca cat exclusively。We will see an exact research。

And here we have the floor， you can see that cats in the subject is fine。

 it's cats not contact either。You can see here that your score is higher than the score， understand。

So this field here， if it is technically the most and most relevant then the one below， then。

That's why the score is a little higher。Okay， now let's work with indexing an entire document。

So how can we do this？How will you work with indexes of an entire document？

We can work with wildcard characters okay， that's also a widely used method， so， for example。

 we put the index in a combined form on the subject and content fields and there may be。

Scennaris where， for example， you want any type of text content in your documents to be able to。

To be searchable， be to search so that it can be found。So how can we do this then， for example？

This is often used for emails， for example， so you have one， one email。

 and all the fields are relevant。For example， the sender field or recipient field。

The subject and the field itself must obviously be researchable。This is just an example。

 so in this case you can index all the string fields of your document using a special。

Wild card Specifier， we use the dollar sign。And two asterisks。

 so this is a wild card research that we are going to do， so how can we do this？

Let's create an index， let's recreate it。Let's delete it， we already have it， let's do a get indexex。

 let's delete this index here， it's text， we have to delete it。Look at the name， okay guys， always。

 always look at the name here， it's deleting it here you can see that we don't have it anymore。

Let's now create one with our Joker。With Joker。So it's the index。Here is a dollar sign。

 to asterisks text， this is how we create a wild card index。Yeah， let's insert it， for example。

 let's insert a new document here in this message collection with a new field called Location。

For example， the word Chicago， for example。And let's run， run a search here。

Let's just do a search here。And the word Chicago。Let's press enterter here。

You can see here what he found。Obviously， the last one is the last， the last moment。We created it。

 you can see here， look。Then it will search all fields， OK， that's in general terms。

 so we are not necessarily going to specify whether it is this field or ours。If this field likes。

 if this language field is there， it will catch all of them。And obviously， this is a matter of logic。

 if he will research all of them， be careful with your consumption， it is being processed。

 because it can take longer。This may affect or cause some kind of performance impact on your MongoDB database。

So imagine this for millions of queries per second。

So you have to be very careful when you work with this type of index， which is our wildcard。

So you have to pay attention and plan your document index as well。How can you do this？

So this is a very interesting way for us to work with indexes in our MongoDB。

 so let's continue on this topic in the next class。



![](img/b4bd7a8c3759c7613d7572fcaa81ec17_5.png)