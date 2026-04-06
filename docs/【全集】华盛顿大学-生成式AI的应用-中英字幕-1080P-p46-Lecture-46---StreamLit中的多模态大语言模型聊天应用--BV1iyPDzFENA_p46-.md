# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p46-Lecture-46---StreamLit中的多模态大语言模型聊天应用--BV1iyPDzFENA_p46-

Allright， continuing on with our streamlit introduction for generative AI。

 Now we're going to put do a whole multimodal。Chat bot。

 so kind of chat EP like where you're just entering your。

 your prompt and it's responding and you're going back and forth， just like your。

Like you're using discord with somebody and you。We'll be able to put images into this now。

So if you look here。We will go ahead and will run this。We will click。Run anyway。

 and it's going to basically bring up our chat application。And we'll see that it。We'll grant access。

We'll see that it has the ability to。Conduct a multimodal conversation， so let's let that run。

And we'll go down here。 We are going to go ahead and run this。 This is our chat application。

 Let's see how it works first， and then I'll pop back in and show you how the code works。

 So I'm running it。 What this will actually do is create a file called app do Py。

 because we're going to run this actually in coab and access the server through a tunnel。

 Look back at 10 do1 if you want to see how to do that。

 We also have a little LLM utility that lets you use a variety of different。😊，Chat servers。 Now。

 not all these chat servers are going to be multimodal compatible。 So be aware of that。

 This is the configuration， though， for how we will make use of multimodal。Chat EptT 40 mini。

 we'll get our password， We'll get our password here， and we're going to run this part here。

 which is going to launch our server and open the tunnel so that we can get to the VM that's running inside of collab for us。



![](img/702168106c1a3273a8b0ed5c3433d85e_1.png)

We capy hairs return， okay， so we'll run that it always creates a cute kind of name。

 some of them are a little sketchy。

![](img/702168106c1a3273a8b0ed5c3433d85e_3.png)

We'll run it， we'll put that in and click submit， and you can see this looks a little different if you been following my earlier ones。



![](img/702168106c1a3273a8b0ed5c3433d85e_5.png)

We can now put a。A file there， we don't have to do that， we can just say hello， how are you。

 just like a normal sort of chat message， and it gives me a very robotic answer。

We'll click browserow files and I'm going to put a picture of me there。

And I am going to say describe。The image。Now it it gets a little it gets a little scared to describe people。

 I mean， it does want to say this is a。Man， that clearly looks like he has a face for radio or something a face for podcasts or something like that。

 it doesn't want to accidentally insult me。So I'll click sendend and it's getting the image。

 so that's the image that I gave it。And it's now going to respond。

 The image features a man with a beard and glasses， smiling at the camera。

 He is wearing a blue and black clad shirt。 Guty is charged。

And in the background there are She filled with books suggesting a scholarly or academic yeah。

 it's what I'm trying to kind of fake you guys out with so yeah it sees right through my the lighting is warm and inviting and well I try。

And highlighting his friendly expression， I'm just so friendly。I am。Anyway。

 that's its description of me。

![](img/702168106c1a3273a8b0ed5c3433d85e_7.png)

And here we are going to look at the code behind this， so the code behind it， this is streamlit。

 so realize this code it's going to go through here a bunch of times。

And the first time that it goes through， you've not clicked a button or anything it's just drawing the initial state。

 then when you click the button and send it， it goes through again。

And you have to preserve that state because if you didn't the next time you sent the next chat message。

 it would just start over and it would be responding to that and you wouldn't see any chat history。

 and that's no fun。So here what we do is you have to give it a parameter。

 it's server one that I'm passing in， and that just tells it that it's using this server one configuration。

 So here I can put in multiple different chatbots。Providers like right now， we're just using open AI。

 but we can put the others in there and starts up。 Now it says chat with image support。

If there is no chat connection in there， it goes ahead and establishes one。

 according to that profile that I showed you below in the configuration file。

We're going to display any existing messages that were in our current chat history。

 those are all stored in the state。f。Streamlit。Now realize I say state and not session。

 if we were establishing a user session， then we'd have a cookie and we'd keep track of that and you could click refresh and come back to the browser later and it would still be there。

 it'd be there until the session timed out。Which is up to you。

 You can make those sessions last really， really long。We check to see if the user has entered。

Anything， so we create this we create this chat form。

And we're giving it a prompt where you can enter it， and that's just text input。

 and we're also giving it an upload file so that you can upload a file into it。

We have a submit button。 Once that submit button is clicked， then we're going to build a response。

 So we're going to。We're going to append the the the last prompt that the user typed in to the ongoing chat message。

 If there's a file， we're going to upload the file and we're going to put。

 this is how open AI and many of the others do。Do multimodal， at least through。

Through laang chain that we're using， we're just adding in another part of the conversation。

 So the first part would have been。Instead of， instead of image， it would have been。Text。

 we get the message back and we're checking to see again if there're states so that we know to put that onto the rest of it。

 we get the response。We add the response onto the ongoing chat as coming from the assistant or the AI。

And then we put the， we put the mark down。Response into the As pane， which is panel。

 which is below all of the input area。So that's how it works， the large language model utility。

 all that is doing is just reading that config file that I give you here。

And basically just instantiating whatever class you asked for here with whatever parameters you're passing on。

 so this allows me to put all of the model specific information off in my config file and we can change that out and even define several of them。



![](img/702168106c1a3273a8b0ed5c3433d85e_9.png)

Without having to actually modify the code。So thank you for watching the video if this was useful smash that like button and subscribe to the channel so that you don't miss out on all my other AI projects and other developments with this course。

 Thank you for watching。