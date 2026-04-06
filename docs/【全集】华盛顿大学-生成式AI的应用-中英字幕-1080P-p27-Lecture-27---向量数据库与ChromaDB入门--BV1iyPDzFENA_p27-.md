# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p27-Lecture-27---向量数据库与ChromaDB入门--BV1iyPDzFENA_p27-

If you're going to make use of rag for large language models。

 you're going to need a place to store that the embeddings。

 the documents that you're going to augment your large language models with。

 Rag lets you create a whole collection of documents that turn to get turned into chunks that。

You then augment your large language model with so that it has this information to help it answer questions。

 This is really good for very current。Or very proprietary information that would not be in the foundation model already。

We're going to look at Chroma Db， Chroma Db is an open source。



![](img/6b826c3df5e31b32911009ae16bd0026_1.png)

AI application database and look at that batteries are included。 I'm not sure what that means。

 but this is a very， very popular。 there's commercial ones as well， but this is a very。

 very popular embeddings database that you can use。

 We're going to make use of this in this course in the last part of this module。

 we're going to also see how you can run this as a separate server right now。

 we're going to just run it just as a Python library so that it's it's pulling data in。

 but you can run it in a much more advanced sort of detached sort of way that you then use a client library to actually access it。

 And I'll show you how to do that。 That's probably not the kind of thing you'd really want to do in coabab you'd probably want to do that off running on a server somewhere that you would then connect to。

But let's take a look at how we're going to make use of this。 So you'll run this portion first。

 This is going to install Chroa Db and everything that we need。

 This also gets you your open AI API key， which you should have stored in your keys section。

 If you want to use something other than open AI， you'll have to make some adaptations to this code。

 But it's la chain so that should help you to be able to make that make those changes。

 This course focuses just on open AI。 So introduction to the chroma Db。 I've got a link to it here。

 And you can see this is sort of the structure of it。 So you're going to have queries。

 And by the way， this。😊。

![](img/6b826c3df5e31b32911009ae16bd0026_3.png)

![](img/6b826c3df5e31b32911009ae16bd0026_4.png)

![](img/6b826c3df5e31b32911009ae16bd0026_5.png)

This image comes from Chroa themselves。But you're in have your app， it is going to submit queries。

 and those queries are going to go through an open AI in this case， embedding。

 so it is going to put it through an embedding model。

 and this is going to turn those query that query into some sort of an embedding string。

 and we we'll embedding vector， really， I guess I would call it。

We're going to see more of those in the next part of this module。

 We're going to see exactly what they look like and how we make use of them。

 but the embedding is some sort of a vector like this。

 and it's going to go across all of its documents， and it's going to find the ones that are the most applicable Now you need to specify some sort of threshold for how close you would really like these these embedding vectors to be in terms of they're doing like a cosine distance or or some other some other vector vector distance。

 I believe that is one of the further things you can。



![](img/6b826c3df5e31b32911009ae16bd0026_7.png)

You can optimize on your search。

![](img/6b826c3df5e31b32911009ae16bd0026_9.png)

And then it returns it and it gets added to the context window。

 so you've got your query that you normally had plus this。

 and then that goes to the LLM and you're going to get an answer。

So that's fundamentally how RaG is working with an embeddings database。

 The embeddings database becomes very important because it's your search。

 You can also bake some security into this， because most databases do have the ability to only allow users to certain users to access certain things。

 So if you have your security models set up so that the embeddings database is also observing that。



![](img/6b826c3df5e31b32911009ae16bd0026_11.png)

You don't have to worry about a user accidentally getting some data into the large language model where it can ask about it。

If you don't have your security set up properly， I mean maybe you're a corporation and you've got this big SharePoint site that has all kinds of information about it。

 it's your company's intranet， so to speak， is what they used to call this。

A user could actually query and say， you know， as a as a level 4 software engineer。

 what are some documents that could help me that the company probably didn't want me to look at。

 and it'll it'll go and find those for you， because LLMs are extremely extremely helpful。

But you if so long as your users who are putting these documents onto SharePoint are flagging them correctly。

 then you shouldn't have to worry about them accidentally appearing in a search。



![](img/6b826c3df5e31b32911009ae16bd0026_13.png)

So here we're going to import it and we're going to use just the regular client。



![](img/6b826c3df5e31b32911009ae16bd0026_15.png)

And then were going to add， we're going to see how you can add some things to it。

 so you'll add your documents。And then any metadata， which is just what you're going to filter on。

 explaining that you give the documents IDs as well so that you can refer to them later。

Then you can do a query。 You can use the usual wear sort of things。

 usually the where is controlling the mask of what's actually coming coming back to you， but you can。

You're usually going to be looking for things according to how close they are in terms of a vector distance that the two embedding vector is the embedding vector of your query versus the embedding vector of each of the documents as it's going through how close are those。

 and that determines if you're going to get that back in number results too。

 that would mean you would want the two closest ones。



![](img/6b826c3df5e31b32911009ae16bd0026_17.png)

![](img/6b826c3df5e31b32911009ae16bd0026_18.png)

![](img/6b826c3df5e31b32911009ae16bd0026_19.png)

So the example here， we're going to use the PsIQ data set， this is a hugging face data set。

And it contains a bunch of questions and answers for。



![](img/6b826c3df5e31b32911009ae16bd0026_21.png)

Yeah。For science exams like in college or high school。So we load it， we load the training data。

 and we basically just set up the filter， so only if it has support。

 support is the answer for that question。

![](img/6b826c3df5e31b32911009ae16bd0026_23.png)

And we get the number of questions with support， and we load them all。 We load them all in。

 Now we're going to embed。 So that means calculate the embedding for it and store the first 100 supports for this example。

 So we're not loading the whole thing in just for just for time and cost reason。 Now。

 if you want to see what this looks like， you can see a question like what type of organism is commonly used in the preparation of food。

 And then it finds the support。 So this is the data。



![](img/6b826c3df5e31b32911009ae16bd0026_25.png)

![](img/6b826c3df5e31b32911009ae16bd0026_26.png)

![](img/6b826c3df5e31b32911009ae16bd0026_27.png)

Based on this question that are found in that document that would potentially answer that。

And you can see we go through， we display quite a few of these。

 We're basically just taking questions from from the data set and then finding the appropriate support that would that would answer those。

 Thank you for watching this video。 this is a very brief introduction to Chroma DB。

 We're going make use of it even more in the next few parts where we plug it in and make use of it by loading rag documents and other things into that。

 So thank you for watching the video and please subscribe to the channel and。



![](img/6b826c3df5e31b32911009ae16bd0026_29.png)

![](img/6b826c3df5e31b32911009ae16bd0026_30.png)

Click like and this was helpful to you， thank you very much。

