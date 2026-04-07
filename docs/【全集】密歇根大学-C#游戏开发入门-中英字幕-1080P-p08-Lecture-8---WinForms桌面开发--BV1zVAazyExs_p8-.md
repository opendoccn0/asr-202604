# 【全集】密歇根大学-C#游戏开发入门-中英字幕-1080P-p08-Lecture-8---WinForms桌面开发--BV1zVAazyExs_p8-

![](img/ebec260aa31c2af2c1d0b7e869071eed_0.png)

All right， well happy Thursday again， we made it back。It's been a bit of a rough week。

 I pulled a muscle in my back blowing up an air mattress because getting old sucks。And then took。

A bunch of stuff。 and apparently it was the bad combination of things and was like out all of Tuesday。

 but I slept， which was good。 So I'm still hopped up on Ibuprofen to keep me up and moving。

 So I'll be a little spaceier than usual just。Hler me really back in。 It's all good。 We'll get there。

 We're doing our supplemental stuff today。 We did a blitz through here's all the things you know how to do。

 Here's how you do in the sea sharp last week。 Now we're gonna talk about Windows forms。

 We'll do a really quick Maui demo I'll hit run on the hellello world demo essentially show you that it works which is fun if that's your kind of thing really cool You got lots of options in net and then Zamel will kind introduce because we're gonna be using that later in the universal Windows platform section when we build our game to run an Xbox。

😊，Still trying to get in contact with the guy who support the Xbox because it's not IT。

 it's the CIS admin guy， but he works for a long story。

 but we'll get it up and running and we have two so even if I broke one the other one should still work。

 which is good news。And then we'll come back next week wrap up the second section object orient programming we've got three different parts here essentially there's a lot to it I'm going to try and show a little bit of it tonight just for fun show you some cool things we can do with object neuro programming and C sharpharp some fun shortcuts we'll get to the advanced topics and then we'll have all of the C sharphar basics we've going through the book hopefully got a chance to find the book if you enjoy it let me know if you hate it let me know。

I think it's better than most of the dense textbooks。

 but again that's my opinion and I've been doing it for a while now， so if he's not good。

 let me know we can look at a different book。And then spring recess still in the dead of winter we'll probably still have snow for your spring recess。

 maybe you'll go somewhere but it feels like spring and that's why we call it spring recess I'll come back to the midterm and we'll move on to data stuff。

 spend two weeks working on databases， and then move on to our final project。

 doing universal Windows platform programming to build our game on Xbox， have a lot of fun doing it。

 build some silly little Atari clones。It's not nothing， but it's not amazing。

 it's not like a really cool platform or game， but you could。

 we've got the basics down and we can do it that way and we should be to go from there so。All right。

 howd the project go for you。 Our first game， our terrible game game is the bad word for it。

 I apologize and misled you。 I told my wife and her sibling， and they。

 they thought it was mean for me to tell you we you were going do a game and then call it the don't go to jail for tax evasion game。



![](img/ebec260aa31c2af2c1d0b7e869071eed_2.png)

I thought it was funny but。That's me。They go， okay， was it， half an hour and an hour。

 no more than two hours？All right， cool， so we're going to do that real quick。

 I'm going to show you a couple tips， tricks， things I might make that quick for you here。

And then the next project we're going to work on is actually doing that again。

 but with the Windows form is we're going talk about Windows forms today。

Instead of typing stuff at a black box， which almost no one does anymore。

 will'll actually build a user interface with clicky buttons and click text boxes and you know。

Somewhat modernly things， it's no website， but we can build websites and C Shap we just don't have time for that right now。

So I'll build my console app here， we'll call this I'll make sure I put in the right folder here so if it didn't this is again the course GitthHub repository this is where I'm linking the lecture archives。

 someone had emailed me and asked where they were so they're out here in the Gitthub repo down like the copy of the syllabus。

 I didn't put them in Can。

![](img/ebec260aa31c2af2c1d0b7e869071eed_4.png)

![](img/ebec260aa31c2af2c1d0b7e869071eed_5.png)

I just didn't want to have to copy paste the link twice because I'm lazy。

 so they're here if you're looking for them。So when your classmates ask you， hey。

 where's the lecture archive point them here to the GitHub Repo okay？



![](img/ebec260aa31c2af2c1d0b7e869071eed_7.png)

嗯。Alright， so this will be。Project zero。

![](img/ebec260aa31c2af2c1d0b7e869071eed_9.png)

And then we need that little money chip， money chipimp link because that's going to have all the bracket info for us here。

It's be pretty helpful。Did I put it and I not put the link in。

 I thought I gave you the money chimling， I'm sorry， the money chimp。

I'm sure you could Google it yourself so。No worries here。 And then if you did single brackets great。

 if you do me brackets， great， it doesn't really matter which one you picked。

 they just have different start endpoints here。 Is going to throw you off if you do the me brackets as as are the numbers I'm familiar with。

That okay。All right， no one said no， so all right， we'll go with that。



![](img/ebec260aa31c2af2c1d0b7e869071eed_11.png)

All right。So a couple things we needed， right， We' were going to have。

Probably integers for income and deductions if you wanted to use doubles， that's great too。

I don't actually know if they care about the pennies。 that's not really sure。

 I don't think there's room for pennies， but I don't look at the forms because I had to pay a。

 you know， turboax a bunch of money to do it because they lobbied and。The Fed said， okay。

 we won't give people a freeway because you'll look get a freeway。

 but the freeway also gives you like 15 prompts to pay them money。 and you're like， oh。

 maybe I should pay you money。But soon， I think this year they were going to try and pilot a actual free through the IRS way to submit your taxes。

Yeah， is it okay so they're piloting it this year right the problem is if you've already filed like previous years and you've already paid。

That's the first option that comes up unless you have a link below it that says I want。

Options that you have to answer a bunch of questions for tell you， yeah。

I'm a little embarrassed to admit， I think I probably checked the box that said。

 give me the turboax subscription because I saw a charge comes with my credit card I'm like。

I didn't buy turboax yet， but apparently I did。But yeah， so that you can get additional things。

 And the more money you have。 turns out the more savings you can find in taxes because tax avoidance is perfectly legal。

 right， maximizeim your deductions to as as much as you can here。

 And the software is good at that because they cater to people who have money。

And that's sort of how the system works。 And okay， anyway。

So I'm going to a new in here for we'll have our how about gross income。Right。

 and maybe we'll start off at zero， and then we'll have an int for total deductions。

Start that one off at 0 And then we wanted to do some sort of loop， ask them。

 Keep on entering income until you're done， or how many incomes do you have to enter。

 Either ways fine。 I sort of like the idea of， let's just keep entering numbers。

 and when you're done enter 0。 That's sort of value like a sentinel value inside of a loop。

 I'm fond of that because otherwise I have to enter number and hit yes， enter number， hit yes。

 enter number and hit yes， or count them first。 And you know me， I'm lazy。 I'm not going say， oh。

 okay， I've got you know7 W2s to file。 Hopefully you don't have 7。But you know。

 you might have some number of Ws WTs to enter。 so we can say， don into4， here's the income。

Income input， top of that right， that's nice， nice and easy here。

 and I'm going to start this off at I don't know something here， negative one。

 something that's not zero because I want the loop to run。

Doesn't really matter what I started off of。 Again。

 I don't like do loops just because there's a semicolon there at the end。

 And that it's really the entire reason I avoid do loops because I spent like three hours debugging a program once。

 because of a stupid semicolon。 and I hate them ever since。 So'll say， well。

 in my income input does not equal 0。Let's go ask the user for it。 So nopes， that's。

CW to enter a W2 income。Or zero to stop。And then I'll get my income input is equal to a console that read line。

Needline。 and we need to convert that， right， So into that parse。The console read line。

 turn that into an integer， goodness somewhere in here。Right， and eventually。

 we'll get something that's。An income or 0。 If they enter 0 and I add it to my running total。

 it doesn't change。 So that should be fine。 So I gross income， then we can add the income input。

If you wanted to validate and make sure then give you negative numbers that's cool too and ask printing that stuff so that's fine and basically it's the same thing here now and now I feel a little silly calling this income input so I'm going to rename this is just input here and I'm not going to do it。

The hard way of typing it over， I'm going to right click and say rename here。

 and we'll just call this input。And I rename it everywhere for you。And I just do this again now。

So I have to reset it to something that's not zero， and this will be for deductions。

So we'll put it back， enter a deduction。Or zero to stop， and then we'll take our total deductions。

And we'll add the input in there when we're done， now we need to see which one's bigger。

You could use one of those turnerninary expressions because they're fancy。 And。

 I don't really like those because I always confuse me。 So I'll say， hey。

 if my total deductions is less than。

![](img/ebec260aa31c2af2c1d0b7e869071eed_13.png)

And then if I'm doing the married brackets， the total deductions is different here。 So 2023 standard。

Production for Mary couples is。Jo， there we go， 27000。



![](img/ebec260aa31c2af2c1d0b7e869071eed_15.png)

27000。 Okay， there we go。 That number looks a little better。So if it's less than that number。

No commas here， So I show you， you can put underscores in here， instead a commas for digit operators。

That's super handy， just a nice little visual cue， The other silly thing about it though。

 is like it just ignores underscore so you can do nonsense like this。

Please don't do nonsense like that， but you can use underscores for digit separators。

As in numeric literals， it will ignore underscore so you can use it as a digit separator or you can do it to annoy people in funny places。

Your preference， right， So if the total deductions is less than that。

 we'll set total deductions equal to。That number here。

 right And now I feel bad I have this number here。 It's sort of like a magic number right And anytime we have magic numbers。

 we should feel bad about ourselves because I have no idea what this is。

 And the next time I have to go change it， I have to change it in more than one place here right So let's go and I want to extract Oh is that not gonna give me that。

I don't want it as a method， that's fine。 we'll just come up here and add it here。

 we'll make that a constant int。Standard。Mared productions。And now I can use this here， right？

Put a nice name to what you're doing。Okay， great now we've got my total deductions now Im going have my。

Adjusted gross income。Just as gross income， this is what you pay taxes on。Is your total income？

Po income， wheres gross income？Minus your total deductions。 and then。Because they're deductions。

 not credits。You don't get money back。If if you didn't have this， that's okay。

 but you don't pay negative taxes usually there's all sorts of other rules here。

 things that are considered credits that do give you money back。 but those are a little more。Tricky。

 it's not the standard deduction。 So having kids is one of the things。 and the earned income credit。

 there's a couple things you can actually get money back for。

 And this is one of the things that irritates me about Tesla。

 I bought an electric car because I thought it was cool I don't want to be hip right because I can do that and makes me I'm cool right because I'm an electric car。

You guys are shaking your head at me okay that's all right， no worries。

 but you can go to Tesla's website and they advertise the price and they say this is how much it will cost。

 but that's not actually the price you pay them and they're assuming you'll get all of back when they used to have the electric car deduction that you get all that money back。

Turns out if you didn't pay that much in taxes， you wouldn't actually be able to claim the whole deduction。

 So it was very misleading and for maybe not everyone， but a lot of people。

 some people who bought the car couldn't actually get the full deduction amount here。

Very misleading here on how they labeled it and that irritated me。 Lots of things irritate me。

And then I have an uncle who works for GM so I get a discount， so that's cool too。Alright。

 so we want to make sure this is not 0， right， So if my adjusted gross income is less than 0。

 let's just stick it to 0， though。Does leave it to zero。Because it can't be negative。

 so if you only made $1，000 and you got your standard deduction of $13，000。Sure。

 you just are going to know， oh， nothing in income tax willll be zero， and that's okay。Right。

All right， so now we've got those figured out， Two quick little loops and。Really。

 this is like the exact same thing here， right？This is the exact same code。

 the only thing that's different is the string here。So you were thinking to yourself。

 I had the same code twice， I should have forgot forgot about myself。

That's what's going through your head。Yeah， so if you had the same code twice。

 feel bad about yourself so we could do better， right。

 we could turn this into a function or a method。Right？So sure， let's do that。

 So let's make a method for it here。 So we'll call this maybe an int gi total here that needs a string for。

Message or something like that。Right。Okay， now we will ask them right to do something here。

 so I can throw。Input is zero， while input is not zero， we'll have something here。

 I we'll just have an inch for total here。Starts off at zero， add to the total。

HereAnd instead of printing this， we can just print the message。Whatever the message is。

 print it out。Get some input， add it to this total， right， We're getting a total here。

 and then we're going to return the total when we're done。So now I can have my gross income。

 It's equal to a get total with a message of。Enter the W2 or 0 to stop。

 that gave you lots of weird quotes here。 It was trying to be helpful。

 And then same for total deductions， right， we can get rid of that one here。And we use this message。

Let I get total？I too many quotes there。And some semi Colons， make that happy。

And now I have functioned for that that I can use。扇倍。Okay， so far， all right。中。Now。

 we need to go figure out taxes owed at each bracket。

 I think one person submitted like the same night。 And I was like， oh， that's cool。

 I took a quick look at it。 and they weren't showing taxes at the 10% bracket。

 the 12% bracket of 22% bracket。 It's not the end of the world。

 This was just a let's just play with some C sharpp here。

 But what I asked you for is tell me how much did you pay at 10%。 How much did you pay a 12%。

 How much did you pay at $22% all the way up here because we're gonna be silly about it and pointed out separately。

 not that it matters to your total number， but that you can see that even if you make a million or if you make 15000 after deductions。

 you still pay the same 10%。That's how our system works。

 I just wanted to illustrate that because you can learn other things while learning how to code。

 right。You look so excited to learn other things。 I mean。

 taxes is one of the most boring things out there to learn。 so I apologize， but it's very practical。

 very practical。So we're going to need a bunch of values here Now these might be doubles right because if you're paying 10% or something。

 you might have a fraction in here， So we'll call these doubles。 so how about taxes owed at 10%。

And we're going to start all these off at zero until we know otherwise。



![](img/ebec260aa31c2af2c1d0b7e869071eed_17.png)

Right， so we got 10%， we got 12%， 22% on and on and on and on。



![](img/ebec260aa31c2af2c1d0b7e869071eed_19.png)

I'm just going to have a bunch of these。 I think that's it right， so 12 and 22 and 24 and。



![](img/ebec260aa31c2af2c1d0b7e869071eed_21.png)

![](img/ebec260aa31c2af2c1d0b7e869071eed_22.png)

32，35，37，32，35，37， Okay， until we know otherwise， there's0。

Now we need to go through and figure out based on your adjusted gross income。

 how much do you owe at each of these？喂。So。A couple ways we can do this， right， again。

 we can write a bunch of code that's basically identical and then feel bad about ourselves。

 or we can a function for it。喂。You guys are all thinking function， right？You folks， apologies。

 while software engineering tends to be a heavily male dominated field。

 there are more than just men in the field。Folks， folks， right？

All you party people there's a list of funny gender neutral terms that faculty could use because it's really boring to say hey folks all the time and then you sound like some southern guy so the list was not great though it was。

I think it's supposed to be cringy， I say is it cringy when I say cringe， it probably is， isn't it？

Okay， I can't say any of the fun words around my kids they got four teenagers now and they all yell at three。

 she's almost a teenager and they all yell at me， come on dad。Okay。

 so if we don't want to do the same thing more than once， we're going to say， okay。

 let's have a double for gi。Taxes owed that bracket。Now we need a couple things， right。

 we need the bracket rate。Right， we need the probably an inch for the start bracket start。

And it strapped， start and in for the bracket。You get that even nose bracket and end。

 love when it suggests code for me。So nice， so if you tell me what the range is。

 you tell me where it starts， where it ends， I can figure out how much you owe。哎。

So what you're going to owe is。and we also need the income shoot that's one more thing。

 so we need to in for adjusted gross income。There we go。

So if your adjusted gross income is greater than。The bracket and end。

We're going to owe all the taxes。Right。There a whole amount。 we're going to return the end。

Minus the start。Start。In parentheses，' want to force some more of operations here。



![](img/ebec260aa31c2af2c1d0b7e869071eed_24.png)

Times the rate。Because if you make more than the 22，000， you're paying 10% of the whole amount。

If you make more than 89，450， you pay that minus this because you already pay taxes the $22。

000 at the 12% rate。So either all of the taxes， some of the taxes or none of the taxes at that bracket。



![](img/ebec260aa31c2af2c1d0b7e869071eed_26.png)

It's one way to go about， again， this is not the only way。

 but this is I've done this several times now because this entertains me to assign people。

If we could calculate it that way， then else if your adjusted gross income is less than the start。

We're going to return zero， if you've made less than the start of the bracket， you owe nothing。

These are the two easy ones。 right， The hard one is the middle one。

 and it's not even all that hard either。 Otherwise。

 we're just going to return your adjusted gross income minus the bracket start。Times the rate。



![](img/ebec260aa31c2af2c1d0b7e869071eed_28.png)

So if you landed in the middle here， so say you made 50，000， 50，000 minus 22，00。

 you already pay taxes on at 12%， that's your bracket rate。



![](img/ebec260aa31c2af2c1d0b7e869071eed_30.png)

And again， you can have more than one return， you could set this to your taxes owed and then return at the end here。

 some people don't like more than one return， some people like lots of returns。

Just a style preference。 Don't really care one way or the other here。 Now。

 the other thing we're going to need is much more conance。 right， So this is the。

 I need the start and end， essentially of all of these。 So we'll say end of。10%。Bracket。22000。

And maybe I should say these are married， I don't know。2023， whatever you want to， right。

 you can put all sorts of details in here。We'll have a bunch of these in here， so we got 10。

 we got 12， we got 22， we got 24， we got 32， 35， and then 37 is infinite。

There's no end of that bracket。Right so I don't really need an end here for that one。 so 22000。

And I'm just going to start copy pasting in some numbers here。



![](img/ebec260aa31c2af2c1d0b7e869071eed_32.png)

And again， use my underscores。190。And I will have some nice names for these things。



![](img/ebec260aa31c2af2c1d0b7e869071eed_34.png)

264。462。6，39。可。So we got all of these。If you want， you can have starts。

That's okay not super concerned here， so really instead of starting these off at zero。

 we can just use our function here now right， we can say hey， get the taxes owe to the bracket here。

Now， if they add more brackets or change the percentages， we'll have to go do a lot of rework。

It's not foolproof， you could do a really fun system and if you Google or ask chattTBT。

 it probably gives you some sort of like a dictionary style that has the bracket rate and the start and the end all in like a bunch of variables。

That's a lot of work and we haven't event talked about any of those cool structures yet either。

 so if you found it great， if not， that's okay， so we're going to get taxes out of the bracket or our adjusted gross income。

 the bracket rate is 0。37。The bracket start is the end of the previous one。

This is the end of the 35 bracket is the start of the 37 bracket， They all start one above。

 And then in the end here's I don't know， in dot max in max value。

RightAs we're dealing with integers， you probably don't have more than 2 billion of earned income。

 which is taxed as earned income， not capital gains where capital gains are taxed differently。

 you're open to have more than 2 billion in capital gains income for the year。

 but you get taxed at a lower rate。 You don't pay 37% of that because， of course。

 rich people are going to pay 37% of their capital gains。 That's what their lobbyists are for。

 Tax avoidance right。All， and we'll just capitalize this。

And then now this is 35 and this is the end of the 32% bracket。 and then the max value。

 that is the end of the 35 bracket。 right， Here's the start。 Here's the end。 Here's the start。

 here's the end。 So this be a little easier to copy paste off of。 Now， this is a little long。

 that's a little sad here。 But if you aren't zoomed in as far。

 It probably will fit on one page and you won't feel too bad about it here。

 or you can bump it down some lines here。 I guess is 24 right， and then 32。And then we had 22 and 24。

And then， we have。12 and。22。And then we had。10。And 12。And then we had zero， right。

 that's the start of that one， and then the end of the 10 is the end of that bracket。

Right so this gets our taxes owed at each bracket amount without having to redo a bunch of work right。

 you could have just had a bunch of if if Elif， Els， Els。

 Els you sure it works right there's nothing wrong with it， but if you have the same go twice。

 you feel bad about yourself。All right， Okay， so we got all that。 we don't need the hello world here。

 And now we need a total taxes zone， some total taxes。Oh。

 it is going to be all of those suckers added together here， right this。this。Plus， that one， right。

 so 10。12。22。24。32。I'm 35。And 37。 Oh， look at， I was suggesting it， and I missed it。はいとございます。

Now we got that one。Oh thank you。 Yes， that would be wrong。

 That was definitely going to do that on purpose， so when we test our code。

 we would find out that it was totally off。Yes， thank you。That's an important one。

That's the one nice thing youve got the dictionary style structure and it's all like in one variable。

 you just kind of loop through， but again that's more complex than it needs to be。

 we haven't seen anything like that before， so。All right， now we got that。

 so now we going to write a bunch of things， so we have taxes。Od at 10%。

 And then if we do our interpolated strings here， right。

 we can throw in some curly braces and throw our variables in。Now add some dollar sign。

 make it look pretty here， sure， why not？And we'll go through。

And do all of the different brackets here so 10， 12， 22。24，32，35 and 37， right。

 and then update these ones。And。22， 24， 32， 35，37。Okay， and then we have a total taxes owed。

 total taxes。O的。That's our total taxes owed。And if you wanted to do pretty formatting， go for it。

 do your pretty formatting， you could add like you know round off here or take away decimal places or whatever you wanted to do。

 the math should be pretty easy here。Occasionally， you might get a bunch of decimal places。

I don't really care。That's okay and then we needed taxes owed as。

Percentage of gross income is the total taxes owed divided by my gross income。

And then we had this again， total taxes owed。That's my end key， My goodness。Really。

Don't have an end key。There it is。Of adjustedjust gross income。My adjusted gross income？Okay。

 so let's give it a run， probably a work， we'll see。

 I probably should have been running more often than this。



![](img/ebec260aa31c2af2c1d0b7e869071eed_36.png)

Let's what we got here， all right， so W2 income or stop， let's do 100，000。And then we'll do 10，000。

And then zero to stop。And then deductions。 let's go for the standard。

 So if we just say 1000 for deductions， we should get the standard deduction here。

I probably should have spit out some of those numbers somewhere too， right。

 So we paid the max at the 10% rate， and then 110000。 Let's see。 So 110000。



![](img/ebec260aa31c2af2c1d0b7e869071eed_38.png)

110。行么。110，000 minus what was our standard deduction 2227，700？82000。Minus 22，000。Times 012，7，236。



![](img/ebec260aa31c2af2c1d0b7e869071eed_40.png)

Let's see that we've got 7，236 checks out okay， total taxes， add those two together， divide by。

 right？If you make 110，000， your effective tax rate。I 8。

5% probably shouldn't put a dollar sign in there， that doesn't make sense for percentages， does it？



![](img/ebec260aa31c2af2c1d0b7e869071eed_42.png)

That's man。No。Those aren't dollars， those are percentages， right。

 so you paid about  eight and a half percent。

![](img/ebec260aa31c2af2c1d0b7e869071eed_44.png)

Right。Because you get the standard deduction and then you pay 10% and 12% right even if you're at the 12% bracket。

 you're not going to pay 12% of all your income。Okay， super exciting， we go now。



![](img/ebec260aa31c2af2c1d0b7e869071eed_46.png)

哎。So there's just some shortcuts in there。 I was at 73 lines of code。

 but a lot of it's copy paste right just because I've got a lot of constants and things like that。

 so not too bad。Let me go ahead and commit that to GitHub。We want to 297。

 so here's what do I have here。Oh did I forget to do that， Sure， Okay， hang。

 on let me do project 0 first。 You can commit selectively。For how it does your snapshot。

 just make your history a little bit cleaner here。嗯。Mt。And we can update。



![](img/ebec260aa31c2af2c1d0b7e869071eed_48.png)

All right， so now it should be in sync right， I can go view on Gitthub and I got my folders here。

 got project zero。Got the CS file out here and we're pretty happy。可。All right。

Was that worth half an hour？

![](img/ebec260aa31c2af2c1d0b7e869071eed_50.png)

Okay， all right。Let me start up a new project here， so now what we're dealing with forms。

We're not doing console apps anymore， we want clicky things with buttons。

 as everyone likes to click on buttons， much more interesting here。So。Two different styles here。

 We've got the dotnet framework， the older dotnet framework stuff。 And then we've got。

Doesn't say dotnet framework because it's the dotnet core stuff。It's okay。

 the naming Microsoft is not great at naming， as you can tell by Xbox。Xbox， Xbox 360， Xbox 1， Xbox S。

 Xbox X。I don't know， naming things is hard， at least they figured out Windows now 1011， right。

 I don't know what happened to nine。You we know what happened to nine？Right we have  seven， eight，10。

11。So they say like every other version is usually pretty terrible。So far， I've been okay with 11。

 that goes probably a little while back。Anyway， so we don to do Form app a couple different ways to do Form app right there's the regular Windows forms here using wind forms in a little older style or a WPF。

 the Windows presentation framework， this was slightly newer sort of caught on here。

 did some fun things here， we could do those as well。

And Gotnet Mauui right is the new stuff that's supposed to be cross platformatform。

 We'll look at that later。 This one is slow， It's a bit of a hog。

 but crossplatform stuff is hard or even do it in Blaazer， which is fun。

 This is their like integrated web development stuff you can do in Charp is really cool。

 There's a couple guys who have lots of fun videos on Blaazer。 if you like doing web stuff。

 It is really neat。😊，嗯。else do we have in here or Universal Windows platform we'll get to。

 this will be a little bit later on， we can do these ones here looking for the Xamel one。

It'sIn here somewhere， there's a lot way too many here。We just search I guess am。Notice that one。

 Yeah， yeah， okay， no， I'm just mixed up here。 Yeah。

 so this one is the one that will be using Xel for us as well。So。For now though。

 we'll try a Windows format map。And we'll call this sure windforms app1。Sure。

's that's a fine name here。 go next。And create it。Now some fun stuff with C sharpp。

 we haven't really gotten all the details of how it all works behind the scenes。

 but you see in the solution Explorer， we get a couple different things here。We've got 41。cs。

We've got 41。designer。cs， we've got 41。reex， and then we've got the program。cs。The program at CS。

 we pretty much don't ever touch。we do what this one does， if you take a look， it has a main method。

 so this is where it starts， it says， hey， go run a form。Make a new form and run it。

So the only thing it does is it serves as the entry point to when you hit the run button。

 it goes and starts the form。It does a bunch of cool things behind the scenes with it being a form。

 but for us， we don't really have to care too much about it here。 So the form one。

 we've got design view。Now the scaling weird stuff， don't worry too much about it here。

 we're not doing anything super fancy where we're going to care too much about responsive UIs that's more advanced than we want to get here。

 you do fun stuff with scaling， you can probably just ignore that message。but in form one。

 I can right click on I can say view code or view designer。

 so the design view is where we're going to drag and drop stuff。On to here。

 the code view is all the fun code behind the scenes。 So if I view code。It says partial class 41。

 again we'll get to partial later here， it initializes components。

And then you see this little colon here， it inherits from form。

 which is in the Windows system Windows forms， form class， so we're using inheritance here。

 we are a form， we do all the things form does in an our' a special version of form。

This is one of the reasons we like object oriented programming with inheritance， right？

I don't have to do anything to be a form other than say， hey， I am one and I get all the cool stuff。

 so I just hit run right out of box now， I can drag it around， I can resize it， I get minimized。

 maximized and close。On a form， those are out box form things。It's not very interesting yet。

 so let's go back to Design view。So in design view， I need my toolbox， where is that。

 so this is the toolbox here if you don't have it。The toolbox is all of the things you can do in a Windows form。

Initializing， there you go。There's gazillion things here， you can do menus and toolbars。

 you can do components， you can do printing stuff， dialogue stuff， data things。

 lots of really fun things here。Most of the time we just want the common ones right you can get crazy if you want again we're not going for crazy。

 we're just going for someone quick here， so common controls。Button。

 buttons are things you click on right so we like buttons。

 so you just drag and drop it anywhere you want here。And now when I click on button， where's my。

Here's my details。That's weird view。嗯。かります。too many windows here。Too many options property。

Property manager， no。I to view the properties。他进于这段。Yeah， I've got it click。

 I should have like a list of properties here。 I'm super confused。 It's in here somewhere。Tours。

Oh man。W'm in a property's window？The one named Pro window， I was looking for properties。 again。

 why is it not in like one of these things， I don't know， it's a common one。

 So the properties window。Generally I have it like in the same spot here as the other ones。

 you can put stuff anywhere you want a visual studio and it drives me crazy sometimes because it's so flexible。

 but let's grab this one here， we care about the properties。

And if you want to change the text that's showing right now， you go to the text property。

 pretty straightforward and we'll sayCl me。With the next mark， because why not？

 So these are all the properties。 You can change all sorts of different things about it here。

 So if you want to change the font， let's go change the font here。

 let's change this to something a little better。Where is it？Comic sands， there we go。

 now we've got the best font out there。Whichs a little bit of a joke。

 but comic San is actually more friendly for people with dyslexia like my daughter。

 so I try and do everything that I can in comic sands and it irritates people because some people hate comic Sans for no good reason。

And I also think that's funny， so the comic Sand is great。You can change the font。

 you could change the color。Any sort of things you want to do about it。

 you can change in here properties， we're not going to get into all the them here。

If we want something to happen when we click the button， we need to go to events。

 So when we write our console applications， they just run from top to the bottom right first line。

 second line， third line and we can make things jump with methods right it jumps to here。

 repeats and does loops and all sorts of flow control， but it's still top to bottom。

 The only time it sits and waits is when you ask screen input。With a form。

There's no loop that's running， the form starts and it sits there。

What it does is it waits for the user to interact with it。

 So we are going to be event driven when an event happens when the user does something。

 now we need to run some code。 right， So I don't have a place to do anything quite yet。

 So I'm going to go back to my toolbox。 I'm going to grab a label。 Labels are great for text。

 I don't know why it's not called text， but it's called a label。Now， an important thing。

 if you want to work with this in code， you care about its name。

Near the top of the list of properties， which is nice。

 So label ones not a great name for this here right， So label I don't know。

 the clickme label maybe how about clickme label。 So in code it'll be known as the clickme label。

 and then I can come to the text here and I can take the text out。Now。

 it's really hard to see where that went now， which is a little bit sad。

 right If I want to try and find that， you can like highlight and get lucky sometimes。

 or you can come back to your drop down here and go find it again in the properties list。

 you can pick each individual item here。 But if you take the text away， is's still here。

 we can go find it again。 Now at the end of the world。 But this is the clickme label。 And again。

 we should probably change our font to something a little better。So let's make this comic sand again。

Allright， cool。 So now we got a better font on there。 Now。

 if I want something to happen when I click the button， I'm just going double click the button。

When I double click the button， it takes me to the code that says what happens when you click the button。

 This is the button one clicked。 Now I probably should have renamed the button。

 It's named button one in the design view， right， It's name here。 button one。 That's not great。

 It's not the end of the world。Don't worry about it， that's okay， we can always change it later。

Well what do we want to do when the button gets clicked， how are we going to handle that event？Well。

 I'm going to take the label my clickme label， right click？Click me label。

 and I'm going to take the text property and set it to。Hello world。 How about that， right。

 Our little hellello world program。So we'll set the text here， so text is a string。

 it's a property of the label class。And now what's interesting， you don't even see clickme label。

 like it's not defined anywhere in here。We don't see it， that's okay。

 I'll show you where it's hidden in a little bit。Now we hit run， we run our little program here。

 I click click me and it says hellello world。We've now done our first graphical user interface program。

 Hello world Style， super exciting， right？It's hard to do these night classes， I'm sorry， I'm sorry。

 we're trying， but we just got a power through。All right， so we did it， so this is event driven。

When an event happens， this is what we're doing to deal with it， to do something。

 So if I can have seven different buttons，I don't just run code from top to bottom。

 I wait for the user to click a button， and once they click the button， I need to do something。

Right other cool things we can do。 Let me go back to my design view here， we can add in a text box。

 textex boxes are places users can type here。So it's a text box， we probably want to name for it。

 right， give it some sort of name so it's not text box one in code right so this is the name text box。

Some people think it's redundant to put the word text box in because it is a text box。

It is a little bit， but in my code view， when I start typing text box。

 it will give me all the text boxes out there because I forget what I name things all the time。

That's all so I like it if someone says don't do it， then don't do it。

 it's not going to hurt anything here。we've got a name text box here。Now。

 if I want to do something instead of hellello world， we can say hello。

 and then I'm going to do some string inter tupolation here， right， we'll take the name text box。

Dot text。Whatever they type in here， we'll just throw into our label。

The computer will say hi to you now how do they know to put their name here though？Well， they don't。

 so we probably want a label on the screen。This is the other reason they're called labels， right。

 So this one now we can say。Enter your name。And then you can just drag it， nope， shoot。

 I did not want that table click。O。Mom， give me my label back。Iund did too much label。

Call this one the enter your name。And drag it over。 Now， as you drag and drop stuff。

 you get these little helper lines。 I don't know if you can see that really tiny blue line is trying to align things。

 It's saying， hey， the bottom of this is aligned with the bottom of that as you click and drag。

 the text is aligned with the text here。 That's where that one sort of is。

You can make it look really pretty。 I am really bad at making pretty things。

 it's not a skill of mine。 I did not go to school for human computer interaction or user experience sort of stuff。

 I'm going to stay in my lane。 I that， okay， I will not make pretty things。

 If you want like to make pretty things， please do。 That's fantastic。 We need pretty things。😊。

But I'm assuming I'm going to show you how it works。

 and then if you would like to take the time to make it pretty， you go make it pretty。Anyway。

 so this label I didn't set the name on because I don't care about it。

 I'm not going to ever touch it in code， it's just going to always say enter your name。

I'mN going to do anything with this label here， so I don't need to change the name of it because I'm not going to bother using it。

So now when I run， it says， hey enter your name， we'll put in Eric Chsky。And I say。

Cl me or click me and says， hello， Eric Schsky。I spelled my name wrong， that's really sad。

 and try that again， Tky。There， now I fixed it。 Or hello， Eric， right。

 And I can type anything I wanted in here。 Whatever I type in gets thrown in this box here， right。

 and text boxes are fun。 They can be like super long。

 You can put limits on and do all sorts of fun things here。 and eventually， it scrolls off the page。

 and we can like。😊，Dgg our window around because it's a fun little window control right。

 if we aren't。

![](img/ebec260aa31c2af2c1d0b7e869071eed_52.png)

There's no rapping。 We're not going to deal with any of that。

 That's harder than we care about right now。 but this is our first little graphical interface program。

 So if you need to collect data from the user like hey， enter your W2 income。

 you need a text box for them to type something in and then a button to click on usually a button now you can wire up the enter key that's a little trickier because you have to say as the buttons are being pressed。

 how do I see if they entered the enter key rather than any other key。

It's definitely doable honestly we could probably just go ask chat for that like how do we wire that up because that's fun too so let's go ask chat。



![](img/ebec260aa31c2af2c1d0b7e869071eed_54.png)

![](img/ebec260aa31c2af2c1d0b7e869071eed_55.png)

The new。UMGPT， right， this is the nice one here。This Virgin 4 bless you。

Let's see if it can figure it out for us here。Com。Using a windform text box。就。I trigger。An event。

And the enter key is press。I'm even going to use question marks because should' be nice to our bots。

 our future robot overloads， my kids are mean to the echo dot and they yell at Alex all the time。

I don't know why。It'sJust just a computer。All right， here we go。

 So possibly a couple things we can do on key press on key down。 so there's lots of cool events。

 So when you go to the text box here， if you want to see what events are possible to handle。

 you click little little lightning bolt here。

![](img/ebec260aa31c2af2c1d0b7e869071eed_57.png)

These are all the events。There's a lot of them， and this is why this stuff is a headache sometimes。

There's a ton here， right， Is it click， is it up， is it down， iss it text changed， is it or。

Lots of fun things here， so how about suggested on key press。嗯。And if you hover over it here。

Or just click on it， it gives you a little bit of helper text down here。

 so keyP occurs when the control has focused and the user presses and releases a key。On key down。

 if I push and hold a key， it triggers。And I'm still holding that key。 if it's key pressed。

 it waits for me to down and up。Right。Slight difference there I think I told you last week we got some poor guys computer red because a cat sat on his keyboard and like kept trying to log into our form because they sat on the enter key。

Probably should have waited for the key up， not just on key press。

Those sorts of things are tricky sometimes。And so we're going to go on Key press。

 so what do we want to do on Key press？So instead of just double clicking it here because it's not going to give me the event I want。

 I'm going to come here to Key press and I can give it the name of a method here。So how about we say。

 I don't know， text box？K press。And hit enter。Now it generates the code for me on text box。

 key press， the object is the sender。 the key pressed event as is E。

 Now this is going to be important here。 when a key is pressed。

 it's going to give me some event arguments。Something about the event here。

 And if you looked at the sample code， it says， hey。



![](img/ebec260aa31c2af2c1d0b7e869071eed_59.png)

E dot key code。So the event as that are past here tell you what key was pressed。

 There's all sorts of cool properties here that we can look at。 So if it was pressed。

 let's do a thing here。

![](img/ebec260aa31c2af2c1d0b7e869071eed_61.png)

Right？So。We'll just use this part here。If E dot， oh goodness， it wasn't key code E dot key char。Sure。

 key chart， what up。Can't be applied okay， so it's not that one。

 so we have to do something slightly different。KR dot， No， what kind of thing is this here？KeyR。

Is just a char。I going get the enter key off of that one then hang on E dot。Keachhar。That's it。

 It's all we got。

![](img/ebec260aa31c2af2c1d0b7e869071eed_63.png)

Why is this one giving me key code？It's not working here。あ。どどい。Should be it interesting。 Okay。

 the bot's failing us， yeah。

![](img/ebec260aa31c2af2c1d0b7e869071eed_65.png)

阿里巴巴。等 the80。Oh down here， I don't think that's why。Yes， we want E dot。Key cha。Is I can't do a。

 How do I do a cha for the enter key。Okay。I'm sorry。嗯。Oh， the return， I don't think we want that。

I don't it might be I much。Yeah， like the new line， it might。Might be that one askky character。

Let's see E dot key。 Let's see E dot key R。

![](img/ebec260aa31c2af2c1d0b7e869071eed_67.png)

And Turkey， we'll see what the internet thinks。Char of 13。That's fun。AOr the char。

OfWhere Id like that suggestion someone had a key dot enter。



![](img/ebec260aa31c2af2c1d0b7e869071eed_69.png)

一点K。Yeah， that wasn't one working for us， right up。So we want。



![](img/ebec260aa31c2af2c1d0b7e869071eed_71.png)

Someone had a really nice one here， convert Qchar keys that return。



![](img/ebec260aa31c2af2c1d0b7e869071eed_73.png)

I like that instead of 13 because I'm not going to remember what a 13 is。13。



![](img/ebec260aa31c2af2c1d0b7e869071eed_75.png)

So might do it， we'll find out so hey we did two different sources here， so again。

 let's cite our source here。Here's that one and the other part， right。Ask the chat bot for this。



![](img/ebec260aa31c2af2c1d0b7e869071eed_77.png)

Asked UNMGBT。We're going to cite our sources， see if this works for us。 so if it's that， then。

Now again， I don't want to do the same thing twice。

 I still want it to work for buttons because people are still like to click things they're not going to know to hit the enter key as most users don't type things that hit enter they like to click things right So I want to do this。

As a method here， I'm going to extract this as a method。We'll say this is update legal。

So it takes all that code I highlighted， made it into a method called update labelbel。

And we'll throw that in here for update label as well， see if that works for us。We'll find out。He。🎼き？

It's working。I是。I don't know where I came from， probably because it's a form。

You get all sorts of good stuff there。That's fun and we can still click me right just still work with click mes。

 we're excited。You don't look as excited as me。That's okay， we made it work。

So we all sorts of fun things like that。So if you are going to rebuild our project zero as a wind form。

 right， we need places to enter values。And then to total them up。

 you probably want to give them a running total somewhere， I don't know。Options， that's okay。

 I got lots of choices of how you ought to do that， right， And then to display stuff。

 you throw it in a label。 So you set the text of a label like we did with our。

Click me label dot text to this。 If you want a multi line label here， right。

 you can throw in your own new lines or back slash ends。

 I've been told the environment do new line is the best way to do that here。Sure。

 you can add in new lines and then say， you know， concateated in here， line two。

And then that should give me line two right on a second line。

It just kind of shows up like we'd expect， which is nice。So you can drag it around again。

 if you don't know where it is， go back and find oops， where to go。Wow， I really confused it。 Okay。

 I just had to load for a second here。 And I click me label right。 If you don't want it there。

 you can put it somewhere else or move it up wow。That was fun。

It's a little weird sometimes put it in you want here， put your labels places。And we're good to go。

Now， a fun thing， if you like this to keep going over and over and over and over again。

 instead of setting the text to this， right we can。Append the text with the plus equals。So click me。

 click me， click me， click me， keeps on going， right。

 but because I didn't have a new line at the end of line two， when I keep on a pending text。

 it just stays on the same line， right？And as I put stuff in here。It's going to keep on going。哦哦。

I did a weird thing。 and my button disappeared。嗯。There's in the UI， things are on top of or behind。

Whi gets to be a fun like positioning wise， what things are at the front to the back。

 so you can say bring to front if you want it to be in front of everything。

 be on the front of the UI and that should keep it from getting hidden if it gets messed up like that again。

There we go， so now it's on top right instead of being behind that's all so you can order things like that。

 gets to be a little funny again， pretty U eyes are tough。That's okay。

 we're not going to worry too much about pretty Uis。All right， so that is our basic wind form。

 let's back to the tool lock。Other fun things we can do picture boxes， if you like images。

 you use a picture box and you set an image Getting images into your project is a little bit tricky。

 We're not going to worry about this until later， but you can use this to pick pictures and then you can dynamically change them in code if you want Later we'll do a little card game will be a little bit of fun and then we can play with images then We don't need to get into that right now。

 Rad buttons。Are different than buttons in that one and only one of them could be pressed in a group at a time。

So if you have options like what kind of milk do you want in your coffee， you can have soy milk。

 whole milk， or cow milk， I don't know whatever you want to call it olive milk， oat milk。

Are there other kind of milks？I don't know what I drink my coffee black。

 which is better for me anyway ass a diabetic， but that would probably be a radio button option I don't know many people who like to mix milks in their coffee。

RightI'm sure Starbucks will let you pay for that， but probably that'd be like a radio button option。

 Which one do you want here Now， check boxes， though， are。Any and all， like condiments on a burger。

 What do you want， you want ketchup， Do you want mustard， Do you want mayo。

 They're not mutually exclusive， so just check any of them that you want here so we can work with check boxeses if you want multiple options here。

 you can have radio buttons。 So if you wanted to get fancy。 we can make our program say， hey。

 do you want the me brackets of the single brackets and that can be a radio button choice。

 I'm not gonna make you do that。 it's just a fun thought exercise if you care that would make sense for us to pick that way。

 right。Not necessarily check boxeses， okay。List views or list boxes are great for like drop down boxes。

 I want to pick a list of things from here。So you can put a list of options in there for them to pick from。

 which is really fun。 so in the list box you can have different options。

 these get to be a little bit tricky here。 I'm going to edit my items here。

 So what items do I want in my list box here。First， second。Third。

Okay now we've got first second and third here。So when it runs， I can pick。First， second or third。

From my list box and later everyone go see which one of these things is picked and you can do fun things when one of these is picked to do something right based on your list box here as well。

 I think it automatically gives us the drop down here if we go and edit。Come on。 wake up。And it。没有。7。

I could have just shrunk the window here， but they let' see， yeah， now I a little scroll bar。

So a lot of these components right there。They they just sort of work out of box which is nice like hey now I can drag and。

 you know pull this up， pull it down if I want here and I've got my nice little list here and do whatever I want with it。

Okay， so we got some fun things here。So if we wanted to do something when it changed。Here。

It's got a load，'s a little slow， which is sad， but this visual design is really nice。

If I double click on it， it says， okay， the selected indexed changed。Okay， oh， I never named it here。

 So let's， let's go and give it a name here。 So This is list box 1。 Here's our。

A all sequence list box。Or so， we will call that。你看。So when it changes。Let's go update the label。

And when we update the label， then let's take our Quick me box and instead of adding line two。

 let's see if we can't get our sequence list box dot。We want the selected item， selected value。

 probably selected value。 one of these things here， item。There's so many options here。

 you can never remember which one's which。So dots like the common on text。

Text to the currently selected， Okay， it's probably all want here。

Let's see if that works for us here。If I pick third， we got third， fifth， first。Third again， seventh。

 Yeah， all right， so we get the text back out。So lots of different ways we can interact with yeah。

The function your name have been in。No， it didn't。 No， if you want to go change it。

 you can in your code， we would go right click and rename。

This is what do we call the sequence list box， sequence list box。

Make sure you do it that way because now the piece I didn't show you all the hidden stuff right where do all these things show up here。

 well because this is defined as a partial class， C sharpp has some cool little shortcuts that say you can have different parts of your class in different places。

Which is really nice so this designer。cs is all of the stuff that's all generated by the design view。

 so if we scroll down in here we see hey， here's all my attributes。here's a private button。

 so this is a class level attribute for the button for the label so this is why these things exist because it's part of the form one class they're partially defined here and then it's got this like hidden section here。

Don't mess with it， right， It can do weird things if you mess with it。

 but if you want to see what it's doing here that initialize components line that initializes components。

 does this， right It initially it creates new instances so they exist in memory when we deal with objects。

 you have to initialize them， so they exist in memory。 that happens here。

And then it goes and sets all the different properties。

 so all the things we change in their property like， hey， the font， I set it to comic sand。

 here's the location。It does locations based on pixels and in computer land， top left is 0，0。

Forget math land where the origin is the bottom is like the center here。 This is 0，0。

 This is the way things work。 because computer land is better than math land。 Okay。

 just don't grab stuff because that gets really confusing。 So it is。200 and。82 pixels。X。

So the X axis，382 pixels over for the button from the top left and 285 pixels down from there。

 So if you wanted to measure， we could measure pixel by pixel does not sound like fun。

 but that's where it is。 right， It's a fixed location in here。's that's that location here。

Its name is button one。 we're going to call it button one。 Sure， why not。

 So all those things that we set， then this stuff here is the event handling。When we said， hey。

 when we click that button here， when you click the button and you look at the event view here。

 it says， you run the button one click method。That's set over here We'll talk about this stuff when we get to the events see sharp things。

 this is really neat we're actually adding like delegates， which is really fun。

And you can do really cool stuff with this later on here。

 but it's really cool that it just auto generates it for you here。 And again。

 generally don't want to mess with these things。 weird stuff can happen。Okay。

Where's that sequence list box， Where's that one？Here we go， so it adds this range of items。

So if you want to， you can change the items in code。If you care to。

That gets to be a little bit tricky， it's not that hard to do。

 but you could dynamically add or remove items from a list box based on other things that happened in your code and you've worked with interesting UIs before。

 this is just the super basics here where things are pretty static。

 we can make interesting UIs that go and dynamically change themselves based on what's happening。

The world is now your oyster。All right， I got seven o'clock， I've been talking for a while。

 should we take a break， come back in 10 minutes。All right， let's do that。

 I'll just pause the recording I'll do it in two chunks again， which should be in pretty good shape。



![](img/ebec260aa31c2af2c1d0b7e869071eed_79.png)