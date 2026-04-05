# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p03-Lecture-2---线性代数-part1--BV1Rww4zXE9a_p3-

![](img/eb777230925634ec1cbbfcc316017147_0.png)

![](img/eb777230925634ec1cbbfcc316017147_1.png)

That's right。反。Let me see。Oh。So so。Noello。Oh， no。对 da da。没有想过。Give it， give it a minute。 It's gonna。

It's going to recompile and everything。We。but。There we go。All right。I think we could begin。Sorry。

 guys。All right， I think we could begin。 The lecture link on the website was broken earlier。

 but it should be working now， so that's good。I'm also working on actually being able to put the source code。

On to the。On to the。Onto the GiHub， I have to change a couple things on the website。

 so I'll do that by the end of this week。I'll do that by the end of this week。

 So that should be good。嗯。So。Hope everyone had a good weekend。What do we do last week， Last week。

 we introduced pietorrch。 We talked about tensors a lot。And。We talkeds about tensors a lot。

 then we talked about chain rule， derivative sort of computation graphs。But。

I do feel like towards the end of last week， there we go。towardsward the end of the last week。

 especially at the computational graph part， I do feel like I lost a good number of you。

 so with your permission， I'd like to retread the computation graph， revisit that topic。

 talk about it a bit more， provide some motivating examples because it is important。

 it will become relevant， especially next week when we talk about auto differentiation。

So we're gonna go over a computation grasp again。 And then we're gonna go over some sort of matrix operations。

 Most of them， most of those operations you've seen already。 But there's a few。

 but there's a few nuances that。Is useful to cover， especially since P torch has a habit of Pythons。

Is a son of I mean， Pytorrch is a son of Python。 And one of the things Python loves as a general rule is abstract away any nuance when it comes to technical issues。

 and that's especially comes with linear algebra。 So I want to sort of go over the nuances of sort of matrix smallimplication and why Pytorch will probably try to anticipate what you want and not and sort of forgive you if you make some notally notational issues。

 which you know， isn't a bad thing if you're a very experienced and mathmatician and you know what you're doing。

 it's not a bad thing， but if you're a student trying to learn， it's not the best thing in the world。

 that's one of the reasons why you shouldn I'm a firm believer that Python should never be someone's first programming。

The first programming language you should learn is C because it doesn't forgive you。

 Then once you know how to program， then you can go to a language that is for you。Re giving。

 but anyway， that's the whole other。Okay， so。Let's go back to computation graphs and。

Let's just get let's just establish some motivation for。What we're gonna learn this week。

 because I know， you know， it's， it's， it's a hard thing You learn sort of。Fundamental。

 fundamental math or science topic。 And that is， is seemingly disconnected from， you know。

 the overall goal。Objected that you have。So let's go over why。

 let's go over what the overall objective is and why what we're doing。

 why what we're learning this week is necessary in order for us to get to that overall。Okay， so。

Let's think of the convolution。Let's think of the deep neural network。 I'm just gonna say。

 let's think of the deep neural network we commonly see in literature。We， for instance。

 in the case of image classification for Alex that。

 the task is that you're given a particular image that's made up of pixels。

 Each of those pixels goes into each of those pixels is multiplied by a weight， goes into a some。

Some， some。Actation function， then those。Those pixel， that information is passed on to a new layer。

 which is passed on to a new layer and which is passed on a new layer and which is passed on to a new layer。

 and eventually you get to the end， the last layer of the network that gives you its confidence on is this image a dog or is it a car or is it a flower？

If you remember image the image of that data set had about 10 categories。

 which included these sorts of things。So this is sort of where we want to get to， right。

 by the end of this course。 Well， we want to get a little further。

 We want to get substantially further than this by the end of this course。

 But by the midsection of this course， this is where we want to get to。 right。

 We want to be able to program this network very quickly and efficiently。Right。

So we have this model and it gives you， it's randomly activated。

 it has a whole bunch of weights that you don't know beforehand what those weights should be。

 Your model， let's assume is not pretrained yet。And so you just initialize it randomly。

 you get some you get some outputs out。 And for instance， in this case。

 your model tells you that it thinks this image is a car， which is obviously wrong。 right。

 So what do you do？You have a particular ground truth。 you know what your model should be outputting。

 which is it should be outputting a zero for a car and a one for dog thats because we know this is for sure a dog。

Right， so we have this ground truth， and we have what the model is output。And we know that。

The model is wrong， so we have to adjust the model in some way， so that。

It better matches whatever ground truth we have for this example。

 And this is true for every other example。So what do we do？ Well。

 we say that what is the difference between。What is the difference， What's the last different。

 What's， What's the change in the last layer that we need to get from what the model is producing now to what the model should be producing。

 So we analyze this and say， somehow that changed。 we analyze this。And say that， okay。

 we need to make sure we need to adjust the model so that this last layer。

 this value increases because it's supposed to be1 and this value decreases because it's supposed to be0 and so on。

So we know how the change of the last layer should be。But。The question is， how do we get there。

 Because we have all these weights that all sort of interconnect and interconnect in and build off each other to get to the value in this last layer。

 So we simply say， okay， the change in this last layer。

Needs to be the change in this last layer needs to be negative 。9。

 And so if we look at this neuron individually， we see that， for instance。

 in order to get to this value to be negative 。9 using some calculus， using some derivative calculus。

 we could calculate out that， okay， in order for this change to be significantly impacted。

 we need to change this way to increase， we need to change this way to increase。

 we need to change this way to decrease and so on and so forth。And then from there。

 you sort of go back through the network and say， okay。

 we need these weight to increase or decrease in order to get these values where they need to be and so on。

Right。So that's what we want to be able to do。 We basically want to be able to adjust the network。

So that the output is equal to some sort of ground truth。

 You want to minimize the difference between what the model is currently doing and what the model should be doing。

And we do that by analyzing the change at the output。

 And we're trying to figure out if the change at the output needs to be this much。

 then what should the change at the layer before the output be and what should the change for the layer before that be and so on and so forth。

 So that's our motivation。Okay， all we're trying to do is adjust a complex function in order to better match some sort of ground truth for training。

And then of course， we evaluate how well we train the model with a test or verification set。

Does that make sense？All right， so。Then， the question is。How do we do this automatically。Okay。

 how could we go from。How could we do this automatically？ I mean。

 it's possible to not do this automatically， right， Faly， Alexnet。

 there was no pie torch for Alexnet。 So famously， you wrote your own auto differentiation function。

 And literally， you had to write the structure of the network using default Python。I mean。

 not default， I not like nu pie。 And then you sort of。To you。

You calculated the derivatives and programmed them in by hand。

 and then you back propagated the derivative。So。That's great。 You could do this manually。

 quote unquote manually， I。e。 by creating a model and by analyzing the function。

 the actual activation function from the beginning to the end for each layer of the model。

 You could do that。 But pi torchches， but we're learning about pi torch and pi torch is all about automation。

 that you won't have to do this。 So pi torch abstracts away the process of manually understanding the understanding each function each。

😊，Intermediate function in the network by computation graphs。

 So that's why computation graphs are so important is because pitorrch is going convert this to a computation graph so that when you backproagate when you want to make sure your grade when you want to make sure the output is adjusted by so much。

 then pitorrch will understand。 Okay， in order to get this to be in order to adjust this。

 then I need to adjust this by this much， then I need to adjust this by that much and so on and so forth。

 Okay， so literally， we have to reconstruct the computation in the forward way and in the backward。😊。

That's what that's the idea behind a computation。Okay， so。In order to do that， I'm not gonna。

 we're not gonna go over。 We're not gonna go for the a complex network right off the bat。

 Let's go over hello world network。First， okay， and let's。

 let's first consider the network we talked about in last lecture or the the computation the function that we talked about that last lecture。

 namemely， we have a composite function。That is made up of three separate functions。And。

This composite function is simply the sign of log of x squared plus 1。

And we know that this function here is the composite of these three individual functions。Okay。

So we could rewrite this function f of x。As K of H of G of x。Okay， so why is this important。

 Its because basically， this is allowing us to separate out。The computation into distinct steps。

 because it's very difficult to get the derivative of this whole。

This whole function right off the bat， but。It's easy。 but we could break this derivative up into DF。

Oops， there we go。We could break the derivative up， there we go。Should have put a slide break there。

But we could break the derivative D of F of X into D of K， D of K。

DK of H times D H of G times D H of G。Times Dg of x。

And multiply those three together to get the total gradient。That。So。Let's look at an example。

 We have this。 let's look at the actual code that helps us do this。We have。Okay， let me。Let me use。

Okay， let me， let me go back to the side。Come on， okay。Maybe go back to here。 Okay。

 so we have this network。We have this network right here。Now， for some value and now， for value of x。

 let's say x is equal to one。We， let's say x is equal to one。 Y is equal to。Some value。Okay。Now。

 what we want in this network， this network has no inputs。What we want to do is something similar to。

This network， right， we have a particular output we get。From the network。

 But we have a particular ground truth that we want to get。Okay， so for this network。Here。

 let's say the ground truth of this network is that we want this network to simply output y equals to 0。

Okay， X is just some parameter in the network。 It's not an input。

 It's just some parameter in the network。 The network has only a single parameter。

 and that parameter is x。 and we want and our ground truth is y has the equals 0。Okay。

 so we want to be able to solve for。 We want to be able to figure out what value of x。

 What value does x need to be in order for y to be equal to 0。Does that make sense。

 So there are a couple ways to do this， of course。We could， literally。Oops， there we go。

We could literally set F of x equal to 0。And we set F of x equal to 0 and then solve all of this。

 Take the inverse cosine， inverse cosine。Then。Rised to the exponential。

The square root of that or -1 time then the square root of that。

 We could literally just set F of x equal 0 and solve directly that way。

Or we could do the machine learning approach， which is。We said the output to 0。

 We set x is some value。 We calculate what the network gives us at that value。

Then we calculate the difference between what the network is giving us versus what we want， zero。

And then we adjust x up or down based on the derivative at the output。In order to get closer to 0。

 and if we do that a couple times， hopefully we get approximately the value of x to what x should be in order for y equal to 0。

Does that make sense？What we're doing。So that's the difference between machine learning and sort of analytic mathematics。

 Analytic mathematics。 we would just set this to equal to 0。

 and we would solve directly for 0 that way。And those of you that are clever。

 I know that you see what x should be already in order for y to be 0。That's， that's， I mean。

 is's a simple example。 But let's say we're not clever。 I'm not very clever。 I don't know。

 I didn't see immediately what X should be。 So I'm just going set x to be some value。

 I'm gonna just set it to be 1。 I'm gonna look to see what that function is equal to。

 And then I'm going adjust x up or down based on the value of based on the value of y and the gradient at that at the output。

😊，Okay， so。That is literally how pi torch works。 We define a function here。And we sets x to B。

 some particular value。In this case， were setting x to be X as a torch sensoror。

 and it we're just setting it be to be a scalar that's equal to one。Okay。

 but we are also telling the machine， and we're gonna tell the machine we're gonna go over this in a moment。

 We're telling the machine that we're gonna require that it keeps track of X。

 and it keeps track of all the functions that are built off X because we're gonna want to do back propagation in a minute。

 Okay， we're gonna go over that。But that's what that requires guides me。Okay。

 and this optimizer is simply。A way is simply what a function that will adjust x。

In that will adjust x to so that y gets closer and closer to 0。 Okay。

 literally what optimizer does is that whatever value you give it。

 it basically tries to adjust the parameters so that。The function so that the output becomes 0。

 So in next lecture， we're going say that in this case， we want y to be equal to 0。

 So that's why we don't really need to do anything right now in in next week， we're gonna discuss。

 okay， maybe instead of y equal to 0。We want the difference between the difference between what the model predicts and what the ground truth is equal to 0。

Right， that's another way to use optimizer。 Okay， we're just trying to。

We're just trying to make the difference between the current output and the ground truth output equal to 0。

 So that's what an optimizer does。 It just tries to force the output of a function equal to 0。Pick。

 so we。Have we initialize as optimizer， we。We zero all the gradients。

 we set y is equal to this composite function here。And so。After a first step。We see x is equal to 0。

 X equal equal to1， and y。There you go。Actually。Could I do that。No， I can't。

I had it write originally。Okay， I just gonna have to。Sorry， my。Fairfa， there we go。

So at the first iteration， X is equal to one。 Y is equal to。6，386，9，6，1， something。

 And we know that D， Y， D， X is equal to some value，07693 and 9239， okay。And。

We know that this is true because we could manually calculate the gradient as we did before in the previous slide。

 And when we manually calculate the gradient， you get the same value。 Okay， that's a good。

 that's a good sand in each other。So with this information， X is initially one。

 Y is some value greater than 0， And the gradient is positive。 What do we do with that information。

 Well， we tell ourselves， okay。😊，If。If x is equal to1。And the gradient is positive。

 and y is greater than0， greater than where we want to get it。 We want to less than y。

 So if the dy the X is positive and we want to less than y， what do we do， We have to less than x。

 You have to make x smaller。 So that's what the optimizer does here。 Next next step。

 the optimizer simply sets x is equal to 09， And again， calculates y， we're getting closer to 0。

 Y is now now00。55。 And the automatic gradient of x is still positive is 082 greater now。

 but that doesn't really matter。 It doesn't really matter what the derivative is。

 All that matters is that this value is telling us in order to make y smaller， Dy the x smaller。

 then all we need to do is make x smaller also， right。😊，So next iteration。

That's what the optimizer does instead of instead of 09， it now makes x 。8。And then y， again。

 decreases the value， gets closer to 0。 Y is now at 0。47。 We're getting closer。 And again。

 the gradient is roughly the same。 So we the gradient is roughly the same and it's positive。

 So again， we tell ourselves we need to make x smaller。 Then we make x at 07。 Y gets smaller。

 then x become then the optimizer makes x 。6。Why gets smaller。

 and we do a couple iterations until we sort of settle on。嗯h。😊，We do a couple iterations。

 and maybe I should have done more than 10 iterations。There we go。 I'll do 20。

We do a couple iterations x until y gets pretty much close to zero。

And then if we're not careful with the optimizer， X could also， X could go off the rails also。

X could go too small and into the negatives。 And then we， we would have。

 we would have a function that we're not， that we're not enthused with。 But then it will， will。

 would increase， and then it will slowly decrease back。 Okay。

 so we'll get into the nuances of how why that happens。 how its a stochastic operation。

 So why that happens。 But the point of all of this is that。😊，We just calculates。

 We just want y to be equal to 0， so we。Take a random value for X。

 We calculates the gradient at that random value。 And in this case， if it's positive。

 then the optimizer tells itself， okay， in order to for a positive value of y to get closer to 0。

 we need to make y smaller。 And if D Y D X is positive， then we need to make X smaller。

 So we'll then make x smaller and restart the whole thing again and again。😊，Does that make sense？So。

So。This is the， this is the essence。Come on。YeahOkay。Let's try this again。There we go。Okay。

 so this is a this is the essence of like gradient descent。

 And we're gonna be going over gradient descent in more detail with more complex examples next week。

 But this is the idea behind it。 This is what we want to do， right？ So the question is。

 this model of high source， all the information that we gave it。Is this function。

 We didn't really give it much information about the network itself。 We just said。Why。

Is equal to this composite function。And。It's equal to this composite function。

 and we want to perform a backward propagation from y to。The value to the 2 x。 Okay。

 so how did pi torch figure all of this out， How did pi torch figure out how to calculate the gradients。

The gradient of y at x。That's the question。 that's the point of all this exercise。It did that。

There we go。It did that。By using computation graphs。

And if you and if you guys want to go into more pie torch internal details。

 I highly recommend the high torch v or this guy E Z Yang。's， he's been。

He he's a big contributor as Pisource， and he writes a lot of blog posts about how Ptorch works。

So I highly recommend that。 But how do we create the computation graphs。 That's the question so。

Let's start off。Well's are from beginning， where we told Pytorrch？

To initialize a new tensor X and to require the gradients equal to true。 Okay。

 so this sets so this so doing this tells torch， okay。

 we have a new we have a new tensor one that will be involved in a gradient calculation。

 So what does this mean， It means that it allocates allocates a structure to store a particular graph。

Okay， it allocates a structure to store a particular graph。

 even though that graph doesn't contain much， it's much yet。

 only the tensor that requires the gradients。But it creates a autograd meta objects that can store to graph information and where new nodes of the graph can be added to it。

Okay， so we start off with this blank graph or almost blank graph。 We start off with the。

 with the tensors， with the leaf tensors that require a gradient。And then， we。Go on。

And we start adding functions to our sensors right， We start putting functions on top of the。

So the first function we put on top of the tensor is that composite function G of x。Okay， so。

If we initialize G of x， and I did this just because pi torch。

 when you ask when you tell it G equals to x squared plus1。

 has a it basically allocates multiple nodes in the graph because x squared plus one。

 there are multiple operations in that phrase。So that's what that's why I broke it up there。But。

When you so when we ask， so when we define a function on top of a tensor that's requiring a gradient。

 what pi torch is doing is it's allocating a new tensor。Okay。

It's allocating a new sensor and it's allocating a gradient function。

depending on what the operation you defined is。 So as you see， if we for G1 equal to x squared。

 it allocates a new tensor， that's literally a single value。And。It's。

And the gradient function it allocates is called power backward。So what does this mean？And。Pi toch。

 And so all the pitorch is written in with with C， by the way。

 So that's why it that's why you'll have to go through Yal files。

 But the idea here is that every time you define a function here。Pitorch looks at this function。

 It inserts some extra code and basically says every time I see this function。

 every time I see a function， that's a power function， I'm gonna add in a new node。😊，Here。

A pointer to a new node。 that's literally the。That's literally the derivative of the power function。

Okay， so that's what's happening here。It's literally so that's what's happening here。

 You're adding in a tensor。 So you are adding in G here。 This is the tensor G。

 but you're also adding a pointer to a new function。

 which is literally just the derivative of whatever operation G performs。

And how these operations are defined is basically there's a preset file and you could look it up。

 there's a preset file under tools Autographd derivatives at Yaml， a YamL file is just like。呃。I mean。

 you guys have seen it。 It's just sort of a data。 It's a data file。 It's this data format， right so。

So the word literally in this file is basically。Most functions。

 most activation functions that we could possibly see， you know， addition subtraction。

 multiplication， a whole bunch of arithtic operations， sine， cosine， trig。

All the transcendental functions， a lot of common， a lot of common。Neural network functions like R R。

 sigmoid。 All those functions are in there。 And literally all this file does。

 is's defined a derivatives to these functions。Very simple。 It' it' a bit of a manual process。

 But given that people have been contributing to it for。Almost a decade。 Well， not almost a decade。2。

 two thirds of a decade。 It's a substantial file。 right， So this file literally defines all possible。

 not all possible。 Most possible derivatives of functions that you'll use in your network。

 And if you don't， and if there is a function。 if you have， if you come up with some weird。😊。

Very weird you know。No non， what do I say。If you come up with a function that someone hasn't added to the MO file yet。

 you could actually define your own derivative for that function。

 and pi towards will add a pointer to that， just like。But the major point of this is that you。

You add the computation graph， looks at this function。 It looks sees X requires gradient。

 So that flag is raised。 So it says， okay， I'm gonna create a new know G in the computation graph that performs that is related to X to that leaf through this computation。

 And I'm going to actually。😊，I'm going to actually have a point。 I'm going to add a new node， DG。

依据地主。And I'm going to change this leaf to DGD X。 and the。

Operation between DgDG versus EGX is the derivative of this computation。Okay， that's all it's do。So。

You go through this。 So you add a new composite function。

 so you add a new function on top of X and it adds new nodes to the computation graph。Okay。

So same thing when we define the log function。 Now we say H is the log of G。 So what does that mean。

 Well， you define a new tensor， and the gradient function is literally called log backwards。

 that makes sense。 All you do is define a new add new nodes to the forward direction to say H is the log of G。

 Asome。 But you also add。😊，New new node in a backward direction and a new function in the backward direction。

The backward log backwards in the backward direction， which would simply be one over。

One over to value。Okay， and all of this is defined in the animal above。And same thing with sign。

You have。A you define a new sensorsor。You tensor， okay。

 and you define a new backwards function in cosine。 Okay， so doing all of this。

Allows you to calculate。The actual backwards， the actual backwards gradients。呃。DG。

D K D X by simply following D K， D X from。D K， D K D K， D K to D K D。

So it uses this computation graph to actually calculate the gradient of D K D X。可。

So that's all this is doing。 So that's how it， that is how it。Hels。

 so that's how pi torch keeps track of the computation from X to any value that is built off of x every time you。

Create every time you create a new tensor that is， that performs an operation on。

 on a ten on a tensor that either has the required gradient flag such a true or the gradient function flag set to something。

 Then it creates a new tensor with a new gradient function flag based off the operation that you do。

😊，可以。Does that make sense。So that's the conceptual idea behind computation graphs。

That you're just keeping track of the order of operation。And so。

If we look again to the tensor board utility that we had before。That could be created before。

 We could initialize it the same way that we did before。Using this。Using this piece of code， again。

The syntax is slightly different because we have to use torch and N modules。 It's the same idea。

 just different types of syntax。 I don't know why they do it this。 Well， I know why。

 It's because like multiple libraries got merged。 And so we have multiple syntaxes that are。

 you don't want to ever。No one wants to upset anyone so someone whenever someone is already used to pieces syntax。

 like it's sort of legacy software， people add it to the software。

 and then you're left with like a whole bunch of different synaxes。But anyway。But so in this case。

 as mentioned before， if you got the tensor4 utility， you could define a torch N N module。

 which is which is literally you're defining the network。 Again， G is equal to x squared plus  one。

The log and H is equal to the log of G， and K is equal to the sine of H。And you defined a network。

And so you could do the same back propagation with this network that we did earlier。

 but in our case right now， I just want to show you the graph so you could use this little function。

 add graph， you could initialize the input to whatever。 So in this case。

 we just want to input of one input shape of one。A single scalar value。

And then if we write that to our。If we write it to our file。

 we could open up the Tensor board utility。You can open up the Tensor board to you using that command。

 and it'll show you something like this that we have a network。That's。Goes from a single value。

And then it is of dimension 1。And then what happens at this particular node？There we go。

At this Per particularwi node。We see that the operation at this node is a power operation and the value of this node here。

Is simply 2。 So what is this telling us， It says x goes into a node that's the power of 2。

I don't know why I saw any Zoom。Okay。I think it's messing with the。

 the projector screen is messing with it。 Okay， I'll just do this， yeah。Perfect。

 so x goes in as though x is a scalar。 size 1， it goes into a power operation of two that makes sense。

 That's literally what we defined here。Power operation 2， then G1 goes into an addition。

That takes in one。That takes a one。 that takes them one and it adds it to one。 Then we got H。

 That is a log function。 Then we got。K， that is a sine function。 And then you get the output。

 Then you reach output。Makes sense， right。 So Piport is keeping track of all of the of the computation from X to any other to any other tensor built upon x。

A sense。So。I want to posit something for you guys。I was working on this。

 I was working on this other night， and。I G。嗯。Yeah。F Firefox been nice to meet today。

CG and its addition， right， that makes sense。That makes sense， and G takes in G1。

That also makes sense。 That's one of the additions。Now that makes sense。 It's a power。 G。

 Its O x squared。 It G takes an x squared。 makes sense。And then you add。1。Oh， man。I'm going to use。

 oh， this is chromrome I'm going to or is a Chrome？I'm going to use Firefox X。 You' down。

 You've let me down Google。So G addition。 and so it takes in a one over there。 That makes sense。

 We're adding x square to1。Okay， all all its closure there。 Then if we look here。

There's an extra one。Well， there's a tensor one。That's the x squared plus one。

 And then there is an extra one。Right here， right It's not a tensor。 It's a value， but it is there。

What is that？Any ideas？How would we actually try to figure out what this is？

Why are there three inputs？To the ad node right there。Yeah。One of them is one。 Yeah。

 so we have x one of them is x squared。Which would makes sense。

 One of them is the one that also makes sense。So what's the other one。

There's two ones going into that node。And I don't expect you guys to necessarily know what it is。

 but I mean， it' would be great if you do。 But I'm wondering what what you guys would do in this case。

Yes。What you that stand out to me。How do。I like。I make。Could be。Right， al right。Could be。 So it is。

 Yeah。 So it is。 so。So this comes in how you would define metadata。 I think you're right。

 You're right。 If you define metadata as something that's not explicitly defined。

That's not explicitly defined。 So there is something there。

 So there is like some parameter or something that we didn't define right here when we did this plus one。

 there is some parameter that didn't we weren't explicitly defined， but it is there， right。

 So what answer is so。I'm I'm telling you guys this just to get you into the habit。 You look at this。

 You see add。 So this is， this is literally the torch that ad function。 So you could literally go to。

😊，Towardch that ad。Here and look at the actual documentation。 And then you notice， oh。

 there are more than two inputs。 There， there's the input。 There's other。

 And then there's this alpha input that coincidentally is implicitly equal to one。

And what alpha is is just Al is just a way to scale the second opera end of that。

In a computationally efficient manner。So。Its was a bit of a mystery。 It I had to work it out a bit。

 but I wanted to share it with you guys because youre gonna come up with。

Things that supposedly don't make sense。 Like， for instance， add taking in three parameters。

 So the best thing to do， instead of wondering， instead of googling and all that。

 just go straight to the documentation。 and you'll probably see immediately why why that is。Okay。嗯。

Okay， so。That was fine。 Okay， so is everyone satisfied with that， Any questions there？No， okay。

So computation graphs。 So I hope that this convinces you。That piey force store。

Hope this convinces you that。Actually， computing the。

Computation and computing the derivative is actually a very simple is a very simple thing for pi to which to do。

 It's very algorithmicallyically simple。 All pitorrch is doing is that whenever you define something like G1。

 it's literally saying， hey， this， this tensor has a required grads flag。

 So I have to write in a little bit of extra code， that in the computation graph。

 in addition to adding G1 into the forward pass， I'm gonna add。😊，D of G。1 D。

 X into the backward pass。 also， And then once you have this computation graph。Here。

Once you have a computation like graph like this， it becomes trivial to calculate the gradient of the。

Of any， at any point in the network。D， X or D， whatever parameter。

And we're going to go over that in more detail with more complex networks next week。 Okay。

 but it's just important to sort of gain to sort of understand the motivation and have some footing what we're trying to do。

O。And as mentioned， literally how Ptorchches work is that it's actually inserting extra code in order to calculate the computation。

 so the easy Yang blog post I linked to earlier that goes into that detail on how it's adding that extra code。

Very well， a lot better than I could go into it。 so feel free to read that。可以。Okay。attempts4。 Okay。

 so， so now I think we've beat in this horse。 It's near death， so。The question is， we。

Could understand the ends and outs of some simple network。Basically a no input network。

That there where there's only one parameter。 and we're trying to optimize it so that I'll put it to 0。

 We we understand how that works for the most part。But we need to get from this。One value。

 one scalar value that goes through admittedly a complex function， a complex series of functions。

But still， it only has one scalar value to something that has hundreds。Thousands， millions。Billions。

 etc cetera， the number of parameters。 Okay， and how we optimize those。 Okay。

 so how do we get from this to this， Well， we get to it with matrices and mill linear algebra。

So that's where we're going to start on today。 and that's where we're going to end。Next lecture。

Thanks to everyone。All right， so。Linear algebra， most of you， I believe， have taken 275， not 2，75。

 so I。wonon't belabor any of these points too much， but please feel free to ask questions。

 but as we mentioned before， a scalar is a single number。

 A vector is a one dimensionional list of numbers。 Maric is a two dimensional list of numbers and a tensor is an n dimensional list of numbers。

 and in fact， one of the things I like throughout this graph is that。A good way to visualize it。

Vectctor， one dimensional， two dimensional， three dimensional。 And when you go to greater dimensions。

 like four dimensional， it's good to visualize this as multiple three dimensional。

 multiple three dimensional matrices。Multiple three dimensional tensors。 And in fact。

 with the tensors of rank 3， you can visualize the tensor of rank 3 as multiple two dimensional matrices。

Makes sense。 Anyway， I think that's a good way to。 I like to think of it that way。

 So hopefully it helps someone else。So we refer to anything that has three or more dimensions as a tensor over a matrix。

All that makes sense。 We went over that， I believe that last week。 So fundamental。

 I sorry fundamental operations of matrices go。 The transpose of a matrix is found by switching its rows with its columns。

 So we have。😊，A particular matrix here， A1 through M rows and n columns。

 so the transpose of that matrix is literally n rows and M columns。So。We could do。

 we could do in pi torch。 as we discussed last week。

 we could transpose a matrix in two ways using torch t or torch transpose and we defining the actual dimensions。

 So if we use torch do T， we just simply。Chain we just simply switched the dimensions。 So a two by3。

Yeah， a two by three matrix becomes a  three by two matrix。 That makes sense。

 And if we do matrix transpose and actually say is saying that we want dimension 0 transpose with dimension 1 a。

It does the same thing。Okay， literally the same thing。 And again。

 we went over sort of this function does not work。 Well， Why。

 why setting the actual dimensions is important Remember that。

If you're dealing with larger than two dimensions， you have to use transpose and set the actual dimensions versus if you're dealing with this dot T only works matrices of two two dimensions or fewer。

嗯。Will you remember that？The dot product， the inner dot product of two vectors is simply。

A single number， a scalar。And it's calculated by multiplying the corresponding elements you see in each vector and adding off all of these products。

And I'm adding all of these up。 So， for instance，1，2，3 times 4，5。

6 is equal to1 times 4 plus time plus 2 times 5 plus 3 times 6 and 32。

So a good way I like to think of it is that pitorrch is effectively doing the transposing for you in a lot of these operations。

 right， So this is literally the matrix multiplication if we're multiplying a column vector by a row vector。

😊，So。That I prefer to think of it because it stops me from making minor errors but it also is much harder because you end up debugging for hours when you forget to transpose something。

 P toch takes care of a lot of that for you and basically says that okay。

 if if we want the dot product to two vectors。 We don't have to make sure one is a column。

 one is a row or whatever。 just two vectors。 we know just take the element。

 just multiply each element in at altogether together and get it a scalar。That makes sense。Yeah。

 so code， if we have two sensors of the above， we get some scalar 32。是。Okay。

 and the operation is commutative， of course， because it's just multiplying two values two together。

 Multiplication is commutative。 addition is commutative。 Therefore。

 the Do products is also commutative。是。And you can prove this by simply multiplying B times that verify。

O。And so。Let me ask you guys， what happens if the vectors are not the same size。

What what do you guys think happens？This is zero pad one of them。 Oh， thatll be interesting。 No。

 simpler than that。 simpler than that。 It just throws air。😊，Yeah。

I know why would I ask who's such a simple question and the answer is。Why not。 Yeah。

 I don't try to Detroit anyone。 So yeah， if， if there are two things， it's just undefined， right， So。

 yeah， so and it tells you literally right there。 if we read the error inconsist of tensor size。

 expected tensor 2 and source 3 to have the same number of elements。

 but two and three elements respectively。😊，But got two and three elements respectively。 Good error。

 Good error message。If only I actually read my errors before going nuts， okay。Okay。

 matrix vector dot products。 So we multiply。 I mean， again， this is similar to just matrix matrix。

 matrix matrix。嗯。Similar to matrix matrix multiplication， there we go。

 You could effectively just imagine this as a matrix。

 as the matrix getting multiplied by a matrix of M by n， getting multiplied by a matrix of n by one。

 and then you would get， of course， a single 1 d size M vector。😊，Okay， but in pi torch。

 there is a special function called called torch matrix vector multiplication that just calculates a doc product of a 2D matrix matrix with a vector。

😊，And to give you that。Okay。So again， we have a matrix of size of two rows times yeah。

 two of shape2 by3， and we have my matrix of vector of size3。

 and of course the matrix vector dot product is size2 long and notice here that the shapes。

It's not like this where you have to board a vector has to be a column vector over here。

 It's just a single row。It's just a single row。 again。

 P torch figures out sort of the dimensionality aspect of it and returns back a single row vector there。

A single vector as well。 I shouldn't say a row vector。It first。嗯。Make sense。I think that makes sense。

And， of course， this is the same exact thing as if we did the matrix multiplication of A times B。

Literally， remember this at symbol。 I keep forgetting what this symbol is called。

 What's the symbol called at symbol。Does anyone know your formal name。No， was it ago。Oh。

 I I always call it that。 there is there is a name for it。 I'll look it up later。😊。

The this ad simple literally says matrix multiplication and does the exact same thing as。

Toorch shot envy。So I even have tor strategy。Oh， and by the way， the ad symbol。 Remember。

 the ad symbol is literally just a way to。Its a torch MMM。 So this is matrix multiply。

This is matrix vector multiply。And literally， they do the same thing。

 like that you get the same output if you use either。 So why does why does。

Matrix vector matrix vector multiply even exists。What are you guys saying。Yeah， no， perfect。 Oh， you。

 you got it way faster than I did。 I spent a lot of time looking at this。 So yeah。

 theres optimization。 Basically， you have a little bit of additional code。

 namely that the second quote unqu matrix is actually a vector。 So we could actually test this out。

 And if we do that， if we actually test out the two functions， the time taken by。😊。

Torch by the time taken by matrix vector multiply is almost， is significantly less。

 what is like almost 20% less than the time taken by matrix matrix multiply。Not orders of magnitude。

 but it is significant。 right， could be the difference in days if your training time takes a significant amount of time right。

Yeah， perfect。Yeah， so that's a good。 so that's a real good rule of thumb。 And。

 I'm glad you guys have already picked up on it。 If there are two functions that do almost exactly the same thing and it's not apparent why one function exists when you have another more general function that does pretty much the exact same thing the。

😊，Reason is almost always speed。 And so if you really want。

 you could go in and try to figure out the algorithm behind it。Although that's a lot of work。

 I just accept the fact that it I just the test case and accept the fact that it's faster and move on。

😊，Okay， so Ha to Mar product is probably one of the few matrix operations you probably haven't seen yet。

 So in contrast to matrix。Matrix multiply pattern products is sort of a combination between the matrix。

 is sort of a dot multiplication for。Two dimensional multidimenional matrices。

 namely if two matrices have the exact same shape， you just multiply each of the elements within that matrix to get a new matrix of the same shape。

And so this comes in useful for a variety of neural networks， as you can imagine。

 especially when you're calculating the weight metric matrices times sample。嗯。Yeah。

 so resulting matrices of the same order。 So again， this is just the code to the above。嗯。

We have a two by two matrix。With the Ha moderate products of a。To another two by two matrix。

 And we get a third two by two matrix as a result， one times 5，2 times 6，5，12， Yeah et cea。Okay。

 and kind of interesting is that remember， matrix matrix multiply is the at symbol。

The Haamard products is literally the multiply symbol。hiPersonally， I find confusing but。

But it is pie Torch is built for non mathematicians。That no worries is it more evidence than here。

 Yeah， So at symbol is matrix， matrix multiply true multiplication time symbol for matrices is how to our products and for vectors。

For vectors， it's the had of our products also。 But instead with vectors， you get a single。No。

 for vectors is not the ad of Ha our product。For vectors， it's not how of our product。 It's only the。

It's only the dot product， sorry。O。Actually wait a minute。Now， now。As I'm saying， this。

Is there a difference between， if I do the vectors like this， let me see。

Let's see something real quick。Do we get the hat of our product if we times it or。Print a times B。

I think we get the head of mark。系。Yeah， we get the hat of our products of vectors。 Okay， good。

That makes sense。So。So time symbol， how to mar product， add symbol matrix products。

MV matrix vector multiplication。Torch。 dot dot multiplication。With vectors。Okay， all that。

You guys able to have all that memorized。Keep it in your head immediately。So yeah， Dow product。

 the two matrices。Is。Requires。The dow products of two matrices is literally the。

Matrix matrix multiplication。 So again， it requires matrices to have a certain a certain shape。

 basically for left opera to have equal columns to the number of rows in the right opera。

Ntri matrix small。So。We've seen that。So To shut atM is the dot product。嗯。Yeah。I do wonder。See。

 as I'm saying this。Does it allow me to do。Toorch that dot。That would be。Oh， no， it doesn't。 Okay。

 so Torch that data is for vector for1 D vectors and。

Towards shot MM is sort of matrices of any shape。Okay， all right， so that's all good。嗯。Yeah。

 and of course， the dimensions matter。 so for instance。A two by3 times 3 by two matrix。

So this row gets multiplied by this column， this row gets multiplied by this column and et cetera that is a that will output a 2 by  two matrix but a 3 by2 times 2 by 3 matrix will output a 3 by3 matrix Okay。

 so you guys know the 2D matrix multiplication rules。

I don't think we need to go over that too much and of course matrix multiplication。

 as we showed before， is not communutative because A dot B is not equal to B dot A。

 and so you have to be careful how you do the dot products。So should that。呃。And， of course。

What happens if the dimensions all match， we get a nice little runtime error that says the shapes cannot be multiplied namely。

 since both of these matrices have the shape 3 by 2。

This value and this value are supposed to be equal， but they're not。 So therefore。

 it gives you a runtime error。Oh that makes sense， right？Okay， so。We have a bunch of difference。

We have a bunch of difference。Fctions to multiply two tensors。 And when when we have the option。

 we should of course， use dot M V or dot M M。Because they give us。

 because there are runtime operations because runtime wise， it could be faster， right。

 But there is a general torchtop mat mall that computes symbolimplification of two。

Marices or vectors or mixed match between the two。 And given what you enter into it， for instance。

 if you give torch do matmal to one dimensional2 vectors， then the scalar product is calculated。

 Again， this is the dot product。If you give it。2 matrices that are both unal。

 The general general mat multiplication is done if you give it a。Vectctor in a matrix。

If you give a vector in a matrix， the tensor 1 is prepened with a value to match the dimensions of tensor2。

 and then everything is multiplied that way。 And if you give it a matrix multiplied by a vector。

 again， the torch MV is calculated， although not as fast。嗯。

And then if you give it larger dimensional matrices。What happens？Well。

 remember to image before three dimension that a four dimensional matrix is like literally could be considered a collection of three dimensional matrices。

 a three dimensional matrix could be considered a collection of two dimensional matrices。

 So this is very useful because if you want to batch your matrix multiplications right if you want to do perform a bunch of matrix multiplications。

Mult buy a bunch of different matrices。 but and the same time at the same time。

You could do some interesting operations， For instance， over here， you could batch multiply oh。

 so scalar。 so you could batch multiply those matrices together。

 So going over two vector multipied together， it gives you a scalar。

 matrix times two matrices multipied together， gives you the matrix multiplication。

Vect theitized matrix gives you vectorize matrix multiification。And。Same thing here。

And two and matrices that are multidimenional。 So， for instance， this is a three dimensional matrix。

Times a。Vctor。Then what happens is that this vector is multiplied by each of these matrices。

 each of these matrices， like so。So all this is doing all this is called is a batched matrix multiply。

So big thing of this is that you going to be you're going to be pretty much with your networks。

 you're going to be pretty much using two to three two or one dimensional matrices。

 and so when you see something like this that's three dimensionmensal。

 what's happening is likely batching， you're trying to collect a bunch of matrices and do a bunch of the same type of multiplication together。

And so here're going to see more of that。Later in the semester， when we discuss batching。嗯。

Makes sense。Okay。Okay， so， yeah， so I think that's。

 I think we've gone over lot the basic matrix operations you guys have seen it before last week。

 So next， so next time， we're gonna go over how to use matrices for linear algebra。

 systems of linear algebra and also sort of eigenvalues， eigen de composition。

 some more advanced linear algebra stuff。😊，And then we'll be ready for auto differentiation。

 So have a good day。 Enjoy the weather。 I'll see you on Thursday。😊。



![](img/eb777230925634ec1cbbfcc316017147_3.png)