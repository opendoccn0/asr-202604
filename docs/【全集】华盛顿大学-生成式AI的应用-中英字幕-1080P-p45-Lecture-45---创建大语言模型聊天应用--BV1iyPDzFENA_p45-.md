# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p45-Lecture-45---创建大语言模型聊天应用--BV1iyPDzFENA_p45-

So I'm sure all of you have seen chatt ET， you can talk to it， hello。

 how are you and it talks to you and it's a pretty standard sort of chatbot interface I'm going to show you how you can create your own sort of mini chat ET using streamlit。



![](img/bfb252797cacf2f735b5047209afd4b0_1.png)

So let's take a look at this。 I have this actually running in。Collab。

So we're going to run a streamlit application inside of Collab。

 I'm going to run this part to start with。This is going to install everything that I need and also obtain my open AI key。

 which comes from my secret store that you have here。

 Make sure you've put your open AI key in your secret store。

 If you want to use something other than open AI， you'll need to make some changes。

 although not too many because it's running in Lcha。

 So you'll just need to swap out the open AI driver for something else。

 So we'll let that run that'll be done momentarily。 and then we're going to run this part。

 which is our actual application。 You can see here， it's not too long。And we will run it。

 it is just writing it to a file because streamreamlet wants to execute that file。

 we're not actually running it in。The actual notebook。 so to speak。

 we're running it in the virtual machine associated with the notebook。

 We're going to also run my LL M utility。 This just abstracts the difference so that you can plug it into other。

Other providers。T open AI。And here's the configuration file。

 so this is this is using open AI if you wanted to switch this to something else。

 you would just put in those parameters for other。LOMs now they have to have an open AI or a Lang chain driver。

 and many of them just emulate open AI， so you'll be using this one a lot。And here， by the way。

 is a configuration file that shows how to use Oama。Open AI bedrock and also LM Studio。

 which are the main ones that I tend to play with。So we've got that in there。

Let's go ahead and also write our Config file。We need to find out our。Address， this is our password。

To prove that we know what LLM this is running on and here we're going to actually run。

The Stamlet app and tunnel it out so that we're able to actually access it。

And here you can see that's the standard interface for the tunnel。 we put the。



![](img/bfb252797cacf2f735b5047209afd4b0_3.png)

IP address into there and it takes us through the tunnel and now we're in our application。

And now we have a chatbot。 We can talk to it。 Hello， how are you。And it responds， and I can say。

 and this is talking to GP 40 mini。My name is Jeff and we can just go on and have this whole conversation it's anything that it outputs is actually in markdown and streamlit displays and markdown just fine。

Write a Python program to。Do a loan calculation。Not being really specific there。

 but it's going to write some Python code。Whenever you don't give it clear requirements。

 it just goes ahead and fills them in。As it sees fit。

 so you can see the Python code there properly formatted in markdown and other markdown here。

All this is for free， just from using。

![](img/bfb252797cacf2f735b5047209afd4b0_5.png)

Streamlight。So let's look at the code that we're actually making use of to actually go and do this。

 So we take in arguments。 These are arguments from the command line。

 So you'll notice when I ran it down here， I said。I configured Ser1。And then when I run it。

 I tell it to use server1。 So if I was using this one， I could have multiples of these configured。

And that's what I do when I typically run this， so we get this。

 if you don't give it a server to run it， it gives you an error because it doesn't know what to do。

And then we this code here creates the requested chat bot because it's going to create the conversation memory。

 so it would have remembered that my name was Jeff as we had our conversation。We put our title in。

And if there's no chat in the session state， then we create the LLM and initialize it otherwise we get our messages back and we that's how we remember the ongoing conversation that is going on。

 that's all stored in the state， so it's in the state。

 not necessarily are not actually in a session so if you click refreshsh。

 you're going to start all over with your conversation。The prompt says what's up？We。

 we then proceed to。Build out that conversation where we keep putting in the user and we also put in the assistant messages for what it's。

And this just keeps building this whole chat conversation as we continue to use this application。

And you can see we're adding these down as markdown that way。

We get all the necessary formatting the LLM utility that I have。

 this just loads that that Yal file so that I can configure multiple。Providers。

 which are just Lang chain drivers and the underlying connections to whatever is actually driving them。

 I just read the the parameters in and attach those to it that way I'm able to define it here。

 So the name is server one。 and that's what you're gonna refer to it as this is the class that it needs to instantiate model that's just being passed on to So all the rest of these are parameters。

 So we're passing that on to the the model。 I'm using a temperature of zero。

 So it's not going to be that creative at all。And。Those are the two parameters that are given when we instantiate it。

 and then I give you the other types of models that you might want to put in here。

 So thank you for watching the video。 and if this was useful please smash the like button and subscribe to the channel so you don't miss out on all my other AI projects and other parts of this class。



![](img/bfb252797cacf2f735b5047209afd4b0_7.png)

Thank you for watching。