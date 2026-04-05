# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p78-P78-转接连接--BV1bjAgzAEAg_p78-

Hello everybody， Gu， another class， this time we are going to work with call transfers。

It is an important resource， even more so if you have a network there， a call center or even。

A simple PABX service transfer extensions from one department to another， from one place to another。

 this is important， and here we have two types of transfers that we can work with。

One is the assisted， right， that is， the assisted， you have to stay on the call until the destination answers。

So you stay there following， let's say you stay on the line from the person to that person。To meet。

 if you don't answer the call as it is with you， not yet， no。

 there will be no problem of the call being dropped。That is， loss of service。

 the service now the transfer， the blind， the name itself says it makes the transfer。

The call you have with your current person ends and is transferred and keeps ringing。

Then you hear the ringing until that person answers。That person doesn't answer。

 the call drops and that's it， so you have to do what again， call again until the person answers。

Okay， so these are the two ways we work with call transfer。

We have the parameters T lowercase and T capital。In other words。

 the destination and origin must be in our dial plan along with its function so that we can work with it。



![](img/b9c91da702397bb3491f41036179c786_1.png)

So， before that。Let's see here in our terminal we have to edit a file here in our Linux and our asterisk2。

We can make our settings。So let's exit our CLI here and see if it's in the asterisk directory。

Let's go there。Assteris gives an LS。We have to edit this file here， O features。

It is in alphabetical order here， this one， here's what we have to do our addition。

Here we edit some transfer settings。Okay， let's edit， edit right here by wine。So here it is。

 you don't need to touch the entire file， just make some settings and the general part is here。

Some settings are already default， so you don't need to change them。

Others we can change and configure according to our needs， so for example。

 the main thing here is the assisted transfer， which is the ATX fair， which is a configuration。

That we have is more towards here， down here。Let me see here ATX Fair。It's higher up。

Here we have the B and the blind， which is the blind transfer。By default， it is already configured。

 including the sharpr。So when you say you're on a call and want to make a blind transfer。

 just press play。From the old woman on your keyboard， from your cell phone， from your keyboard。

 from your cell phone or from your phone that the transfer blindly begins。

The assisted transfer is this one； it is not configured by the fault， it doesn't come configured。

 so you need to configure it and it gives you an option to choose from， which is asterisk2。Okay。

 so you're in a bind if you want to do an assisted transfer。It's asterisk too， you can change that。

 you don't have to leave it like that， but it's just so you can see how it works。

So our feature is here， so you come here， you can or not comment on this file line， okay。

 but it is already configured。By default in the sharp or the T ta toau。

And here we have our assisted transfer， which we need to configure。

You need to comment this line to make it effective。But if disk2 is the default。

 I think it's interesting， but you can leave this one the same。Okay。

 so just these two parameters are quite important。Remember to configure it。

 it even warns you here to put the capital P and the lowercase T in the。

Dial options to be able to enable this type of feature here in our calls。

So we have other interesting types of features。Let's go up here。

 we have one and we have a delay a while。Let me come up here， we have a transferfer timeout。

 which is a time and seconds to be able to make the transfer for you to type。The transfer。

If you want to increase this time， just comment here and put a longer time out。

 I don't know six halves。The beep is cool too， because the beep indicates that the transfer is complete。

 it was done successfully， so that's how it is and the only person who will listen is the person who is serving the person who is listening。

So it's also cool that you hear the beep when the transfer is complete or the transfer。

Fails too It's cool for you to see it too， right， the sound we hear is different from one to the other。

So that we can pull the connection is already configured by default。

 and the asterisk gate you don't need to set by default。

So if you want to make a transfer or pull an asteriskis8 call， then you don't need to move。

So that you can pull the call and hear that it was actually set up， you can enable the beep。

So you can see here the bebe both for successful and failed。Same thing， transfer date。

The transfer was successful， it's a type of sound。If there was a failure and another is the audio part。

The part about picking up the beep worked and made a sound。The error is another。

So these two settings are the interesting part。There are others as well， such as assisted transfer。

 in case you want to cancel the transfer。The asterisk one you can see here and configure as well。

 among other things as well， you can do configuration too， but the most important thing is this okay。

 we have other settings， but that's the basics。As for call transfers， everything is fine。So。

 saving here。Let's save and let's exit now。What is a features' configuration like。

 a more in depth configuration， so to speak of our asterisk， we need to reload here？In our system。

 but before that， let's look here in our extensions file。



![](img/b9c91da702397bb3491f41036179c786_3.png)

We have our function here， remember our extension editor that we configured just that day。

That's enough， we won't touch Europe for now。Eura has already been to past classes。

 it will change now on the day or even in our rule here。

We don't have a T configuration here from lowercase T and uppercase T and not a amount。

 so here on this line we have in R in our extension 1000， let's put a comma here。

 let's put a 30 second service mount here。In other words。

 it will flash for 30 seconds and then the call will end and the letters T will appear here in lowercase。

And capital T。All good。After enabling transfers and also receiving。

So let's put these two settings here。That alone is enough。Our file is saved here。

So we edited two files。We also have to edit our SIP or our PJS IP。So we have to come here， look。

Let's see our PJSIP here and also configure our groups。Who can receive and who can transfer？

This is also important， so let's see， here in our extension 1001 I created three extensions in this class here I have three extensions here。

 10011002 and 1003， so we can make our settings here。

So below allow you can put your settings for S is different from S。Just change the code a little bit。

So for PJs， we use our underlying CAT group。For S， you just need to leave a certain position without the underscore。

These are the differences between PJSIP and SIP， then you define which group is defined in numbers 1。

 2， 3， 4， 5， 6， how many groups you want， then you define which groups that animal will participate in。

Okay， between commas， so1 are from group5 to7， for example。So it goes from 1-5-0607。

And do pickup group pickup group is the same for SP and for PJ SP。

So that we can do our configuration here， there is also the underscore， but the name is the same。

So group group puts it here exactly the same。One， you put1， two，3， in short。

 the group that belongs to them， okay， so let me get it out of the way here that you won't participate。

So every group won。Then they can all receive and transfer between them。So pick up Group 1001。

 1002 and 10032。So that's it。Come here， save our PJSIP We changed our stations， our PJSIP。

 since we made a lot of changes in station， not in PJSIP， let's also configure our language as well。



![](img/b9c91da702397bb3491f41036179c786_5.png)

In Portuguese so we can hear the word invalid transfer。Anyway。

 I remember that we edited our audio settings class in PTBR。Let's also put our language too。



![](img/b9c91da702397bb3491f41036179c786_7.png)

So let's put our language here， by default it comes in English， you don't， if you don't set it。

 then we'll set our language here。PBR So both in 1001 and in 1002 in 1003。

It is important to define our language， to leave everything right。

 remembering that this PTBR here has to be exactly the same name as the folder we downloaded。



![](img/b9c91da702397bb3491f41036179c786_9.png)

There in our directories show you here in the Var Libbar。Lib asterisk here is our sounds here PTBR。

To try exactly the same， the same type of extension， PTBR if you are underline， if you are uppercase。

 lower case。

![](img/b9c91da702397bb3491f41036179c786_11.png)

Anyway， it's exactly the same here in our system， I was able to identify the library， the folder。

 in our language。Okay， no， it won't， you will hear English words by default。So that's it。

 like this here。As it is now a very large setup。We stayed in the features S stationations；

 we can restart our asterisk system directly。

![](img/b9c91da702397bb3491f41036179c786_13.png)

So let's see here in our system， our asterisk。This can give a core start now to restart everything directly。

You will even exit your CLI。And then you have to open it again。That's all。

Let's start with our featuresatures features show。So look how cool， it's important。

 we see this part here。So here we have our pickup group， in other words， we can pick up calls， right。

 from one extension to another， and the asterisk8 is it already configured by default。

 and the client transfer， which is the blind transfer or the tick ta toe game that we use。

Then you will press the T T toe game and look for the extension number you want to transfer to。

But it's a blind transfer。The connection between you is currently speaking。It ends there。

 the person who is calling you hears the call ringing， the transfer。It's like I said。

 if the person answers， the call drops。And the connection ends and the person has to dial again。

Assisted， as the name suggests， it is not configured by default fault， how are you doing here。

 what we enable it there and put asterisk to？Then you put an asterisk too。

 wait for our system to speak。To make the transfer。

 then you dial the extension number and wait for the person to answer and you stay on the call until you are answered。

If you don't answer， the call doesn't drop， you keep talking， then you do what you have to do。

After that， everything is fine， so guys， that's it， the basics of the basics。

 let's see our Joplin here。Xo。😔，It also has to be here， look。Trying enabled us and our transfer here。

 look。Our extension must be 1000。Let's call We have three branches， let's call one。

 it's pulling someone else's connection， I will make the transfer。From another branch。

 so three branches that we will use in this class here so that we can work with this type of transfer。

 it's about picking up the extension， picking up the calls。

Then we also have PJSIP Show Endpoint 1001。They will all be the same。

I configured the language the same way here。PTBR OK Check if our language was actually configured correctly here Sure。

 we set everything up well in the pickup group part is the group too。Let me see where it is。

 they are separated。Group 1。It is also important to see if the pickup group was actually configured here as well。

Then the three extra ones are configured the same。But now let's do the tests。

 so I'm going to call extensionten 1001， extensiontenion 1002。It's extension 1003。I'm going to call。

 I'm going to answer extensionten 1002， then extensionion 1002 will transfer the call on extensionsion 1001。

 which is originating extensionten 1003， so this is how we are going to do our configuration。

 I will make other configurations in other tests so we can visualize them here。So let's go then。

Extension 1002， let me enable the audio here。All'll answer。Wait。So far so good。Now。

I will do the normal transfer 1003。Let's go then。This is the blind。I used the sharp。

Blindly transferring my call from extensionten 1002 has already ended and extensionsion 1003 is now arriving。

And they will keep ringing until it is answered。If not answered， the call drops。Did you understand。

So let me turn it off here， so this is how it works。So my call was blind。

Here is the blind transfer that I used the T Tact to game。The sharp is the connection finished。

My connection to extensiontension 1002 has ended。It ended and was transferred to Extension 1003。

And it is， and it is playing， if the person answers，Great， if you don't answer。

 the call ends and drops。Let's create our extension， our assisted service。So let's go then。

 I'm going to call my extensionten 1003 extensionten 1001 and from 1001 I'm going to call。

 I will transfer the Ased person to 1002。Let's go then， let me get it here for 1001，1001。

Picking up here， it's calling。

![](img/b9c91da702397bb3491f41036179c786_15.png)

All'll answer。On the microphone so you don't sound bad。So I'm attending normally， I'm talking。

 talking。I'll come here on my iPad。It's about connecting here to the artistic community， too。

Transfer。Transfer。1002。So I'm doing my transfer from one extension to another and it's ringing。

But my connection is still working if the person answers。Beauty， If the person doesn't answer。

 we hear this sound。But my connection， my extension 1001， continues。My call didn't end。

Then she goes back to the branch and she comes back。For normal connection。Just try again here。2。

 transfer 1012。End answer。All done。The connection was made successfully。

The microphone now extension 1001 has to be 1002。It has to be turned off。He turned it off。However。

 my connection to extensiontension 1003 is working normally。Hello， hello， hello， hello， see。

I actually turn off everything that works there。All good So guys， this is how our connection works。

 so we have assisted transfer and blind transfer。So those are the differences。

And be careful with your internet network， 4G network， latency， Nat。

 all of this interferes in the part。Of the connections。

 so all of this interferes a lot with your connections。So that's it until later。



![](img/b9c91da702397bb3491f41036179c786_17.png)