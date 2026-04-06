# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p03-Lecture-3---OpenAI入门--BV1iyPDzFENA_p3-

Let's see how to create an open AI account， get the necessary API keys that you can complete this generative AI course so you'll want to go to playground。

 openaiI。com it's going to require you to log in I usually use Google to log in but you can authenticate really however you want to there once you're in you're gonna to be in this sort of a playground and here you can chat with the underlying things like g40 or mini like we're dealing with in class these are the two that we're gonna to use primarily don't use GPT4 Trbo because it's older and more expensive and not as good that's a bad threeway combination you can define your system prompt you can put in your user your actual user message you can configure things like temperature maximum tokens all these kind of things that we're gonna to see how to do in code if you want to just go through and use a user interface and do it and do some experimentation this is a great place to。

Do it so what you're going to want to do and they have the various things they have chats they have assistance text to speech and completions Those are the we're gonna deal primarily in chat and text to speech and this course but if you click on your little name here if you got a profile you can see that I'm going to totally block my phone number there I get enough spam calls and you can you can configure it I' probably block my email address too although that one's fairly public so here you can define a number a number of things so what you'll first want to go into is billing and this is where you can set up your credit balance and payment methods I'm gonna to not click on those I've already exposed my phone number I don't need to need you to see my credit card too but this will be the credit balance and I suggest doing really pay as you go that way there's no surprise。

It doesn't accidentally hit you with something something really big and this way too。

 you can control really when things go in， I wouldn't put the whole hundred that I recommend you need for this course and here at once you may not need that amount if you find your burning through credit balances pretty quickly especially for the Washo students let me know becausem this is the first semester that we've done this class and we're figuring this out somewhat as we as we go and there's a variety of things that you can you can set here So going back to your profile。

 you'll see that there's user API keys。 you'll see a lot of tutorials that talk about using user API keys and honestly when I set down to record this videos when I first realized that they have change this up a bit you can see I have some of these API keys here they really want you to use project API keys So I suggest using project API keys We're gonna go ahead and create one I'll let you even see it and then I'll delete。

After the video is done but here we are Project API keys。

 you'll notice it says default projects If you're doing more of like a dev team startup company。

 I don't know， something like that you'll probably want multiple multiple projects going on there I tend to just use the default project and we're gonna create a new secret key and here you've got some configuration options I would suggest keeping it just as you service account I have not used those a great deal I am guessing that is where the computer is is the primary user of it rather than than a person I'm gonna name it as Jeff believe this I'm going to let you see it and that could be bad project is' going to be the default projects that's the only project that I have I would say go ahead and give it all permissions but you can certainly restrict it or even do read only for this course you're pretty assured that you it's read read only。



![](img/0ae6366d74f6d86d6bb73e29fccb7291_1.png)

We might do some readWrite in in the fine tuning but I'm going go ahead and make this one all。

 you can also do restricted and you can literally pick the API points that you need and don't need in the future I'll probably put a list of which of these that you need and you don't need you would need you would certainly need this one you would need some of the well you pick them all at once so you need this one you need this one you don't need assistance。

 don't need threads fine tuning you won't need till the very end and files you't if you want to be more secure read right you'll need some write and then fine tuning you'll need write so that would be the but I'm going go ahead and do all and I'm going create my my security key so if you do try to finet those you might need to turn some things on and off later so I'm going create the key and this is it you'll do copy and you'll never get to copy that again because that's really how they handle security。



![](img/0ae6366d74f6d86d6bb73e29fccb7291_3.png)

Don't want you to be able to somebody to go in later and get it So if you lose that。

 you need to do you need to delete it basically and recreate it and just so I don't lose it there it is don't go through all the trouble of typing that in thinking you're going get something free because you're not I will delete it right after this video I promise I'll still get three people that say oh my gosh Jeff。

 you expose your key so let's make use of that key and I'll show you how to how to do that so if you go to any of these assignments that I have for you and we're going will use so I'm going into my generative AI course material I'm going open up three part three of module1 let's go ahead and open this in coab so we can experiment with it you see these keys here I'm going open that I I have quite a few keys in here for various various things nothing here is to here that I need to that I need to delete but。



![](img/0ae6366d74f6d86d6bb73e29fccb7291_5.png)

![](img/0ae6366d74f6d86d6bb73e29fccb7291_6.png)

![](img/0ae6366d74f6d86d6bb73e29fccb7291_7.png)

![](img/0ae6366d74f6d86d6bb73e29fccb7291_8.png)

![](img/0ae6366d74f6d86d6bb73e29fccb7291_9.png)

You would want to add a new secret So what you would do because you wouldn't have any of these you would click on new secret。

 It would give you a little thing like one of these and you want to create this one open AI API key this one open AI underbar API under except I've already got one there so I am going to do that you get to see the two letters of my real one and you just paste it into here and now it's now it's there and what's going to happen is this open AI API key your notebooks are going to read it this line right here reaches out and reads it from over here and this notebook access that refers to the current notebook So if you run it and it doesn't have access。

 it's just going to ask for it So there's no big deal there but now that I've got that in there I am going to run this first part is we're going to test it I trust it even more and that's what happens here this notebook does not have access to your to your secret key API key so'm。



![](img/0ae6366d74f6d86d6bb73e29fccb7291_11.png)

![](img/0ae6366d74f6d86d6bb73e29fccb7291_12.png)

Granted access I took too long explaining it。 So click that quickly when it asks you okay so what it's doing now is it's installing L chain and all kinds of other stuff that we need to do this and you'll notice it click this one so this is this is how you control which of your notebooks have access to these secrets and why would you not just dump the key right into your notebook I could change this to a string right here and just type it in the problem is now you put this secret key inside of one of your notebooks there's multiple problems there I can think of at least two one is if you upload this notebook somewhere say you throw it on your Github repository you're going get hacked and you'll have people use up all of your all of your credits so don't do that the other is I use this key and all of the assignments I mean there's there's probably 70 notebooks in this course that all'll make use of that key when I。

Delete the key and want to put put a new one in Now I'll be I'll be in trouble because I would have to change it in all of those notebooks if it's here in the secrets area then you don't you're not going to have to go and change it later。

 Allright it's finished running that and I give you all the instructions here on on how to do this that's another key that I've deleted so So I am going to run this part down here that says testing your key。

 I will ask it， are you working properly， sometimes I've accidentally asked it if it's alive but then it has an existential sort of crisis So yes I am functioning as intended。

 So that means your key is working if you messed up your key， then it's not going to work there。

 So this is an important step this is a pay key So every time you use it it it doesn't charge much per use I mean if this thing costs even more than a penny I would be surprised but you'll see you'll see how these costs。



![](img/0ae6366d74f6d86d6bb73e29fccb7291_14.png)

WorkWhen we get to module 3 All right， thank you for watching and please subscribe to the channel so that you don't miss out on all my other things related to artificial intelligence。

 Thank you very much。