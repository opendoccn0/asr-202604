# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p44-Lecture-44---理解StreamLit状态管理--BV1iyPDzFENA_p44-

Continuing on with our discussion of Strelit so that we can add interactivity to our generative AI applications。

 now we're going to look at Stamlit state。So state is critically important to web applications and how you manage it。

Ideally you want to make your web applications as stateless as possible。

 but you need a degree of state， so this is how we handle it here。

We'll see first of all why you need that state， so let's just go ahead and run it first so we can see the state in action and then we'll look behind the scenes at how we're actually。

Causing that to happen。So here we go， we are running this， we are assuming that you're using open AI。

 although this application is going to just use a lo amortization。

 so you don't really need an open AI key， but you do need it for the other things and I assume you have it stored in the secrets。

Of Google Coab。Well'， fast forward through this， this takes a moment。 All right。

 we have this available。Here we go， we're running this code now notice I am writing it to a file。

 we're actually running it because it has to be in a file is we're going to start a server up。

If you go to 101， I have a whole discussion on how you run Streamlit from inside of Coab where like we're doing here。

We're going to get our password that we will need， this is just the IP address of the virtual machine that coab is running us on。

 but that proves that we are who we say we are。Let's go ahead run this。

 This will launch the streamlit server， We're going to open it here。

 paste that in and run it and we should say my endpoint address is not correct。 All right。

 and we're in。 So this is just like before you saw this in a previous example but you can put in your loan amount and that's the amount that you've borrowed the $7。

5 is the interest rate and 30 years is how long it is going for so we're going to calculate the amortization table and just like before your monthly payment is going to be about 2000。



![](img/8af5f8ae9268406768e7dd73d8bc44ba_1.png)

And the total。Interest paid is going to be that， so a lot of interest。

More interested in the actual home amount， but that's not surprising。

 And we basically we start through。 so you see your first payment。Is just right around $2100。

 just 200 bucks or so is going to the principal。 The is going to interest。

 but you're at the very beginning of a 30 year loan， and it's not unusual at all。

But what happens if we want to play with this， we think， okay。

 what happens if I do a 15 year loan and as soon as it changes it。

 it now takes our old loan and it just gives you a summary it's not giving you the month by month amortization。

 you're just getting your payment and you're getting the total interest and we're going to calculate the table and you can see the table is here just like before。

But you can see that。It is now， there's two of them here， this is where the state came in。

Because we've clicked that button twice now， so we've gone through this twice。

It's entirely stateless if you're not saving things。

 so that first loan would have been gone if you had not kept that。

 so every time you're clicking that button and we're going to need this when we do a chatbot in the next video。

Because you would， you would do your first re your first prompt to the LLM。

 and it would come back with something。 But then when you click it again。

 it would have forgotten all of that。 So that's got to be stored in the state。 Now。

 it's not a session。 Session is something else。 that is even that that stays with you until the session times out。

 So if I click refresh on this browser， everything goes away。

 But you can see here I am putting the the monthly payment into here。

 And you can compare these two different loans。 So 30 year versus 15 year。

 Your payment is about $700 higher。 So you're paying more money per month。

But over but you're also done in 15 years and you've paid way less interest。

 so this is why I like the 15 year loan， certainly the times that I've done。Real estate transactions。

But there's plenty of other finance channels on the on the YouTube that will tell you all about that。

 Now， let's look at the a session。 This is not a session。 If it was a session。

 I could click refresh so click refresh and everything's gone now。

 So a session would have put a cookie in here so that it it's tracking me and then when I came back to this web page。

It would still remember who I am and that cookie could last as long as you really wanted it to usually set some sort of time out like maybe a week。

 if you haven't come back to this page in a week， then it throws away who you are。

 but we're not doing sessions， we're just doing state。

 which lets you remember it from button push to button push。



![](img/8af5f8ae9268406768e7dd73d8bc44ba_3.png)

So now let's look at how we actually accomplish this in the code。So this is the code。

 I provide a function here called calculate amortization。 This is just some financial math。

 There's not a lot going on here。 You just need to know the loan amount。

 the annual rate and the years。 There's a ton of videos that describe exactly how this calculation works。

 and it's not too bad of a calculation， but we define that and we continue and。

We check to see if there's a list of calculations that are in the session state。

 so ST that session state， initially this is an empty list。

But we're going to set it and it's an empty list because we will set it。

 so it wasn't in that dictionary， so we're going to initialize it to an empty list。

We create our title to be the amortization calculator。And we create， is remember。

 we're going to be going through this multiple times the first time we go through。

Is when the page is initially displayed。 So it's going to display these three inputs that you use to enter your loan amount。

 amortization amount and your loan term。 How long it is。

 These will initially come back All as none because there are no values for it。

 We've just now created them。We also add the button called calculateulate Loone amortization T。

This will initially also come back as none because the button is we've added the button。

 but it has not been pushed pressed yet， do you push a button or press a button？Anyway。

 we then calculate the amortization amount based on those values that we just retrieved and we write out the the monthly payment total interest pay。

 Those are the two key things that you're really looking at How much of a monthly payment can I afford versus。

How much total interest am I going to pay over the life of the loan and save that， Then we。

 we display， Oh， before we display， we put the we add。Those values into that table。

 the state table so that we'll have it when we go back through for the next button push and then we display the save calculation。

 so if there are calculations saved there， then we're going to do the subheader for the loan saved amount。

 we're going to create the data frame for those calculations that we stored。

And we are then going to display that data frame。And give the option to download the CSV if you so desire。

 and then you can also clear the state if you also so desire。And I think I skipped explaining this。

 but you probably saw it there。 this is where we display the amortization table to the whole to the whole page。

 So this shows you how to add some state to your。ToTo your page and thank you for watching the video。

 And if you have any questions， post them in the comments and。

Smash that like button if this was helpful to you and please subscribe to the channel so that you don't miss out on all my other projects in artificial intelligence。



![](img/8af5f8ae9268406768e7dd73d8bc44ba_5.png)