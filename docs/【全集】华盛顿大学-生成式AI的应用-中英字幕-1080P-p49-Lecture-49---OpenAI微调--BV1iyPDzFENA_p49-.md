# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p49-Lecture-49---OpenAI微调--BV1iyPDzFENA_p49-

Continuing on word with fine tuning， let's see how we can fine tune an open AI model like GP 40。

From code， rather than using the console， like we just did in the previous video。

So looking at the code that I have here， you'll want to run this part up front。

 This assumes that in coabab， you have your key defined for Open AI， which I use here。 That's a nice。

 safe place to keep it。 I don't like embedding those keys directly into there。

So let's go ahead and run this just so that we get this underway I'll fast forward through this because this has to install all of the necessary libraries and you'll want to grant access so it can see your key。

All right， that is loaded， so let's continue onward。These are the two files that you will need。

 I already have them downloaded， you don't need to download them for this。

 we're doing this entirely from the cloud。 so notice the code here。

 it is going to download those two and then it is going to load we're going to mainly just or we're only going to use the sarcastic one we're not going to use a validation set although you certainly could and probably。

Probably should， so here we're loading it， this loads it into open AI， and we get an object back。

 and that's how we're going to refer to it。You can print out the object ID just so that you can see it。

See， it's not， oh， helps to click the right cell。And that's it。 And you can see these up in。

In open AI。

![](img/4eb38bb7a8feb1e4b83d8f9938b44e4e_1.png)

If we go to here and we go to storage， yeah， you can see there's a whole mess of them because I've been writing my example here。

 These you can delete。 and you do want to， you probably want to delete those。

 I'm not 100% sure if you're charged for these at rest。 It would not surprise me if you are。

 I know the models you're not。 And then we are going to。



![](img/4eb38bb7a8feb1e4b83d8f9938b44e4e_3.png)

Basically。I give you a method here that I that I created to be honest ChetyBT and I created。

 so here you can pass in the object ID that you're going to want to train it on and I'm going to go ahead and run it because it's going to take it a moment to complete while I explain it。

Will multitask。And this is the model that you're expanding。

 you might very well see me change this in the future if that's the only change and the code doesn't change a lot。

 then or doesn't change any， then I won't update the video but if the code changes a lot。

 then we'll update it。But I do keep the code up to Das。

Open AI loves breaking changes on this kind of stuff。 And the irony is their own models。

 even the latest GP for。Or 01， the latest one。It' it's quite behind and often uses old code for。

When you're interacting with AI， so AI's constant breaking changes is hard on all developers。

 even their chatbot。So we set this to false and we are going to keep a set of the event IDs because we're going to print out the events as it goes and you might see some you can see some events being printed out already。

 these timestamped ones， those are events。And then it says waiting for updates。

 it only checks every 20 seconds while the training job is running because the training job is running right now。

So we are going to loop through this， we're going to print out the current job status and then we're going to get our list of events and we're going to go through all of the events and we're going to place them into there but。

We're going to use that set that we previously established so that we don't。

And so that we don't print out the same event twice。Because you get the same list of events。

 you get the whole list of events every single time you go through here。

 so that's how we manage that。And then we print out the new events， like I said。

 and we keep track of the status， it either succeeded， failed or we're continuing to wait for it。

And as we continue to wait for it， every 20 seconds we check and we print out the steps。

So here you can see that it is going through that。Often like when the job first starts it。

You it'll go through entire 22 intervals and not have any updates。

 so we're going to fast forward through this we'll let it get done I'll probably give you a few updates as it goes this doesn't take too terribly。

 terribly long。Okay， here you can see it has started going through the steps， so1 of 84。

 these are going much faster so in that last 2 second interval。

It gives you a lot more updates and another batch， so we'll go in fast forward till this hits the end。

All right， it is done， so it's successfully finished and now we can print out our model。

And by the way， we' go to watch the whole thing going on also in the GUI， the platform。openaiI。com。

 so you can see that there now along with your other models。We're going to go ahead and test it。

 we're going to use that same model ID right there， we're just going to pass that in。

We are telling it， we're asking what the capital of the US is and it would， it says Washington， DC。

 which is where I'm going。Very soon。You know that everyone knows that， so it's smart alloy。



![](img/4eb38bb7a8feb1e4b83d8f9938b44e4e_5.png)

And then if you do want to delete models， you can do this and it will delete those。

 but it's still going to show up in the user interface。I don't know。

 I find I find that part a little bit annoying。 I I don't like the clutter of having a million of these laying around。

 but。They're not charging you for the storage， so who am I to complain？Now。

 if they suddenly start telling me and don't tell me， don't give me the memo。

 then I'm going to be a little upset， so thank you for watching the video and please subscribe so that you don't miss anything in the future for this course and smash the like button。

 thank you very much。