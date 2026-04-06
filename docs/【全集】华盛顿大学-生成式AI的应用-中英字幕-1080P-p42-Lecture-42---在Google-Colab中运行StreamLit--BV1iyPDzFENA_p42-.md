# 【全集】华盛顿大学-生成式AI的应用-中英字幕-1080P-p42-Lecture-42---在Google-Colab中运行StreamLit--BV1iyPDzFENA_p42-

We're going to add user interface to our large language models and generative AI。In particular。

 we're going to use Streamlit， which is a web application。

Development framework that lets you do this completely in Python。

 So you don't have to use Javascript and。React and Tpescript and all the all these other fun things And I use the word fun loosely that lets you really customize it。

 Now you can make use of those technologies， but here we're going to look at doing a pure Python sort of solution。

 So here is the example that we're going to run from the link to this code is in the description。😊。

I do assume that you are using Open AI and that you have the key setup in here。

We're going to go ahead and run that because that key comes in here。

And I am going to run through this complete example， show you how it works。And discuss the code。

 This takes a moment so we will fast forward through this。

 So streamlit is a Python library that lets you design these user interfaces that are designed to be web。

There are other libraries that you can make use so flat， for example。

 that gives you a variety of different so you can even deploy it potentially as a cell phone application or just a standalone application as well。

We're going to use a streamlit because it really integrates well with machine learning and some of the generative AI that we're making use of。

I' give you a couple of links here， there is Streamlit itself and then the documentation that goes along with StamL。

 they do have really pretty good documentation and they have an application gallery as well。

So we're going to do a hello world in streamlit。You can see it here。

 and you notice I do have this command at the top。 This is a Jupiter a magic。

 I believe they're called with a double percent。This basically says that the code in this cell。

 when we run it， we're not going to actually execute it。 rather we're going to run it， generate it。

 write it， I guess I should say， to the local storage that we have attached to us。 So in this case。

 it's the virtual machine that Google is setting up when we run coab。Because for。Lane cha。

For StreamL using Lanching to work， we need it to run as a server， as an application。

 a server that you will access through a browser。To run those through coab。

 it takes a couple of extra steps that I'm going to talk about here。 We have to use a tunnel。

And if you send this to production and you want to do something real with Stamlit。

 you will deploy it onto some sort of a server where it's running constantly waiting for connections to come in。

 But just for testing and prototyping。 like we'll do in this class， we will use coabab to run this。

 So when we run this， it's not going to actually execute that code。

 it's simply going to write it to app dot Py， which we will use in a moment。

 And this is an ultra simple streamlit application。 It's simply printing out hello world。

 and that's it。 Now， when we run this。 We're going to run it through a tunnel。

 And the tunnel basically takes this locally running server。😊，And。

Tunnels it out to something that is exposed to the Internet。 You're running behind a firewall here。

 these virtual machines you can see and run your Jupiter notebook。

 but you can't listen on server port unless you route them out with some sort of some sort of a tunnel。

Now you're going to need to know the IP address of your virtual machine。

You can't go and just connect to this IP address。 That's not what it's for。

 This is just a security sort of thing that the tunneling software makes use of just to verify that you are the one that is in control of this virtual machine。

So we're going to copy that because we need it。 This is essentially our password。

And then we're going to run this command， which will run streamlit in the background。 so to speak。

 So it will run。And this these commands that you see here we basically piping any output to this log file that we can take a look at later stuff goes wrong and this and that's a UniX command that basically says to run it in the background。

 So when we run this， nothing is really going to happen because it just started it up and it's running in the background。

If you have Google Coab Pro plus， you could actually launch a terminal and go look at it。

 and you would basically see that it is actually running if you do a P in Linux to see all the processes that are running。

 We'll skip that for now because we don't really don't really need to do that。

 And I'm not going to assume that you have。Collab Pro。Now we're going to run this。

 this will actually start up the tunnel。Notice it and it does ask you this。

You will type yes to let it go ahead and install its library。And no。

 I don't want to add that to last pass。 So now it is， it is running。

 And you can see the 11 Street dress Looka this， this is just a virtual。Temporary address。

 if you go and you hit this， it won't do anything for you because by the time you see this。

This server will no longer be running。Now it's asking you for password。

 so when you hit this this tunnel， this is kind of like the front guard。

 you paste that password that I told you to copy into there。



![](img/5681dfe461b0e758d55a6b6f2d793a8a_1.png)

And you submit， and it's running。 yay， we have a hello world application。

 So this shows that you are using this tunneling software able to actually run Java。 I'm sorry。

So this shows you that you are actually able to run Python applications from from this， not Java。

 That was another lifetime ago。 All right， so now we are going to go ahead and terminate that what I like to do when we're going to switch to another whole server。

 like we're going to do here。

![](img/5681dfe461b0e758d55a6b6f2d793a8a_3.png)

Is I like to terminate。The notebook。 So it's completely， not even a restart。

 but just a complete terminate。 So now you have to run this first part again。

 where it installs everything for us to look at our second example。

 I'll fast forward through this again。 So now let's run the second example here。

 We're going to do some stream lit input Here。 we are going to basically run a program。

That will be an interactive web application that lets you input expressions like  one plus one。

 I don't know， And it will return 2， and it'll display that all through the web。

 So I'm showing you how we do input in streamlet。 You'll notice I have the evaluate expression。

This allows only numbers and the appropriate parts of expressions。

 this is kind of a security feature just to make sure that we're not running anything that we should not run。

And also just a user interface thing to tell you that you entered something completely invalid。

 perhaps， so this evaluates the expression and returns it to you。

You can give your streamlit application a title and we're simply saying that it is evaluation。

Expression devaluator ST is kind of the normal。Prefix that you import Streamlit as。

You'll notice what we're doing here。 This is really interesting the way and important to understand。

 you'll notice that we do expression equals this。What this is doing is twofold and this is critical to how Streamlit works。

You're not creating sort of a control。 you are creating control you're placing the text box onto there。

 but you're also retrieving the input to it at the same time。

 So what you've got to understand is the minimum number of times that this code is going to be ram through when you launch the application is twice。

The first time you're coming through。It is going to just place the item on top of it。

 And this is why we have this code here that only evaluates the expression if something was returned。

 because the first time through this code， you're just setting up the page。

 And then the second time through something will actually come back。

 And that's going to be the value that you input into there。

 And then we're going to actually write the result。

 So you're not going to see this result here or any of that until the second time that you come through。

If you wanted to see result here， but just be blank。

 you' would need to move that outside of it and then update it if something had actually come through。

 So that's an important aspect of how streamlit actually works here。

 So let's go ahead and run this so that it gets written to disk。 We're going to get our I address。

Which is also the password。Copy that because we're going to need it。

 Sure you copy in the whole thing。 Then we're going to run this second part。

Here that launches it in the background， don't expect any output from it。

 and then we establish the pipe so that we are the tunnel that we're able to get to it。

You do have to say yes to this and it's running and you have this weird。Temporary URL。

 so we're going to run that。It takes you to the tunnel welcomee page and you're going to enter your password IP address。



![](img/5681dfe461b0e758d55a6b6f2d793a8a_5.png)

That should let you in。And now we've got the expression evaluator。

 so the first time through that code。Notice it doesn't display the result or anything。

 we're just trying to put something in here。3 plus two。And we'll just press enter。

 and now it runs it a second time， it leaves all of this on here and then it actually rebuilds it。

Because it's keeping no state from the time before， we'll see how to introduce state later。

 but now it says result is5。 so there you have it， simpleple streamlet application and showing you how to run it in coabab and expose it to the internet so that you can test it out。



![](img/5681dfe461b0e758d55a6b6f2d793a8a_7.png)

We'll do much， much more with this。 This is just the， this is just the beginning。

 So thank you for watching this video。 And please subscribe if this was useful to you。

 so you don't miss out on any of the other things。 And what is it they say。

 smashmash the like button。 If this was useful to you。 Thank you so much。😊。

