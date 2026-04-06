# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p35-Lecture-35---轻量级大语言模型--BV1iyPDzFENA_p35-

You can run large language models actually from your laptop。

 and we're going to look at that in this part。 So so you' you have a kggle assignment。

 That's what this module is about， you will see that you're able to in the next part to run a large language model from inside of kle。

 Now when I call them large language models。 these are actually an oxymoron。

 they're a small large language models。 So theyre they may have started out as a large language model。

 but due to other。Other processes have either been trained to be smaller。

 either they started small or other techniques， pruning other term created them。

So we are going to utilize something called。Lm studio。This notebook for part three。

 you'll notice this book is not designed to run in coab。

Because I think you can potentially start a large language model inside of Collab。

 but that's not really the point here。So we're going to run this code。

 if we run this part right here， which doesn't do a whole lot for us。

 it just says not using coab basically because this exception was thrown， so it knows that we're not。

Now there's a variety of small， large language models that you can run in the general sense。

 there's things like mistel， which you'll probably want to take a look at。

 but mystrel is actually the LLM itself。 You can use mystrel through these three and others as well。

 If you're on a Mac， you probably want to look at Oama。

That is a command line tool that you can run on the Mac。

 I'm not going to demonstrate it because I'm actually on a Windows computer for this recording。

But it's， it's not too terribly difficult to set up。 There's Lm Studio。

 which runs on Mac and Windows。 So we're going to look at Lm studio。 And then there's G for all。

 which。Allows you to run GPT models actually on your local computer。So if we look at LM Studio。

 which is a free download。

![](img/ef5047614921ee5e056baa4370c388b5_1.png)

You can see basically I was here searching for Mistrel and it gives you you can download these LLMs into your local environment so like if you go to here this is where you can chat with it now I have not yet loaded a model so you need to pick a model to load and the model that that I chose here is is Mistrel。

It's a very famous， a small large language model， it's a 7 B， so 7 billion parameters。

And then there's other。Encodings， other， other types of these models。

 This is a whole area unto itself。 is the small， large， large language models。

 different tunings that they can do to make them run in smaller and smaller。

Session and small footprints， basically。So we're going to load this one and is going it takes 3。

08 gigabytes on your disk。And it loads the model。 This computer has about 32 GB Ram。

 So more than enough to pull that model completely into Ram。 And then you can ask it thing。

 So I asked it something up there。 I can。 And this is then continuing the conversation。 So I can say。

 are you sure。 So yeah， it's like， I am sure。And I don't know， I can gas light it。

 it doesn't know what the data is， I could say， well， I'm actually running it。10。

000 years in the future， I don't know， I could do Buck Rogers and basically that's。A old。

 old television series I used to watch， but I think Chicago no longer existed， so I don't know。

 I could gaslight it see if it would believe me。So anyway， we have that ability。

And it's loaded and you can continue to chat with it。

 It gives you a lot of things like the open AI playground that we saw you can certainly specify the system prompt and other。

 you can even define multiple presets if you want to use different system prompts。

And they do have a playground that I have actually not used their playground it it looks like they can do multimodal sessions。

 so I believe that lets you have multiple models talk to each other What I like to use is this session server。

So here we're going to use the mystrel， and then I am going to go ahead。And start the server。

You can see that the server is starting and of course the firewall is going to get involved in our business here。

 so I'm going to allow and you can see that it's up and it's running。

If I were to take one of these curl commands， I don't know if I have。

Curl available to me on this machine。I might not。Curl is just。Yeah， I do。 So curl is just a it's。

 it's a command that you can run on traditionally Linux。Linux machines and yeah。

 Microsoft being all worried about security， you're about to paste multiline code， be afraid。

 so I'm pasting it anyway。And it。Yeah， it。The curl works a lot better in non windows environments。

 I probably need to。Need to set something up， it's misparsing it and splitting it amongst two commands。

 that's why it's not working。But anyway， the servers up and running what we're going to do。

Is now access it。

![](img/ef5047614921ee5e056baa4370c388b5_3.png)

From a oh， and of course， the thing that I killed， to run it was my Jupiter notebook。

 Thats that's wonderful。 Okay， back in here， we'll go and run。

 I don't think this part's actually needed， but not， not using Google Colab。

 Now we're gonna run this part where it does Lang chain with Elm Studio。

 If you want to run it on a Mac with Ollama， that code works quite well。😊。



![](img/ef5047614921ee5e056baa4370c388b5_5.png)

So we're going to run this。 It's just saying hello world to the model。 And it you get a response。

 Can I assist you with anything， So this is really cool。 We're running a whole large language model。

 everything。😊，Just completely on this machine， this is completely。Completely private， so to speak。

 you're not sending what you're up up to the cloud and back。

 the other thing's kind of neat with LLM is you can download uncensored models。

 those will talk about anything that you want them to talk about。

 they don't have the safeguards built in。So I'll leave it to your imagination what you can use those for。

But that is。That is it well and actually uncensored models can have some practical use beyond the obvious。

 they are they are able to like if I remember writing a program that we were processing our own data。

 so it's data that we had permission to use and we were extracting birth dates from it。

On maybe three or four out of every 10，000 rows that we extracted the birth dates on。

 the large language model was like you shouldn't be accessing private information and it refused to do it so usually around 1% or so of those would air out。

And it's like， come on， just you have one job， just do it。If you use a uncensored model， it。

 it doesn't get upset about that。 or if you're， say you're writing a movie script and there's going to be violence and。

And romantic entanglements。You're certainly going to need to use an uncensored model because the normal models are' going to just be like。

 nope， can't do that。So certainly something else that you can do。



![](img/ef5047614921ee5e056baa4370c388b5_7.png)

By running these small large language models， so thank you for watching the video and please like and subscribe so that you don't miss any future videos。

 thank you very much。