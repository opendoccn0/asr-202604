# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p58-Lecture-58---语音转文本--BV1iyPDzFENA_p58-

Okay， continuing on with speech applications and open AI， We just look at using text to speech。 Now。

 let's flip it。 and we're going to go speech to text。 So it's going to listen to me。

 and it is going to transcribe what I'm saying。Now， this is all very dependent on open AI。

 I'm not using Langcha or anything like that that would make this more widely compatible。



![](img/fa08f03ca9f0723264caefd42d35094f_1.png)

So I'm gonna to assume you have an open AI API key。In your。

 which I just granted access to in your keys like you have here。In Google Coab。

 I'm also assuming that you're running this because we're going to do some special things to be able to record voice right from。

😊，Right from Google Collab， which I'll be the first to admit， chatt EptT actually helped code。

So it is installing all of that。Stuff。And we are using the technique described here just to give credit where credit is due for recording audio in Google Collab and we're basically using a JavaScript technique and I am using this together with some code generatedrated by。

Chat EptT。 So here you'll see this is the this is the。

The JavaScript code that is going to actually make use of the microphone。

🤧That the browser has access to。 And it's going to actually record it。 I am not big on jascript。 I。

 I code enough of it to be， to be dangerous， certainly。 But when you get into all the promises。

 awaits and。🤧。Just the very single threaded sort of nature of JavaScript that is。

I honestly find the whole thing of promise is probably my least favorite part。Of。Of JavaScriptscript。

 I promise you， I don't like promises。So now this is the code that will make use of that and actually record。

So I'm going to run that， did I run this， No I did not， that's how you get yourself in trouble。

And what we're going to do now is I'm going to say record。

 I'm going to tell it to record and we're going to record five seconds。 Now。

 the problem with this is if I wanted to write this more sophisticated， I would detect maybe a pause。

 This gets actually really hard because you're how long of a pause do you wait for。

 You don't want to interrupt the user when they're still speaking。And eventually。

 they're moving towards fully streaming chat models where you can interrupt it。

 you can continue just like how humans communicate， sometimes rudely with each other。

 So let's go and run this。 It's going to give me five seconds to speak。 and I am going to do this。



![](img/fa08f03ca9f0723264caefd42d35094f_3.png)

Okay， now this part， I need to explain a little bit is saying this is requesting browser permissions。

 we will accept that。

![](img/fa08f03ca9f0723264caefd42d35094f_5.png)

And it says now it's recording four or five seconds。

 sometimes this doesn't work and if it seems to be going just endlessly， you will have to stop this。

 so let's just see what happens。Okay， we do have to stop it。

 It's kind of consistent that the Mac makes exactly the same error too， so let's go and run it。

And now you get a slightly different one and we are going to allow。

Now I believe it is truly recording， so let's see what it does， it'll probably cut me off。Okay， good。

Now I believe it is truly recording， so let's see what it does probably。All right。

 so there you heard it a record and it actually cut me off and you can see。

Down here that we're going to now transcribe it。So we are going to open that same audio file that we saved it as recorded audio。

 you could keep it completely in memory if you like to as well， but this is getting that file。

 we are going to open it and we're going to transcribe it。Now I believe it's truly recording， bh。

 blah， blah， that's what I was saying。I like how to， when it interrupts you on a sentence。

 although that was mine， it assumes that you have ended that sentence and puts a period。

Let's's do another one， so I am going to do one where I'm going。Switch， not really switch my voice。

 I'm going to basically have Nova。Say what I said and it'll do that sos let's go ahead and do that what we're going to do is we're going to generate the text so this gets the transcribe and then I've got this other function called speakak text。

Where whatever one of these that we created will actually。We'll actually do that。

 so this is just generating the audio of the text and this is going to speak it。

 The transcribe code is a little bit higher， so let's let's run this。Okay。

 repeat what I am saying now， computer， it's recording， I hope is it yep？Okay。

 repeat what I'm saying now， computer。And obviously， this is just text。Going on in there。

 so let let me put some emotion into this is。Oh my gosh， what are you doing Wait， no stop。

Let's see what that does。Oh my gosh。 what are you doing， Wait， no， stop。

So she puts what she thinks is the emotion in there I said， oh my gosh。

 what are you doing like really， really bored and。Obviously， it's just going voice to text。

 so any emotion， all that sort of information is basically lost in there。



![](img/fa08f03ca9f0723264caefd42d35094f_7.png)

So all right， you have seen how to take text to or。Text to speech in the previous video。

 this video showed you how to do the other way around where you take spoken word， turn it into text。

You'll want to check out the next video where we wrap this up together and we produce a chat application。

Thank you for watching this video and please subscribe to the channel and give it a like if this was helpful。

 thank you very much。