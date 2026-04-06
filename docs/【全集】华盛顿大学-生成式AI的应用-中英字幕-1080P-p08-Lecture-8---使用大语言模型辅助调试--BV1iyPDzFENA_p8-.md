# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p08-Lecture-8---使用大语言模型辅助调试--BV1iyPDzFENA_p8-

You can use LMs to help you debug， they are really， really good for this。

What you'll often want to do is just take the error message output that you get like if you're using pieytorrch and you have not gotten a like a tensor mismatch thing where it's just telling you the shape of this going into that just doesn't match and boom you're dead。

You're a very lucky person because I get those all the time and those plague the students very often of my other class that I teach。

 which is applications of deep neural networks with with pietorrch so in this。😊，Part。

 we're going to take a look at how you might use。A large language model to help you debug。

 So I am going to go ahead and run this part and just get loaded。

 You need to have your open AI API key defined。 I recommend putting that in secrets， if you're using。

Google Collab， okay。That's good to go。So what we're going to do here is we're going to use the conversation agent that we did before and again。

 you can， if you want to， you can certainly use the playground。

 put your system prompt in for any coding standards or the things that you want。



![](img/44abd04aec3a94c9472f7bab6f078537_1.png)

And you can request the code generation here The problem that' will happen here。

 though is the code generation doesn't tend to format as nicely now going to chat EptT itself。

 it does work quite well。

![](img/44abd04aec3a94c9472f7bab6f078537_3.png)

So I am going to run this Okay， it's defined our conversational and we're going to do a buggy pi approximate to the value pi。

 you're basically think of a dartboard on the wall on a perfectly square wall where the circle is in set inside of that。

And you throw darts Well the ratio of how many darts go into the bullseye versus outside of it that lets you know pi and the more darts you throw the better of an approximation you get and that's what we're going to do so I create this and I am going use X range and X range if you've ever taken old Python code that was written for Python 2 and tried to run in Python 3。

 you've probably seen X range X range used to be a really efficient way to do range。

 it's simply not needed anymore and it will give you an error。So if you run this。

 it's going to even say name error。X range is not defined。So when I'm using LL Ms to help me debug。

 what I will often do is just go in， copy this error and。

And put it right into the prompt so that we can ask it about it。

I am trying to debug the following code。 This is the prompt that I usually use for this。

 I give it the code that I'm trying to debug。 Sometimes you can just give it the error message and itll it'll give you advice。

 But if you give it your code， it's going to actually modify your code。For you。

 And I actually introduced another bug into this that I didn't even really。

 So here we put in this conversation。 This is the complete prompt。

 and it says it looks like you're using Python 3 where X range has been replaced I range。

 There's also a mistake in your condition to check the point is inside the circle。

 I put in a second bug there。 I thought I was going to do this in two steps。

 but the LOms are really smart。 It knows what I'm trying to do。

 and it also fixes fixes other bugs that it found。 So it fixes both both both bugs。

 there was an error in my in my formula。 and it gives me some notes and it it basically from that prompt that I put together。

 It is able to fix not only the bug that I had， but the hidden bug that we were that I was going show you。

😊，Either as an example of how it found both of them or as a secondary part of the conversation。

Then we can test the code and the appromator now properly approximates pi23。

14 and so on and so on so it's quite good for that。

Another thing that it can be very useful for is if you're looking at complicated code that you just do not understand initially。

 you can。Ask for it to explain the code。 So here I give it some code and I ask you to explain it。

 So if you， as you take my class， you'll see that I give you a submit function。

 and this is actually the old version of my submit function。

 But the before I had its support multiple courses。But nonetheless。

 this is a somewhat complicated function， there's a lot going on in here。And。I basically。

Tell it to take this function and explain it。 And it gives you a nice response。

 It tells you it's doing， it's doing imports， source source file validation。

 encoding the source file， data handling H request and it。It takes it。

So it gives you kind of an overview of how each of these pieces was actually working for this particular function。

 It doesn't seem to understand exactly what it's for。

 I mean this function is basically what you use in this course to submit your assignments。

 but it does figure out that basically I am taking Python source code onm base 64 encoding it so that's it's like a encoding format that I can send it nicely over HTTP and I do the same thing with your output and then my program that is running on the other side that you don't see it's not this code。

Basically， checks it and let you know if you， if you're gonna to do well when I actually go to grade these for real。

 So it's kind of an auto grader。 Alright， thank you for watching this video and please subscribe to the channel and give it a like if this was helpful for you。

 Thank you very much。😊。

![](img/44abd04aec3a94c9472f7bab6f078537_5.png)