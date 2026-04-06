# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p12-Lecture-12---大语言模型文本生成--BV1iyPDzFENA_p12-

Let's look at text generation which is one of the major tasks for large language models Then we'll get into some of the others such as text sumization and text classification the code that I give you here lets you basically just set up some of the things that are needed we're using L chain for everything and you'll need your open AI key in the secrets section of coab if you're not using coabab then figure out some other way to get that to get that environmental variable defined so text generation we're going look at a couple of examples here I'm going to do kind of a hypothetical sort of case I don't actually use this case。

 but it's it's close to something you would see in academia so I。😊。



![](img/eac209a4f624455ed5bc7bbef643191c_1.png)

![](img/eac209a4f624455ed5bc7bbef643191c_2.png)

![](img/eac209a4f624455ed5bc7bbef643191c_3.png)

So I get frequent requests for letters of recommendation and this is a task that certainly you could use it as a writing assistant you wouldn't want to say just write a random letter of recommendation that would be horrible。

 but would you could take， say the points that you know about a particular student and then request that the large language model。

 write that letter of recommendation now we'll see how to under overcome some of the shortcomings that that approach might have because for example。

 it may not fit the tone that you have as a professor to write it also it may not it might not fit sort of the overall format that may be a different institution was expecting。

So to overcome that you use things like one shot， many shots sort of how do you provide it with sort of an example to help it with the tone So what you want to do here is set up and run this this code because this code we worked with this before this is just really the boilerplate code that I use to to generate these。

These responses so it's basically setting up for a system prompt， you see the results here。

 you might want to modify this one even to say you are a assistant to a professor at a university or something such such as that we're going to deal with text generation patterns and this is a very important thing to know this would be this would be an easy interview question if you're talking to somebody about large language models just to see okay do you know anything about this whatsoever you could say explain the difference between zero shot one shot and few shot as as it applies to large language models。



![](img/eac209a4f624455ed5bc7bbef643191c_5.png)

And this really deals with how much background information you're giving it or you're potentially training it with zero shot means for you're letting the foundation model do everything。

 you're just saying write a letter or recommendation according to these points you're not giving you're assuming it knows what a letter or recommendation is you're assuming the foundation model knows everything except for maybe the key points on that student so let's look first add zero shot。



![](img/eac209a4f624455ed5bc7bbef643191c_7.png)

So here is the prompt that I am giving it generate a positive letter of recommendation。

 so I'm telling them overall， here's my assessment of the student in positive。😊，For John Smith。

 a student of mine for， and that's one of my classes。I tell it my name because that's important。

He is applying and this is important too you're giving them the pronouns。

 you always want to give them the pronouns certainly for diversity reasons。

 but also just because they it's just not going to know names like Alex or Tracy。

You can't just you never want to infer the pronoun from the name so you don't want the computer to do it because it will gladly do it if you give it a name that is more commonly he。

 her or he he versus her she， that's going to be it's just going to pick the most common case for that name and go with it。

And then I put in basically the student letter so below is the request because often the student will put in some information on this you'd probably want to give it other information on the student。

 I mean if you were really going to do this this sort of thing。

 this is something I don't really think you should use LLMs for。But it is it's an example。



![](img/eac209a4f624455ed5bc7bbef643191c_9.png)

So then it gives you the response model response It is worth great pleasure that I write this letter recommendation for John Smith。

 a former student of mine at Washington University in St。

 Louis I had the privilege of teaching John and blah， blah， blah blahlah。

 and it goes on and on and on It's not at all the tone I would use for a letter and recommendation I usually。

😊，It is with great pleasure that I write this letter， that's just not how I write letters。

 just it's just me。

![](img/eac209a4f624455ed5bc7bbef643191c_11.png)

So I could do one shot。Example here， and this is what I'm going to do here。 this is what one shot。

 and all we're changing is the props on these for one shot， two shot or one shot， few shot。

 many shot。 So this， this we're giving it just one example。



![](img/eac209a4f624455ed5bc7bbef643191c_13.png)

And I say generate a positive letter recommendation， all that's the same， he is， blah， blah， blah。

And I asked to format it in Markdown and then I say this is an example。

Letter recommendation written by me and yeah， this is this is usually how I start one out。

Whoman may concern John earned an A plus in my course， blah， blah， blah， b， blah。

 So I give just the very basic kind of information there。 I've known them for this long。

 so on and so forth。 And and then letters or recommendation that I write usually are almost like two categories。

 One is just a student that I just don't know that well。

 I know that they've passed my course and did quite well。 That's one type。 and then。😊。

Students who have been an intern or a TA for me or something like that there I can write a whole whole lot so this is more of the format that I use if it's somebody that I just had for one semester maybe talk to him a few times。

versus somebody I really got to know and I know their academic pursuits and and things like things like that。

 so those are the kind of things that definitely be LLM。Will not pick up on。Then I say。

 and then here's the data that I gave before， here's the detail that the student provided。



![](img/eac209a4f624455ed5bc7bbef643191c_15.png)

And then it writes the response， it still doesn't quite change up the tone too much。

If I was going to really use it in this capacity， I would probably start to give it。

 I would break this down， I would say here are some examples of I would go more fu shot。

 I would give it some specific examples of the input。



![](img/eac209a4f624455ed5bc7bbef643191c_17.png)

And then here is the few shot， you can give it just multiple examples of letters that I've written in the past。

 and now the response is getting， this sounds a lot more like me。

 I am writing to highly recommend so on and it basically provides provides all of the information。



![](img/eac209a4f624455ed5bc7bbef643191c_19.png)

So this is just an example of few shot， many shot using text generation to。

To as one of the major tasks of a large language model。



![](img/eac209a4f624455ed5bc7bbef643191c_21.png)

Thank you for watching this video and please like if this was useful to you and subscribe to the channel so that you don't miss。

Many of my other projects and updates to this course as we go through this semester。

 thank you very much。