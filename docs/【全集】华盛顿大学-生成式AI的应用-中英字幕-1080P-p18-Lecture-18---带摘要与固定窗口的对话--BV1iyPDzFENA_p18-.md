# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p18-Lecture-18---带摘要与固定窗口的对话--BV1iyPDzFENA_p18-

Now we're going to see how to use a summary and a fixed window。😡。

Messaging strategy would chat in Lang。So when you're just chatting with a large language model。

 it doesn't normally just remember what you've been discussing like you might take for granted with things like Chet EBT and others。

😡，It actually has to keep a history of what you've discussed and send that back into the prompt。

We're going to see how we can do this now with a summary in a fixed window。 In the last two parts。

 we saw other ways to do this where you just kind of kept this unbounded array of messages。 Now。

 what we're going to do is if it， if the messages get too long。

 we're going to go ahead and truncate them。 and if the messages。

Get too long and we're using the summarizer， then it'll summarize those using a large language model itself to actually produce that summary。

So let's go ahead and take a look at this。 I'm going to go ahead and open this in coabb。 All right。

 and I'm going to go and run this first part so that you can have this going in the background。

 I'm going to give you really three classes in this。 These are not standard Lng chain classes。

 Lang chain remove the ability to do fixed window messaging and summarization in the latest version because they're leaving this really。

 they view it as application specific。 So they are not providing this。

 I provide you these three classes。

![](img/14ee8ecac654f90d647296e51bd21a5e_1.png)

![](img/14ee8ecac654f90d647296e51bd21a5e_2.png)

And part of the reason they don't provide it is you can very easily use， say。

 chat EptT or one of the other large language models just to write these。

 That is exactly what I did in this case。 these three classes were generated from prompts of mine。

Just describing exactly what I wanted to do so。The first one is just passed through。

 It's like we had in the previous part。 It's just going to build up a longer and longer array of messages。

 And then at some point， it's going to just。A out because it's going to have too much data。

We can also specify a fixed window messaging strategy and we'll see that after that it exceeds that number。

 it just starts throwing things away and then we'll see a summarization message strategy。

 This is where instead of just throwing it away it keeps a summary so we'll see that I'm able to basically just put it in a loop and give it a lot of information and that causes it to。

Basically， forget some of the earlier things that I told it， even though they were important。

 The third， the summarization， it won't forget those things from the beginning because it will still consider them important。

 andll they'll find a way into the summary。 especially if you tell it that they are important。

 So we're going to create a number of classes here to implement this。

 This is just the base messaging strategy。 This is what the others will extend from。

And it is using a lang chain in memory chat history that it's sort of。Based on。

So we have ways to add messages and to add the AI and to add the user messages as well。

 because you want to keep track of both sides of that conversation。

 This is the very first one that we create。 This is the pass through。

 This works exactly as we saw before。 you can see this class really does nothing。

 It just it just passes it on to the previous in memory。

Messaging strategy that we saw in the previous part。 Now， for the the fixed window 1。

 we're going to have a window size， and we are。Going to。Implement it here。

 so this is the fixed window1。 you can see it defaults to 12 messages。

And this is how it basically enforces it， it trims it in place as it's being called。And again。

 this is all my own creation， well， my own prompt that I had。I had。Chatchi Beati created for me。

But this basically gives you a windowed。Chat history， if you needed something more complicated。

 maybe a window and summarization。 Are you wanted your own specific type of summarization。

 That's part of why they remove these classes from Lang chain as you can simply have chattyptt create them for you or any other like cloud code or cursor。

 this class that we can make use of here。It will。 it implements the window before。

 but when the window exceeds， it is going to。Start to summarize and that summary will be very useful so that it doesn't forget important details of information。

This is implemented in largely the same way。I created this basically。

 just by describing it and having。ChyPT created it， but you'll see that it starts with。

The system message， just like dislike like before and then continues with human messages going on。

 It makes sure to insert your。Previous history， which includes a summary into。Your context window。

 we are keeping track of the three different types of messaging strategy that we have that way we can select them as needed。

And this is the this is similar to what we had before， but this is the。

The base class that implements all of these so let's see how to actually use them if I run this and I use the simple conversation like I did before。

 it is going to default to the basic message strategy that doesn't have a window。

So I'm able to give it just the usual conversation and it。

It's a little philosophical when I ask it who， who I am there， but it。

That was largely just what we had before proving that it can still do that This is the test。

 the the history。And the overflow， because the trunk craving。So here you can see， I say， okay。

 let me introduce myself。 My name is Jeff。 You have one job。

 And remember that my favorite color is blue and。😊，It's going to。

 I'm going to also ask it if it remembered my name and if it remembered my favorite color。

And then what I do is I loop through。And I put in。20。

 just additional prompts where I'm having to memorize random dates that I create here。

And what happens is it。Pretty well。 I mean， this goes on for a bit。 If pretty girl remembers。

 But then when I'm asking it what my favorite color is at the end。

 it has forgotten because enough stuff has been pushed into that array stack that it no longer。

Remembers what you were talking to it about， so it failed， it's one job。

We can also display the history like you see here。😊，So now we're going to test the summarizing one。

We're going to see that it is able so you can see here I started up with the strategy。Of summarizing。

That she can see here。I keep the last eight and the trigger length is 16 at which it's going to start to summarize。

So here you can see I。I hitd it with all the random dates before， just like we did before。

But now it is able to remember my favorite color。So because it's summarizing。

 it's not just throwing the old information off， it is actually。Using the summary。

 using the large language model itself to summarize， and it knows， oh， okay。

 I'm specifically saying it's important to know what the favorite color is。

 so it's going to remember that。We can also display the summary that it's keeping internally just so we can see kind of how it's working。



![](img/14ee8ecac654f90d647296e51bd21a5e_4.png)

All right， thank you for watching this video， this shows you how you can now summarize and truncate messages now that Lnching doesn't really support this directly。

 you can create your own classes and provide these as chat memory。Thank you for watching and。

And if this video is useful， please hit the like button and also subscribe so that you can stay up to date on all of my other projects and this class。

