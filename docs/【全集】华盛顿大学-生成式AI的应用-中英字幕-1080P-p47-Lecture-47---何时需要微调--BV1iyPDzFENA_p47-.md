# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p47-Lecture-47---何时需要微调--BV1iyPDzFENA_p47-

Let's take a look at fine tuning， so fine tuning。Is a way that you can actually update the foundation model that you are training。

Well， you are training it while you're， while you're updating it。 So now for the first time。

 you're actually changing the foundation model。 You're creating a new model that is based on the foundation model。

And that is going to be what you're going to use Now， this is more。

This kind of has more cost up front than， say， Ra， which we've looked at before。

 What I mean by more cost upfront is the fact that you are now。 I mean， Ra。

 you're loading everything into the prompt that might be。Beenicial to it。

 you're searching through a body of knowledge。And you are finding the chunks that are close enough to the prompt and that you decide to include them。

The problem there is your prompt gets much， much bigger and your build as you go based on that prompt。

So now you can get into fine tuning where you have to pay for training up front。

 and that training can get quite expensive， depending on how much you're actually training training it on。

 But your prompts will probably need will now can become much much smaller。

 You might not even need to use Ra。 You just train it on all of the data that you have available。

 You have to generate all of the prompts for that。 And we'll see that in a moment。

 because that's that's one of the aspects。 Certainly of this。

 Are you going to use some sort of a tool to take a large block of text and generate prompts for it。

 Or are you going to。Very， very much fine tune those prompts that you're going to train it on。

So we have the prompting guide or the fine tuning guide that is provided here from Open AI。

 I do recommend that you take a look at this。 This gives you the most。

Up to date information once it eventually loads on。On how to， how to do this， Oh it's。



![](img/7654e005f78ce3cf075b8c0fd5c1e672_1.png)

I don't know why they do that。But it。ThisThis is a very thorough guide that tells you all of the pros and cons how to calculate the costs。

 everything。I'm not going to reproduce this this document in my others。

 I'm going to take you through some of the highlights of this so that we can so fine tuning can give you higher quality results than can be achieved by simple prompting。



![](img/7654e005f78ce3cf075b8c0fd5c1e672_3.png)

Prompting alone， you can't。Completely changed the tone， so to speak， of the large language model。

The example that I'm going to show you here is an example that comes from open AI that shows you how to how to teach it to be sarcastic。

 so when you tell it， when you ask it，What is the capital of France it will tell you？

Itll tell you Paris， who doesn't know that or something like that。

 so itll be it changes the tone entirely。So if you're trying to do something entertainment wise for this。

 like I saw there's there's a popular site called Yolando， where they。

 they create all these chatbots for all different kinds of historic people and and others， I mean。

Ylando has some slightly slightly sketchy uses out there。 But the thing is。

 if you're like there's Game of Thrones characters on there。

 And if I want to talk to John Snow or I want to talk to Dennerri。 So one of them。

 they all sound basically the same。 They have different knowledge that they're pulling from。

 but their tone， their choice of words。 All of that sounds very。

 very similar because they're not fine tuning it。 You would truly have to take everything that John Snow had maybe said。

In the script， and then you could train it on it。 and it really would sound a lot like。

Like John Snow。 So let's look at this。 So some of the other things that you will want to use this for are。

 first of all， just style and tone。Structured output。

 So if there's a very specific structure that you want this coming out as not just Json。

 but a very specific JSson format。Fine tuning can be very good for that。

 you can completely fine tune it for whatever that output format that you want it to be is。

Tool calling， if you want to be calling very specific tools， very specific ways。

 you can fine tune that into the model as well。 Also agent use through function calling。

 If you want it calling Python functions， you can tune it for that。

 and it'll be very effective at calling your functions to augment what it is actually doing。 Now。

 it's important to consider the cost of this， because you're。

 you're going to deal with really two main costs， you're going to deal with a cost where。

Just training it。 So we running it through all the iterations。

 This is all happening up on the cloud because these weights are closed。 You can't just download。

GP T 40 and expect to be able to train it。 Nor when once you fine tuned it， you can't download it。

 You don't really own it。 It's sort of just held for you so that you can。You can access it。

 so the training that costs money。And then when when you want to actually infer from it or infferencing where you send it props and get your response back。

🤧。That also costs money because inferencing always does cost money。

 but it costs more because it's not just G4。Oh， that's sitting out there。

 It's a special variant of it。 So they've got to keep your weights up in memory dealing with the inferences coming in。

 So it's more expensive， both training and as you use it。So certainly be aware of that。 Now。

 there is not a cost， at least currently for the weights that you train and you keep up there。

 So these new fine tune models that you have， you'll see that they you're not charged for those。

And we'll see that when you go through the G Ui， they don't even give you a way to delete them。

 which is a little annoying to me。 But it's， it's how they work。

 And they're not charging new anything for them。 So I guess that's the。That's the argument there。

So another thing that is very important to think about is what does the what does the structure look like for this。

 This is very much supervised training because you're giving it an input prompt and what you expect the output prompt to be。

So here is an example of what this actually looks like。 This is a Json L file。

 So Json L is just Json， except that it's， it's lying based。 So each line in your training file is。

Is a separate JsonN sequence。 If you were to do this pure Json。

 these would all be elements in a list， but that's not how open AI wants it。 They want Json L。

So here you can see examples， and this comes from open AI。

 You always put in what the system prompt is， or at least what you expect the system prompt to be for this。

 You want to set the system prompt to something pretty similar to what you have here。

 Otherwise it may or may not work。Because if you don't change the system prompt。

 it's getting contradictory information。It's the normal system prompt says you are a helpful agent to answer questions。

 Helpful agent。 Well， here we're saying that Merv is a factual chatbo。

 So tell the truth that is also sarcastic。 So it's kind of mean。

What is the capital of France is what the user might ask。

 And then the assistant would answer Paris as if everyone doesn't know that already。

Who wrote Rome on Juliet， Oh， just some guy named William Shakespeare ever heard of him。

How far is the moon from the Earth？Around that give or take a few like it really matters。

So that's kind of a mean chat bo。 This is open AIs example， not mine。 and then we talk about costs。

 which I already kind of kind of covered the costs of these change a lot and the cost of using these large language models。

 has dropped substantially just in the last couple of years。

 which is all they've really been available in the cloud。 So they。

You've got deflation going on there where basically these are getting cheaper and cheaper to use。



![](img/7654e005f78ce3cf075b8c0fd5c1e672_5.png)

So that's this video。 We're going to continue with this in the next one where we start to make use of it through the console in the platform in open AI。

 and then after that， we'll see how to do this in code and continue along there so thank you for watching this video and please subscribe so that you don't miss the rest of this class and。

Click smashm the like button if this was helpful to you。Thank you very much。

