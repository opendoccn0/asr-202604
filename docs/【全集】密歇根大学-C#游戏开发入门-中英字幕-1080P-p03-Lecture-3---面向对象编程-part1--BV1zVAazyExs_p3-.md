# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p03-Lecture-3---面向对象编程-part1--BV1zVAazyExs_p3-

![](img/afbf3e8a278ff198478d4e5c0eb42c15_0.png)

All right， happyy Thursday again， just a reminder， I've been posting the recording links here in the GitHub repository。

 not in Canvas。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_2.png)

Just because Im too lazy to copy paste voice apologies。

 but you can get to that course repository from here。Then you can go find the links。

 so I had one person asking about it it's like， yeah， that's where they are。

So right they out there and then in the syllabus here， I forgot because。

It's been a great start to the year here， there's a section here for quizzes。Talk about quizzes。

 forgot about them。So now I remember to do them， so there's some quizzes now。

The first one is the syllabus quiz， it's like three points。

 essentially you're acknowledging you understand the academic integrity policy。

And then if you cheat and fail， I get to turn this into the dean and say， look。

 they said they agreed to the policy。And some other silly questions like how would you talk to me and then stuff like that。

 and then the quiz on GuUI programming stuff。嗯。Take some time if you don't get it in today date that's okay。

 I can just change the date on that right now， I guess。

Not super concerned because I don't think I posted this one until like the other day。

 It remember when I even posted it， let's pump that out a week so ideally I remember to post the quizzes every week after class。

That's the goal。And again， open book， open notes， they're untimed。 look at read the questions。

 come back to them。 The goal is you now go open the textbook。

And then maybe you have to go watch the recordings again if youre daydreaming or something。

 that's the idea with these。If the questions don't make sense， it's because I wrote them。

 please ask me。 I will happily tell you what I meant or what the question means because sometimes they're weird here。

 so like。Some of these are a little silly。Like writing a goI program is basically the same as writing a Con based program。

Is that true or false？So these are easy， but they're not hard。Okay， so those sorts of things。

 So just 10 questions each week。 Yeah I z okay。Wouldn't you say basically the same thing do you mean because well。

 for my interpretation， I was like， I'm punching code into a。C sharprk file on Vi Studio code。

I don't remember what I because's fine it's a point what mean by it's very different what all of our council based programs have a start。

 you hit run and then they finish。I was thinkingThey sit there and you have to like type that。しますは。

I mean I kind of took that for me， you still use functions。

 you still do all the coding pretty much the same except for。Like reading input and writing output。

 obviously is different fi。嗯。You're using it like。Yeah， text boxes and buttons and know。

 as opposed to doing aliner right。I will give everyone the point for it it's okay but yeah I think I saw that would come through so the idea here is it's very different that now we're events driven there's no longer a flow of here's the start here's the finish It's the window shows up and we now have to figure out what the user wants to do。

The user then will dictate， hey， I might type something in， I might hit enter。

 I might click this button， I might pull on as drop down。Whatever order they do it in。

 we still have to deal with it。 So having good defaults and all the paradigm has shifted a little bit to be event driven rather than just top down one line after another。

 So the way that we code things being event driven is very different than the way we would code things with just a console program that has a very clear。

 here's the start， Here's the finish。 So yeah， sorry if that was confusing。

 this is a great example of why these questions are confusing because I write them I'm like， yeah。

 of course， that makes sense。 So， no worries。 I will go in and give everyone the point for that， so。

Yeah， no worries there so was idea with the quizzes so we'll do one every week over the stuff we talked about I've not got to chance to look at project zero yet I'll take a look at those less people turned in project one。

It's probably a bad sign and we had 50 people in the class。

 so I'm a little concerned by the numbers here。But let me hit refresh just in case。Yeah。

 that didn't go up very much。That's a little concerning Yeah I'm just asking。

 so I messed up a little bit。So when I did project zeros before the due date and it was working it was fine。

 but then a few days after the lecture I went back and I made it like more efficient。

By including like the commit history that you Oh， it's fine， Yeah， it's it's all the history in get。

你好，Yeah， so that's the great thing， like if I just go to my GitHub repository。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_4.png)

It's all timestamps。So anything you change， this one here， 2024。Right， I can see when the commit was。

 what date it was。 so essentially if the file' has been changed after the due date。

 I just go find the latest commit or like。They commit closest to the due date that's not after。

And then I'll look at that version， so yeah， no worries about it there had a bunch of stuff on this one here。

Yeah， it gets great， at times Sams at all。There are ways to cheat it。

 please don't because it will cause me all sorts of headache and then you're messing with git commands you probably shouldn't be so。

If you use the Gitthub desktop client， it won't， and it it this work for you。

 another reason that tool is great。All right。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_6.png)

So we want to talk about Project 1， our redone version of our。Stay on a federal jail game right。

 where we have to guess how much we owe the IRS instead of them telling us。So much easier， I don't。

Anyway， so let's pull that one up， nope， I'm in the wrong class here aren't I this one。

 this one here？I was shown you the wrong version， my apologies， you saw what was coming up。

 you're very excited， I'm sure。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_8.png)

All right， so project one， and let me pull a visual studio， we'll go through this。

 it should be pretty quick to build this out here， so I'm going to make any project。

I don't want a console app I want my。Form app， not the dotf framework。 This one should be fine here。

 So let's go project one。Next and create。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_10.png)

And then I have everything from Project 0 here。 I'm pretty much going to steal this code right。

All the same stuff applies here， we just need to know instead of it being some console input loops for what's your income here。

Now we're just going to have a text box and a button and let it accumulate for these things here。

 and then I'll hit show me my taxes， or we can have an update every single time as you start adding your income。

 you can watch those numbers go up and up and up and enough and be thrilled with how much you owe the fence here or we can wait and have give it a button lots of different ways to go about it here So we can have fun with it。

😊。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_12.png)

So let me go to my toolbox， I'm going to grab a text box here。And I'm going to grab a label。

 this is the fun part， right building all this out here。So something in here。

 right we need to tell it what we want it to be called。Text here。 so enter。A W2 income that。

Probably makes sense here， right？And then a button to do something with it。Over here。

And if we call this one， add income。Here。嗯。Bigger， again， I'm terrible at UI。

 I think I've apologized already for it。So if we're going to use this text box。

 right we give it a name here， so here's our income text box。喂。We got the add income button。

 So when we click this button， what do we want to do， Well we want to do something here。

 So we get some code。Now I'm in my co behind。Now， if I want。

Values to be available everywhere in every method they have to be class level attributes。

So we can add classical attributes to our code here。So we want a double。 Do we do integers。

 Do we do doubles Im trying to remember， It's probably doubles， right， for some of these things。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_14.png)

Let's go copy paste。 We had。I know， we had in for total deductions。 Okay， cool。

 so we did integers for those。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_16.png)

So we have ints here， now I don't need to get total stuff。

 but just like I've got some variables here， we'll start them off at zero。Shart them off at zero。

Okay， so I got gross income I have total deduction。

 so these are two values that I'll be able to access everywhere in my class。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_18.png)

And then I'll grow up all my constants here because those were useful。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_20.png)

You can throw those in here。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_22.png)

Again， those are the brackets I was using， we can add in our function here for calculating。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_24.png)

This is all nice and good here， having a little helper function。

Putting it in this location is probably a little funny here。

 You probably generally want your constructors near the top， and it's probably a little better。

 I don't care too much， but that's fine。 We'll put it somewhere。

And then we need a label somewhere so we can show taxes right。

 so maybe a this will be our taxes owed label。owed label， nope， sorry。

 that's all one word taxes owed。Label， and we probably take the text off for now or text is owed。

上不给 take it。So as we go then， when I click my button。

 what do I want to do I want to take the value that's in the text box。

I'm go add it to my total income， so I'll take my gross income。

And I'll add to it my income text box dot text。 and I need that converted。

 So I need that as an integer。 so。part and 32 that par into that purse。Probably a parse here。

 this will probably work again。We haven't talked about exceptions。

 it will probably crash if you give me weird stuff， that's fine for now。

 we'll get to that in these next couple chapters， how we can not crash。I for some reason。

 it's super annoying when apps crash， especially as software engineers and programmers。

We'll learn how to make the nut crash and then when a app does crash。

 you're just pissed off like why you the lady to let your app crash devs and you can have other people。

Alright， anyway， let's add to the income and then。If this button is going to trigger updating our taxes label。

 maybe we have a function for it， we have a void update。Taxes。Ohold the label or something。Co後。

So that I can call that function。To update that label。So to update that label。

 we have to go do all of our calculations， right， so all of our calculations are pretty much the same things here。

 right？

![](img/afbf3e8a278ff198478d4e5c0eb42c15_26.png)

![](img/afbf3e8a278ff198478d4e5c0eb42c15_27.png)

Here's total taxes owed。Here we go， I'll just copy paste all of that in here。

Now I probably should cite my source here， right？Because that's what I expect you folks to do。

So I think I stole it from like everywhere， so I'll just throw it up here at the top， you know。

Rdon version。There we go， it's probably close enough。

I don't know if 50% of this is going to be new work。I'll be honest。

 but because it's the same assignment， I'm not super concerned。

 that idea for like our English papers and things， you should have some original effort。

 I said at least 50%。It's okay guess。We have done already， so don't sweat that。All right。

 so our taxes owed label then it was going to use， so we don't have an adjusted gross income variable yet。

 we probably should make one。Right。I don't know， let's go have a variable for adjusted gross income。

It started it off at zero， I guess。And then we can go and calculate this as we go。

 So I think the first thing that it does is it says my juster gross income is equal to my gross income。

Minus my deductions。Productionions。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_29.png)

Follow deductions， but that's not really going to work， right。

 Becauseuse I had to make sure my deductions were right， so。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_31.png)

Make sure my total deductions is here， now this feels a little bad because I have a bunch of stuff happening。

But it's probably okay。So every time I we update the label， I'm going to see， hey。

 is there a new value here？We could because our button does that。Because as I'm adding income。

 I'm just going to keep on updating this tax label here So either I have to be part of here or I think later I'm going to add the deduction and I'll also trigger the same update the taxes owe label。

 and I can just do the calculations for me。So now I've got all these taxes owed。

 now I don't want to console right line though， because no one is going to see the console because it's a graphical user interface program。

It's gone。 So what I want to do is instead update my label。

 So I'm gonna to take all of this console right line stuff。 I'm going replace。

 So control H or go to edit， find the replace。 I'm gonna replace that with Now。

 I just need one line here for my text label。 Was it Texas owed。Label dot text。

 and I'm going to say I don't know plus equals。And I can replace every time I say console， right。

 come out and console， come out。Right line parentheses。

 replace that with my tax owe labeled that text do append like plus equals right。

 we're appending here， and I can start replacing these things。As I go。Now I've got。

Couple extra parentheses at the end here。 And that's okay。 Sure， so I can go and edit those out or。

I don't have anything super clever at the moment here。

 I probably could go like search for a quote and then a a parentheses then a Col in， but。

This is probably okay。No。The other piece that I'm missing is the new lines。

Because this is just going to string them all together all the way this direction because I didn't that any new lines。

 so I have to add a bunch of new lines here。Al right， sure。

 So I guess I'm going to try and find this。 We'll try this for a， let's replace that with。

The same thing。 So curly race， quote semicolon with。Another environment。

nu line is that what that what it is？It's that new line。

 this is supposed to be the better way to do it， right？That's what someone told me。

P that with an environment new line。 And then I can go through and make sure I'm not replacing too many of these。

 right， So let's go。I want to find the next one。 Yep， so it's highlighting this one。

 It's about to replace this one。 So let's see， all right， it looks good。 looks good。 looks good。

 looks good。 looks good。 looks good。Didn't find anymore， okay。

 because I'd had spaces I was missing here and me throw these some spaces here。Hey， and look at that。

 I picked it up， replace， replace， replace。20。So I have as bunch of new lines。

Probably we'll update the label as it goes here。 Should we try it。 Again。

 we haven't really done anything with deductions yet， but that's okay。 We'll get back to it。

 We'll come come back to it when we go。All， so taxes owed， so let's say here's 10。

000 add some income。嗯。Well， nothing yet because the standard deduction， that's okay， so let's add 10。

00 more。哦。The first one should probably set the text。Right because if I keep on app and app and app。

 that's not very good here。 So we're getting close。

 So let's go say then the first line will be setting the text and then we'll start app here。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_33.png)

And I might even want to add in here like a total taxes owe or total adjusted gross income。

 or maybe will leave this in here， I'll take my taxes owe label。

 I'll set the tax equal to gross income。Equals your interpolated string， gross income。

And probably format that， right， is it with the digit separators or something， I forget what these。

Oh you remember see sharp。For咩。Dit separator。See sharp inteature， that my be。啊。String format。

None of that looks good here。String format is your。Poition。

I'm so glad it does the I think you meant to type this thing here。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_35.png)

Let's see what's our format here then。My format string。I just want some numbers now。

Don't want literals。F3 that's fixed， right I want fixed。Special care。

 I don't need special characters and culture。 I just want like。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_37.png)

Digits whatever， I wanted the digit separator。Wer。Pound comma zero，'s try that。Coollon pound 0。

Sound like great？

![](img/afbf3e8a278ff198478d4e5c0eb42c15_39.png)

Give a try and again， I'll drop this in here because。I shamelessly copy paste everything。Okay。

 so we looked that up。 So we add gross income。 So we should see if that's changing now as it goes。

 So we add some income。000 00 oh I forgot my new lines， but okay， now it's 20000。

 now it's 3000 Now now we start owing taxes right because I have the married deduction for mine。

 which is $2700。 So the first 27000 are tax free。 Thank you for paying your taxes。Okay。

 so it seems to be working so far， but now we don't have any deductions yet and we get our new lines right。

Firement that new line。Thats or new lines make it look a little prettier。

So now I need a way to add my deductions。 Okay， we'll come back to our form and in some more。

Stuff here， so I had a label。Actually， I can not。I can grab these three things and copy paste them。

It's a little bit fun。So here now we want to just change the text， enter a。Proedduction。

This is now gonna to be a。Deduction text box。行。And we want to say add deduction。Here's my text， and。

Deduction or is a subtract deduction。The math is confusing here， what do you want to call it？

I left this button too， I feel a little bad about it， that's okay。

So it pretty much does the same thing as this one here。But we're going to。

Do the deductions instead of the income。Deductions。Total deductions is parse my deductions text box。

 and then we'll update the label。哎。Okay， cool。つざしん。Oh， I forgot to add it to my label here。

 let's add it to the label。 make it look a little pretier。 So I've got gross income。

And then we'll add total deductions。It's going to be。Coal deductions。With the separator， right？

And the new line。 Okay， that looks pretty happy。Give it give that a shot。So let's said， say 50。

000 here， we'll just make it a little faster in one shot here， we'll add some income。

A little bit large， but that's okay， we should probably do some digit separating formatting here。

 right？Okay， so let's go fix that so when we were printing out here。

A tax is owed as a percentage here。Now， this number is not really a percentage because we didn't multiply by 100。

 but if we multiply by 100， then we'll get the actual percentage of it， right？But%sh。

And then if we want to format that with like 0。2 F for something， I think that's 0。2 F。That might be。

 we'll do that times 100 or do't even care about decimal places at that point。Maybe we do。T2F。

 and then that's percent here。Let's give that a try。See that looks any prettier。So50，000。

And my income， okay， it's just a little bit long。 Oh， no， I didn't like the F there okay。

What is a coin。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_41.png)

To oh goodness。Where's my。W了。One comma zero。And they don't want to end digits。Digits， leading zeros。

 what's this significant digit？哇哦这。た什么？Ps。Hey， there we go。Zero point pound pound， okay， sure。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_43.png)

Let's try that。For two decimal places， let's just go one decimal place。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_45.png)

Let's see that works。I should cite this one right and see if that one works for us。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_47.png)

This is what you do right。 You just try things and see what sticks thrown against the wall。

Super technical process。Hey， 4。5%， okay， folks it's pretty reasonable， right， total taxes。22。

000 as adjusted gross income， right with that， I think that's pretty close， 10%。Okay， we。

 we could throw in all the other numbers too if we wanted。 Oh， what happened to my。

I copy pasted and forgot the plus sign plus equals there now we'll keep our gross income。

So should we do with the adjusted gross income to， taxes no label text。Plus equals。

Adjusted gross income。Just a gross income。Environment new line。Here we go。

And do our little formatting here， right？We're going to make it look real pretty。

Real prettyties stretch for my project， but that's okay。哦。Mi。 semi colon。Let me call on that。

There we go。 That was easy。 I feelel like sometimes I should just add those for you， shouldn't it。

Kevin knows the missed one。All right。Yeah， so just to gross incomee 22，000 total taxes 2200。

 I think we're pretty close 70%。All right， so if we had some deductions now。

So we need to add more than 27000 right before this will。Actually do anything。

 So this would be a little confusing right as you start adding numbers and nothing changes。

At theduction， nothing happened， but we did。Add to it because I changed my total deductions。

Did a bad thing， right， Did you see that happen， Because this one changes my total deductions。

When I add a deduction。Added it to that plus the total， which is not allowed。

 the Fs will be very upset if you do that。 So maybe we need to just calculate it this way here。Say。

 hey， my adjusted gross income is that minus the standard。Otherwise。

We can calculate my adjusted gross income is my gross income minus the total deductions。

Does that seem a little safer？So if my itemized deductions is less than the deduction。

 now I've just calculated here instead of changing it。

But now my total deductions is going to be a little bit off now。

So I need to know which one I'm using。O。Well， we could do another F else or we could have another value for it。

And we just add another value for it， that seems easy， right？Im an ink for。deductions claimed。

We do that。So free to do that。And we can say my adjusted to gross income is my gross income minus the deductions claimed。

And just set that one real quick。You can use one of your this might be fun for one of those turnerninary expressions。

 right？Should we do one of those instead， because those are so fun。The deductions claimed is。

Proeductions claimed is equal to。This will be my total deductions is greater than my standard。

 less than the standard。So then colon， I get the standard。Standard。Brit disease。questionion mark。

That was a good question mark。 This is why I hate these things。 There we go。 So standard deduction。

 if that's true， we take the standard， otherwise coal and we take the total deductions。Look at that。

 We saved so many lines of code and made this worse。But sure， right？Do you like this。

 if you like these better， that's great， I don't mean to make fun of them all the time。

 they just irritate me。That's all right， so how do we leave this comment out so we'll say this is an endt。

And we'll go comment this out。Because now we're cool。And then we can use our deductions claimed。Here。

 our deductions claimed。Euctions claim， how about that。make this look nice。

Now this is a little bit too far over， so I'm going to drag it a little bit more。

 see if I can squish it up。So it's a little bit closer。

And then some other nice things to do when you click this button and parse it。

You probably want to clear out the text。😡，Because otherwise I can just like click， click click。

 click， click， click， and it never does anything， right。

 And you might get the wrong income and then go to jail for tax fraud。 It's bad stuff。 right。

 We don't want that to happen。 So I'm going to take my gross income do or my income text box income text box dot text and assign it it。

String got empty。 Look at that。String dot empty。It's even better than a quote， quote。

 I don't know why， sure。And then we'll do the same for this one down here。

 and we'll do our deuction text box。String empty。Okay， so now we can say here's 50000 income。

 We have that。 We got some deductions。 that' that's more right。 but let's add 25000 more of income。

Alright， so now we got 75 gross income。 and now we can start claiming about 15000 deductions。

 Oh Well， we're still claiming that。 Okay， how about another 15000 deductions。All right。

 now we hit 15 post 15， 30，000。So just for gross income， get some pretty easy calculations here。

 life is good。Does makes sense。Okay， I want to do one more thing and play with this because why not。

 we can have some fun here， right？So let's take this and committed it as it's here。

 so we've got the history of it here。And then we'll make it more fun because why not we got the whole toolbox here。

 297。There we go， so project one。V1。So having two different buttons to click is a little bit annoying here。

 right， so what if we said instead we had some radio buttons。So if I add two radio buttons here。

Take this and this。So we'll call this one， then we'll set the text on this one。To。W2 income。

And I will set this one here to deduction。对的。And we should probably give them some names here。

 so this will be a deduction。Radio button。 And this will be the。Income radio button。

And now one of them I want checked right， so I'm going to say hey。

 checked is default to true here so that it starts off checked。Okay，Otherwise。

 they have to click one by default， like make them choose， so we'll just assume that's here。

 and then I can get rid of these ones for now because I don't need these anymore。

So we'll say enter a。Value。哎。And then we'll have this button now。Okay so we don't need button two。

 right， this one's gone， so we'll kind that one out。Now， my button， then we'll say。

 how does the text just add here？And I want to give it a name， so this will be my add button。

Then we have an add button。Now we need some event handling for these， right， so when they're clicked。

 so do I want it when the checked is changed？Probably。

 I think that's what it's suggested when I double clicked here， check changed。Okay， sure。

 and then how it for deduction to when check changed。Here。Well。

 I want the same thing to happen right if either button does something， so we'll go add a method。

 so I don't know。avoid。没U button。Check changed。Now。

 I don't really need to know a whole lot here about what happened because I can go see which button is checked。

So I can say， hey， if my。Now I have my income radio button， In radio button。Income， income。

Radio button dot is checked。 No， it is not checked。There we go， dot checked。

 so if the checked property gets or subsid indicating whether the control is checked。

So if it's income， we'll do the income thing。So we'll take my gross income。

 what we were doing up here， where did they go？This one here。My gross income and we'll add it。

And update the text box。If it's not the income one， well， then it's got to be the deduction one。

But now we don't need to change that one。 It's the income text box。 I got to go rename that one here。

 I'm going come back and change this now to just。I want to call the name here。

Can this just be text box？So if I rename it there， it renames it in here for me too。

 which is really nice。If I try and rename it otherwise。

 you could right click and rename is the other option。Don't just start changing names here。

 and especially don't go to the design view， designer sees and change it， you're in for trouble。

 but is this fun， though， we can have a little checkbox to say which one that we do？

So as I change that checkbox， it will set it to deductions。Well。嗯。We don't。

actually want that to happen when I check the box， though， right？

Becauseuse then like I have to enter a number and then I have to click one of the radio buttons。

 Then my add button's not really doing anything。So really， this is what should happen。

When I click the add button， when that button one is clicked。

And then I don't really care when stuff is checked。Nothing should happen when I flip between the two。

Because I shouldm be able to flip between my radio buttons and then I click the add button。

 it should do something for me。Right， or if I wanted now， how about we be fun。

 Let' paste that in here。 So we'll just say。When we take our add button， was it our button？Button 1。

 I call it add button， didn't they， Yeah， add button。Dot text。And we'll change this to add income。

And we'll take this add button dot text。We'll say deduction。

So we can change the text of our button because that's fine， too， right。So add deduction， add income。

 add deduction， add income。Well， that's fun， but now I don't know which one's which and it starts off at Add and that looks a little silly。

 doesn't it？So how about I go back and say none of these are checked。

 let's go where's my design view？What are they come？Come back。We upset visualual Studio。

Maybe it's time for a coffee break。I was so happy went to the gas station this morning on the way to class。

9 30 in the morning classes are bad， it's a bad idea。

But usually like I stop and I bring two different buttons like hey。

 can I get my mug refill but I brought my Stanley， the OG Stanley， by the way。

 not the crazy one targetet head I was like can I fill this up and just pay you for a bunch of cups like I was like。

 okay sure I only charge me for three mug refills It was like three bucks to fill this whole thing up at the gas station。

It's like that was pretty sweet， still would be cheaper to do at home。

 but I was too lazy to make a pot of coffee before I left。Viial Studio what happened here？

I don't know what it's doing。Can I come back now， please？I broke it。

 I'm just going to close it and reopen it， Why not？



![](img/afbf3e8a278ff198478d4e5c0eb42c15_49.png)

Give it the old restart。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_51.png)

。Waiting for Intels to finish initializing， you can continue working。Thanks， Visual Studio。

 we will continue working。I work， okay， so I'm going to come back here and uncheck this one。

 so let's say it's not checked。Where did it go here？一。No开嘛。Checked， let's set this one to false。

And then I'm going to come to my button here。And I'm actually going to take the text out for now because that's fun here。

 and I'm going to come to enabled， I'm going to set enabled default false。

So now the button are going to be grayed out and we'll be able to click on it here。So。知道。

Some people call this ditherered out。 I don't know what the official term is， I call it gray out。

 It's disabled。Sure， so you can't click it。 It's not。 it's there， but you can't do anything with it。

 So now we can go and turn it on once we hit one of these things。 So I'll go set the text here。

 then I'll say my add button。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_53.png)

En。It is true。Let's go turn to the button back on so you can change the state of your controls in code。

To super fun。 It doesn't have to be just the property。

 You can go change these properties in your code here。This will be really useful for your project。

 that's why I'm spending a little time playing with these things， that's all。

AndNow I can click my buttons， do whatever I want here。 I add some income。And we see that right。

 and maybe we could make it grayed out every single time and make them pick again。

 we got lots of choices， whatever sounds like could be fun here for you okay。Okay， so far。

 this will make sense， all right。If you want to do it as a drop down instead of radio buttons。

 no that's not worth it， that's okay。All right， let me go commit this version here。

 So here's project one。一定啊。More about。Thankically one more button right。

 we got rid of the one deduction button where we had a two radio buttons we a net gain of one button。

The more buttons in your UI， the better。Obviously， right。No。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_55.png)

Here's the terror。Was it phoing data birth？There's a whole funny thread here。

That's best not the worst。Terrible worst。There's a whole funny thread on Twitter。

 see if I can find it。必须6是8月份。It a flater yeah。嗯。There is a hole funny think was it not going to birth。

 but worst。My for。Is it this？Borard panda。Please enter to your phone number。

You can build it in the UI， I don't recommend doing。This one was really fun。

This one would actually be amusing。OldRotary phones， they remember these。

It was a funny video that went around showing Gen Z kids like。

 how do you dial on the rotary phone and no one how to do it？I mean， obviously。

 they haven't been around in forever。てす。な。I think that you would stop being supported now that all of our phones are actually digital。

 I don't think you can actually use one anymore and you plug it in。Yeah我 your home。有。はいつて。那个。

Obviously not take itulating all the way。I just stretched。my house。His little crank。

 crank up your volume all right was。Making noise as loud as you want the volume to be。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_57.png)

All right， some of these are fun， all right， so you can do fun things with the UI。

 that was the idea here。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_59.png)

All right， so we got that committed。All right， can we move on to the new stuff then？

What are we week three， right？I'm going to do another form here because forms are fun， I like forms。

 This is week three。Object oriented， there are two Rs， I think there is。Programming。

There's two Ms though， right， really bad at spelling。 Sping is not my strong suit。

Or should we take a break？Keep going to break。Someone said keep going。 All right， we'll keep going。

All right， so I've got my form here， I'm not going to put anything in here yet。

 right so when we think about object oriented design。

Hopefully there was something you talked about in some other classes that might have been preretureed this one here。

 but building things as classes， making things reusable。

 and encapsulating all of your details into one nice little class。

Having people work with your class its this abstract public interface， your API。

 there's public functions， public methods they interact with and private attributes。

 you keep everything private though they shouldn't be manipulating。

 they have to go through your functions。The class protects the integrity of its attributes。

 so if it shouldn't have a negative value for something。

 it doesn't allow you to give it a negative value for something。Any sorts of ideas？

Not enough people are shaking their head and I'm sad， but that's okay， that's all， we'll practice。

 we'll practice。All so I'm going to come in here， I'm going to add a new class。

 so at the project here I'm going go and say， hey Im going to add a new item。I want to add a class。

Oh， it came right up as class 1。 That's awesome。Didn't really want to call class1。 That's okay。

 Let's go rename this here。 Now， the name of the file doesn't have to match name of the class。

 We're not in Java in Java land。 you have to do that。 I like that though。

 and that makes me happy so I'm going to go rename it because I think class one iss a terrible variable name。

It's also a terrible class name， it's a terrible final name as well。 So let's call this one。

 How about rectangle。Rectangle super boringing here says， hey， do you want to rename the thing， yeah。

 let's rename it。And it renames it for me， love this tool。It's even suggesting values here。

 I love it。 So rectangle then one of the ideas with object during programming is we have private attributes and public methods so I can have a private int for length。

And a private in for width。Right。It suggests height， don't have a 3 limitment。 This is not a cube。

 This is just a rectangle。 so sometimes the suggestions aren't great here。But that's okay。

 So length and width， and then maybe I'll make a constructor。 So public rectangle。

That takes a length and a width。Look at that， this length， this width。

 I love these suggestions that I just hit tab a bunch。

So maybe have a constructor that takes parameters， a parameterized constructor。

So of my favorite things to say is such a funny word， Primatized constructor。

 you instead of a default constructor or no argument constructor。 We can write one of those two。

 if you want it， right you can overload your constructors。 So here's a rectangle sets。欢迎。

0ero with the zero，m sure。You can have a nothing rectangle by default here。

 or you can give it a length and width and we'll accept your length and width。哎。Now。

 these are private。 I can't access these values anywhere， So I need public methods to go get at them。

 right， so we can write a public。Look at that。How fun。 anyway， So it get blank。Return length。

And a public end， get with。Yeah。Well。Ts the width。Right so now you can go get these values back out。

 and now we need ways to set them。 So generally， our set methods are void。

 they're not going to return anything。 so public void。Certainly。It length。There we go。

 this length is a length， I like it。Thevoid set width and width。 It knows what I'm doing here。

 I don't even to have copil enabled。 This is not that this is like the cheap community version， too。

And it's suggesting it， which is really fun。 The Co stuffs even cooler。

 You give it like a comment and then I' like， here's the code I think you want。😊，It is fun。All right。

 so now I can go give these values and I can set these values。

 but nothing is stopping me from doing stupid things， a rectangle as far as I understand。

 can't have a negative length or a negative width， something about the laws of physics。

If you can show me a rectangle with negative length width， I'll be very impressed。

 but if our code should model things in the real world。

We should put the same constraints on in our code。the class is going to protect its integrity。

 If you can't have a negative length。 don't let it。 That's why we make this app to be private。

 It's private。 so someone can't just come in and say， hey， your length is negative too。

 They have to use my public function set length and my public function can do something about that。

 we can say， hey， if the length is less than 0。嗯。assumesum it's zero， right， otherwise。

 I'll take the length you give me。没有。Again， you can use one of those cute little ternary expressions。

 if you like。I find him confusing， but I know now the question mark goes first。

 I will remember that for the next 10 minutes。He use the construct。So we have to fix that。 Yes。

 so good that's a good point。 So my instructor would accept a ridiculous length here because it's not sanity checking it。

 So let's go change it。 We'll say set length。Give me a link。

If you have the same code twice each you out about yourself。

 that's a pretty good rule of thumb in programming right so if I have a place to check the length。

Don't copy paste it， just use the method。That's why we write methods。

And we'll do the same four width here。Se width， but now we need to change all these to width。

 width and width and width。And went and went。Again， double clicking。

 I think I mentioned this will highlight an entire word。

Whi is nice so if you do Cam casing right that counts as one word， everything till finds a space。

 and then C control C control V for copy paste。I don't want to right click rename。 Oh。

 it's telling me unnecessary assignment of a value to length。

 So this length that I'm setting is the attribute length。 Not how it's lit up length here。

 and it's the bluish color。 If you're not color blindin。 So what I really want is this length。

 right this is your implicit pointer to your current object。If at this pointer in C+ plus。

 everyone's happy with that。 Okay， cool。 So this dot width is 0。Or equals the width， right？

So now I can go and set the values， so we'll have set width。Even the width。Okay， good length。

Set length， set with， get with， so now I go use my rectangle。So over my form， let's。

Let's go add some text boxes here。Really？Really。It's thinking hard。No usable controls。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_61.png)

I don't know why it's upset with me today， let me close it down， start up again。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_63.png)

W and out， restart。Youve seen the Dilbert？

![](img/afbf3e8a278ff198478d4e5c0eb42c15_65.png)

This is one of my funny favorite comics。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_67.png)

Oh， come on。No， this one。This is one of the best comics。I worked in the help deskk for。

A littlettle more than a year， and I definitely appreciate this one because I worked at the help desk。

It was a great job that I worked the night shift and got so much homework done between calls。

 it was awesome。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_69.png)

Good time all right。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_71.png)

Let's see if we get our toolbox back。 There we go。 I don't know what was up with that。

 but that's fine。 So we'll make a text box here。G went in。

And then I need some labels so people know what this text box is for。Justs call this one。Link。

And then I'll copy paste and have a width。We'll call this one width。

And then I should give you some names， right， so not one and two， some links。Text box。Very exciting。

The width text box， very exciting and a button。And we'll call this the make。ecttangle？Button， sure。

And the text should be。Make a rectangle。那么可能。You like tall buttons。 We can make a tall button。

 You can make your UI as crazy looking as you want。's okay， You don't like tall buttons。

 It's a really sad face。😀あは。Yes， I won't lie， but it amusees me。

 so when you click make a rectangle now， let's go do something。

So let's see if we can take those values so I want to make a rectangle so if I want this rectangle to exist other places it's a class level attribute。

 so I'll have a rectangle， I don't know rectangle sure。When you click the button。

 now we can say rectangle equals a new。Rectangle。Now。

 the new keyword here means we're creating a new instance here。Because this is a managed runtime。

 it doesn't mean I'm dealing with pointers and I don't have to manage this object and throw it away when I'm done and free up memory here。

 C sharpp does all of that for us thanks to the dotnet runtime。 It is amazing。

 so don't be afraid of the new keyword anymore， It doesn't hurt。

But we're saying create a new instance of this object。对。Great。

 so now we have a rectangle now I probably want to give it the length and width。

 but I can go set those separately if I want， or I could pass them to the construct either way it should be fine for me。

 but we'll just do them one of the times， we's say set length to my length text box。

Dot text and all of that as an integer here。 So I want。Ins stop parse。Given that。

Okay so we'll set the length cool， and we'll set the width。So with。Give in the width text box。

And I'm just hitting tab a lot。 And usually the first suggestions， right。

 Sometimes I have to go back and change it again。 So now we got the rectangle。 Now。

 what do I want to do with a rectangle， though。Let's go add another label here。

And we'll call this the。Tectangle。雷东。And probably don't need any text here yet。

 we can go set that in a minute。Okay， so once it's done。

 then we can go and update our rectangle label。 Sure， we'll take our rectangle label。

And we will set the text to something here now。I got a rectangle two string I want to get a two string version of my class。

 sounds like fun， this two string method。Notice belongs to object。We haven't got to inheritance yet。

 we'll get there in a second， but remember in C++ everything is an object， all of our classes。

 same in C chart， everything is an object， So object gives us a couple classes like two string。

It's probably garbage though， right， but we'll find out we'll see what kind of hot garbage we get。

Okay， so let's go I don't know， four and four， make a rectangle。

And we get we three objects are into programming dot rectangle。

 The two string tells me the name of the class by default。Not very useful。

 but at least I could get a string out of it here right， so thanks object。

 it's probably the best they could do。So if I want to do something better for a two string。

 I need to go write a two string method。So let's go， I don't know， let's throw down at the bottom。

So I want public string to string。And I need to return a string。 then right。

 that matches what they want this to be。 So we'll return。 I don't know how to lengthen width。

Or rectangle。Bnk。Link。还有问。Maybe some colons， I don't know what is going to make that look pretty。没有。

Sure， so now I can get a string representation of my class here。Word must begin with uppercase。

So really， capital， it is capital T， my bad capital T， two string。There we go。

 and now it's telling us， hey， it hides the inherited number object2 string。

To make the current member override that implementation， add the override keyword。 Otherwise。

 add the new keyword。This is really weird here， but you've got options here。嗯。

Do we want we don't want to replace right， we don't want rename all those suggestions are not great for us here。

 so but we can say add the override keyword。And say， hey， this will override the other version。

Which is nice。 We want this keyword。 This is helpful for us。

 It helps with our polymorphism where you can treat one object as another type。 It's parent type。

Some more fun buzzwords we can throw around。Not quite necessary， but it's useful。

 And then we get some indicators like， hey， this is overriding。The two string that was inherited。

So we get some more visual cues to us。 It's a good little note， hey。

 we're changing the behavior of a parent class。 Now， for object， we don't really care。

 Not all that important， but it's good good practice to get into。

 So now if you make a rectangle 4 and4 length of4。 look at that a cans spell length and width the four。

 super exciting。😊，We've got it here。Now， other cool things we can do with rectangle。

 we can calculate an area。Right mean can be a perimeter。是。We love geometry right why not？

 So now let's look at some fun shortcuts we can do。

 So instead of making an entire method like public and get area。It returns length times width。

You can do this， that's perfectly fine here。Or。one uppercase。I'm really bad at this notation here。

Fixed name violation， There we go， uppercase， Okay， sure。

I don't like when I have all those lines bothering me， so let's go fix these here。

Capitals for my method names， Why not？Almost there， sorry。漂吧。Thanks。6。All right。

 was that all of them？So we can't get an area like this。

 The other thing we can do is we get lots of fun little shortcuts and C sharp because it's written by developers for developers。

 and like all good developers， we're lazy， efficiently lazy。

 I don't want to do more work than I need to。 And having to type all of this is so tedious， right。😊。

So instead of doing that， I can say， hey， I have a public int and one will say this is how a perimeter。

Pimeter。Parameter， that seem right。 And then I'm going to use this crazy syntax here。 This arrow。

 double fat arrow。 I think they call this one the equal sine arrow fat arrow。

 I'll say the perimeter is length。Times  two plus width。Times 2。

So it looks like it's a public attribute here， but it's backed by an expression。

 so this is an expression backed property。So I'm computing something。

 but it looks like it's a property of my class here。Which is fun。 So in my code here， then。

 if I want to do more things like。😊，What's。We can do more things。

 let me add some more labels here because labels are fun。Let's add a。Aria label。

And take the text out。And then， we'll add a。Perimeter legal。

I probably should have left the text in here， actually， so this is perimeter。Is my perimeter label。

Or。Label， and I don't know where that other went。 I can yeah， there I can drag it here。

 so we'll call this one area。I sure， we'll try and line those up。Okay， so we've got area。

 we've got parameter。 So in my code， then when rectangle changes， I'm going to go set those values。

 So let's take my area label and will'll set the text to。呃。Area。

 and now I have rectangle dot gi area。We'll get the I calling this method here。But for perimeter。

 it looks a little different because it's a property。 It's not a method。

 So I'll take my perimeter label。 We'll set the text to。嗯。is this perimeter。

And I just say rectangle dot。And。The first thing that comes up here is perimeter。

 And this has's got this little wrench here。 It's a property。 You might have seen the。

 like different icons here。I that spelled wrong， I feel like that's spelled wrong？

Pererometer perimeter， that's okay。We can fix it later。 So perimeter is a property here。

 Remember when we were working with a rays， you had the do length because the rays are actually smart and C sharp。

 they know how long they are。And we had an intra。Numbers。Newance。Aray， sure of six， why not。

 you have numbers do length。Come on， numbers。No。Why。Numbers。Oh， because I'm not smelling it。

 I have nus。 My goodness， Like， how many times is I going to take me numbersumbers dot。

We see these are all。Interesting thing。 So these arrows mean stuff， right， the squares usually mean。

 hey， it's a method here。 that's happening。 We have。Length， and that's a property。

 gets the total number of elements in given the array。

So this length here is a property we can go get the value of， so a perimeter looks like a property。

 it's an expression backed property。We don't need any that。 So it shows up there。

 So now when I make rectangles。Here， it's going four and five。Are is 20 perimeter 18。 Sure。

 that's fun，7， make a rectangle。We're doing all right so far。Now those are fun and all， but you know。

 text boxes are kind of annoying we've looked at making some terrible UIs。

 so why don't we try a terrible UI and what be terrible this looks actually should be kind of fun。

I need a Windows update， I put it off today， and it's not happy with me， I think。

 that I put off my Windows update。And I'm being punished。Probably。All right。

 let's try one more time we'll probably take a break it's almost seven will'll take a break in just a minute here。

Let me see if I get this working it'll be super fun you guys like sliders， right？

Someone mentioned doing had a slider for our income right。

 I think that you said or slider for phone number was it。

 let's see if we can do sliders for length and width。So instead of a link in with text box。

 let's go see if we can find a slider。Well it's not uncommon common here， let's go search slider， no。

 that is where is the slider。There is one， what is it called？Not a scroll bar。No I have it in here。

 where is it？Com now。That's my slideer。See a control。No。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_73.png)

是。Does it not there really explain？

![](img/afbf3e8a278ff198478d4e5c0eb42c15_75.png)

Slider class。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_77.png)

Can make a slider。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_79.png)

Got one there。Sighter。Yesす。Those。Or2 box。I need the right words here， slider control missing。

Is it track bar？

![](img/afbf3e8a278ff198478d4e5c0eb42c15_81.png)

Yes。You can try a track bar。Okay， do we have a track bar？P Q RT。T bar。Okay， it's not called a slider。

 it's called a trackbar。So the kind of stuff you don't need to memorize。Clearly。

 this is an illustration for you， I'm looking dumb on purpose， this is intentional。All right。

So let's see so we've got some properties of our track bar here， so let's call this the length。

I'm going to call it a slider because that makes me happy because I was upset that it's not called the slider。

And。Small change。Tab index。Tick frequency， so tick frequency is good here， how many ticks we have。

Where's my max and min。Its it not in here？Lo margin。Wow。I do want one every tick here。

 I want some values。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_83.png)

Okay， let's go search it track bar。Next。嗯。See sharp。Specific intervals。Maximum and minimum， okay。

 so you do it in the code， I guess。Sure， that seems like fun。



![](img/afbf3e8a278ff198478d4e5c0eb42c15_85.png)

Avin， I guess。All right， so we got our slider anyway， and then we want events here。

 so what happens when I scroll let see？Is the the scroll event？But let's get the value of it here。

 So let's get my length slider dot。What value？Gets the numeric value represented by the current position of the scroll box on the track bar。

Okay， so and this is going to be our length here then， so let's call rectangled at length。

Set length given。The value of our effect bar。And then we want to update our。Label here， right？

All right， that's fine， so let's go and update our label。Let me go and re extracttract this。

 I can extract this as a method。F update， rectangle。Lebelles。I know it turns into no method for me。

 which is nice。So after you do that， then we'll update the labels and see we get here。上面空文。

Let's see if our slider works。So first， if we don't have that。

 it crashes right a null reference exception because there is no rectangle。

 I never click the make rectangle button。It's probably a bad thing。

 so maybe we turn that off until we make a rectangle or we pick some values or we've got some options。

Now if I try the slider here。Let me go from zero to 10。How fun is that。

 So must be the default length and width。 So min and Max。

 we can probably change that later if we wanted here。 we got one slider working。

 We could put in a second slider have fun with them and go go from there。

 Well we can do that after break。 Sound good。They almost want new coffee。

 if not I'm going to finish it。

![](img/afbf3e8a278ff198478d4e5c0eb42c15_87.png)

All right， you got it， all right， see folks a little bit。

