# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p07-P7-Deployments--BV1bjAgzAEAg_p7-

Hello to all students。How are you guys？This time we will work with deployment。

In our Kubernetes and here in this class， we will study a little more in depth about deployments。

Although we have already done some classes there in our other configurations。



![](img/a63c5f6ee89f3ca5ed76870d09703228_1.png)

But here our focus will be working with our deployment， which basically provides us with the。

Theeclarative updates to our objects， whether it be about hypotheses or about our replica sets。

In other words， it allows us to manage the new versions to be used， but in a different way。

 very easy and very practical， so we can use sanity checks too。

 something we've already seen in previous classes。To be able to ensure that after the changes everything works perfectly and if there are many failures。

 the。People can interrupt， so we can do that too with those sanity settings。In this case。

 here are the testimonials。We use the concept of rollout a lot， that is。

 something that makes updates more reliable without。The need to downgrade or get errors。

This type of rollout concept is widely used in some Linux distributions， such as CallI itself。

 LinuxW， which uses the socal rolling release。So it is always up to date。

 so you just need to update it through your terminal。😡，It will automatically update all programs。

There are other Linux systems like Arch Linux， which also use this type of concept。

And here in Kubernetes we can use this， obviously， using our deployment so we can use it。

So let's start here， let's open our file here。Let's create Let's create our first manifest with our deployment。

So I'm going to create a new one here， a new one， a new file， let's open it in our eye。



![](img/a63c5f6ee89f3ca5ed76870d09703228_3.png)

Open up in your ride。Let me put the markers。And let's put our file here。

Let's call it forward deployment， you can call it whatever you want。

So the main part is our client and our type。Like， here will be our deployment。

So we can create and everything else will be very similar to what we have already created in previous classes。

So here we will have our metadata name。Our lips will be the labels we are using。SAC， replicas。

 a selector， template and other things。And let's finish here with our container。In fact。

 door is the image used that doesn't matter much。What's really important is that we use our client here。

 which is our deployment。Let's save it here， now let's create it。



![](img/a63c5f6ee89f3ca5ed76870d09703228_5.png)

So let's see a CTL here。F is the name of our file， in this case deployment。

So they are our command so we can create， press Enter。All done。It was created。

You can see in detail how it works。You can use the deployment guard command like this。

What does CTL get？And we also have an option for us to be able to filter our query in JO format。

We use our Match label selector。You can see here that we placed our label here as art， that is。

 we can use this label。Our label as a query with our replica set。Imagine， then get replica sets。

And use a selector so we can filter， for example， what we used， which is this one here。

 which is highlighted， which is basically。

![](img/a63c5f6ee89f3ca5ed76870d09703228_7.png)

This one， look， we're not supposed to know where it is， so I think it's our lips and also us。



![](img/a63c5f6ee89f3ca5ed76870d09703228_9.png)

Can climb it。Let's see here， let's filter by selection as well。We can't filter it either。

We can climb， we saw here from the replicas， we only have one。

 but we can easily increase this number here。

![](img/a63c5f6ee89f3ca5ed76870d09703228_11.png)

So what happens the ideal is to always change your manifest and always change your file This is what I will always say。

 I will always repeat， these are good practices， so we can deal with Kubernetes and always move and change it through our file。



![](img/a63c5f6ee89f3ca5ed76870d09703228_13.png)

For our manifesto or template， whatever you want to say。

 then you can come here and do a CTL get reapply assets are not what scaled so we can scale。

Deployment deployment。Deployment with art， and for what replica？Equal to two， in this case。

 you are increasing， so from1 to2。Let's list it again。Let me see here， let's give it an upgrade。

70 went to 2。In the past， he only had one， let's go back here， our command。

Only then can we scale very easily using Kubernetes itself。So he only had one non reply。

 and now he has two。Look here， look。And we can also reduce it if you want。

 let's see here not to replicate one。Let's go back to Get again。四。😊，Easy。Also， so， for you。

 how is it really easy for us to do this， so we can also use a script。

 we can get some details about our deployment。Then the CTL described deployment command。

Guard look how interesting， here we have a lot of interesting things。Here we have our lips。

 our labels， our notes， if we have any。We saw something about notes in the last class。

Other parts here。Image of luggage carrier。What I consider it the most important part and this one here。

 look， these two fields here what is highlighted， which is the World replica sets。

 is the new replica sets， which is this one here。These too。

 they show that our deployment is being managed。If we're in the middle of a rollout and an update。

 both of these fields here， you can see。They show a set value and if they are complete。

 they will be none。In other words， it is already finished。If you need to update。

 just change our manifest and then run and apply。So what would it be like in this case here。

 we have it here too， in that case you saw our events。What are our logs？



![](img/a63c5f6ee89f3ca5ed76870d09703228_15.png)

So， for example， let's open our manifesto； our file is to be placed as a replica。

4 let's save it here Save here， let's apply here again with CTL applyly。



![](img/a63c5f6ee89f3ca5ed76870d09703228_17.png)

It's the name of our file， our manifesto。Minus f。LesD。 Now， yes， we can see。

It will give an error here， but it will configure， okay， he'll set it up。



![](img/a63c5f6ee89f3ca5ed76870d09703228_19.png)

Or you can update your image， for example。We are using the blue version。

We can upgrade to a green version。And put another policy like always。

Let me see if there is space Leave it as always， you can leave it as pull policy。



![](img/a63c5f6ee89f3ca5ed76870d09703228_21.png)

Let's apply again。It has been configured。So you can view it here。

 it doesn't describe all of our events。Here we have our deployment settings and all our messages。

Scarlet and everything。Here we have our two World Series and a replica series 4X4 replica created so we have here。



![](img/a63c5f6ee89f3ca5ed76870d09703228_23.png)

Our settings This is perhaps the most important part yet to put a warning。

I consider this warning to be very important and here is the notes so far for you。



![](img/a63c5f6ee89f3ca5ed76870d09703228_25.png)

The file there in Dock。This page here， notes。Then you take a look at this part of the documentation。

😡。

![](img/a63c5f6ee89f3ca5ed76870d09703228_27.png)

We can add， I find it very interesting here below our metadata， you can put the A here。

In that line of the name。Then you can come here。Be careful with the spacing。This is important， oops。

 this won't give an error。All set， be careful with the Tadu part。Our spaces If it doesn't work。

 I'll do the configuration here。Let me correct that here。One， two， let me see。1，2。Exactly。😊。

Otherwise， there will be an error here in the notes section。So it's always too。Two spaces。Okay。

 otherwise it will give an error when creating， he has an invisible identification。

So it has to be right here， look， one， two。This is interesting here because when you make an image change or any kind of change。

Image change change， it's always good to use this key of ours here， right？Which is chaos or chaos。

 right， which is the cause of the change？So changing from green to quard。

 then you come here and change it。

![](img/a63c5f6ee89f3ca5ed76870d09703228_29.png)

Then you come here and apply again， see if you haven't made any kind of temptation error。



![](img/a63c5f6ee89f3ca5ed76870d09703228_31.png)

It's on the side of the spaces。All done。This is very interesting because with it we can see our rollout and our changes。



![](img/a63c5f6ee89f3ca5ed76870d09703228_33.png)

Let's see， So let's do a CTL here。It is the root command。Here status is our deployment。

Deployment art。So we've already given our rollout here。

 and now we can see the new and old reapply sets。We have already done this in previous classes。

The getet minus white command。So here's our settings in case you want to take a break。We can do it。

 no problem。Here， what we created here， demomo Guard， blue and Green。

 has already given us a case of some kind。A problem， we can use the PA command。

 which is this one the CTL rollout Pa file only changes the status。To pause。

And press enter if you want to go back。Just run ours， he summarizes。You can see our get here。

And we can also use the summary that it will run， that it will return。Where did you stop？The summary。

 right， some people say，" so you can also see a stock of ours， use the same command exchange。

By the word summary and by our history command to see the history。Look how interesting。

 here it always shows from oldest to newest， we just made a note。



![](img/a63c5f6ee89f3ca5ed76870d09703228_35.png)

So we only did one in this case here， which is our change case， which is this little part here。



![](img/a63c5f6ee89f3ca5ed76870d09703228_37.png)

This key， right of notes。So here are the IDs。And the note history。

If you want to see this type of review in more detail， here you use the same CTLTL rollout command。

History deployment， cut and use the command revision revision and put the value of number two here。

An example。Just so you know， here we have all the changes we made， especially in the part。

Of the annotation。So that's also a pretty interesting part， if you want。

Let's change our room back to blue。

![](img/a63c5f6ee89f3ca5ed76870d09703228_39.png)

Then we'll apply it again， so let's see here。Let's change our green to blue here。

Let's write the word blue here。Yeah， let's change green。Here we will change it to blue。

Changing over there。Changing too。Oh blue， from the room， I don't know。

A message here any little bit matters。The message is just for you to see the change。



![](img/a63c5f6ee89f3ca5ed76870d09703228_41.png)

Let's apply the change here so we can see。Apply here。So we can see and restore it。Clean here。

Look how cool， another one has already been created here， so it's always important。

 what always happens CTL apply， so with that we have here the entire history of changes。

This is important， we have the entire history to keep things organized。

If you want to roll back from the third to the second， we can do that。

We use the command and use the command， the same command as the CTL rollout and use the command Exchange for。

History， the command。Which is a rollback command， so to speak。

Then you can revert Schwartz's deployment。USAA no plural， in this case here。

 deployment is the command that went。Now we can use the handle anywhere in the rollout if you want。

We can also see the numbering。Let's see our assets， how did it turn out？Here we have green blue。

 we have blue green， and we go back to blue。So we can see。And let's see our history。Here look。

 do you see that too was removed？One，3， four， we went。

 we were able to see that there was a missing step。But we can change it if you want Look here， look。

 we did it， one，2，3。We walked a little and he disappeared。It was 1，2，3，4。

 you can also specify a specific version。I want to take a walk， Let me go back to our command。

 Have you been here？Oops， here it goes。There is our specification。For example。

2 revision equals number3， for example。Or number one。And we were able to use it。

If you use Endo just without anything。Without another review， he will understand， so by default。

 which is equivalent to zero？So if you don't specify， it will stay back there at the beginning。

So that's the setup part。Three or four or five； you see here how I chose one and one had nothing。

None then it will be as if it were， I'll bring it forward again now， just right。And finally。

 we can remove it， let's now remove our deployment。So we have two ways for us to remove it。

 which is CTL Dete。What about the name deployment？Deployment， sorry， in plural。That's one way。

It was removed either by the CTL Delete file itself。

It's the name of our file since it has already been removed then it will not be removed again。

 so this and these are the two ways we can remove it correctly So guys， that's it， if you liked it。

 I took a basic class on deployment What is it for how do you configure It's basically you updating versions using the root command。

 seeing some other concepts here about revisions？If there is any problem。

 we can revert to a previous version of our file R。Manifest through our history。

 this is very interesting because it helps with our development。You released a new version。

 did you have any problems， did you encounter some kind of bug。

 then just use one of the reverts by viewing history to see the history and you can return to the stable version。

So guys that's it， I hope you liked it， any questions or queries can be asked directly on our course forum。

 remembering that all these commands are there for you to download any type of change in the file。

 sometimes an update to our Kubernetes has to change something。Always look at the file；

 there may be changes in versions。

![](img/a63c5f6ee89f3ca5ed76870d09703228_43.png)

So that's it below for everyone。