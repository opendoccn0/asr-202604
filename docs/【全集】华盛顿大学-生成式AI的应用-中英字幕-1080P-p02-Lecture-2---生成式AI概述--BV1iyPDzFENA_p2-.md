# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p02-Lecture-2---生成式AI概述--BV1iyPDzFENA_p2-

Welcome to applications of generative AI at Washington University。

 We're going continue with our introduction to generative AI。

 I'll start by showing you some of the information actually from part1 and then go right into part2 which is the primary purpose of this video so I'm going to go ahead and open this in coab Most of these modules that I give you are all of them have an open and coab button at the top。

 you are looking at it right now in Github and you can't actually run the code or change the code directly in Github but if you open in coab。

 you will go into coabab like you see here now there's several levels that you can purchase of coab it's free and everything that we're going do in this course absolutely you should be able to get through with the free version because the majority of what we're going to run。

 we're going to actually send off to another cloud provider open AI and in the next part you'll see。

😊。

![](img/81c848e2ed7f0ec5ac938b30b3e68f42_1.png)

How to register for an open AI account and use it inside of coab You'll see this code at the top of every single one of these。

 And just like any Python code， you can actually click and run it things like coab pro plus which I have I pay a monthly fee for that and that basically gives me additional GPUus and other things that I can use which you do not need for this course。

 you can certainly use just the free version generative AI has been around for a while。

 but like many things， it just now came into into being in the last couple of years。

 mainly the text totext models where you can go to something like chat GT you can ask it to do your homework。

 whatever， which is perfectly fine for this course and it will it will give you something back generative AI is AI that generates obviously So if you took my other course。

 some of you may even be taking that simultaneously。Of this where I teach you about deep learning。

 a deep learning model is something that accepts some number of inputs and then outputs something generative AI is just running that sort of a thing in a loop where it's constantly predicting the next letter or the next token as you are getting a response to whatever it is that you put into it We will make use of Python for this course。

 Python has a long route in artificial intelligence and deep learning。

 which generative AI is very much based on deep learning。

 The two major players there are Tensorflowlow and Pytorch I have a completely separate class on on Pytorch where we do need to use deep learning we will primarily use Pytorch tokens and keys So there's a number of different tokens that you will deal with in this course these are textual sort of numbers and and it's something that I。

Identifies you so your homework submission API key。

 you will get that email to you and that is how you submit your assignments in this course。

 That's really just if you're at Washington University if you're following this course through the internet you won't be able to use those。

 but for those of you in the class I will the first night of class。

 I will show you how to submit assignment1。 There's also a hugging face key。 this is free。

 you'll sign up for that later in the course when you need it。

 you don't need it initially the open AI key， you will need immediately because that is that is how we actually run the generative AIs we'll see how to run text2 text models locally on your computer that can actually be done with some of the the newer and more personsimonious I mean more smaller kind of models。

7 and8 billion parameter models can certainly be ran on your on your computer。

And you can run this code if you want to check your Python installation。

 you can install all of this onto your local computer and run it from a Mac or Windows computer just fine。

 I will suggest for the course that you make use of Google Coab and certainly the free version of Google coab is more than sufficient So let's look at just an overview of generative AI and particularly the parts of generative AI that we will cover in this course textex to text models are really what people often think of with this。

 This is where you give a text text comes back a good example of that is chat G。😊。



![](img/81c848e2ed7f0ec5ac938b30b3e68f42_3.png)

So this course will you don't really have to use chatt ET itself for this course。

 it is certainly very helpful and it will help you on the assignments for sure。

 so you may you'll probably want to take a look at chatt ET just to use together with the course。

 however， what we're going to use is the underlying model that Chat ET is built upon。

 which is the GPT40 model。So we will will use GPT 40 and a variant called GPT 40 mini quite a bit through this course Now as you watch this video in the future this is something I will probably change as new versions come out it probably won't be chatGT40 and 40 mini but you'll see the course material updated to use whatever the latest versions of those models are because often the newer models come out and not only are they better they're faster so you always want faster often faster and also cheaper。

 less expensive so here I am making use of chatt GT4 I like that you can actually give it a writing style when you are having it compose text for you so I will often tell it write in active voice and I'll give it some other some other things just to just so that if I generate a paragraph today。

Generate a paragraph a few months from now it looks like they're at least halfway in the same writing style Now what underlying technology is this making use of it's using something called a transformer and a transformer is a type of deep neural network layer so this can this is used as a part of a bigger neural network these large language models that you use will have layers and layers and layers of these and the more that they have that's how you get these 400 billion parameter type models that they that they talk about or a very smaller one like a 7 or8 billion parameter it's just how many of these that have and like how many heads and other things they have configured them to have。



![](img/81c848e2ed7f0ec5ac938b30b3e68f42_5.png)

So Transformer takes its inputs。And it encodes， you see this kind of sine wave there。

 It encodes that sine wave just to give it context so that it knows kind of where。

 where it's at in in that sequence as things go into it。 And it uses attention。

 attention is all you need。 That's a very famous paper that I I believe I have linked and cited in there。

 But attention basically causes it to not pay as much attention to different parts of the text as as others。

 And this basically creates sort of a。Interstate that that that it builds up and then the decoder side。

 this was the encoder we were looking at， actually forms the output， one character at a time。

 It's constantly going through this process as it generates another major。

 major area of this is the text to image models。 These are pretty pretty amazing。

 here I am telling it a square image of a student studying generative AI You want to tell us square or wide so that knows the general format that you're that you're looking for。

 So you can see the student here drinking coffee， Yeah。

 that cup of coffee is the most important thing in this study session。 But secondarily。

 he's using a book。😊。

![](img/81c848e2ed7f0ec5ac938b30b3e68f42_7.png)

![](img/81c848e2ed7f0ec5ac938b30b3e68f42_8.png)

And he is looking at all these amazing diagrams that I guess those are his notes。

 he's he's a very good note taker， I've always been impressed with people that use multiple colors and pens and stuff S as part of their note taking。

This will also， this also gives you a good example of something that's often discussed in in AI in generative AI in particular。

 If you look at the person that we generated， it is a Caucasian male I'd say maybe he's in his 20s。

 I't I don't know I'm very good very bad at at determining people's age for just by looking at them。

 you didn't tell it what gender， what race， what age that you wanted。

 So it's going to go by what is seen the most pictures of when you asked it to generate and that's called bias。

 So it does have a bias towards how the training data。

 the prevalence of things in its training data and that's that's a good example of it we generated 100 of these you would get。

You would get some variation there， certainly for sure。

 but always give it very precise instructions as far as what what you want。 Otherwise。

 it'll just make something up and surprise you。 Now， these images like this do not use transformers。

 There's multiple technologies at play here。 thing that's being used here is an auto encoder。



![](img/81c848e2ed7f0ec5ac938b30b3e68f42_10.png)

I go a bit deeper into auto encoders in my other course， which is on deep learning。

 But the thing that you will always notice with with the auto encodeder is this hourglass sort of a look in here。

 you have input coming in and it gets narrowed， narrowed。

 narrowed until it's finally just a small code that goes to the next part and then expands， expands。

 expands。 So it's kind of an encoder decoder sort of situation just like you had with a transformer andr would be here。

 decoder would be here。😊，And it basically compresses what you ask for into a small stream of numbers。

 And then this part learns to decode it。 And that's fundamentally how those images are actually generated。

s it's much more in depth than that。 But if you want to read all about that， look at the。



![](img/81c848e2ed7f0ec5ac938b30b3e68f42_12.png)

Academic papers on stable diffusion Thank you for watching this video and please subscribe to the channel keep up to date with all the other things that I do with AI beyond just the course and thank you for watching。

