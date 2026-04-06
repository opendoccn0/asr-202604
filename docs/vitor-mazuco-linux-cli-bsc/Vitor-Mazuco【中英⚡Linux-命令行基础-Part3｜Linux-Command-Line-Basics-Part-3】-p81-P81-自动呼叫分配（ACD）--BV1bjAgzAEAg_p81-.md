# Vitor-Mazuco【中英⚡Linux-命令行基础-Part3｜Linux-Command-Line-Basics-Part-3】-p81-P81-自动呼叫分配（ACD）--BV1bjAgzAEAg_p81-

Hello everybody， How are you guys In our home today。

 we are going to create an automatic call distribution here。



![](img/1ad3e6826a6c158920c632d62722ea22_1.png)

So basically how does it work， it's the way， right that asterisk uses to automatically distribute incoming or outgoing calls。

Even the outgoing connections， it is also possible to automatically distribute it to customer service agents。

And the function basically most used in call centers。

It has two types of services active and receptive。What sends the messages are the calls that are made？

But how do you work in a call center？The best known function is the function of receptive to the functions it receives。

The connections all right， so see who receives the calls here。

 an illustration so you can understand how it works。Very simple， we have here， for example。

 several connections， several people wanting to call at the same time to us。

Type of extension or a type of extension in short of your asterisk。

And it distributes evenly to different types of channels， to different types of calls， extensions。

It could be yes， it could be late， it could be an IACS branch， a comm in short。

 any type of channel here is served through the Q distribution method。



![](img/1ad3e6826a6c158920c632d62722ea22_3.png)

So this is basically what we're going to do。Let's go Let's take our asterisk terminal。

Let's go to the PC directory。So here we go。In the PTC directory here。

 CD asterisk here we will move and what you can see that it has here。The file I made found it here。

Okay， fine， we have two rules that never configure other types of distribution， but。

We're not going to touch that here， I just don't want it even if you open it。Let's give it a go， all。

We have a file here， we don't need it， it's here， we have a more documented file here。

 even if it's just a file。Okay， you better read it。

 I'm going to leave this as a backup for future use， so let's move the file here。

What is the backup for？All right， let's move， let's create our file from scratcht here。

And we have two types of exceptions。One is the general tab， which is the general settingss。Okay。

 it's the type of extension， the type of context。Sorry about yours。

 you can have many different types of context， many different types。There is no limit here。

Services can have a context for accounts payable， support， specific support， some type of。Product。

 in short， ombudsman。Anyway， you can create several types of contexts here and here in this。

Okay no problem Okay， we have several types of context。

 you can create each one with a different function that you want。All right。

 so here's the gender tab Basically we have the tabs here。

 the basic settings are there for you to use。The main part is this one in the service context。

 we have the strategy part here， that is。

![](img/1ad3e6826a6c158920c632d62722ea22_5.png)

How is this connection made？How is this call distribution done when a person calls and ends up in the queue？



![](img/1ad3e6826a6c158920c632d62722ea22_7.png)

So we have several types， we have the R which is the standard。

 it basically rings every available channel until they respond， by default we have others。

 we have other types of strategy。We also have randomom， which plays randomly or linearly。

 which plays on predetermined agents。In recent queries left that touch the agent or the extension that has been idle for the longest time。

 or touching the agent。Or on the branch that has less time with full calls。

So we have several types of strategies here you can visualize it too。

 I suggest you go to the official documentation to read more about it。



![](img/1ad3e6826a6c158920c632d62722ea22_9.png)

Let's see here in the queries we have here， all the main documentation that I can build。

A cue or even view。The settings。Of strategies， here our memory is for you to memorize。



![](img/1ad3e6826a6c158920c632d62722ea22_11.png)

We have several different types of settings here for you to use。

But I will even leave it in our file better explained。So that's basically it， let's do a test here。

 the class is also default， you can change the type of music that will play until you are answered。

Timeout 15 halves。Ring use cannot use ring sound type。The members too Okay。

 let's add members here that are the members of that one。

These are the branches belonging to that type of context。Context service。

 so only put members here who really belong to this type of service or this type of。Of service。

 I it specific？So that's it here that's basically it。

 we have an interesting option here which is the negative pendant invalid， that is。

 it will treat the members with a negative penalty as disconnected if the person has been suspicious for a long time。

 if the person is not working as they should， will be considered a penalty。Okay。

 so it might touch it more than other types of extensions here。Okay。

 it's a good option for you to activate or not。Okay， that's up to you。

 let's save and let's exit here， let's now get into ourselves。Let's go in。Let's edit the main file。

Let's add it here。I'm going to add it here right below the extensions here of the default extension。

Let's add our cubee our automatic distribution。So here it is， it's very simple then asterisk 70 okay。

 no， be careful that it doesn't have the same extension。Okay， no conflict， then 70 will fall。

 will answer first of all， okay， then answer the cu。In other words， the service。

 the name of your context there in the conference Corps。Okay， so it has to be the same name。

 it can't be different， then we can give it an upgrade here。

It's always good to add a boost at the end。Hello， hello， and how everything is fine again。

Let's go to our CLI。Now， everything worked out。Let's go in its ours。Let's restart now。

Open our show Exsion CLI again。This is asterisk 70， correct？

So your service is perfect and you are already validated。Check that there is no conflict of any kind；

 it is always important to check that there is no conflict of any kind， and also you can use QQ。

Show service。Look here at the name of your context that we created。

 here you have some interesting information where you can check the percentage of attendance。

The percentage of how many， how many extensions were answered， and how much time more or less。

How many connections have you had？Which members or which Is are in use or not？

So that's pretty interesting too， you can also see it's great。Let me see here in rules to no， no， no。

 no， there's nothing Anyway， it's more for you to visualize Now let's do a test here。

I'll call asterisk 70。Let's see how it will connect asterisk 70。Turning it on。

 it calls all extensions。 Do you see all the extensions？He calls at the same time。

We are using the R all option。So you answer someo。He hung up， but you already hung up。

 nobody pick up on 215s， In other words， the timeout is 15 halves， nobody called。

 he answers again until someone calls， let me answer here， Look。One answered， but others started a。

 stop ringing now。So have you called yet already， have you called yet？Let me give it a boost here。

 let me hang up， so it's working here。You can use the customer service show here。

 see here how it went。The information， shallll we go out， let's change strategygy now。Let's see here。

 let's edit， let's get out of the ring， let's go to the interesting option， which is recent East。

That touches the agents are extensions， which has been idle for the longest time。Interesting that。

Sometimes the person， sometimes some people always let the other one play。And it never rings。

 so we're going to come here， we're going to restart here。Let's see how it is here， show service。

 and we will call again。I leave here my asterisk 70 zipper。Dial it to see what the call is like here。

Now， who is he just calling 021001， because the system says that he is the one who has answered the least at the moment？

Okay， so he's the one who hasn't received a call in the longest time。

One option here and we have several of them。You can test others too。Let me change。

 here we also have the RR memory， which basically touches the agents or not， just another 1A1。

 remembering， always which was the last one he called。So he also has that option as well。

Let me put it here。Give it a restart。Show service， how is it？Let's call again。I think 70 called。

Now 021000， because 021001 has already been called， so 021000 is now being called。

 you can see it here。You can follow here which calls are currently being answered。

Now go call another 1001021000 did not answer within 15 seconds No pickup truck in 15 seconds Now 021001 is calling now I'm going to give it an upgrade here Now 02102 is being called I turn off here 021001 on purpose 021002 is calling here。

So guys， that's it。Let me hang up here。I hope you enjoyed it。

 we also have several call center options， very simple， it's very easy。There is no difficulty。

 so that's it， doubts， questions only in the course forum。



![](img/1ad3e6826a6c158920c632d62722ea22_13.png)

A hug to everyone。