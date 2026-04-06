# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p59-Lecture-59---语音交互聊天机器人--BV1iyPDzFENA_p59-

Allright， continuing and our speech open AI part， let's go ahead and we're going to build a speech bo so previously we saw how to do text to speech then we saw speech to text now we're going to combine those two and we're going to create a bot and then finally we'll conclude it with just talking about some future directions in generative AI。

The following code you need to run， This is very open AI specific。

 so you won't be able to run it on other LLMs or other chat speech models。



![](img/b8ea2c9946ba6408e9e0ebc92c87780e_1.png)

![](img/b8ea2c9946ba6408e9e0ebc92c87780e_2.png)

This assumes that you have your open AI key in your keys section。

 and it's going to install everything that it needs。We can go ahead and fast forward through that。

So here we're creating a speech spot Now this is code that we had before。

 so I'm not going to explain it greatly， but this is just a class that I created that abstracts a lot about what you need to do to create a。

A chatbot， a text chatbot。I did make some changes to it， though up here。



![](img/b8ea2c9946ba6408e9e0ebc92c87780e_4.png)

I say you are a helpful assistant， do not use Markdown， normally I want Markdown now I don't。

 because Markdown is not going to be spoken well， just regular text。

 limit your response to just a few sentences。Sometimes chat GT really likes to throw a wall of text at。

 and that is a little annoying when you。When it's going to be speaking， everything。

So it'll go into a monologue if you're not careful。

If the user says something that indicates that they wish to end the chat， just return by。

No quotes so that I can end the loop。This is really useful because this would be difficult to program。

 you'd have to look for buy， goodbye， all these kind of things， but this helps it to stop。

And then the chat bot， if you probably saw this before， I have converse， I have chat。

 converse actually prints everything out on nice chat is what we're using here。

 It's just going to return it， We can dump the chat memory because it does keep memory we can clear it。

 we can undo the last thing that we said to it， or we can regenerate what it's said to us last。

And then we can also save and load the chat history。

So if you've made real good friends with your chatbot。

 you can save its memory so that it doesn't cease to exist when you close down the program。

Model is G 40 many。And let's just go ahead and run it just a test to see that the chatbot is indeed functional。

 at least at a text level before we do anything fancy Nice to meet you， Jeff。

 how can I assist you today？So now what we're going to do is I am creating this record method。

 we saw this before， this is just basically a fancy way to record audio while you're still in collabab。

It's basically using JavaScript to do that。Got some other functions that I give you。

 there's generate text， so this。Basically you give it the text it generate the audio and then you can actually speak the text and you'll notice I get a whole lot more fancy here about how I speak this text than in previous ones I have to admit I use ChatCT to generate this code for me but this works with Google Coab the trick here is when you say speak something。

It is synchronous with a chatbot， you don't want it to immediately just throw out what it's going to say and start running into the background because it'll actually be listening to itself and it'll start talking to itself。

 it's really pretty funny。So we don't want that to happen。

 that happened a lot when I was debugging this code。And yeah。

 you've got the record like we had before， so that just records。Using JavaScript。

 it records the microphone。And then we transcribe the audio。

 this takes what we've spoken and turns it into text。

 so I think I already in that doesn't hurt to run it again， those are all defined。

Now this is the chat bot， notice it's in a loop until it says until we say by。

 now I can say by to trigger or like I showed you in that system prompt。

 if I say something similar to it to tell it to stop， it will stop。

And we'll look at an example of that。And then it goes in a loop， it prints out what the human says。

 it prints out what the AI said and here you can see a conversation I was having with it before。

 I don't think it actually stores these， does it Oh it does okay？So let's。

 that was from my previous conversation when I was creating it， let's go ahead and run this。

I'm doing well。 Thank you。 How can I assist you today。Okay， it's recording now hi， my name is Jeff。

Oh， it's in that endless loopy kind of thing， you've got to stop it。And then。Run it。Okay， hi。

 my name is Jeff， how are you？I'm doing well， Jeff， how can I assist you today？

I want to know how much longer it's going to be until AI takes over the planet。

The timeline for AI taking over the planet is highly speculative and varies widely among experts。

 Many believe that while AI will continue to advance and play a significant role in society。

 a complete takeover is unlikely in the foreseeable future。

 It's more about collaboration between humans and AI。Goodbye， I'm done talking。Byai。All right。

 it's done， bye。

![](img/b8ea2c9946ba6408e9e0ebc92c87780e_6.png)

So there you see we were able to。We were able to talk to it and it responded back and forth。

 so this is this is a coab one if you wanted to do this say in JavaScript or is a cell phone app or something like that。

 obviously you would have to do a lot of platform specific coding but this this really just gets you started。

So thank you for watching the video and if you please like and subscribe all that usual YouTube stuff and。

Thanks for watching， definitely subscribe so you can see future projects that I work on with this。

