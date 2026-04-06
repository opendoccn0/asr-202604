# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p19-Lecture-19---带持久化、回滚与再生的LangChain对话--BV1iyPDzFENA_p19-

We're going to continue on with the previous part and add more to our growing chat bot memory for Lng chain。

 Now， we're going to add persistence so that we can save the contents of the chat so that we might want to continue on with it later。

 We're going to show how to roll back the last one to or even more。😊，Chat。Things that you've told us。

 So if you told it something and you didn't like how that went， you can roll that back and try again。

You can also do regenerate， so you can tell it to regenerate whatever it last told you if you didn't like that。

 I'm going to go ahead and run this part of it。 So as we're running coab。

So that it is there and available。 What I do want to show you is this much longer chat。

Utility that I've created。 You'll see that I'm pulling it in here。

 And this is just a file that has the complete chat object there and available。

 You can see this file here。 There's， it's not gigantic， but there's a decent amount of code to it。

 I will tell you， I created this with chat Gpt。 I basically created a prompt that described everything that I wanted in terms of this overall chat utility。



![](img/16a287ad89d17822f0e504f3a7201d8b_1.png)

![](img/16a287ad89d17822f0e504f3a7201d8b_2.png)

With three different memory types， just a simple array。

The ability to truncate after a certain number of messages。 and then also a summarization。 So it's。

 it's got quite a few capabilities that I all described in the prompt and ChayPt was easily able to create that。

 So now that that's completely installed， it basically just pulled it into into coabab from Github。

 So we'll be able to then import that， which we'll see here in a second right here。

 you can simply import it。 And now it's available。😊。



![](img/16a287ad89d17822f0e504f3a7201d8b_4.png)

![](img/16a287ad89d17822f0e504f3a7201d8b_5.png)

![](img/16a287ad89d17822f0e504f3a7201d8b_6.png)

![](img/16a287ad89d17822f0e504f3a7201d8b_7.png)

So looking at just an example with a fixed window buffer memory。



![](img/16a287ad89d17822f0e504f3a7201d8b_9.png)

I use the u chat dot chat conversation。 so it's got a chat conversation in there。

 This replaces the simple conversation that we had before。

 So this is now a full ledged utility for chat。

![](img/16a287ad89d17822f0e504f3a7201d8b_11.png)

And then you can see here we actually。Create a second。 So we're creating a second one here。

 because we put this into its memory。 Now we can create a second one and we reload it。

 and we're able to see that it remembers what my favorite color was。😊。



![](img/16a287ad89d17822f0e504f3a7201d8b_13.png)

![](img/16a287ad89d17822f0e504f3a7201d8b_14.png)

Because there were two chat conversations here， there was the newer one。

 but we reloaded the state from the previous one。

![](img/16a287ad89d17822f0e504f3a7201d8b_16.png)

And we can also look at the history just to verify that it was there。

We can use this with the summarizing as well。

![](img/16a287ad89d17822f0e504f3a7201d8b_18.png)

Here we create the two just like before。 but this one， we are using a summarization。

 and then we are giving it various information。 I'm telling it the name of my dog。

 and I can see that even when I load it。

![](img/16a287ad89d17822f0e504f3a7201d8b_20.png)

![](img/16a287ad89d17822f0e504f3a7201d8b_21.png)

![](img/16a287ad89d17822f0e504f3a7201d8b_22.png)

It still， it still remembers it， even though I've given it a bunch of irrelevant things。

 it still remembers that my dog's name was Hickory。And we can look at the the history as well。

 We're truncing And it。 obviously， it's kind of long。 Undo and regenerate are fairly neat。

 You're able to tell it。 Okay， so I tell it。 my name is Jeff。 I tell it that I like coffee。

 but then I do an undo。 So it's going forget that I like coffee。 So it'll say nice to meet you。😊，嗯。

And I tell it this informationist says，  do I like coffee， it doesn't know。

 even though I just told it that I do， but I told it to forget。And then I can also regenerate it。

 So if I just wanted to give me another form of the last one so this。

Part introduced my kind of general purpose， Lang chain compatible。Chatbot。

 and we will make use of this in a number of different。Parts as we as we complete this course。

 we'll see how to put a。GI front end around it so that you're able to。



![](img/16a287ad89d17822f0e504f3a7201d8b_24.png)

Use it through a web browser and then we'll see some other things as well that gives you access to it with memory。

Thank you for watching this video and if this is useful slow， please。

Subscribe and click the like button， thank you very much。

