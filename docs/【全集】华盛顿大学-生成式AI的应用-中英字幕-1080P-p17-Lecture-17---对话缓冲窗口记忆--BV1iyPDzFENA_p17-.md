# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p17-Lecture-17---对话缓冲窗口记忆--BV1iyPDzFENA_p17-

Langcha， you can make use of memory in your chats to actually keep track of what was conversed with the large language model。

 large language models don't remember this kind of thing just automatically and you take it for granted when you're using things like chat ET tell it some piece of information and it's able to recall it just fine。

In the last part， we saw that we were able to just keep a bunch of arrays。

 an array of a bunch of prompts and responses。 And that was used for the large language model to be able to。

😊，Keep a memory and tell you what you'd previously talked about。However。

 we'll see now that we're able to actually use the a buffer that is memory inside of lanching。

So let's go ahead and get into Copit， I have the link to this in the description。



![](img/80e87b75f632c1213742c31f7d3f48c8_1.png)

Coilt will allow us to actually run this when we need to。

 I am going to go ahead and run this part right off the bat， which is my code that contains。



![](img/80e87b75f632c1213742c31f7d3f48c8_3.png)

![](img/80e87b75f632c1213742c31f7d3f48c8_4.png)

![](img/80e87b75f632c1213742c31f7d3f48c8_5.png)

Just all the general setup that we need for it。So I'm going to create a class here that I call simple conversation。

 I'll go ahead and run this so that it's going in the background， but simple conversation。

 we're going to build upon this as we go through the parts of this module and chat。



![](img/80e87b75f632c1213742c31f7d3f48c8_7.png)

This very， very simple one， What it does is it takes a。Model name here。 we're giving a G P 5 Many。

 This may be a later model if you're watching this video later on。

 because I do always update this code to using the latest most cost effective model。

 The system prompt defaults to just your helpful assistant。



![](img/80e87b75f632c1213742c31f7d3f48c8_9.png)

And we start with a temperature of 0。3。We're going to use a prompt template from Lang chain to basically put this in so that we'll have the history inserted where it needs to be。

 and we'll start out with the system prompt and the initial human。

Prompts will go in here and subsequent prompts as well。



![](img/80e87b75f632c1213742c31f7d3f48c8_11.png)

We create a chat open AI。 This is designed to be used with open AI。

 but L chain usually makes it pretty seamless to convert this to other。



![](img/80e87b75f632c1213742c31f7d3f48c8_13.png)

![](img/80e87b75f632c1213742c31f7d3f48c8_14.png)

L Oms。And then we also keep up per instance in memory history store。

 so this is where our previous messages are actually going。 It's just going to be a long。

 ever growing list of what has been discussed。If you exceed the list。

 it won't truncate or summarize or do anything like that， we'll get to that in a subsequent part。

 but this will simply run out of space and probably error out if you continue to just give it more and more prompts to go through。



![](img/80e87b75f632c1213742c31f7d3f48c8_16.png)

![](img/80e87b75f632c1213742c31f7d3f48c8_17.png)

This is something that changed a lot in。Langchain previously Langcha。

 they provided a whole variety of message memory classes for you to make use of whether you wanted to truncate it or summarize or whatever。

 Now they're leaving that largely upon you and we'll see in later parts how we can build those types of messaging so that we can truncate old messages off。

 or we can just keep summarizing as we go。

![](img/80e87b75f632c1213742c31f7d3f48c8_19.png)

![](img/80e87b75f632c1213742c31f7d3f48c8_20.png)

![](img/80e87b75f632c1213742c31f7d3f48c8_21.png)

So you'll see here I have the chat command， this basically displays what the human wrote as bold and displays it as the markdown and then queries the AI to find out what it would say。

 and output's that as well。

![](img/80e87b75f632c1213742c31f7d3f48c8_23.png)

You can get your complete history from this， this object if you wish and then。



![](img/80e87b75f632c1213742c31f7d3f48c8_25.png)

You also convert it to a dictionary form， I provide a couple of helpful functions there if you just want to print out the history。

 see what it looks like you can use that you can also clear the history。



![](img/80e87b75f632c1213742c31f7d3f48c8_27.png)

![](img/80e87b75f632c1213742c31f7d3f48c8_28.png)

And to even get the session ID that it's using to track that history too。



![](img/80e87b75f632c1213742c31f7d3f48c8_30.png)

So here we'll see where I make use of it through this simple conversation， I say hello。

 what is my name， it tells， of course it doesn't know that yet。And then I say， oh， sorry。

 My name is Jeff。 And then I queried again for what is my name。 And now it knows my name。



![](img/80e87b75f632c1213742c31f7d3f48c8_32.png)

You are conversing in markdown， so if you ask it for something that has a table like here we're asking for the most populous cities。

And you do want to typically tell it give me a simple table that renders correctly。

 otherwise it might ask you a subsequent question。

![](img/80e87b75f632c1213742c31f7d3f48c8_34.png)

As we saw before， you can also constrain it。With the system prompt here I'm telling it just to answer questions about Washington University。

So here I ask it， what is my name， it doesn't really as to what its name is。

 it does know that it's bear bot， bearers of the team at Washington University。

And then I ask it for some recommendations for lunch at Washington University。

 and you can see it does follow up with another question。

 so you would have to continue the chat if you wanted useful information from it。



![](img/80e87b75f632c1213742c31f7d3f48c8_36.png)

![](img/80e87b75f632c1213742c31f7d3f48c8_37.png)

I ask her what the world's tallest building is， it's thinking Washington University。

 so it's telling me it's asking if I want to know on the Danford or the medical campus。

 which are two different locations in St Louis。

![](img/80e87b75f632c1213742c31f7d3f48c8_39.png)

We can also examine the history if we do this， we just see the messages。



![](img/80e87b75f632c1213742c31f7d3f48c8_41.png)

That's not too easy to look at， so it's often better to just put into a loop like I have here。



![](img/80e87b75f632c1213742c31f7d3f48c8_43.png)

And this is the memory object， this is the very most basic memory object that Langching gives you。

 we'll see in the next section we can create some of our own more advanced messaging strategies where we either summarize or we truncate after a certain window。

😡。

![](img/80e87b75f632c1213742c31f7d3f48c8_45.png)

Thank you for watching this video and if this is usual， please smash the like button as they say。

 and please subscribe to the channel that way you can see all the other projects that I'm working on in artificial intelligence。

