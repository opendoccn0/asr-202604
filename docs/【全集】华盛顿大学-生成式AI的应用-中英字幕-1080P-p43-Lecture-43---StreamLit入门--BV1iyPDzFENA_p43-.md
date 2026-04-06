# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p43-Lecture-43---StreamLit入门--BV1iyPDzFENA_p43-

Continuing on with Stamlet， let's get into a little more complicated of examples that we looked at before。

If you want to review what we did before， take a look at 10。1。

 the link to all of this is in the description。Again。

 I'm assuming that you're using Open AI and that you have your key set up in here。

 you want to put your key into the open AI key secret there。

That keeps you from accidentally uploading your key to the internet if you distribute this。

Your notebook。So here we are going to。Run。This application。

 so this application is going to just calculate a loan amortization table。So if you're dealing with。

 say a home loan， a car loan， the amount of money that you pay each month stays stable through， say。

 the whole five year or 30 year loan， it's the same amount each time。

But what's happening is the principal amount。 So the amount that you're paying to your loan is very small。

 and it's mostly interest at the beginning。 And by the end。

 it's almost all principal and just a little bit of interest。 That's how they basically keep it flat。

 because at the beginning， your paying for interest for the whole life of this very long loan。

 So your， your interest is naturally going to be much much larger in the beginning of the loan。

 This is why doubling down and paying more at the beginning will really save you some。

 some interest if you want to do that， But then you have to calculate。 okay。

 is that interest that I'm saving。 Can I get a better return elsewhere。At any rate， this first part。

 this is a very standard calculation of an amortization table。Very standardized formula for that。

 you can find it on Wikipedia or look at any of a million videos that show you how to run through this calculation。

 so there's nothing unique to AI here。Well'll leave that alone if you want a description of this specific one。

Put it into chat EptT or something like that。 It'll tell you exactly how the math behind it works Here。

 we are going to title it just like we typically do and stream it。Applications。

 and we're going to put three controls on the form。Now， wouldn't we。As is common with streamamlit。

 it's coming through here twice， so the first time it's coming through here。

 it's just building and placing the controls。So these would return none when you first come through here。

And we're putting in a number and we're putting in a another number， the loan amount。

 the interest rate， we're defaulting to 7。5 per cent。 And then we're doing the loan amount in years。

 We're going to assume a 30 year loan。 So we're thinking more a。Real estate alone。

 then we're putting in a button。This will initially return none because it's just putting the button under the page。

 But then when it comes through the second time is when you click that button now we're going to now these will have values in it the second time。

 So the loan amount will have the value that。Of the amount that you tuck out the loan for。And then。

The the annual rate and the years， we used to always use 100 k for， for the house， but。

Got 1 inflation。 And now we're doing 300 k。 So we retrieve this。 We calculate the amortization table。

 Now it's going to return a pandas data frame。 Padas data frames work great with Strelit。

 We're going to print out our monthly payment because we didn't know what that previously was formatting it with two decimal places。

😊，Dealing with dollars and cents， kind of US focused。And then we。

 we are going to display the data frame。 So this displays the data frame into。The page。

 and this only gets invoked the second time that you call it when you click that button。

 assuming that no error occurred because if an error occurred。

 then this button is going to return none and you won't do anything。

Then we also give another button that lets you download the CSV table if you so desired。

So let's run this so that we can see how it works。That does mean we need to run this code up here that I skipped。

 This is again， assuming that you have your。Open AI key in there。

 you don't really need it for this first example， but you will need it for the second one。

So we're running this first part up here。 Well fast forward through all of this。 All right。

 let's run the rest of the code。 So now we're going to run this and again。

 remember it's just writing the file。 it's not actually running it because the file won't get ran。

Until。You do this down here。 Now this is getting us the IP address of our virtual machine node。

 this is basically just a password for our tunnel。We are going to start the server and establish the tunnel because roomor streamam LED is an application server。

 We're running it through collab so that we can see it。 I've got the previous video。 10。

1 shows how how to do that， but it's pretty simple。 We're just doing that here。

You can see the URL that you're given， this never actually stops until you。Kill the server。

 but we're going to go ahead and run that。It wants that password that we copy and pasted。

 which is the IP address， just a little security here before it lets you into the tunnel。



![](img/f4944963d96150a7d73402fb6666a3fd_1.png)

And here's the loan amortization calculator。You can specify your loan amount and you use the plus and minus to increase it。

7。5 interest rate 30 year loan， so let's calculate the amortization table。

 so this shows you as you're going through the life of the loan， making a payment every month。

You can see that you're。You can see what your payment amount is。

Only a little bit's going to principle， the rest is going to interest。

 and then you slowly pay down the balance as you go through this。

So this shows you how you can put a table up here using a pandas data frame we did very minimal on formatting it。

 I mean ideally I would probably like to。I would probably remove this and do just dollars。

Because I mean， the sense don't really matter a great deal here。



![](img/f4944963d96150a7d73402fb6666a3fd_3.png)

Let's look at the next example now for this class， this is going to show you how to create something that you you give it an image and it turns it into a cartoon for you。

Okay， and I will note that I did restart the complete environment。

 and I did run that script at the very beginning that installs everything。

 I'd like to completely clean things out before going through entirely different examples。

Of streamrelit。 So we're writing the code for this。 I'll explain this in a moment。

 It's a little longer。We're going to get our IP address password。Copy that。And then， we're going to。

Run this。

![](img/f4944963d96150a7d73402fb6666a3fd_5.png)

Okay， let's pop that open。 It's going to want our IP address password。 we'll click that。

And here we are in this application， so we're doing something a little more complicated。

 We're letting you actually upload a file， so we're going to upload a file。

 I am going to grab one that I have。 It's picture of me。We will make that into a cartoon。

They're showing you the image that it pulled， that's pretty much me with this current background。

And it's generating， so it's working， creating the cartoon。

 and you'll see that pop up in just a second。And that's me as a cartoon， I guess。So。

But you can see some of the elements he's got a beard。

 he's got a whole lot more hair than I do that'd be awesome I have not had that much hair。

Since my undergraduate days in college。And then you can download the image if you so desired。

 I am not going to download him， sorry。

![](img/f4944963d96150a7d73402fb6666a3fd_7.png)

So let's look at the code necessary to create this。First of all。I created this modify image。

 We've seen this image from or this function from earlier in the class for sure。

 But what's happening here is you're passing in an image and a prompt。 This is using two models。

 First you choosing a multimodal。Image to or a model to take in the image with the prompt saying。

 give me the prompt that would create a cartoon version of this image。

And it creates a whole intermediate prompt， which I show you how to extract。

 you might want to print it out here， it's interesting to see the intermediate prompt for sure。

But what's happening is we're creating GP 40 mini。Which at the time that I recorded this was the most cost effective model and still capable of doing it。

We take the image that we received and we convert it basically just into a base 64 encoded。

Object that we're going to basically just put into the text string and the text string you have here。

 the message is。Human message， and then there's two parts to the human message we're putting in the normal prompt。

 but then we're also putting in this base 64 encoded image。

Now we are going to send the message that we get back and the message that we get back is the command from that prompt。

 which is， we'll see it in a moment。 It's down further。

 but it it's basically asking for a cartoon version of the image that that was sent to it。

 We're going to use dolly to do that。 You'll see here we do all the normal doally stuff。

 We're creating a standard one。 We could create a higher resolution one。

 but usually usually the standard ones are okay。And it wouldn't be higher resolution it be still 1024 by 1024。

 but it would put more detail in。We get the image URL because it writes these out to URLs。

 and we basically grab it and bring it into a pill image。 We also input a a pill image。

 That's what we're。What we're receiving。 Now， here's the streamla app that we're going to do。

 The title is Carify image with multimodal LON。We have a control。 And again。

 this is going to go through it twice。 The first time that it goes through。

 it's just putting a file uploader on there。 like we saw when we first ran it。

 The second time through， it is going to have a value for our uploaded image。

 And here it is going to。Now。Obtain that image from。From Streamlet and turn it into a pill image。

We are going to display the original image。 Remember it did that。 So we put that into the stream。

 But again， remember on the second time through， this is getting executed on the first time through。

 this if would have bombed out and you would not have anymp because you don't have it yet。

And then it write out that it's generating the cartoon image and it kind of pauses here because it's creating the image and get once we get that image back。

And we get it from this modify image that we're calling， that's the function we just looked at。

And we put the image into here， and we。We make it be the whole width that we have available to us。



![](img/f4944963d96150a7d73402fb6666a3fd_9.png)

And then we give the option to download the image if so desired。

 So here you can see we created a little more complicated of a streamlet application where we're dealing with images coming back and forth and putting images right sort of into the stream of the window。

So thank you for watching the video。 And if this was useful。

 please smash that like button and subscribe to the channel so that you don't miss out on anything else that I am。

😊，Putting onto the channel。Thank you for watching。