# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p16-Lecture-16---快艇骰子游戏-part2--BV1zVAazyExs_p16-

![](img/b98197a5092690c847b07685feef4ac0_0.png)

All right， so now we've got this now， again， we don't really know how to test it right now。

And that's not really a problem we have solved because I can only get random value so we could either go and make a bunch of sets here so I can do that。

Or we could go to something else so why don't we come back to testing in a minute because there's a way we can do it after we talk about the new stuff today。

 which will make this a little bit easier for us to test that that not okay all right。

So the last thing we need is to build the UI for it。So this part's a little tedious。

 I'll build a little bit of it， is that that fair oh， we need the player class， that's right。

 we need a player。

![](img/b98197a5092690c847b07685feef4ac0_2.png)

So let's add a new class for player。

![](img/b98197a5092690c847b07685feef4ac0_4.png)

欢。

![](img/b98197a5092690c847b07685feef4ac0_6.png)

So player is actually pretty easy here， right player。

 you could have a name or a number if you wanted， but really all we need here is the scorecard。

Whether you got these scorecard。I' then a constructor for player。Setets my Yai scorecard。

To a new Y scorecard， we should make this probably a get in set。No。

 so we know we need that should be。Can't do capital in their company。Whats it once。Could be kept。对，1。

Then we have a scorecard。So as we flip between players， right we can see。

If their scorecard has a value or not， if it's no or not。

Everything kind of drives off in the scorecard here。So really， we don't even need player necessarily。

 It could just be a list of scorecard for my players， right， at this point。

 So this might not be very useful to have because we're not tracking a whole lot of stuff here。

So we can probably even skip that right a player is just their scorecard essentially in this game if you don't want to give them names。

 if you want to give them names I need a place to name them and that's fine。



![](img/b98197a5092690c847b07685feef4ac0_8.png)

So we need to place on our toolbox here。We need a button for rolling。You roll button。

And we'll call this the roll button。And then it'll roll。

 and then we need a place to set a bunch of values here so we need some labels。Right， so we need。

That one label and on and on and on。I'll just leave their names for now。 That's fine can。

Change them up later。 This is my die2 label。D3 label。D four label and D five label。Again， not pretty。

 but that's okay。3 label by four label。Enable milk by four label。And I label。

So weve got their labels here and then we need some checkboxes for whether or not we want to roll these things or not。

You're going to add some checkboxes。This is。Hold thigh one checkbox。they can just。

Have the text here for hold。That's probably fine。I can put it in five boxes。

Maybe in the copy paste for me。And。哦。Hold and hold。I think I'll change these names here， this is my。

Wold die2 checkbox。And then I hold that3 checkbox。A whole di four checkbox。

And a whole diveive checkbox。Okay， so you got those， great。

And they're going to be a place to show some scores here and some buttons， right？

I think this is be like。Score ones。Buttoned。This can say score ones， which my text here is。Or ones。

And score twos and threes and fours and on and on on as far as we want to go here with our scores。

Next more twos。Or choose button。And we don't need to do all of them now we can finish that out later that's just more exercise and we'll add some labels。

This is my ones score label。I can't use the number one， which is sad， but that's okay。

 I'll just leave that in here。And then a twos score label。S label。And so on and so on。

 and we can do as many of those as we want here。Now we need something to happen right so in our form code。

 then our view code。

![](img/b98197a5092690c847b07685feef4ac0_10.png)

viewew code， our form needs some things。 So I either have a list of players or I might have player 1 player 2。

 I might have a private Gaci scorecard。For player one， and we got these scorecard for player two。

 over we're becoming this end list here， and then I'll need to know the current player。

 so private Nazi scorecard for the current player。So when I create the form， we in slide。

 we'll say current player equals player one。Right， and then。Probably want to set up some dice， right。

 we need some dice to roll。 so。Nancy Dace。Ill be dice。 so then my dice can equal new dice。 Oh sorry。

 lets starts to player one。Player 1 equals a nuoc scorecard and player 2 equals a nu yo scorecard。

And then my dice can equal a new yay dice。You got some nice to work with。So when I create my form。

 we should be all set ready to go and then I should set some labels here， so my one die one。

One first time I want to call all those labels。Here。This is a die one label， yeah， die one label。

So die one label text is。I you'd like to start？Now， if I would have set them blank。

 I wouldn't have had to do this， but that's okay。 Sometimes I just like leaving them showing in the UI。

So they're all blanks ready for me to roll。And then when I roll， I can go do something so in my。

Roll here。We should wrong。 So take that wrong。And they go set the labels。

Dy1 label dot text will equal my di dot dive1 value， two string。

My die2 label text will equal the I2 value 2 string， the I3 label。

 this is why it's nice to have like everything's named the same it just sort of picks things up for you here。

Die four label。That text equals the die4 value 2 string， die 5 label， text， dice die5 value 2 string。

Yeah。Wheres my format， there it goes， E and then D。So we roll them and we set the labels， cool。

Then we need if we're doing our check boxeses here， so when we check a box here。

We should do something， so when this check changed。

 we should take our dice dot hold die1 equals die1 checkbox dot checked。That's either true or false。

 If it's checked， hold be true。 If it's not checked， hold to be false。

 which is what we want to have happen。 So it works out nice that this is the po。

 We didn't change that to be like。Should roll because then we have to flip this one。

 but doesn't matter too much or the other here。Next we do that and then we do the next one here。

 when this one changes， we do it for die2。Hold die2 should be the I2 checkbox checked。

Now these are a little sad that it's pretty much the same code for all of them。

 but there's not too much we can do with getting around that here。We could check for source。

 but that's going to be just as big to have to like have one method do all five here。

 that's four and4。And then five and five。Now the other thing we want to do。

 though is disable the role button or not。Or we just let the roll button roll every time because nothing will change after that。



![](img/b98197a5092690c847b07685feef4ac0_12.png)

So maybe we have a roles remaining， we could add a little label here if we wanted。

It label for roles remaining。Wow， that was weird。Can we call this our roles remaining label？Meing。没录。

Okay， so my roles remaining label。

![](img/b98197a5092690c847b07685feef4ac0_14.png)

Thatt text will equal they start。Number of times rolled。That's。3 minus that。All of that。Two string。

Right so three minus how many times I rolled is， how many rolls I have left。

 so eventually I get to zero and I'll click it nothing will happen。

 that's probably fine if we wanted we could turn the button off to be fancy。



![](img/b98197a5092690c847b07685feef4ac0_16.png)

But now it should at least roll and set some values when we roll， so when I roll。

 I should get some values， roll， roll， roll， and then they get stuck。



![](img/b98197a5092690c847b07685feef4ac0_18.png)

RightAll right oh， that didn't update though， oop。Oh。

Probably don't want this in my constructor right because I need to update that every time。Right。

 so I probably want a private void。Update。ます。Meaning。To do that。

 and I can call this both in the constructor。And in the roll button here。



![](img/b98197a5092690c847b07685feef4ac0_20.png)

Now it's three rolls remaining， I roll， let's hold the four to see if that works。

Hold the floor see if it works。With that。 And no matter if I check them or not， now。

 nothing should actually change when I try and roll because I have no roll ups。

 I kind of yatszi the very first time I tested this。 This is。

This says good luck right that one's hard to see if we ever get here all right， so now we did that。



![](img/b98197a5092690c847b07685feef4ac0_22.png)

But now every time we roll we want to this is not really just update the roles remaining。

 maybe well call this update labels。Me， we call that update labels。

Because we want to do that every time so I can go to my one score label and I can set the text here if I've not scored or not。

 so if my player not current player。Dot。嗯。One score。Is not known。So if it's really， if it is null。

 right， I want， if it is null。If they haven't scored it yet。

Then I want to go set the label and now people will probably say hey。

 you don't want to go and use much cur racists here。

 but I always like cur racists so why not then this will be my。Vice do one score。Onces no。They start。

 get possible scores。Thatt one score。Two string。So if they haven't scored ones。

 set the score for the ones。Right。Great。Do the same for twos， right if they haven't scored the twos。

 current player twos score。Heres no。Because if they have scored it。

 I don't want to change that value that they have。Right。Now this get possible scores。

 this is a little tedious to do this every single time， so maybe I have a Yatszi scorecard。

Of possible scores。Heres my dicet gift possible scores。This will me a little bit more efficient too。

 because then I don't have to calculate that every single time。

Although I have be calculating a bunch of times since my my two score。A tube score label。Next。

Was it not like of this？Oh， that's just spaces， okay， that's fine。哎，那拿能拿能拿。

So now I should be able to do that。

![](img/b98197a5092690c847b07685feef4ac0_24.png)

I want to be able to score this if I want so I should be able to save my score so when I click my score ones button here。

 I should be able to go and save so my current player do one score is equal to I need to get my possible scores here again。

 okay sure。

![](img/b98197a5092690c847b07685feef4ac0_26.png)

Or just the possible scores that one score？I don't know if they nott get possible scores。

Not one score。哎，三的。No， we've got a score here。When I scored the ones after I scored the ones。

I should probably turn this off or I don't really want to turn it off now。

 but now I want to send the next player's turn。Right。It's my current player。我一锅。Or the next player。哦。

哦。I if my current player is equal to player one。then my current player will equal player two。

Otherwise， my current player equals player one。This could be a fine turnern areaary， right。

 if we wanted to avoid it， if else。Do you like using turnern areas， has those been fun？21。

That's backwards， though， if it's player  one， we won't player two， otherwise we won't player one。

That makes sense what this one's doing。 sometimes these are confusing。

 Do you have any like memory technique to。Triarily like。

every time I write a pair function after me teach myself。That happens to me。

 that's why usually I avoid them， I think they're cute sometimes though and we just did a bunch of that when we did the dice I remember the question marks first。

 otherwise it's the colon and if you do the colon first it yells at you。

But it doesn't actually expect a semicolon， like which is weird。

 you have to remember that it's actually used to be the question mark。question like。や就是。

For of our Knowllable stuff， which is weird like we use it for noable or the noll lessons we use the question mark。

 so it's really weird we'd also use it here I don't know is it better to do the FLs。

We can ondo put the FLs back。Right ondue and then。Maybe we leave that as an commentant just in case we want it。

Now the problem is， though all of this logic。Should happen somewhere else， right this should be。

 so let's go extracttract this as a method。Next player。

Because I'm going to do next player in every single button that I do， right？

But then what also happens now is I need to turn buttons on and off。Once I load the next player。

 they shouldn't be able to score the ones of the twos of the threes and the fours if they've already scored them and all the labels should show for them as well right so now we have a bunch of stuff so I can say hey if my current player do。

One score。Is not nu。Then I'll take my score ones button。Enabled is false， turned off。

 they've already scored the one， don't let them click it。Now， really。

 though if I'm going to do this and otherwise say， hey， otherwise set an is true。

I don't need to do all that work。 right I can set the enabled to。Esノ。

And to save a bunch of typing hereop。So。If it's no。It should be enabled。If it's not nu。This is false。

 it should be enabled false， so just works， and we just do this for all the buttons here。

I don't have all the buttons written yet， so I only have two of them， for examples here。

 my two score button is the two score is null。For the current player。

 so as the players change to go to the next player， I'll turn all their buttons on and off。

And then we should also settle the labels。Maybe we still need the F then because we're going to check for the labels there。

We can say the one score label， one score label text is equal to。If I have a score is null。

Then blank。Otherwise， the one score value。呃。To stringed。Let me call问。I think it's a little bit gross。

 but that's probably okay。Like we can either do the buttons first and then the scores first。All。

 so then the two scores label， twos score label。Current player two score is null。

 otherwise it's the two score。Two string。So as my players change then。

It should be go and set the labels right。When I do next player。

So when I score player two then or score twos when I click that button。

Set the score and then go to the next player。Two score is the two score。Go to the next player。

So this should work for two players， right so I might want to label for current player。



![](img/b98197a5092690c847b07685feef4ac0_28.png)

And here， if I wanted， I could also have a label。For let's do a label。Here。

 you what we'll call this like current player。And there's going my current player label。雷中。



![](img/b98197a5092690c847b07685feef4ac0_30.png)

So every time something happens here， what I want to do here。Update labels。

 so update labels then should also update the current player label。

Current player labeled dot text or equal。Current。Player is。 And then what I want， I want the。

Value of player one or player two。哎呃。Okay this。We're just abusing all these turnernaries in here for fun。

 right， so current player。Is equal to player one。Then we get。Player one。Otherwise， we get player two。

Oh goodness， that's really ugly。I can't put quotes inside of that， can I？Okay， that's slide。

 so current layer。Plus， we can append in a string here。Current player equals player 1。

 Then we get player 1。 else it's player 2。No， you to make one。Says player one is not allll hair。

 current player。It's not all here can't be applied to string and Yatzi scorecard。你 the same。

For some parentheses， for some board of operation。So we be able to change players as we go。

 so current players player one。

![](img/b98197a5092690c847b07685feef4ac0_32.png)

Probably don't want to have any working until enrolled， right， that's probably bad。

The one I roll now， okay， now I have a one， so I at least store my ones。I only have one one。

 but I have one it so I can score ones。Oh， you didn't reset any of that。

 So I guess once we update too， we also need to then go update to next player。



![](img/b98197a5092690c847b07685feef4ac0_34.png)

So， then dice should equal。New dice。 New dice。For that player， right， we have the dice here。

 yati dice。And then all my labels should go back to。Blanks again here， oh， all right。

WellAll of that happens then when I do new dice， so let's extract that。

 let's do make a new method here for new dice。Okay， I can call youlace。When player changes then。

 right？You get new dice and the labels change。So the next player then will go。

Well we also have to update labels， right， update labels。And update labels。So in my。Next player。

Next player， where is that one here？Next player we' change the player， do new dice。

 and update the labels。

![](img/b98197a5092690c847b07685feef4ac0_36.png)

![](img/b98197a5092690c847b07685feef4ac0_37.png)

A bunch of different things happening I so player one。Roll all right， let's keep our twos。

 we got some twos here。R roll。All right， we'll score my tunes。I know current players too。

 although I didn't reset my checkboxes， probably should reset my checkboxes here。

We can roll right so now I've got a one Ill hold my one。Pll my ones here， let's go my ones。

And I'm back now， player two， player one already has a score here， so I can't score that。

 so it was looking pretty good。

![](img/b98197a5092690c847b07685feef4ac0_39.png)

All right， so then what did I need to do when I was updating my。New dice。

 right or no updatingating yeah new dice， then we had to reset all the holds， right？So hold that one。

 checkbox do checked。It false。Right， do that for。Hold die2 checkbox， check is false。4our is false5。

 so I love it。 I love when it does that。 That's very exciting。

I don't get out very often because that' the most exciting thing that happens in the day。



![](img/b98197a5092690c847b07685feef4ac0_41.png)

， okay， so now let's roll and we can hold our ones， Btimore ones， score by ones back to player two。

 right， they're all on checks， we can enroll。So。Probably should turn the buttons off when we go to next player until they click role。



![](img/b98197a5092690c847b07685feef4ac0_43.png)

And then turn them on， I don't know， that this seems a little tedious here。

 but that might be nicer so you can't score into the roll。So we do new dice。

So new daysce should turn off all the scorings， right？Until we roll rolling turns on the labels。

Here's my role。ItThe roll button， yeah， roll then we'll go update the labels and update the labels we'll figure out what we should be scoring or not here。

 right？I think that makes sense。When I do new dice， then let's turn off all the check boxeses。

Score dive1， scorere ones button enable is false。Score twos button button enable as false。

But then when I go roll， I can turn on based on and I update my labels。

That's not turning on the button， where do I turn on my buttons， I was doing the buttons。

In next player。I should set those are not。So maybe not a next player， I maybe we only set。

Those have to we roll。I think it would be good to do that。SoThe next player can settle the scores。

 create the new dice。Update the labels， yeah， let's do that and update labels。

So we updated our labels will set whether or not those should be active or not。

 and I think that'll turn that on or not when we roll。

Nope shoot for the constructor that needs to turn them all off。That's annoying。

So we set our score ones。Button， score ones button。Itか one。Score ones， button， enable old。

Is false and the score twos button enabled is false， let's see now。



![](img/b98197a5092690c847b07685feef4ac0_45.png)

So they shouldn't be able to score them yet。Now when I roll。

 they should turn on so we can save a  two， we can roll， save a  two， we can roll， right？

I can't roll anymore Morris so now I can score。Go to the next player。 oh， they're still on though。

 shoot， I want them turn。Of I hit roll。Something in the sequence here isn't right， but that's okay。

 it's not that important。 just you shouldn't be able to score until you roll something。

 but now I can roll get some twos。Roll， get some twos。Score my twos， okay。

 I've updated the right one here。

![](img/b98197a5092690c847b07685feef4ac0_47.png)

Probably okay， because I think we're updating。And update labels。Roll should update labels。

Next player also updates the labels。 That's the problem。 We update the labels at the end。

And update labels turns of on or off。Want roll to turn the model on or off。

Should you make we turn them I don't know， that's fine， we can fix it later。Not too worried about it。

 we would probably turn them all off and then make Ro turn the right ones on。

Does that make sense for what this one was doing？

![](img/b98197a5092690c847b07685feef4ac0_49.png)

The last little bit we have to do is just add the rest of our buttons and labels。

 I think functionally it's all here now， the last bit is for the game over for reset。

So a new game should just reset everything。Make sure we got a button for new game。

So it's probably a bad place to put it here， but that's okay， new game。

 you can just rage quit anytime you want。Or be a safe scummer。

 like just every time we don't get a bad role to start over， do a new game。

 We don't have save and load yet。 We haven't done any file I stuff。 We should do that later。

 So new game then。

![](img/b98197a5092690c847b07685feef4ac0_51.png)

Pretty quick， we basically do these things that we do in the constructor， right set up new players。

 call new dice， update our labels， so maybe all of this goes into a new game。And do a new game。

Ouction us this new game here。RightAnd this one calls New game。New game。And then front Boy new game。

can do all I should have just extracted here for a new game。

So I'll just reset anytime we want we can make that available to start over。Right。Throw it all away。

 That's fine。 Maybe we should have some sort of like diet prompt。 Are you sure you want a new game。

Does that be kind of sad to get that going all the time？

Is this okay if we leave it not completely finished？

We can finish up the of the rest of the labels later， okay， that's part's not the exciting part。

How we' hooked up the UI， right we just call our functions， call the methods in our game classes。

 our dice and our scorecard。We mean ended up not even really using player。

 which is fine we can get rid of player if we want， that's okay。All right。

 should we take another break before we start new stuff？It wasn't quite a whole time。

 but we're getting close to eight when we take just a five minute break。

When I come back and do new stuff， I'm going to go get some water， right？



![](img/b98197a5092690c847b07685feef4ac0_53.png)