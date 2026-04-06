# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p76-P76-创建简单URA--BV1bjAgzAEAg_p76-

Hello to all students。Guys， another lesson here， let's create our hurahh。

 which is the kind of system we use when you call。To some call center and there is already someone who automatically answers a robotic voice。

 we call。Of hurahh， of audible response unity， it is basically prerecorded or dynamically generated audio。

So that we can guide the user on how to proceed in case of assistance， for example if。

He wants to dial， he wants to talk to support， he wants to talk to purchasing。

 sales or some other department。Type of department anyway。So you can do this with our asterisk。

We can use this and it is not difficult to use。Create one in this class。

 we will create a simple and functional form。Okay， so there are two ways we can do the audio part。

 which is the main part。Or you can record what gives you this condition。

It has a function called the record function， which is a function to be able to record， that is you。

You can even create your own audio if you don't want to pay other people to do it or you don't want robotic audio that。

😡，Robotic message for you， you can take a person with a good voice and make a recording。

For your company how you want your pronunciations to be done and used in asterisk itself。

That's right， that audio。You can then edit it。It's an audio editor of your choice to edit。

 add background music， etc。They at will， as you wish。

So what does have in this class I'm going to make a simple recording of U， so I'm going to record it。

 I'm going to listen to it， and then I'm going to。Use in our Ho， so let's make our creation here。

 so let's use some functions likeGo to Go。As I said， let's learn some cool features。

 you like go to Back， Record Watch， Exton， among others， Let's start with our Go go Go Go2。



![](img/3c522c0c9932bbc528d86441e034933c_1.png)

It is a function of asterisk that it has the name itself says take to， that is。

 it indicates that it is used for you to send a call to another part of the dialing plan。

It is basically a redirect， we can say that it works more or less like this your context is here。

 ours is our extension。Go to go， In other words， it goes to us。

 put here in parentheses the name of our context， the extension you want and its priority。

So that's how it works， a certain go go。Let's create a go to redirect a star hurrah。So let's go then。

 let me put it here to wash the clothes。So let's go then， Exton， put yours here。

 just like your little arrow。I will create extensiontenion 8000， be careful not to get into conflict。

We have a bunch of extensions there， millions of extensions being used。

 use extensions that do not generate conflicts with your extensions， your company's extensions。

 in short your location。So let's go then 8000， it's the name of my extension， priority1。

The word go to put here。The word break， which is from record， puts one here。Close parentheses， Oa。

 a comma。Close parentheses So what is this here， I have my extension 8000。If I stay here， 8000。

It will fall here。My priority， U go to， that is， it goes to where are you going for ours？

For our scale。For our context， it's just that we don't have it yet。

 let's create for our here our extensions S extensions S extension， let's say generic Tau4。

You who want to create numbers 1，2， 3 or N， you put everything right from top to bottom。

 the system itself already does this reading recognition。Tah he reads from top to bottom。

 and once again we save time when programming。It's priority one here。

So let's go then so we created our first go to here Let's create a second go to to Duars to be able to test our honor or come to our honor。

How did it turn out， so let me copy the line here and paste it here。😡，We've already gained time。

 the body changes here to another extension， so as not to cause conflict。

And here your context changes。I'll call it hurrah。All good。

 so we have two contexts to be created here， we are in the context of the branch。

 so let's come here and create another context， which is wreck。

So you can copy the exact same name here。So we have a new context here， the context of clipping。

 that is， of recording a message。As I said， if you want to record your own hurrah。

 you can do so easily。By our asterisk。It already has this function， we record it and use it later。😡。

So here we go， so let's call our lowercase extton here。Exton。There's an equal sign here， an arrow。

 aa 1。The first function is the hamster。That is， that is when you will answer， so this is mandatory。

 you need to comply。Now let's create our exton here。And let's call the record function， that is。

 where our audio will be recorded。Then you have to put it in。Not in a directory on your Linux， right。

 in the proper directory， what is the proper directory do you have a directory on our Linux。

 Let me go back here to our terminal so you can see it。



![](img/3c522c0c9932bbc528d86441e034933c_3.png)

Let me talk about my CLI here， We have a directory in Linux that bar。libib。😡。

Asster sounds and in this directory here in Linux is the PWD。If you are unsure where you are。

 click here。If you look at it， we have a directory here called in， that is where all our files are。

 audios that we used， including in the last class， that hello world in English。By default。

 when you install your asterisk， do you already have it installed or in English。

 is it available for other languages， it's also available in Portuguese， okay， it works fine。

If you want to take a look at our directory， we have a bunch of audios here。All in English。

With a lot of configuration already with voice， everything configured， we have the volume extension。

 we have digits。We have a lot of stuff here， legal， but it's all in English。

But let's leave our files here in this directory。

![](img/3c522c0c9932bbc528d86441e034933c_5.png)

So coming back here to our file， let's make the directory complete。This is important。

 leave the full directory name or full path。

![](img/3c522c0c9932bbc528d86441e034933c_7.png)

Give me a PWD so you know where you are。

![](img/3c522c0c9932bbc528d86441e034933c_9.png)

Copy exactly the same。And let's put the name of our file in the format of our Koak。Welcome。

So this here will be our name。So here is our setup It is important that you leave it on a codec。

 of course， all a GSM Finally， it is important that you define here what type of codec you are going to use。

There we have it， let's call another extension here， let me copy it here to save time。Of extension。

In other words， it is a time and a pause； in other words， the person goes。

You go and make your recording。When you finish recording。

 you will press the sharp key on your sound on your dialer。Right。

Is this one sharp or tick taactaue Do you see here， then you finish making your recording。

 we use our exton， that is a pause in seconds。It's okay。

And now let's follow the order of our programming。Now let's call playback。

 which is the same as our playback。We use it here。Playback is what plays the music， the audio。

So it will be exactly the same path。No need to put the extension。Why don't you need to put it？

Because the cool thing is that you can record your audio in several codes。A law， ILBC， GSM， Enphme Y。

 because then the system itself can automatically detect which codec that endpoint is using。

Using it and thus making it easier for us to communicate， because we don't need to encode the audio。

This saves time， CPU， etc， so all this makes communication easier。So this is a very simple way。

And we conclude our beloved Agape。Okay， let's go then。This is how our recording looks like。

So this is our， our context for recording。What is this one？So when I type Extenion 8000。

 it will fall into our context here。In our here， in our context。S priority 1。

Then he follows our order exactly here， but we have to create one more， which is the IVR。

So let's see here how to create another IVR context。Very similar to our wreck。

 we just won't have our record， it will have our background。So let me copy it here to save time。

 so here we have our Einstein。We do not use the playback function， the background function。

 what is the difference the playback has to be。You have to listen to her without fail。

The background too， it plays that audio， but you can kind of skip it。For example。

 you are touching your grape， you are going through the options。Enter a commercial two for sale。

You can dial now and you don't have to wait for the audio to finish before you choose。

What to do So this is the difference between playback and background， background and a song。

 let's say from。Background， but you can dial and it will interrupt。

 let's say that audio and it will continue accordingly。With your need。

And we finish here with our function here with our dial plan。So here we have our background。

After you finished the audio， we have the three seconds okay， three here are in seconds。

 you can change the time value as you want， 3 seconds， 10 seconds， 20 seconds， whatever。

 and then you conclude what you want to do。We usually use the dial， we have it here。

 one day he will ring for an attendant。We can make this more personalized， more intelligent。

We will change this later， so here's our attendant。What is this attendant。

 it's a macro that we're going to have to do what， creation here is our global。

So here comes another piece of news， so our attendant doesn't have it。

Let's come here and put it here。The attendant is the same。

Same as 1002 If you want to put more than one extension here， the commercial one。Put it there。

 I don't know 1003 if you have it。So here are our global variables。

So you can use this attendant in any type of context。Here you just call it in a macro。

 which is the dollar and the dollar signed here in brackets。And put the name here， the same name。

 right？Because this way you don't need to create all your settings here。😡。

You just come here if you have more than one place， for example， so you come here。

 change your attendant。And you don't need to mess around with your programming here， that's fine。

So guys， that's it。So it's pretty simple here， so let's save it here， so in short。

 dialing 8000 will use GoTo。It will fall here for our context。Priority 1。And let's record。

 after you finish recording， use the pound sign or sharp here to finish。Finished three halves。

We'll listen to our audio right away and give it a boost。If it turned out well， great。

 let's test our IVR Come here It says that for our context 9000。

 remembering that this context here is within our extensions， Just remembering that。

 it says that for our context， here for ours， for our extension， sorry， 9000 he will fall。

Here is the context。IR， sure。It's not a priority here one。

 so here it is and here is our configuration。It will play as a background and will play the audio。

Wape three halves and call our attendant。Here what is JSP 1002 and 1003。

 so he will stay at the same time for these two more， or if you just want one。

 you can delete it here。So let's go then， let's do our tests here。



![](img/3c522c0c9932bbc528d86441e034933c_11.png)

Save your file here。Let's go to our CLI， our asterisk。Let's reload。

Let's see here before one more show how our 8000 extension turned out。9000 here it is；

 it has already been registered correctly， what about our other extensions？

We have others now we have the URL。Look how it turned out here， 1234，1，234。And we have our wreck too。

Here， hello， extension。Now Im going to make our list here， I'll look for it on my cell phone。

Extension 8000。I'm doing our audio here and then pressing our sharper T Tact toau。To finish。

And then I'll listen to my audio again。As you may be hearing here。And then we finish。Sure。

 but now it has been successfully recorded， here is our audio， see。

Our file is already there and already saved。If you want to view it， you can， as I said。

 take this file and put it in the audio editor。Put some music in the background， change the tempo。

 etc， but you can do whatever you want to hear。Just dial the extension now， sorry for the length。

9ine，000 we here。So let's take here， take Audio 9000 and I。I'm doing it here with our audio。

 the audio， and then pressing our sharp。All done， we finished successfully here and it is now ringing here on our extensions 1002。

Here is the audio。So it also rings extension 1001 here and 1002 already dials here。

Now dial extension 1002 and 1003 at the time， as I don't have normal 1003， this error occurred here。

 but it's normal。So guys， that's it， so you see it already worked perfectly。

Use your cell phone to record。I tried to do it here for my computer。

It doesn't seem to work very well， but your phone will work fine。Or some other type of file。

If you want。So folks that's it， I hope you enjoyed it， if you have any questions or concerns。

 you can send a photo of our course to everyone and see you later。



![](img/3c522c0c9932bbc528d86441e034933c_13.png)

![](img/3c522c0c9932bbc528d86441e034933c_14.png)