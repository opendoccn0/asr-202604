# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p57-Lecture-57---文本转语音--BV1iyPDzFENA_p57-

So continuing on word with speech applications and Open AI， let's have a look at text to speech。

The link to this code is in the description， so let's go ahead and run this part。

 This is very this code that I'm doing here。

![](img/1075bbc9390889ea9a6625473a5a851d_1.png)

![](img/1075bbc9390889ea9a6625473a5a851d_2.png)

Then I'm going to first open in coab。

![](img/1075bbc9390889ea9a6625473a5a851d_4.png)

This code that I'm using here is very open AI specific。

 I'm not using L chain because this is speech and text。

 We will use a little bit of Lng chain when we build the chat bot， using。



![](img/1075bbc9390889ea9a6625473a5a851d_6.png)

![](img/1075bbc9390889ea9a6625473a5a851d_7.png)

Text to speech and speech to text。 So I'm going to assume you have your open AI key in the keys section and collab。

 like is common for this， this tool。 And we're going to install the necessary。



![](img/1075bbc9390889ea9a6625473a5a851d_9.png)

Stop， now I do have line chain in here， even though we're not using it。

 but this is just primarily what we've been working with up to this time。

 So I will leave that in there。 T to speech。 That is where you take text and you render it as。



![](img/1075bbc9390889ea9a6625473a5a851d_11.png)

![](img/1075bbc9390889ea9a6625473a5a851d_12.png)

As speech， while that's installing。 Well， we'll talk about this。 There's a， there's a number of。



![](img/1075bbc9390889ea9a6625473a5a851d_14.png)

Voices that it gives you access to there's alloy， which is sort of the default one。

 it's kind of a neutral I don't。Know that it's particularly strongly male or female。

 and then they give you a variety of male and female voices of。Of different type。

 there are two models that you can deal with。 There's the TTS1 and then TTS1 HD HD is a little bit slower。

 but it gives you better sounding speech。 Now， often you're interacting with somebody who is who is talking to you。

 so you do want to you might want to use the faster one when you're in a actual chat situation just so that your responses can be relatively quick。



![](img/1075bbc9390889ea9a6625473a5a851d_16.png)

![](img/1075bbc9390889ea9a6625473a5a851d_17.png)

Here you'll see that it says I'm one of the open AI voices。 How can I help you。

 This is really all you have to do。 You're specifying TtS1。

 You could put high def in there if you wanted to， and we're going to use alloy。 So it generated it。

 The audio data isn't here。 Now， it's not speaking it yet。 You'll hear that in a second。 Hello there。

 I am one of the open AI chat voices。 How are you。

![](img/1075bbc9390889ea9a6625473a5a851d_19.png)

![](img/1075bbc9390889ea9a6625473a5a851d_20.png)

So that's alloy which is apparently neither a male nor female voice， you can also store it to a file。

 can then basically download it and you can play it locally we won't go through that it's an MP3 file it would be easy enough for you to play it。



![](img/1075bbc9390889ea9a6625473a5a851d_22.png)

![](img/1075bbc9390889ea9a6625473a5a851d_23.png)

![](img/1075bbc9390889ea9a6625473a5a851d_24.png)

So you can see this is really pretty simple， you don't need to do a lot here you can basically say put this in and it renders it for you now the thing is you do need an internet connection if you don't have an internet connection available like Alexa is actually quite useless when there's no internet around she can't even tell you what time it is。



![](img/1075bbc9390889ea9a6625473a5a851d_26.png)

![](img/1075bbc9390889ea9a6625473a5a851d_27.png)

![](img/1075bbc9390889ea9a6625473a5a851d_28.png)

So clearly， all of her speech recognition is occurring in the cloud。

 as is the case with the applications you would develop with this。



![](img/1075bbc9390889ea9a6625473a5a851d_30.png)

So let let's do a multi voice sample， I'm going to loop through all of these voices so that you can hear what they all sound like。



![](img/1075bbc9390889ea9a6625473a5a851d_32.png)

And we're going to loop through them， and I'm going to say， hello。

 I am the alloy or Onyx or all these cute names that they have for their various voices。



![](img/1075bbc9390889ea9a6625473a5a851d_34.png)

And text to speech one。That is basically。Using not the higher def one， but the regular one。

 we're going to use pi du so that we can basically。



![](img/1075bbc9390889ea9a6625473a5a851d_36.png)

Link these together。 So we're going to get one audio sample that has a whole bunch of these。

 You could even create an audio sample that intermixed， say， between recorded speech from you。



![](img/1075bbc9390889ea9a6625473a5a851d_38.png)

And what it's saying。And then we， we get the combined thing and we， we output it。

 So let's go and run this。 We'll hear all of the voices。 Okay， it's generated it。

 So now let's play it。

![](img/1075bbc9390889ea9a6625473a5a851d_40.png)

Hello， hellello， I am the alloy voice。 Hello， I am the echo voice。 Hello， I am the fable voice。

 Hello， I am the Onyx voice。 Hello， I am the Nova voice。 Hello， I am the shimmer voice。😊。



![](img/1075bbc9390889ea9a6625473a5a851d_42.png)

So there youve you've heard all of them。 You can pick which one you like the best。

 Which one do you like the best。 Let me， let me know in the comments。 Then we can save the。

 the audio to， to a file。

![](img/1075bbc9390889ea9a6625473a5a851d_44.png)

![](img/1075bbc9390889ea9a6625473a5a851d_45.png)

And we can even download the file。 There's not a lot to this。 It's really fairly simple。

 You're saying the the voice in the。

![](img/1075bbc9390889ea9a6625473a5a851d_47.png)

That you want。There are a couple of standards for how you put emotion in and other things into here like you you could put a laugh or you could put say certain things with emphasis。

 so it does try to do some of that。 So like if I if I run this one。

 it'll say hello there and then we run it。

![](img/1075bbc9390889ea9a6625473a5a851d_49.png)

![](img/1075bbc9390889ea9a6625473a5a851d_50.png)

![](img/1075bbc9390889ea9a6625473a5a851d_51.png)

Hello there。 Hello there。 I am one of the open AI chat voices。 How are you。

 You can put other things in here， and it'll try to detect the emotion for you。 Unfortunately。

 I forget what it's called。 But there's a mark up language for how you and mark up this。

 and some of the other platforms do。Do support that， but。Let's see， oh my gosh。What。

The heck are you doing， and by the way， it will do profanity if you ask it to。

I really don't want to get my video demonmanetized， so let's not do profanity。And then let's say， oh。

 I am okay now， actually kind of bored。Like you're probably bored with my video by this point。

 are you let me down in the comments， so let's run this。And see if it puts。

 usually it does put some emotion in there， then it detects。Oh my gosh。 What the heck are you doing。

 Oh， I am okay now。 Accutly kind of bored。So that's a little bit maybe there。

 It's not at least like the very monotone。诶。Versions of computer voices that we used to have。 Like。

 I don't know if anybody's watched war games， but shall we play a game。

 I remember that video or that that movie from from a long time ago now at， at this point。

 But anyway， that's the video。 So please like and subscribe。 And thank you for watching。😊。



![](img/1075bbc9390889ea9a6625473a5a851d_53.png)