# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p31-Lecture-31---LangChain智能体搜索工具--BV1iyPDzFENA_p31-

We're going to continue looking at tools that you can allow large language models to use。

 particularly through Lang chain agents， but in this video we're going to focus on search tools。

 search engines， that's a huge aspect of what you want the large language models to do often they're sort of your agent using using the search engine for you。

 they take the results synthesize and give you that。

That does bring up an interesting question of given that the fact that a lot of the internet is。

Advertising revenue based， how that will work， just gleaning the information out of it and returning that to you。

They're essentially the ultimate ad blocker at times。So in this example， we're going to make use of。

A search engine that is specifically used for large language models was specifically designed for large language model。

 and that's the Tvaloli。APpiI， I like using duck do go because it's it's design。

 it doesn't require an API key。 So I often use it for examples。

 but Toli is a more advanced and specifically tuned to search engine or to large language models。

 It's a search engine for computers。 so to speak。 So anyway， these two。APpiI keys that you need。

 one for open AI， one for Cavally。I suggest putting them in I suggest putting them in in the keys here。

 you can see I have some of the common keys here you can't see what they are。

 obviously you don't really need to sign up before this particular one to make use of the class。

 everything that I have you search engines for。You can use through duck do go。

 So first we do talk about duck do go， so duck do go。Is is basically a search engine that。That will。

That we go out and find you current information。So here I ask it。

Who is the president of the United States of America？

And as of when I ran this and as of when I'm recording this。

 it is it is Joe Biden that will be changing， given that he is not running for reelection。

 so this will give a different answer in the not too distant Now we're going to basically allow it to make use of some of these tools。

 so I am。Giving it GT 40 many that's a very cost effectiveff search engine or I'm sorry large language model from Open AI。

 it's the one that we use throughout most of this course。

 and now I'm asking it a question that I used it as an example previously but return the current value of the Dow Jones industrial average。

 but here I'm doing a little more prompt engineering I'm saying just return it as a floating point number。

 the number， no text or comments。And it gives me just the output and fortunately the Dow is a bit higher than here when you're running it。

' hopefully it's still higher yet。But now let's look at Tvioli。

 Tvioli gives you something a little bit beyond what？I mean。

 it gives you capabilities beyond what duck duck go will give you， but it does cost money。

 The free version gives you， I don't know， maybe 100 or so。



![](img/5250295ea79e6b831360b52deaaaca21_1.png)

Transactions that you can use。 and if we go look at Tvily。

 the idea is connect your large language model to the web。There is pricing for it。

 this could be out of date by the time that you read it。

 the free version gives you 1 thousand0 API calls to and they don't even make you put a credit card in。

 which is nice。You can pay 30300，30，000 a month，$30 a month。

 and that will give you 4000 API calls and then similarly you can。You can get 15，000 for that。

I don't see that they have。Yeah， they don't have an unlimited option but。

You can then get to a point where。$100 dollars for each additional 8000 API calls。

 Lang chain does have specific tools just for them。 So this is。



![](img/5250295ea79e6b831360b52deaaaca21_3.png)

This this is a pretty interesting tool that you can have I'm going to show you just how to basically use it。

So this is an example that they actually gave What happened in the last burning man floods。

 So I don't know whenever we hopefully we don't have a future burning man flood。

 but the next time they have that。that concert that event， hopefully they won't have floods。

 but there were a lot of trouble the last time with floods。

 so I think that's why they use that as their example quote。Or example search。

 and you can see it gives you some of the results back。

Here we basically create the search tool and we're going to use the same prompt that we have been using this is just a prompt provided by Lachain that is used for agent Channing。

And I'll ask it something this fairly， who is the oldest world leader？

And it gives you is somebody from Cameroon。People might think it's the US。

 but we are known for our old leaders at all levels。

This is apparently the oldest leader as of 2 I don't know why it's saying 2021。

 but that must have been what the search engine came because search engines also will find data that's not necessarily the latest。

 I guess a more advanced version of this could go to Wikipedia and pull the world leaders and。

And look at all their birth years and find whoever's the oldest， that would certainly be a。A better。

 a more involved example of doing that， that would be a lot more complicated though。

And the large language models are not at the point that they would go and try to do something like that。

 even with tools。We can also put in retrieval。 So this would include rag as well。

 So here I am giving it a number of。So these text files。

I created those actually with large language model， they are fake synthetic data。

And if you look at one of them， they're just a bunch of random biographies of people。



![](img/5250295ea79e6b831360b52deaaaca21_5.png)

![](img/5250295ea79e6b831360b52deaaaca21_6.png)

Just a bunch of people， Samantha Clarks is a season project manager， etctera， etca。

So it has access to all of these people， but then I'm also giving it access to the search engine and this code is all similar to what we've done with RaG before。

 we're just loading in those text files， chunking them。

 making them available through the chromrome Db。Embbedding database。 and now basically we can。

We can ask it questions like who is who is Samantha Doyle and it will go to our text and retrieve that。

 we can also then ask it some things that relate to what you might want to do in a search engine so here I'm saying what are the job prospects in 2024 first Samantha Doyle's career return a to sentence so it's going to look up in our RAg data。

 so this is an agent this is it's looking up multiple things it's looking up it's finding that she's a project manager through Rag then it is looking up project manager and giving us a result on that so it tells us Samantha Doyle。

 a seasoned project manager is well positioned for successful career that she can do with that career path。



![](img/5250295ea79e6b831360b52deaaaca21_8.png)

So this is using search engines and agents together and a little bit more complicated of example。

 so thank you for watching the video and if you。Fund this useful。

 please give me a like and please subscribe so that you can stay up to date with all my other。

Videos and information on machine learning。