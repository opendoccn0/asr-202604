# 【全集】密歇根大学-基于C++编程的数据结构-中英字幕-1080P-p03-Lecture-3---容器--BV1KfNFzrEtd_p3-

别了。Already。Happy Tuesday， we made it。 You guys arrive for no we got in， okay， yes。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_1.png)

I was fine with the snow。 It's the ice that got me。

 I was trying to shovel my way out after my Thursday morning class to get here。

 and I slipped and fell not even bad， but I'm an old person now， and it hurt。

And then it hurt to sit and I was like。I just got I'm just going to go take some micro girlfriend lay out like I was not going to drive an hour in while it hurts。

 sit you in the comfortable chair when it hurts。对。But。You know we got there so all right。

 these dates were all wrong here I know that they repeat from February unless there's a leap year and I don't know how I screwed that up so let me go fix these here9 seven and5 its four1。

3，10。Eat。15 and 17 okay those should be better here so we're a little behind we didn't get into our containers yet that we wanted to get into so you got to talk about the project got to talk about containers。

It's not going to take us all that super long here， so I think we can start that today。

 talk about the project today recursion might take a little bit longer。

 but we'll get to containers today so we'll call this。Cauch a week。Couch up time。

And then we'll throw this in here， you point review and containers and recursion。

I'll do 11 and 12 and we'll see how far we get here。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_3.png)

Should be okay， so hopefully all those dates are good now goes back here。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_5.png)

Okay。Yeah，Good afternoon。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_7.png)

Yes。All right， so let we play our visual studio I we'm going to go look at the project。

That's why I had so many emails with submissions okay I got it it's likem getting email after email after email after email so ready our class and test cases here right for all this fun stuff here as we go oh let's work on this one first if Vi Studio will load。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_9.png)

Consul app， call this Project one。No。I'm actually going to uncheck this box because it'll make the unit tests look nicer because then I'll have a folder for my solution and then I'll have a folderer for the project and I'll be hold for the unit test within that it'll be a little bit nicer ahead of time so it's project one project one。

But then they'll have project one and unit tests as all you don't have to have it like that。

 but this will just help keep it a little more organized as we go。So。All right。

And we don't actually need anything in Maine at all here because we're going to unit test our code here from all bunch of classes。

 we're going to go add a new。header file here and again I'm being lazy I'm putting all my implementations in the header file I've acknowledged it's bad I'm sorry I'm just going to keep repeating it here as I go so we'll call this one unit。

And we can， oh， that's too big， we can have our class for units。

I think yeah we're going we need the namespace right because we've got strings。

 yeah we'll do using namespace。Standard and include string。😔，Okay。

 so in class for units here of our private section。

L our public section so we have a bunch of private attributes for unit right looking at this sort of UL style diagram here's all the attributes。

 we didn't have any functions I'm sorry here these ones are the functions here so attributes first and then functions we'll just go drop these in here。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_11.png)

![](img/8fb9df090e5ffdebf34e4c6d6713e012_12.png)

So we're a little bit backwards though， right because UMl is backwards for fun reasons here。

 so an in for attack power great an in for hit points。Now， interestingly here。

 if you need to keep your hit points between zero and max。

You probably need to know what your max hit points are。Right so。It wasn't specified here。

 but thinking about how I can go change it or keep it between Mac。

 that's the sort of thing you're going to realize， oh wait。

 I need another attribute here for Mac hit pointss。系。You might have found a way to do it without。

 but that's probably the easiest way here。Okay， oh you could like make a new unit and see what the hit points were。

 but that gets real messy， that's sort of like a double for range。😊。

It's going to be squared root of two to start and then its for X position and Y position now some people like putting these all in one line。

 I'm not some people， I'm very much like having them all on their own。

I don't care if you put them all on online line that's fine too， some people think that's better。

 sure。Doesn't matter one way or the other to be。I just like this way and then this boolean for is alive。

Now we can use this one here。We could also， and if you would there out the time turn this into a function because really this is。

 do you have any hit points？If your points are zero you're not live。

 so it's calctable computable right rather than storing it as an attribute because then you have to remember to change it all the time here so if you did move that to is alive over here is alive。

And you just return hit points。Not equals zero， I' have been great with that and I think that's probably even easier just save us a little bit of time。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_14.png)

Okay， and then functions， a virtual function we want this to be overwrittendden by our child classes attack that takes a unit pointer。

 we'll call the target。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_16.png)

so on a virtual function， we'll call attack that accepts a unit pointer as the target here。

And we don't have to do anything with it yet， but that's okay。

ops virtual sorry void if there's no return type on this one。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_18.png)

And then move so and then we'll also have a virtual for move。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_20.png)

Function。Oops， boy， we're not doing anything， we're not returning anything here for move。

You don't really know how units move right now， other classes have their specific rules around moves。

 right？

![](img/8fb9df090e5ffdebf34e4c6d6713e012_22.png)

No。We need to figure out what makes sense for these once here， right if these are private。

 we need ways to go change them here。But we don't always have to go set these things right if hit points should be between zero and max right there's a way to like deal some damage when you're attacking we're probably not having a public function for set hit points if you went that route that's okay that didn't say you had to but I think。

It doesn't make sense like call it set， that's not typically how this sort of thing works here。

For range， this is going to be set once and stuck there there should be a way to change your range so there probably needs to be something that's passed into your constructor pack power doesn't seem like it changes ever so something in the constructor X and Y change based on move right move will move you a certain way。

Right not you just go change your act and change your watch so we don't need sets for those your team doesn't seem like there's a way to change that。

 we don't need to worry about that。So most of these then just have getss。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_24.png)

Right so we can have our get functions for those ones and again I don't want to have to go write all that here。

 so let's go ask our chatbot here。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_26.png)

嗯。嗯。All to get functions for this class。😔，And I would paste in the whole thing， but I'm feeling lazy。

 sorry。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_28.png)

GPT。Promps， right good functions。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_30.png)

is that okay， and we've done it before we would have the rest here？Care functions。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_32.png)

Okay， now we get it Mu get functions I don't want to write those myself but I hope you didn't write them yourself that's just a big waste of time。

Okay it didn't give me the stupid comments this time last time was giving me all those stupid comments right oh it started here with the getter functions there we go that's very useful comment here right you didn't know that this was a getter function or this one a getter function。

😊。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_34.png)

![](img/8fb9df090e5ffdebf34e4c6d6713e012_35.png)

Very helpful for you。Okay， so got our gets。 So again， none of those things really set。

 but if we don't have a public set， we need a way to pass them into the constructor。

 So we need a unit constructor then that takes a bunch of values here。

 you can get an in for attack power and in for hit points。 We need a double for range。

 but that should default。Right， so we need this to be a default option here。

 so that shouldn't come not at the beginning here unless we're also defaulting x and Y and team maybe have string for team and then a for ex position。

In for my position。Right， so in here then we can default range to。

Scrore root of two if we want to here。Right。And it's a bunch of this attack power。

This arrow attack power equals E。Make powers， the attack power。

And this arrow hit points is the hit points and then my max hit points right is the hit points so i'm assuming you probably get created a max hit points maybe that's a bad assumption but that's what we're going to go with for now we have a this team。

Is your team？You made this exposition。Is the ex position， this y position。

I's the y position and then this range is the range。

So we' go set all these things and we don't have other set functions for。

The construct's job is to give all of our attributes values。

And if you don't have a public set function， you can't take a default。

This is not going to work for you here。Okay。The unit had a close。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_37.png)

Right。😊，But not quite done so the virtual function right see if they're within range then do this and then we attack we reduce their hit points by the attacker's power。

 so if we don't have a public way to change their hit points we need a way to do that。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_39.png)

So we need a function like avoid， I'll take damage or something here， but takes a damage。Yeah。

And this will change my hit points then， so my hit points。

mininus the damage and then I'm going to check hey， if my hip points is less than zero。

 we'll put hit points back to zero because the idea is that stay between zero and the max now also then we can check right I guess else if my hip points is greater than the max hip points。

是。We'll set hit points， equal max hit points。Exent points right if you didn't have this。

 that's okay right but hopefully you had some way to give them back hit points I just know if you pass a negative number now you're going to go positive。

Right that's an option right lots of ways to go about here。

 this is seems like it'd be useful to have to take some damage for a unit。Okay。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_41.png)

So then attack right we need to see are they within range and should we attack the base on our team right so if that's two different things we can have that so let me just make of that a private function here so bulloleing is within range。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_43.png)

Given a unit pointer target。So we can just compute it here so if you're going to say if something's true return true don't bother just return it right save yourself typing here so we're going to take my exposition plus their targets get。

Get exposition。Squared more sets of parentheses。嗯。So mathed up how， is that what that one is now？

Yeah， there's no shortcut for that that's po， including now。Yes。

or could it multipied by this again too is it math。h or c， is that what you get here？

I think both work， trying to remember which one you usually do。啊。I don't know， so that that。

So not do it for me？啊。It's really CM thought math Ator， that's a CMM。Sure。Mas stop。

I'm gettinging nothing as's just there now， yep， thank you。All right。

 so the double to what is it xes the power？Oh my goodness， power， that one。

Another set of parentheses。Comma2。Right， is that the right one？It。Is terrible here。For overloads。

 none of this is helpful left and right that's probably the right number anyway。

 so that square root squared plus the power of。Why position？Must the targets get why position。

W position。W position。All of that to the power of two another and app parentheses here this。

So those two put together then the square root of all of that then。All， so square roots。

Of that is that range greater than or equal to this thing here。Goodness。Screw of the power of that。

Right。That's our basic triangle were so we have a little helper function for it。

And then we probably want another one like should attack here right if we're just going to combine that you don't have to put these incentive functions。

 but again a little overkill is nice here for illustrations should attack a unit target we'll call the target or unit pointer we'll call the target so we're going to return self dot。

This is our team。Equals chaotic。If we're chaotic， chaotic， we're attacking anybody every。

 no matter what or yeah， so does this have to be private， No， all， if it's not specified。

 usually if you're adding stuff， you probably want to make it private。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_45.png)

Just that idea of encapsulating of our details and giving someone an abstract interface to work with。

Do they really need to know if my unit should have taken on a unit， probably not。

 not wrong to put it there， but just limiting what's publicly exposed is usually best。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_47.png)

So if we' chaotic or my team is equal to。Us and the targets。get team。Is equal to them。

But that one in parentheses， right making sure we're ordering these properly here。That one。

Ended together。So if I'm chaotic， I shoot or if I'm us there them I shoot or。

If I'm them and they're us。I shoot。Right， if any one of those is true， we shoot。

 we should attack them， right， Okay， so then to attack。Right， we're going to say if。Hes within range。

Given the target。And should attack the target？If we are， then we'll do target。 take damage。

 given our tech power。Right。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_49.png)

So reduce their hit points。Byre our attack power。So again， if you had a set， you could do the set。

 you'd have to get their hit points and subtract my attack power and then set it to that value。

 that'd be okay too， but again setting doesn't feel like it's a good fit for this one here。Okay。

 so we've got attack we've got。Virtual move， we don't know anything yet about move， that's okay。

 don't really have a good way to do that one here。Okay， so far with unit。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_51.png)

Okay， so now we need to know， does it work？系。So all the giftss are really boring in here。

 I'm not super interested in those， but the attack probably should do something， right？

So we want to test that one right any code we wrote is worth testing and attack will use take damage。

 it will use my should attack will use night within range here。Okay， so let's go write some tests。

 So I'm going to go up to my class here and say go to。

Oh my goodness no that's it doesn't do that when I forgot I going to go to our project and I'm going to add。

New project here， we're going to add the test project。The nativeative unit Test project。

And sure unit Test one is fine， we'll create that one here。Excuse me。Okay。

 so from here then we're going to include dot dot to go folder slash project one。You with H。Right。

This way they're all on the same I can show you this in Explorer here。

So I've got a project one folder。For my solution that is the solution file and then a subfolder for the project with the project code and a subfold for the unit test for the unitt code it's a nice way to organize it here remember the other one here we ended up with like unit test being in a weird spot here set in inheritance like we have unit tests inside of that but not in this one it just。

It's okay， so like some were subfolded and some wasn't。It's not the biggest deal。

However you want to go about， oh yeah， when it ended up with unit test one here for this one。

 that one was ugly at the same level， it was no fun。

So putting it in the folder is nice so we're going to go test out unit so test method。

 this is testing test。Unit attack。And we're going to arrange。We're going to act。

 we're going to assert。Okay， so variables that we need， right。

 we need a bunch of things we don't really care about most of them except for hit points。

so I need a unit。We'll call this one the attacker。And these should be pointers or at least the target needs to be a pointer right So I pass a target here。

 it has to be a pointer。So we'll make an attacker。You're making both pointers。

 right why not so unit attacker equal to new units。

We have to give it a couple things right so I need to tell it it's attack power so if it's attack powers five。

 five hit points， team doesn't matter， exposition， y position and range of square root to two that's fine here。

And then a unit pointer for the target here is a new unit five and five and team does matter here that's right。

 so we do care about teams and maybe in us and of them。And then if they're at 11。

 that should be this square root to two。so it should be within range here。

 so I should be able to hit them， and if I'm doing five damage。

Right I should go down to zero hit points We could even check that right we could do maybe if I have。

10 attack power here they should still stop at zero。If I want to check out。

 does that if block work here， so I'll have an in for expected hit points。As zero。

 we're going to act， let's call the code， so we'll say attacker。Not attack， target。

And then I in for actual hit points。Actuaual hit points is my target。Get hit points。

And I'm going to start， do they match， right so a。啊。This says cers full and colon are equal。

 there we go， the expected and the actual。Os expected hip like ce。Did they match？Now。

 if you don't have Viual Studio on Windows， you could do it in the main method。

 you just have to go and， you know， if these match then print test passed else print test failed or if wanted to do it there ass just a little uglier here then you don't get any of the fun stuff here。

Fantestastic Expr， we'll go ahead and run it。It should go ahead and discover our tests。嗯。

It's really dry lately with all the cold in look art has passed， we're excited。You're excited， right？

It worked， life is good so I feel like it's probably doing pretty close to what it should be doing here now we didn't test all of it yet right we didn't make sure we don't attack somebody。

Because we've got to check here right， technically that line of code is running， right。

 this this line of code ran。But did we test is it doing all of the things it's supposed to do No。

 I don't really have a great feeling for that yet， so I know I got back a true。

But I'm I going give back a false at some point I'm going gonna give back a false within range here。

 you know you could go crazy with tests and I could write 50 different tests here。

 but I want to make sure that I am within range works and that I'm not within range works right so I'm going to do another one here so we just copy this here this is attack works here sure go copy。

So if you stopped at this one I'm okay with that right I just it's probably better to go make sure this is correct here so won't pack out of range here。

 so if they're at22 then my expected hit points to be five。That's it。

 they just have to change a couple things， so it's a lot of copy paste， right？😊，We'll give it a try。

And their hit points is still five life is good right they kept the number of hit points they had because I didn't attack them here so I feel good about that one here。

 won't attack out of range and then how can we also test won't attack same team。Right。

So for both uses， then and we're at 11 here， it shouldn't attack。

 we should still have five hit points right， let's go that test that one out。

So in just being thorough， trying to make sure that all the things we wanted it to do。

 it does do here and all the things we don't want it to do， it doesn't do。

Whi sometimes is the bigger list and that's okay right so we've got unit feel pretty good move doesn't do anything so I don't think you need any other tests we could test the construction all the gets but that's really boring and I don't particularly care I think I told you that last time so an infantry extending unit it has a specific attack by hit points and a specific way to move okay so if move is virtual we need a way to be able to change its behavior for move here。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_53.png)

![](img/8fb9df090e5ffdebf34e4c6d6713e012_54.png)

Where does their move go here virtual for Mo？All right。

 so we're going to go add another one now I like one class profile again that's just me so you don't have to do it that way you could have them all in one if you want here。

 but I'm going to do one profile because it entertain me here here's infantry。

So this is going to import unit include unit， sorry， include unit。

H and using Navaspace standard oh we actually we shouldn't need any of that right because we' get it from the unit file I think so class for unit then I'm sorry。

 infantry tree。Private section in a public section now what's different about unit well we know what attack power and hit points are and then it has a specific way of using Arab moving here we're going to have to override move。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_56.png)

Does attack work any differently？No， it's virtual， but we don't have to override it if it does what we want it to do。

 so we're going to change our constructor here so we always have five attack power five hit points。

 right？

![](img/8fb9df090e5ffdebf34e4c6d6713e012_58.png)

So like a instructor， then so for this is an infantry instructor， now what do we need here？

 so my main infantry， my unit needed。InP hard hit pointss we know so we need a team using an ex position a Y position and I know what my range is right so I only need a couple values here for infantry。

So I need to call my super class instructor， right so that was was a unit colon colon unit。

So was that right？5ive and 5。Eam exposition， y position。Rangngeel sign。I is this how we did it。

 I don't even remember。I think you can also use the colon over here， right？Is that it unit Yeah。

 I think we did it that way right that was the other syntax。Okay， we'll do it that way then。

I think both ways work here。嗯。Co and colon unit。No。Did't like it。Just a unit。Oh。

 I never inherited from it。And here from public units。That would be helpful here， right。

 if you told me inherited。There we go now we'll say okay， pass these values on okay。

 lookll at that we can write code eventually。That's it another little special here。

 right and then a void for move。😊。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_60.png)

Now， this one gets a little weird and I was expecting more questions for that。

I don't know if you guys just don't like to ask me questions or if you just assumed you knew how it was supposed to work but。

You can either move X or Y， no more than five units， so to get that information。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_62.png)

You have to be given it， so we probably need that to be。Passed in。

 So I think it makes more sense than if the virtual function。Take some infrx。And then for why？

wasn't specified with this's one of those things that， hey， we got to think about it。

 what makes sense here？Okay， so if this one has an x and a y。Here， and this is an override。

Right now we can move given an x and y here right so we're going to check if x does not equal zero and y does not equal zero well then bad stuff happens here we'll raise of some sort of exception throw and exception。

Exception。😔，Bad exception。There we go， invalid， an argument。valid argument。

 but I have to like go include cheese， that's awful， include standard exception。Sure， email argument。

一五好。Exhale line sure， why。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_64.png)

And if you did throw an exception that's okay， I don't think I specified it should throw an exception。

 but these are things we've done before， so we have learned them we're probably going to keep doing them here but wasn't point specifically for saying use an exception here so either x or y no more than five so over they're not zeros great。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_66.png)

Then， if。X is greater than5 or x is less than negative5。 can't move that far。Yeah。Can't move far。

I guess we can throw on the y's as well here then or y is greater than five or y is less than negative five。

Should you like the absolute value of why that sounds better right we already have math。

 I think we already have maths right abs。Thanks。Creer than five or abs Y。

Look at that we saved like an inch of code typing here， I already typed it and I had to erase it。

 but this feels better， right， do they feel better？Okay， we like that one here。Can't move therefore。

 otherwise then I'll take my exposition。Now。don't have access to exposition。Right。It's not public。

I can't go change x position， I can't go change Y position。I've got options。

 we could go to unit and make that protected because the protected level。

 which says your subclasses have access to it。Right。

Or we can make this one actually go and change and just override it with the checking here。

 between you want to do it。Protected， okay， I like it。So Annie protected。Level of。

Values here and we'll put them in protected。Read to go here there we go so now when we go to move I can say okay x position and now I have access to ex position plus equals the x and a y position。

Plus equals the y now I don't know which one's which， but I know that one of them is zero。

Otherwise we would have had an exception。Great， I can just add them to both and it might not do anything。

 it might do something。 that's fine。Ihy is that one gray in this one not gray that should be gray I think it's just visual Studio being dull yeah either so this one doesn't have to do nothing this one could go and change them here at this level if we wanted you could say hey x position plus equals the x and y position。

Plus equal to the y， and then we could just call our superclass version of it here。

 so this is protected access。Ted access， otherwise then we could say， hey， I want to use my unit。

Co on Col。Move given x and y right so I'm overriding it。

 but I'm still going to use it this way if I want it here。Using。ThatsCas version。

So it's probably better to do it this way and override it was protected and not have the logic be here。

I don't know， you know， totally up to however we want to implement it here so it's know optional I'll believe that commented out for now。

Okay。So that makes sense， so what do we need to test here？

Well move it's the only new code we wrote was move right for infantry。

 I know it's got specific values。 We could test one to make sure we passed it five and five in the right order。

 That's probably a good thing to do。 I'm just feeling lazy right now。

 so I'm going skip it but ideally we got to test for that。 but yes。

 we passed now and five is even ugly here too like it would be better to have those be static values probably right let's have a I don't know attack power。

There's five。😔，An int or attack power constant int to attack power rate。

 we can make those a constant int。Hit points is five or something like that you could use a hackbar hit points。

Yeah。This is probably better， let's try some good habits here。Okay， so we want to test it。

 so we'll go to our unit test class here。And then。If you want a unit test per class。

 that's probably a little excessive。You， sure I don't know， I say I like individual classes here。

 but then I do different ones here project one。Infantry， let's go test infantry。

 So this is test unit， Test unit， test unit。But essentially the same idea here， right。

 we copy paste in， maybe down at the bottom。This is test Inry。Infantry move here。

So we're going to arrange， we're just going to use an infantry。

 we're going to act and then we'll assert so we need an expected x position for expected x。Position。

 I don't know if we move one， we go one and an unexpected y position is zero。And we make a infantry。

 so infantry。I we'll do pointers， I don't think it adds anything to be pointers， but why not here？

Infantry， new infantry。And we give it then。The team team doesn't matter here。

 we can just give an empty string here and if we give it 00 all right。

 we've set it all up and we're going to act， we'll call our infantry。Got move， given 1，0。

 my new exposition don't move y at all。 And then we'll get our actual exposition。It is my Inry。

 gi exposition。With some parentheses there and then an actual Y position， or just copy taste。

Get the Y position。Can they begin an assert？Sert colon colon cap， right。

 ct colon colon are equal by expected exposition。And my actual exposition。

And then we'll copy paste for y。是。Y position， right。

 so it should have moved x here right and not moved y should be。 that one seemed to pass。 Now。

 it shouldn't let us do other ones here。 right， So we've got our。

I think there's a nice way to test for exceptions here， we're just going to cheese it is that okay。

 I don't know if we looked at that before， so I should be at 00 if I screw this thing up here so if I try and move 10 here so I'm going to put this in a try block。

Here。And they're going to catch how we want to invalid argument。Yeah， I don't know。 extra。

And then we can say， hey， here's my string for error。Gots solve but nothing here。

And then I can set my error to ex。1s。And I can have a string for expected error。

Is I forget what we said it here， right can't move that far。嗯。Okay we're that far， so I'll try。

 we'll catch and then we'll assert by。是是。Or equal an expected error。And am I actual error？

What do I call it and it should be actual error。And the actual error right did they match this is cheesy。

 but it's going to get the job done here I think there's a nice way to do it with the assert library and I just don't remember how to do it right now I don't want to Google。

Oh goodness， bills， when we do here。Me function， oh I forgot to change the name of it here test infantry move。

 this is won't move too far， there we go。嗯。He， we won't move too far。 I passed here。 right。

 And again， one more time then。Cpy based， won't move。Both x and y sure why not。

 so go copy our error here can't move both x and y because I don't remember。

So if I try and move head and I'm sure it doesn't matter right。

 because he's going to check that one first not。And then I'm also checking it didn't actually go anywhere it stayed at0 zero where I put it here and raise an exception。

 oh， that's the wrong button here。I don't have any main code here， test Explorr run tests。什么说。Hey。

 your so far？All right， awesome。Okay。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_68.png)

I think we're good with infantry and artillery。Basically the same thing， but Lou is different now。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_70.png)

Feel a little bad， but that's okay。 All right， let's go for it， let's go add another header file。😊。

For artillery。Tillery and then I'm just going to go copy based remove。Here。

 and then things that are different than right these fives right should probably be another attribute here。

 so constant ints。Max move is five， I don't know why I like the number five everywhere。

 but apparently I like the number five everywhere。Next move， next move。And then I can say， hey。

 this is a artillery。Oh， actually， let me go copy paste this one back because I like that change there。

 then we'll put it back in artillery。Tillery now its the attack power was 10。

 its hit points was one and its move was one or something， I't that right？



![](img/8fb9df090e5ffdebf34e4c6d6713e012_72.png)

![](img/8fb9df090e5ffdebf34e4c6d6713e012_73.png)

10 range oh and a range， there we go in range， constant enter range goes 10。

 so we're going to pass in then oh that should be artillery。No click， please， there we go。

So we're going to pass in a range of 10， we should do range right range should Yeah， thank you。

So yes， it'll fit as an integer because ints are smaller than double so you could pass an int in place of a double。

But yeah， it probably should be a double， it's going to be a little nicer。

I think all that same stuff is here and then it moves one at a time， right？



![](img/8fb9df090e5ffdebf34e4c6d6713e012_75.png)

Oh we didn't have a。I didn't specify hit points， all crap， although I did specify hit points。

 hit points one， okay， it's going going crazy right， and then move is really the same thing here。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_77.png)

Right。Okay。😊，Cool。So。not really a whole lot to test， we could test the move if we wanted。

 but now we're feeling bad because we have the same code twice。

Could't we just do this in the parent class if we tell what its max move is？

I'm glad you asked what a great idea。 right， Let's do that。 Let's put that in our para class。

 So we'll just have this here then。😊，And move it over to unit here。

And then we'll have to define so instead a max move here， we'll have a max move value。

 oops that's probably the wrong。Move and Im Max move。It says， well， what's my max move， I don't know。

 let's go figure it out， so let's go add another attribute here。Probably they can protected。

 I don't know， in case we wanted to change it here and we'll add that in as an argument here。

In for max move and we'll probably default it to zero between otherwise。

 right you just can't move it all to you Tony。It's probably fine。

 I'm going go change infantry right so I don't even need this move function here at all。

 I don't need to override it at all。 I'm going to pass in a。range。

 I should put it in the other order。 That's fine we can pass and two。

And then five right for max move there。And then for artillery。Great we're just going to pass in。

 we already did range and then we'll have a max move that's where you go。

 we even have to be before it， there we go。You can have that max move。

Feel bad with that default here， but that's okay， not too big of a deal。

But now my tests should still pass of all the same codes that's still there。

It's not really testing infantry now， right？Oh， infantry move。Unhandled exception。

Where we get an exception？Infantry。😔，Yeah。Really， the other one's passed though。Move line 69。听完了。

can't move that far Oh， I never set Max move we took it as an argument， we never said it so this。

Max move equals max move。喂。That ought to fix it here now what is an allli unit？

Uninitialized maximum we just did it okay it's just visual Studios being slow now let's try it see that was good it caught a problem。

 tried to be clever here and didn't work。Oh goodness， really？

Unna exception still can't move that far。Maybe be setting next move？

Are we not pass in Max move for infantry？Max move。It's5。Looks like we should have passed it in。😊。

Now I'm curious okay， well that's fun this is this is a good example。

 let's go to our unit tests here and this is test infantry move let's put a breakpoint in。😊。

Let's run in the debug mode so we can debug our tests here。

Is why it's nice too you don't even need the main method to debug here we can debug right in here so here's our infantry class here right it is a unit here and it's unit values that it's not set。

Value of Max is not set， how does the value of max move not set？Didn't it get set here？

In unit to Max move。嗯。It's warning me something。Oh okay。

 let's put the breakpoint here thens try again， go back to test Explorer and debug it again。嗯。

That's we're calling unit constructor。And when we step in to our code。

Our max move is uninitialized where our values here。Because we have a failure。

How do I screw that one up like power and hit pointss don't have values either？Really？Wow。

 none of those are values。Oh， holding them up here didn't work as conants。

 why didn't that work as conants？I have to say static。talk。See if that works any better。Yep。

 so if it's not defined a static， it was initializing these after parent class constructor。

As the order in which things are initialized， so when you create an instance。

 it does the in it the superclass in it first construct first then it was setting these。

 but if I say they're static， it gets set once at the class definition level ahead of time when we compile it gets set。

That's obnoxious that's fine we can go do that so professor yeah so can you go back and what were you saying yeah to do so you need static。

So that therere classes only if you want to use that value in the sub superclass and here is it the way that the order in which they get set。

 so I don't know if you saw when you were stepping through。

 it didn't set the value until we came down。From the unit class constructor。

 So this constructor runs， it calls this constructor。 Then it runs， and then these things get set。

 So thiss also by like setting these things in。Definitions here rather than the construct are ugly。

right。Why is it not like that？Consant can't have an in class initializer what？😔，We know。

What does it not like a member？And I have an in class initializer。

 are we doing that differently somewhere？not， right？I think that's just being done。

They're going to build。I think it builds。Yeah， okay。I don't think that's actually an error。

It's weird。Remember of type concept double con increase from the sper。😔，嗯。

And why is it so upset about this one here， Max okay， that one went away， look no， it's still better。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_79.png)

Let's see what the internet says here。I is it only the double。We declare。😔，All right。

 I think it works anyway that's super weird explanation very helpful it's anything that's like old standard things are really weird。

嗯。If it's in the class， like the order which you initialize it here and if you have your0 file versus your implementation file。

 it can get kind of weird that's lame。Constant expression。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_81.png)

And now compiles fine and C++ 11 plus you can sure。constantstant expression， no。

 if we don't have access to that， that's fine。Well'， just take ignore it。All right。

 so now though artillery and infantry are kind of boring， right， they just don't do anything here。

And I don't even need move to find it all， I don't even want move to find it all because it just works here sure。

 and then Calvary is going to be just as boring。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_83.png)

So again， if you didn't do it that route， that's okay right I'm just as we're working through it here。

 so this one now is 10，5， five， 10 here as we go， so let's make another class for Calvary。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_85.png)

So。Calvary。And we can copy paste that in with our other one here， right it's the same thing here。嗯。

And this is Calvary， I don't even think we need exception here and we just need units。

We don't need the prim once twice， so max move is 10。He points is 10。😔，Tack power is five。

And ranges five。Thank。RightAnd then this is Calvary。No。スス。Oh my goodness。All right。

 we'll do it the old way， you can't double click。🎼，Calvary， why hates me。Great， great， howevers good。

 nothing to test。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_87.png)

Kind of boring now actually as we do with that much inheritance。

 but that was sort of the idea if you find the right way to override these things。

 you don't want to do any extra work。If you did it the harder way， not sure you did the extra work。

 that's okay， maybe that was learning and then Captain is an infantry so this one is definitely different and their attack is different here。

😊。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_89.png)

So captain will extend infantry。 So let's have a new past for that， captain。

So we're going to include infantry。Moving3 H。And a classroom from captain。

private section and the public section， I don't actually know if we need all of that here。

 but that's okay。So we need。Captain extends infantry public infantry right so we got a specific attack bar and hit points okay let's go get those then so infantry。

Pack hour hit points， move was the same， right？嗯。So we said attack power was one doesn't actually matter here because we're not going to do that。

 but hit points was 20 here。And we're going to change the behavior of。Attack。

It're going to have a void for T， given a unit to pointer called a target here。可以。😊。

Now we still want to know if they're within range right do we get a range。

 I don't think we changed our range here so we still range of square to two is fine we need to know if they're within range so easiest way to do that was to move this from unit。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_91.png)

![](img/8fb9df090e5ffdebf34e4c6d6713e012_92.png)

To protect it， right so we have access to it。And I want to be able to use this in my subclass。

 I don't want have to reinvent the wheel here。We can do that。But then the should attack doesn't work。

 right because we're only looking for same team， right？

So we can say if I is within range of the target。And。咩。If they're my team， so if the target。

 get team。It team equals my team。嗯。No， you have get team， sure I can use a get team。If that's true。

 then i'll take target do I don't know we can do damage， think damage of。Target。get maxo points。

Time was negative one。Give them negative max should put them back to max。A little cheesy here。

 but it should work。Okay， but we need to instantiate ourselves with more hit points here right so we need a captain。

And yet function here now we still need what a string for team。

 we need an inx position an in for Y position。And we need to pass all that to infantry。

So infantry needs the team， the exposition， the Y position team， exposition， my position。Well。

 this is not going to let us give it hit points， though。

Kind of a bummer so we can either let that be passed in。

Or give a way to change that to other classes。Might make sense for protected access for this here。

 and again there's not necessarily a wrong way to go out of here。

 but if we want this hit points to be able to change right， we should go make these protected。嗯。Here。

 so this is wow。Captain to change。是。😊，So we can then go to make my hit points hit points is。

Hit points。 and my max hit points。E equalals the hit points。Not the most pretty solution here。

 but it gets the job done and then attack power， we also could change to one if we want。

 we never actually really use our attack power so I'm not super concerned if we use that or not。

We could also make that protected as we wanted to change it here so instead of having to pass everything through these constructors。

 we could go and set them。But most of the constructors have things we want to assess。

So the last thing we have to do is go test it here then， so we're going to test our captain。嗯。Yeah。

So test captain。Heal。Now this one， we need a unit that's damaged to go back up at health。

And captains can't do damage to units and units should be able to damage themselves。

 so we're going to need a couple different units here。Right， so we'll do infantry on us。

This is the attacker。And then we'll have a target infantry。

 actually let's put them on the 17 here because we want to be the else team， of course。A target。S。

No what attackers us。No's okay， sorry， I'm confused your infantry of us。And then we'll be at 11 here。

 so within range and then a captain， hope we got to include captain。嗯。Include。Project one。Ctainナ。

To help if you could spell include， there we go，W why the  typepo wasn't working？All right。

 so we're going to make our's。Yeah， we don't have this in okay。

 so we're not going to do any of that here this here。She。Sp happened。All right。

Captain captain equals a new captain， we should make that a pointer right just for fun we're doing all the pointers Captain then should be on the U teams so it'll heal them and then if they're at two2 they should be within range of healing the target here。

So then the attacker should attack the target。Infantry have how many hit pointss I don't even remember anymore。

Five hit points and five attack power， so it should take them down to zero here， right？

ForNow we're testing of Captain hits so we'll have an expected hit points。I did。The points is five。

Who would make them attack someone else， that's fine。We'll take our captain。 attack。

The target here and then in for actual hit points。That' will be my target do1 hit pointss。

And then we can insert the。A equal expected hit points。And the actual hit pointss。

rightLet's see if that one runs。Should have killed them。

 we brought them back to life because we're magical like that。Oh， it didn't work， expected five。

 actual is zero。Okay， well let's see what happens so captain。In the attack。

 if there within range and their gi team equals myga team。We should have them take some damage。

 maximum points I'm saying，'t let's put a breakpoint in ands see what went wrong here because I think that should work。

S me。Thank。We don't need a breakpoint here， we'll continue。All right， so we're tackping。

So this is our captain， where'res check if we're within range， apparently we're not within range。

Or the team was wrong， okay， and let's go back。Here and let's step into our code step in。

 so is within range of the target here？So my target is at 11， oops， where did that go， one and one。

 I pinned it？And this， my captain is at 22。That should be final let's the captain's range square root to two should be okay。

 so let's step。We got back false。What' we do wrong here， targets。Good position。Is it not plus。

 is it minus， it's minus？No。Oh my goodness， my math is so bad right now。It's minus。Right。Notless。

So we didn't get that because we never had the range being other than。Zero to one， interesting。

Well that's fun， we've found an error with our is within range。We didn't know before look at that。

 so we had a bunch of tests， it looked like it was working， you all thought it was working。

 I thought it was working， and it did not。You had to know。 Good good to know。Whats happened it is。

 it is， all right？嗯。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_94.png)

Sounds good， we got our tests here， so let's take a look。We've got unit class and tests。

 interview class and tests， Calvary class and tests， artillary class and tests。

 captain class and tests。I mean， we actually were able to skip some of these because we put it all in unit。

And I thought that was clever if you thought that was cheating my apologies。

 hopefully would have asked me， nobody asked me if they could or not how I would say go for it。

 save yourself the time right any code you have more than once if you have code more than once you should buy out about yourself good rule of thumb。

And we don't want to feel bad about ourselves， right， because we want to be efficiently lazy。

Project one and they go， okay， all right， cool me push that。Here's product one。W。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_96.png)

And push。All right， so what else were we doing today， we've got to talk about templates， right， see。

No， not templates， this is the containers， right？

![](img/8fb9df090e5ffdebf34e4c6d6713e012_98.png)

We just updated this， here we go， and we look at it in here and'm why the canvas is slow。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_100.png)

。Okay， yeah containers or AD heat type and then we can work on recursion later。

 so we'll look at chapter 11 and our outlooks here。



![](img/8fb9df090e5ffdebf34e4c6d6713e012_102.png)

![](img/8fb9df090e5ffdebf34e4c6d6713e012_103.png)

![](img/8fb9df090e5ffdebf34e4c6d6713e012_104.png)

mters。Really。Thats okay， I went to this at the beginning of the semester and I've forgotten already。

 this one is not interesting at all。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_106.png)

Other standard template library containers we can use so we did this range four base loop we've done these enhanced four loops before I think this is what you guys were confused about at the beginning of the semester some people said they've never seen them before。

It's essentially a read only loop so we spend time with those here。

 we can loop through them here that's fine other things we do then， other built in container types。

whichch are nice so this is more than just vector right so there's a list here list specifically is a doubly linked list this will make more sense once we get to doubly linked lists here once we start doing our own linked list stuff so we'll build it ourselveslf but the Python on the C++ list is a doubly linked list so it's going to be fast at some things and slow at other things here so you can push back you can push front。

Hund and they're fun， it's ways of storing data， you can pop from the back。

 you can pop from the front。You remove a specific item。

 go try and find that item here and all the things you can do。Here。

So pretty similar fronts and backs and things that's the list I will write our own it willll be really fun。

 you can insert。At a given position， so kind of like we' were doing with our inserts when we had our iterator we're removing things。

 we can insert at given positions， you can remove， erase things at given positions with the iterators。

Pairs are fun because they let you store two pieces of data you have the first thing and the second things when you make a pair you get first and you get second so just way of grouping these things together and you can have a list of pairs which can be kind of fun so say hey I want a pair and then a pipe string common int so that the first thing is a string the next things in int so you can group these things together just a way of holding data together in a pair here I might argue a class is better but this is faster than writing a whole other class to store a string in an int it sort of an on demandd and I'm going to store these two things together here as a pair。

Maps you'll spend more time with next semester map gives you a key and an associated value think dictionary it's probably a better word for this。

 so in the dictionary you go look up a word and the associated value is its definition right what makes them unique here is the keys have to be unique。

You can't have duplicate values right and you don't have the same word more than once in the dictionary。

 you just have more definitions because English is stupid and some words have multiple meanings。

I don't know why， but that's okay so you get keys and values so these are a lot of fun here we can play with maps as we go。

And we'll probably do some of these as we go so you can M place add to it。

 you can get the value associated with a key， you can see if the key exists here。

 you can erase the key or you can clear them all out so we'll play with these in lab when we get there a set。

Is just a single list of only unique values right if you're a stamp collector you want a set of stamps so you don't want the same stamp more than once。

That's not very interesting to your collection sure so sets do that so when you go to add things。

 it gives you。I think it gives you an error doesn't if it already exists， right you going to add。

Yeah， insert， if it doesn't exist it it if it already exists。

 we get back the iterator to its current location， where is it here？

With that iterator object and then return false。Oh， they're chess fans， Casper Robin Fisher， Carlson。

It's the number one chess player in the world， Mags Carlson。

 but he's not the world chess champion because he decided he be bored of it and we'll think bother defending his title。

Really interesting and chess just made it into esports officially this year so there's actually a lot of stuff going on and we just had an event today qualifying with a lot of prize money on the line which is really fun good stuff。

 good stuff， count size， so other things you can do with that。

So they even have Nakamura think he's the number two American player for Carro Nakaura just behind Fabi Carano All right Qes we'll write our own queue it'll be very interesting。

 very first in first out think line when you get in line you want the person ins the front of the line to be served first so you get front you get push and you get pop things you can do with those so you're very limited in what you can do and then you think this will be pronounced DQ but no it's pronounced guy。

Sure， so they're like a double ended queuee you can push or。嗯。

Take from the front and you can push or take from the back whether other ones didn't allow us to do that so they just give you more options at either end here and then there's a find function given some sort of structure here from the iterator from the first iterator and the last iterator you can go find a value in any one of these standard standard table of libraries which is kind of fun I'm going give you the value back find if is a little more complicated we're gonna skip it for now you can read about it it's fun you can tell it what you want to find or how you want to get that as a match here so this function is formatted number you can pass that as an argument to the find if you say hey use this function to tell me if it's true or not here not just as the value match so it's kind of cool。

And then sort， this is the built in sort one sorts based on the less than operator。

 so we write our own custom classes if we overload the override the less than operator。

 we can now sort。Which is cool so we can do that with our custom classes it to be a lot of them we start putting them in structures here。

All right。Yeah， we didn't need a whole week for ADT containers， I think this was fine。

That was that was pretty quick， so we've got recursion still we want to talk about and we can do that on Thursday。

And then I think we're doing pretty good， oh we got to start the next project I don't we got time do we have time for the project？

We got to wait till recursion so on Thursday we'll talk about the project then that'll be due then not during spring break but the 13th when we come back from spring break because it'll give us two weeks to work on it Okay and might put us like。

Two days behind。For that， but it be should be okay starting the final project on the 27th versus the 25th I think were。

If anyone really wanted to start early， I can give it to you early， I promise it's okay。

 so all right， anything else？Cool， if not， we'll talk about recursion and the next project on Thursday。

 thanksbook。

![](img/8fb9df090e5ffdebf34e4c6d6713e012_108.png)