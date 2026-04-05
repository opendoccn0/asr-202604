# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p07-Lecture-6---原始优化--BV1Rww4zXE9a_p7-

Okay。Alright。All right，Ho everyone have a good weekend。And now we're back at it。

 so today is the seventh lecture。In this section of。 there's only one section， sorry。

 I'm so used to that intro。 Today is a seventh lecture in in 364。

 and we're gonna be talking about optimization， primal optimization and all sorts of。😊。

Graient des nuances that we got introduced to last time， but then are really formally defined。

 So we're gonna basically talk about gradient descent today。 And then that's before。

 that's before we'll jump into。

![](img/6d16c6cbcffd1d443899fb9310241f15_1.png)

Linear models， linearar regression。Le just the career， that sort of thing。Make sense。All right， so。嗯。

Allright， so first question。Okay， alright， I think it's4。First question， why can't I spell？All right。

First question。 What's primal optimization。Primal optimizationization is effectively what we have been doing so far。

 We have a。We have a optimization problem。 for instance。

 we have a function that takes in a bunch of inputs。 in this case， x is one or more variables。

And then we have some constraints we subjected to， some inequality constraints。

 we could have some equality constraints we suggested to。

 but the basic idea is that we want to find a mini or maxa of the。A minimum or maxa of the function。

 right， we want to find the， we want to find the arguments that minimize。

That provide the minimum of thiss minimum value。Right， so that's the， that's what we've been doing。

 Okay， that's exactly what we've been doing。 That is the original optimization problem we want to solve。

So when people say primal optimization， that's sort of that's what it is in the name taking you're taking a problem and it's primal form and it's default state and you're trying to optimize it Okay this is in contrast to dual optimization。

 which tries to reformulate the problem and generate and generates the formula generate the problem in new methods。

Different thing。Com吗 there right。So that's what you mean by primal optimization if this only really comes into play。

 this term comes into play when we're talking when you talk about those more advanced methods。

 namely dual optimization in your optimization class I forgot I forgot the number is it's like ECE490 something so in that case you're going to go through primal optimization first thing you're going to go to dual optimization in this class we're not going to go into too many optimization techniques。

 so all you have to know primal optimization just simply means it's fancy word for original optimization problem。



![](img/6d16c6cbcffd1d443899fb9310241f15_3.png)

Okay， so。Turning back to optimization problem。We have。A function。

And then it subjects to some constraints。And。We want to find the smallest value to find the smallest set set of inputs for for which this function is minimized right so we have。

 for instance， you have a function， this is represented in the space and you have a saddle point。

 for instance， somewhere where the grade in is zero， but it's not done decreasing。

 you have local minis and you have a global minimum where it is the complete where it is the smallest that it possibly could be。

So this is what we want to find， right。No。That's what we want to find。

 but the issue is that finding that global minima is a hard problem is a hard problem because finding。

 well， it's just a hard problem， optimization problems。

 finding a global minima for any given function is a hard problem and that's why we have to group。

 we have to group problem， we have to group functions。

By their characteristics in order to develop new techniques and new methods for optimizing them。

Namely。Namely， we one important property of functions is what's known as convexity。

 a convex function。Is a function where the lies segment between any two points on the graph lies above or on the graph of the function。

So this starts off， so a linear line is still a convex function。

 but all this means is that you have when you have a dip， you won't have another dip。Okay。

 and this is especially important for。

![](img/6d16c6cbcffd1d443899fb9310241f15_5.png)

Trying to optimize， because as we see in this graph before， this right here。



![](img/6d16c6cbcffd1d443899fb9310241f15_7.png)

Is not a convex function because if we have a point right here and we have a point right here。

 then the entire line doesn't lie above or below the graph。

The issue here is that the the function is going up and down， up and down。

 and it makes optimization significantly more difficult compared to a function like this。

 which simply goes down once and then up right， It has a glow。 It has a， it is convex。

 So why is that important， well。It's important。For reasons that you could prove and you could prove in your optimization class。

 but for reasons I'm just going to tell you， it's important because it makes optimization of this function easier in some respects。

You don't have to necessarily worry about getting stuck。诶。In a local minimum。

 versuss a global minimum， because in a convex function， every mini is the global minima。

 And there is only one there， there is one global minimum。So。If a function is convex。

 that sort of alleviates。Your worries a lot。Because right here。We have local minimum。

 we get global V。 If we do something like gradient descent like we were doing before。

 and we choose a initial point here。 you would follow the gradient and you would fall into this local mini and have no chance of recovering。

 And what' worse is that you would never really know if。The bit you found is。Local or global。

 you would never really know if this is the true mini of the function or if this is or if there is a better minima somewhere out there。

 that you should kick yourself that you should kick yourself and try to find right？

 But if you could prove that the function is convex。Then when you find the minimum。You know。

 you're done。So knowing the endpoint is kind of a nice thing。

So that's what it means for a function to be convex， the mathematical definition。



![](img/6d16c6cbcffd1d443899fb9310241f15_9.png)

There we go。 The mathematical definition of conveity is that give it a function。

Where you have a bunch of real inputs that is mapped to some real number。A function is convex。

 if for all points。X and Y。If for all points， given two points， X and Y。Then。

For all parameters of lambda， the following inequality holds。Nly。2。

Of lambda x plus 1 minus lambda y is less than or equal to lambda f of x plus1 minus lambda f of y。

So。Why。What what does this function mean。Let's look at this inequality。

You guys are going to have to see this and you're going to have to read a lot of papers that do all these weird inequalities like this。

 so it's good practice to try to decipher them。What does this inequality mean in plain terms， why。

 why。Why did I write it like this？Why is it written it like this， I didn't write it like this。

 I copied it。But other box。Yeah， please。Yeah。The things are different the domain。Leser than。第二。Right。

 yeah。So what， so why， what is that like Lambda doing， I you， I think you got it。

 You got it perfectly。 But what's the， what's the point of the lambmbda right there。Like one and。

Yeah。Yep。So that's so good。 So its， you're defining two ends of the line， right。

 You're defining a X point。 You're defining X input and a y input。And all we want。

 all this is saying is that。This term right here lambda x plus y minus minus lambda Y。

 that is somewhere along this interval。This interval is from 0 to lambda。

 And so if we want an interval between x and Y and we want to adjust if we want some point between this interval。

 we adjust lambda to be from 0 to one。And so what we're saying here is that the function between x and Y。

Is this function， the value of this function between x and Y is less than or equal to the value of this function X。

Mixed with the value of this function at y， linearly。Right。So that's all it's saying。

 It's saying that if you drill a straight line。Between these two points。

 and then you take a point from this straight from this straight line。

 That's what this side is saying。 iss saying that this has to be greater than that points for actual function。

 The output of that actual。It's， is for for any value of Atlantada。

 That to be true for all values of Atlantada。Yeah。So you have to。

 so this is this is literally saying that for every point along this line。

 So for every lambmbda along that line。This property holds。Les than or equal。 So it could be。

 so the equal sign is important because it could be a straight line， like linear line。

 a straight linear line is also convex， so。You need that lesson than or that equal to。

 but basically you want to say that if you have a straight line between two these two points and then you choose a point right here。

This this would correspond to some Lambda。And then you find the function actual function value at that point corresponding to the same lambmbda。

And then you gets you have to make sure this equality holds。

 You have to make sure the actual function value is less than the straight line you draw between those two points。

And this is for all inputs， all possible inputs。And all possible have us。Okay。

 and that's how you guarantee if a function is convex。Makes sense。Yeah， please。

That eitherith a straight line。Yeah。Yeah。Downwards is。

 is a dangerous term because you have to be a little careful what you mean by it。 But yeah。

 you're effectively。You're right for for now。 And then when you go to 400 love courses。

 they could they could tell you why they could give you some counter examples。 Allright。😊。

We were some counter them。Not counter examples， but just like the term downward is a tricky because when you're dealing with like。

 you know，50 dimensions， right， when you have like 50 variables， there。

 there's no real thing as downward。Yeah， but， but in a 2D case， you。1D case。Wai， thisqulifies as。

One0， okay。It also be accurate to describe it as saying。Yeah， yeah。So， yeah。

 I forgot to include that。 But important on it。Cby， right。Kobe， that's sorry。

 Kobe is absolutely right。 yeah， another way to define it。 Second derivative is always positive。

 but sometimes derivatives are hard to find。 also。 So that's why。

 that's why this term of this definition appears more often。😊，嗯。Okay， make sense。So。嗯。

Examples of convex functions， exponential。Negative logarithm， negative logarithm。Negative entropy。

Norms。Bg some exponential， all those functions are all convex for obvious reasons。

 Why is negative log， Okay， let's let me throw about this。 The wise negative algorithm。

Negative logarithm， convex， but not positive logarith。Yeah， please。Well， that's true。

 Second derivative， but also a positive algorithm looks like this， right， It's a positive one， right。

 And so yeah， so it can't be， so it can't be it can't be con。 Okay， see easy one。😊，No， no tricks。

 Yeah， so the same reason for negative entropy。 that's their idea。

Examples of examples of non convex functions。Besides， besides positive。Yes please， Sa。Yeah， sine。

 sine and cosine periodic functions are never convex。嗯。A lot of operations preserve conveity。呃。

All the linear， all the linear functions that we're going to be dealing with in this course weighted sums。

Point wise Maxa is also non comevex。are also conves。嗯。So。No， I should have。Oh， let me adjust this。

Real quick。This was supposed to be on another， so I kind't want this to be。



![](img/6d16c6cbcffd1d443899fb9310241f15_11.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_12.png)

Yeah， okay。 So why is convexity important， And I alluded to this。

This is actually just like a smaothering of importance。 Theres a lot。

 There's a lot more reasons why complexity is important besides these， but。



![](img/6d16c6cbcffd1d443899fb9310241f15_14.png)

You have what's known as the global optimality guarantee。 If a function is convex。

 then any local minimum is a guarantee to be a global minima and。



![](img/6d16c6cbcffd1d443899fb9310241f15_16.png)

That's very， very important。 right， that means that's something that you won't get many times in life。

 But when you have it， it's super nice because you don't have to worry about trying to train your model to be even better。

 once you reach the minimum， then you're pretty much done。Well。

 done in a relative done with the model。 but then you might have to improve the model in some other way。

 but you're done with training it。 So that's that's a very nice thing。

 And there are and other more important reason， arguably for for our purposes。

 is that there are many efficient algorithms for convex problems。Namely。

 we know we could solve economics problems very well using gradient descent。

And then there are other optimization methods， such as Newton and Newton's method。

 interpoint methods， simplex and interpoint methods。That。

 that allow you to solve these problems very easily。 right， So knowing that going back here。



![](img/6d16c6cbcffd1d443899fb9310241f15_18.png)

So， keeping in mind that。Basically， these linear compositions are convex。

 Then it means that linear models。

![](img/6d16c6cbcffd1d443899fb9310241f15_20.png)

Are kind of very nice for， AI， for us， for optimization。We're to 4，8。Sorry。

Lar models are pretty nice for us because it means that we could optimize them and reach a global minimumma and not really have to worry too much about proper。



![](img/6d16c6cbcffd1d443899fb9310241f15_22.png)

About avoiding local minima or finding new seeds or anything like that。 Okay， that's something that。

Is very nice with the small models。 and you'll never you'll never be this free again after。

 after you。That's where you deal with that， because。Seeds become important。嗯。Okay， makes sense。Okay。

 so。That's。So by the way， in this lecture， the major thing in this lecture。

 I'm introducing you to a bunch of terms because you're gonna hear these terms。

 And I remember when I was first learning this stuff。 and I wasn't learning it in school。

 I was just learning it through Internet and by self-teaching。

 like people kept throwing out these terms。 And it makes you。😊。



![](img/6d16c6cbcffd1d443899fb9310241f15_24.png)

It makes you sort of very confused so I want to just throughout these terms so that you guys understand what people are talking about because quite honestly。

 I think people use like special terms way too much。Athematics and physics。I don't know。 anyway。

 people don't need to talk in tongues。 You could speak plaintly。😊。



![](img/6d16c6cbcffd1d443899fb9310241f15_26.png)

I I thinkman Feynman constantly wrote about if you read his lectures。

 Feynman constantly wrote about describing describing models plain in plain language and Im I believe that very much。

 so that's what I want to do here。 disambiguate， disambiguate most of these terms so that you guys feel comfortable about it。

嗯。But we won't deal too deeply with these things because this is more of an introductory course。Okay。

 so now weve have some terms。 we have， we discussed some terms。

 We discussed what primal optimization is。 We discuss convexity。 Why convexity is important。

 Let's talk about how to find the minimum and how we find the minimum minimum is something we introduced last week。

嗯。And we。Introuce lastly， we introduce gradient descent。 Okay。

 so let's take a step back from gradient descent and abstract the problem a little more because there are many types of descent algorithms。

And namely， all these descent algorithms fall under the umbrella of a iterative algorithm。 Okay。

 so iterative algorithm is something we introduced last week as well。 But let's recap。

We have a particular function that we want to find a minimum arguments for。 So we start off。

With some yes for the implants。And then we at that guess， we select a direction in a step size。

 and then we update the inputs and we reevaluate。Check whether we should stop by namely。

 by seeing if the gradient is equal to 0。 The gradient is equal to 0 in all directions， then the。

The probability is that you're in a minima。And that you don't really need to do anything further。

Right， so that's the basic idea。 That's the iterative algorithm。

 Iterative algorithms pretty much have existed since like。Da of dawn of dawn of logic， okay。

That's the basic framework for a algorithm。 We have a input， and we need to update it。

 and we update it by taking a particular direction with all the inputs。

And taking a step size with each of。Okay， so really， the important thing with these algorithms。

The important thing to fill out in this iterative skeleton is what direction do we take。

And what step size should we take， Those are the two major questions in any iterative algorithm。

What direction， What step size。Okay， so。So。The major thing。Is let's start off with the direction。

 And the major thing with the direction is that we want to make sure。That the direction。

It follows opposite of the gradient。Right。That's the major points。

 That's a major thing because we want to minimize the function。 So in order to minimize it。

 we have to make sure that the descent direction goes opposite the way of the gradients， which means。

That will have。For instance， we'll be at a particular point here。

And then we have to pick a direction。We have to pick a direction。

 That's opposite of the gradient and follow our way down to a。没了吧。Down to a of minimum。

It doesn't necessarily we won't know if it is if it is a global or local minima。

 unless we know if the function is convex itself， let's not assume convexity。

But even if we don't assume convexity， the gradient descent seems to work pretty well。 If we seem。

 I mean， descent this descent algorithm seems to work pretty well。 Naly。

 if we make the direction of the descent equal to the negative。Of the gradient。Right。

 seems we saw that last week when we were doing our iterative algorithm， we simply set。

we simply sets the gradients。We simply set the descent direction equal to the gradients and just follow and minimize everything that way。

So this idea of setting。The direction of their iterative algorithm。

Equal to the gradient of the function。 That has a name。 It's called steepest descent。 Again。

 it's like one level， it's1，1 level down on the taxonomy of algorithms。

 You have iterative algorithms。 And then from iterative algorithms， you come up。

 You have steepest descent。 and all the difference is， is that for steepest descent。

 we assume that the direction is equal to。The gradient of the function that you're optimizing。O。

Again， people are going to throw around this term。All you need to know is that this term isn't anything important。

 just means that the descent direction is equal to the gradient。Okay， so。

There are other directions that you could use。嗯。There are other directions that you could use。

 The popularular one is， for instance， scaled gradients。

 where you adjust the where you adjust the gradient to fall down certain directions faster than other directions。

 This becomes important later for reasons we'll talk about。 but I just wanted to to add dis same。

 just so you guys don't think that steepest gradient is the is the only descent algorithm。

 There are other descent algorithms。 but for the most part。

 we're going to be focusing on steepest descent。那么。Okay。So。So。Knowing steepest descent。

The question becomes， how do we select a step size， right。Because again。

 minimize we're trying to minimize F well， we're trying to find the arguments for which F is minimized。

And。One option is the exact。Method， namely， we take the optimal path。

 We take the optimal minimum every single time。Namely， we have a direction of the sense。

 and we find the minima of the curve。That we take。 Okay， we'll come back to this。

 But what we did last week is take a constant step size。 Naly。

 we chose a learning parameter that is equal to。1，10， whatever。

 And then we took the then we took the descent that way。

 So steepest descent plus a constant step size is what we call gradient descent。Okay。

 so that's one level down on the taxonomy， iterative algorithms。

Are the parent of steepest descent and steepest descent is a parent of gradient descent And all these and all this steepest descent means is that direction is equal to the gradient。

All gradient gradientd at the senses is that the step size is constant。So。

Why are we talking about this。Why are we talking about gradient descent。

 Because I already went over it。 So why should we worry about it anymore， It work。

 It seems to work pretty well。 So why worry about this anymore。 And in order to do that。

I wanted to show you guys this nice little。Website。This website was made by Fabian。

By a Google AI researcher， Fabian。Oh， I'm gonna but his name。 I'm sorry。

 if he's watching this recording， Fabian Hegoa， Herigoa。Yeah， Pedrogo， so， okay。

Favian so so this this guy is actually the guy。 I believe he's the person。 I mean， he's a person。

 He's the head of Psyit。We in Python。 So yeah， very well accomplished。 has has a ton of citations。

 I think somewhere under order of like tens of thousands。 So there a lot。

 When he made this but he has a nice little blog here。 highly recommend you check it out。😊。



![](img/6d16c6cbcffd1d443899fb9310241f15_28.png)

But the important thing is that he has a nice little interactive tool。



![](img/6d16c6cbcffd1d443899fb9310241f15_30.png)

Four gradient An decent， there we go。So。It's a nice little interactive tool。

 so we see our gradient and descent algorithm here。

 namely that we update x according to the previous value of x times the learning rate times the descent direction。

 which is equal to simply the gradient of the function。



![](img/6d16c6cbcffd1d443899fb9310241f15_32.png)

so there we go。 So he wrote this nice little jascript view viewer。 So if we have a function like so。

 it this is a convex function， and it is nice because it because it is relatively。😊。

Circular is relatively equal along both dimensions。 We have any possible starting point here。

And possible starting point。 And then we could vary this step size。 So depending on the step size。

 we could， we usually find a very， very strong optimal solution。

 a strong solution to the optimath with not too many wasted steps。

So all we really have to do here is make sure the step size is reasonably small。Right。

 but not too small。 So if the step size is too small， we're going to be waiting all day。Right。But。

 and we probably won't get there。 But if the step size is too big。No， no， no， no。Something。

It becomes unstable， right。So the instability， why is the instability occurring。Oh， please。Yeah。

 I mean， well， yeah。 the step size is too large。 So it's overshooting the minimum effectively， right。

 It's going past this point。 Maybe I could。

![](img/6d16c6cbcffd1d443899fb9310241f15_34.png)

No I wish well okay yeah right here， right here。 you can see it goes down somewhere here and then it takes another step and then it shoots way past the minima。

 goes up here， and then takes another step， shoots past the up here up here and then oscillates back down to get to the step size right and of course。

 if the step size is too big then it will never find its way back to the minima will will it will just sort of be unstable forever and just go out of control and finding。

And finding the maximum step size where for a particular function is a very interesting problem。

 I think it's one of the first homeworks in the optimization lab。 anyway， in the optimization course。

So。So that's good， right。 So in this case， gradient incent seems to be working great， right？

 You have a starting point， regardless of the starting point， it just。No issues。

 There's surprisingly tolerance。The step size is is surprisingly tolerancele for the value of the step size。

 Everything is working well， right， So gradient to sun seems great right now now。😊。



![](img/6d16c6cbcffd1d443899fb9310241f15_36.png)

Now we have comes to a function。And this is the classic hello world。 why we need。

 why we need smart optimizers。 So we come to a function where the two dimensions are scaled differently。

 scaled significantly differently。😊，So we have a function。Right here， that is increasing sharply。

 So this is a parabola， maybe this is exit to 4。And then， you have。

You have a function along this axis that is increasing。 Let's look rapidly。 more slowly。

 Let's say slowly。Okay， and so maybe this is， maybe this is x squared。

 So you have something along this dimension。 that's something like x 4 x to 8。

 You have something along this dimension。 that's x squared。

 And so we have a mismatch between the what's known as a principal aes of this dimension。

 It this whole gradient is elliptical。 It's long and one It's long and one dimension， right， so。😊。

Now。Here's the deal。What will gradient de set do in this case。Cy at the set。When we start off。

 regardless of where we start it， creating dissent will follow the。

The direction of the steepest curve。RightSo in this case。We start it off。

 Let's start it off right there。 The direction of the steepest curve is a long。The y axis。 So。

 of course， it's going to follow the Y axis。Down to the slowly increase this slowly decreasing axis。

 right， So immediately， what gradient descent does， it starts off at this point。 And it's like。

 we need to。Descend along。 We need to descend greatly along the Y axis。

 and then it will get to the X axis， and it will slowly make its way to the optim。 And in fact。

 if the step size is too too small， it'll be， itll be have a hard time making it there in a reasonable amount of time。

 So you have to increase the step size。 And finally。😊，And finally， you'll get to the optta one。

 right， But if we increase the step size too much。Then we got a new problem。The new problem we got。

Is that。We start off this point， and we know that the cent direction， right。

 the cent direction is still good。 But if the step size is too big。

 then we're gonna overshoot the minima。Right， and then we're gonna oscillate along the Y along the Y axis while we spend time trying to gets to the optim。

Okay， so that isn't good either。That isn't good either because it leads to a lot of unstable behavior。

 I mean， it leads to just a terrible step size， because even at this point， look at this point。

 we still， even when the learning rate， even when the step size is 0。01。

 we're still not able to reach the optimma。 So we have to increase。

 So we have to keep increasing the step size， but there is a very small window for which we reach the optimma and also。

A cheat and also where we reach out to and set high。 and we also have semi stable behavior， right？

 And in fact， if we。Go a little bit past that。 Then we just have full on full on madness。

 and we never reached a minimum， right， So it makes this very finicky， right。

 even if we're willing to tolerate the oscillations。



![](img/6d16c6cbcffd1d443899fb9310241f15_38.png)

Even if we're willing to tolerate the oscillations， this is in a large litnt range， right？



![](img/6d16c6cbcffd1d443899fb9310241f15_40.png)

This is in a large range。 You're gonna have to guess correctly when you set up your program for this case。

 So this is't optimal。Right。So that's so that's an issue with the gradient in descent。

 And also this issue exists with non convex non convex functions。

 also like we have a function right here。 We know it's non convex because if we draw a line from here to here。

 it's not always decreasing， right。The good news is that gradient descent works even with non convex functions。

 right， That's the good news。 And it's a wonderful thing。

 It's a wonderful thing that you have an optimization algorithm that It doesn't depend on conveity。😊。

You have。That we should be grateful。On the other hand。

Sort of sucks when when you it's sort of very finicky。 So again， we have a step size。

 and with this start point， we need to increase the step size a fair bit in order to just reach the optima。

 But the issue is that when we increase the step size。Too much。

We just go crazy and in fact we get unstable behavior and behavior as this JavaScript outlet breaks。

Right， just a little bit， just a little bit unstable。 and everything goes to hell， right。So。

This illustrates two important points。 One， I think you real。

 I think it's so it illustrates the first important point is that choosing the correct step size。

Making it a fixed point is' an optimal。 Okay， we do it a lot。 I do it a lot。

 just to get something working。 But it's not something that you do when you're working more with more advanced models。

 And that's why we're gonna to discuss more advanced step sizes and more advanced optimization techniques。

 especially。I want to say three weeks down the line。

 we're going to be discussing some some more advanced if we're going to be discussing what the pi torch default optimizers do。

The other thing is that hopefully this shows you why just。

 this is a good visual demonstration of why convexity is important， right。

 because you get more on because non convexity pretty much invites unstable behavior。嗯。

And that's not good for anyone。So， yeah。All that makes sense。Okay。



![](img/6d16c6cbcffd1d443899fb9310241f15_42.png)

I highly recommend you check out his website。

![](img/6d16c6cbcffd1d443899fb9310241f15_44.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_45.png)

Yeah， he has a lot of。 He has a lot of notes on。 He has a lot of blog posts on optimizations。

 Was it this one I was looking for。

![](img/6d16c6cbcffd1d443899fb9310241f15_47.png)

Okay， I can't find it。 I， I will come back I will。You guys do to check it out yourself。

 a lot of good articles。

![](img/6d16c6cbcffd1d443899fb9310241f15_49.png)

Okay， we're gonna come back to， we're gonna come back to these。Before his website。So。

So we have the constant step size that we were using。 And by all means， I don't want to。

 I don't want， I don't want to crop on like anyone for using it。 Listen， constant step size。

 is's a very， very good， quick quick and dirty way to get something working。

 And a lot of times in computer science。That's， that's step 1。 Just get something working。 Okay。

 so you should always try to go for the constant step size first。 Now。

 if you want to get something working well， if you w to。

 if you want to iterate on it and get it working well。

 then you have to focus on trying other step sizes， other methods， other。Other more adaptive。

 more adaptive steps size choices。 And so that's we're gonna to discuss one of them。Today。😊。

And then well go。And then we'll discuss one of them today。

 and then when we discuss P toch optimizeizers， we'll discuss more adaptive step size。Stuff later on。

 Okay， so。Step size。 So choosing a constant step size is an ideal。But。So what could we do to。

Find the ideal step size。

![](img/6d16c6cbcffd1d443899fb9310241f15_51.png)

Ys。I have to。Jump around between editors。

![](img/6d16c6cbcffd1d443899fb9310241f15_53.png)

That's what I get。What should we do to find ideal step size？ Well。

 let's think of the problem one more time。Okay， we， we have a particular。Optimization problem。

And we need， we have the direction。Right， we have the direction that we want to。De send down。Okay。

 we have this direction。 We have the current value of the inputs。That we have， right？

So we have the current value of the inputs。 We have the direction that we need to go。

The only question is， how far along that direction。Should we go down。可以。Now。

We did constant step size because it's computationally inexpensive and easy to code up。

But if we are feeling。If we are feeling up for it。We could choose something more advanced。 namely。

 we could look down。 We could see the direction。 We， and we look down that line， right。

 And if we look down that line， we'll see a parala。 We'll see a disscent。

 and then we'll see probably an increase later on。😊，Right， so if we look down the。

 if we look down the descent direction。We see that there is an optimal point somewhere down this direction that we need to step to。

That will minimize the overall， that will minimize the overall function。Okay。So。Let's just do that。

Let's just look down the disscent direction。 have a bit of foresight。

 We don't have to take a single step。 We could just search down the line。4our。The optimal point。

 the optimal step size to take at this point in order to minimize the function。 And so this is。

 this is the idea behind。 This is the idea behind optimal line search。 Okay。

 optimal line search isn't necessarily an algorithm itself， but it is a concept。

 It is the idea that when you need to take a when you need to take a step。

You might as well just take the best step。Right， spendend a little extra energy looking to see what what that what the best next step is。

 and then take it。哎。So。So。That's， that's a good idea。 Well， I mean， it is an idea。

 It's like your friend like saying， like， oh， you know， all you need to do is just do it。 I mean。

Awesome， but it's not super helpful in that moment。 It is a good idea。 Of course。

 all we need to do is take the optimal step。 The question is， how do we take that optimal step， so。😊。

This is， so that's the， so how you take this off on a step。

 there's a whole bunch of algorithms dedicated to this。 many， so many out。😊，けれ do thisす。But the。

 but the major， the major thing is that you have to weigh the complexity of finding this optimal step against。

 you know， the time you take to compute， like the computing time， right。

 because were training models， models are getting bigger。 You know， every like second。



![](img/6d16c6cbcffd1d443899fb9310241f15_55.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_56.png)

Every second you spend， like you spend searching for to optimal step is the second you're spending not updating values。

 you know， if you're。If each iteration takes1 millisecond and but calculating this step takes 100 milliseconds。

 you could have taken 100 steps in the time you took to calculate this optimal step， right。

 So you have to find that balance。The major thing is that any function that tries to give you the optimal step basically has to find that balance between computation time and the time that you're actually using to take the optimal step。

So。Many algorithm behind this， but by far， the most popular sort of。Step。

 the most popular step size that the most popular adaptive step size algorithm of them is。



![](img/6d16c6cbcffd1d443899fb9310241f15_58.png)

Is something known as Armijo's rule。 Okay， so Armijo's rule for machine learning。Is。



![](img/6d16c6cbcffd1d443899fb9310241f15_60.png)

Come on。Formting is everywhere today。 Ar region's rule is for machine learning is simply that the step size。

Is it simply that you need to， you start off with the initial step size。And then。You want to。

 you have a condition。You want to you have a condition。 and as long as the condition holds true。

 you don't update the step size。 You start off with a big step size。

 as long ass the particular you have a condition for which you don't which you hold to。

 And as long as the condition holds true， you keep that step size big and you keep going big down。

Now， if the condition does not hold true。We decay the step size， Okay， we cut it in half。 I mean。

 cutting it in half is pretty much all I've seen， But you could。

 you could choose a different decay variable also absentpne 。 actually， absent seenne 。9 also。

 if you want to decay solely。 But every time if the condition does not hold true。

 then we decay the step size and we and we repeat until we。

Until we find the minimum or until the better step size is found。Okay， so we've done this， too。

 right， We've done this， too in our algorithm， where we decay the step size。

 although not with gradient descent。 we did sort of a decay step size just。Right for off the bat。

 but。But we did。 But this is basically everyone has done this， right？

 This is a basic idea behind binary search。 You know， you start off with a big thing。

 Then you break it down into small things， small things。

 small things until you find the solution you're looking for。 Same idea。 So the question is。

 what is the condition。 That's important here。What's the condition？

 And the condition simply states that the difference between。The function。

 well after you take the step and the function before you take this step is less than an or equal to some fitting parameter times the gradient times the descent direction。

Okay，You don't want you want this step， this step， the difference in this step to be below a certain value that is proportional to the function。

 and that is proportional to the current step size。

 and that's proportional to some fitting factors stigma。Okay， so why is this condition so important。



![](img/6d16c6cbcffd1d443899fb9310241f15_62.png)

So why， why this condition， this condition follows from。

This condition follows from a tailor expansion of the。This condition， the way people explain it。

 I think this I think this is pretty intuitive。 I don't think it really necessit explanation。

 but the way people， but the way people explain it is that this files from basically tailor Tayloror expansion of the function。

 namely that if we take the derivative of this function。

 then we take then we have to take this point plus the first derivative。 And then the second。

 the third derivatives pretty much fall off。 And so you're left with。

You have the derivative of this function。 you you have this function is equal to F of W plus the descent。

And then， you puts。This term， on the left。You get this。And then you get the actual descent value。

Okay， and then you add in sigma， which is a fitting parameter that controls how much decrease that you're willing to tolerate。

Okay， so basically， you want to tolerate only so much decrease。 You don't want to tolerate。

 You basically are bounding。

![](img/6d16c6cbcffd1d443899fb9310241f15_64.png)

So you're bounding to decrease because on the right hand side。

You're bounding the decrease on the right hand side。 And on the left hand side。

 you are ensuring a sufficient decrease by basically saying， as long as。

As you're basically saying that you could be as large as you want。 and in fact。

 you want this step size to be fairly large。 You want it to be almost exactly at this value。

 So you want to keep the step size large as long as the step size doesn't get too large。Okay。

 that's the idea。 You want the step size to be large。 So you keep alpha large as long as possible。

 but you don't want the step size to get insane。 You don't want it to get too large。

 which is why you have this bounding condition on the right hand side。

 to keep things to keep things stable and namely to decrease this step size when。When the steps side。

 when the descent is getting too large。Does that make sense？是。This is。Literally。

 what we've been doing， right？ I hope this doesn't seem surprising to you。

 I know every single one of you have probably done something like this before， but。

But it's just taking two very important things， namely， namely decreasing the step size， Decing。

 sorry， Decing the step size at every interval if needed and bounding the step size according to some predetermined to some predetermined criteria。

Okay。So。Going back to Fabians， amazing。Javascripts。Visualizer。He implements。Armiio's rule。

Also basically bound the step size and， and then， I mean here he's using gamma instead of alpha with same idea。



![](img/6d16c6cbcffd1d443899fb9310241f15_66.png)

We are， if this condition is held， then we don't need to do anything。 if this condition is not。

 if the condition is not held， then we decrease the step size by decay of 0。05。



![](img/6d16c6cbcffd1d443899fb9310241f15_68.png)

What happens？Ideally， so under the normal， normal circumstances。Like， you know， when the convex。

 when you have a well behaveved convex function， that's our control， everything looks good。 right。

 We see the step sizes。 They're all roughly equivalent。 and then we see that at a certain point。

 the step size decreases significantly。 I think around that at that point， it's hard to visualize。

Yeah， at that point， you can see this step size basically decreases significantly。

 And so everything behaves as normal as normal gradient descent， which is exactly what we want。

 right， We don't want this to change。 This is perfect。And so。

Doing things this way pretty much maintains that。

![](img/6d16c6cbcffd1d443899fb9310241f15_70.png)

Now。If we have。This。Now we have the case where one axis grows significantly faster than the other。

And what happens in this case， well。We could actually see the break we have。We start off。

 We do the same exact thing。 We descend along the steepest access， right， steepest descent。

 We can't really escape it。 It's just going go down the steepest access and not really pay attention to other access for the moment。

 But that's okay。 Step size is large。 We get to that Other access fine。 Now here。What do we do。

 Step size is maintained， pretty large， and it keeps going， keeps going。

 keeps going until you break until you find a case where something is where your step size is going to be too large。

 and then you。Decrease it by a half。And then you take another bunch of step sizes。 then then you see。

 then you violate Armijo's condition。 again， you decrease your step size by half。

 so on and so on until you reach off。Okay， and this is kind of important because remember where we started out at with just normal classic radiant descent。

 Oh， there we go。 We couldn't。 We couldn't reach the Opima。



![](img/6d16c6cbcffd1d443899fb9310241f15_72.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_73.png)

Without。We couldn't even reach the optima。Without this unstable behavior。Right， not good。

Because we had to make the step size so large， because we had to make the step size large enough so that in this case so that along here。

 we could actually reached out eventually in the number of iterations we had。

 But we because the step size was so big， we would overshoot this access and have asciilliatory behavior here。

 we're not doing that。

![](img/6d16c6cbcffd1d443899fb9310241f15_75.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_76.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_77.png)

Okay here we're choosing a very nice， large step size。 but when we need to。

 we're decreasing the step size。And then moving on， we're decreasing its step size and moving on。

Right。And then were， as we go on， if we're maintaining a large step size and then at a certain point。

 bam， we decay the step size we and keep going until we reach the optimum。



![](img/6d16c6cbcffd1d443899fb9310241f15_79.png)

Okay。And what's important is what's more what's more fascinating is that the same thing happens with。



![](img/6d16c6cbcffd1d443899fb9310241f15_81.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_82.png)

No convex functions， also。You have a initial large step size that you use to descend along the long gradients。

But now that you have sort of the nano gradientds， I don't know what's called this axis right here。

 we keep the large step size until we violate the condition。

 and then we decrease the step size by a half until we reach the solution there。Yeah。So。

Works pretty well。Right， so in practice， this step size。Adjusting the step size。

 decaying it after you violate a particular condition。It works very。

 very well And because I feel like they add these explanations after they find something that works well。

 I don't think it's like a mathematical truth that this is that this works well because it models because it's modeled after material series。

 I think it works well because you're using you're using a good bound with a decaying step size。

 but this isn't the only bounds that people have proposed。

 This isn't the only decaying that people have proposed。 So we'll go into more advanced method later。

 but this is sort of the step one on improving your step size。



![](img/6d16c6cbcffd1d443899fb9310241f15_84.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_85.png)

Yeah。Yes， that size of learning， right。Exactly。Yeah， you say。

 you say step size because in convex optimization。 I mean， in optimization。

 So optimization is part of mathematics， right， So mathematics isn't just dealing with machine learning。

 dealing with all sorts of other optimization problems。 So that's why they the term step size。

 But yeah。Okay， good。 Everyone， good。 Any more questions。 Okay， so last little bit。

So momentum and gradient descent。 So momentum is another key， key improvement on gradient descent。

And。One issue。With gradient descent。 And actually， let me jump back to。



![](img/6d16c6cbcffd1d443899fb9310241f15_87.png)

This。Let me jump back here。

![](img/6d16c6cbcffd1d443899fb9310241f15_89.png)

And let's go back to the normal gradient of descent and see that one issue people have pointed out。

 and like you guys， perhaps definitely see is that gradient descent has no real memory。Right。

 you go left。

![](img/6d16c6cbcffd1d443899fb9310241f15_91.png)

Oops， sorry。You have a gradient。 you have a start point and then it says go go down and you go down。

 and then you get to the next point。 then it says go up， you go up， then it says go down， go down。

 and so on and so far right theres a memory less system and part of what's causing this instability is the lack of memory right it's the lack of inertia。

 if this has some sort of inertia， basically if we have if we didn't if we weren't able to switch on a dime so much if we were。

 for instance， we go down and instead of immediately going back up。

 we sort of because because we're changing the memento， we go up only less than we expect。

 then we would have less of acillatory behavior。Right， that's sort of。

 that's something that we notice， like， you know， in physics。

 when we're playing with when we're doing physics 1 in high school， that momentum helps。Dampen。

Absolutely worry behavior， right。So。So。How does that help us？ Well， well， I mean。

 I just explained how it helps us here。 But how can we implement that in our actual algorithm。



![](img/6d16c6cbcffd1d443899fb9310241f15_93.png)

Right。嗯。Oh， and by the way。This is by the way， the case。Oh， never mind。

 I I actually forgot what I was gonna say。 But so this issue is especially bad。 Oh。

 this issue is especially bad when the dimensions are uneven because， again。

 with the uneven dimensions， we immediately go down the steepest axis。

 And then we have to make the step size grades。 And then we have to change。

 and we have to change back and forth。 And that's where aciatory behavior comes from。😊，So。

We have contour plot。

![](img/6d16c6cbcffd1d443899fb9310241f15_95.png)

No which would be it would be nice if it was a little larger。

It would be nice if it was actually centered。 Thank you， HML。



![](img/6d16c6cbcffd1d443899fb9310241f15_97.png)

Or not doing what I want。So we have a particular contour plot， and we have this acillatory behavior。

 And namely， we have this uneven contour， these ellipses。 Okay。

 so we're not gonna get too much into this。 but idea known as。As condition numbers， okay and。

What you could prove if we were， if we were actually inclined to do that in this course。

 I don't know if you guys really want to go through proofs， I would be happy to do that for you。

 But without without going through to proofs， there's an idea in in in optimization where you have two。

 probably principle you have two principal axes and one principal axes is longer than the other。😊。

Okay， there are mathematical ways to measure how long the principal axes are but。The ratio。

Of the principal axes。Squared。Is what's known as the condition number。 Okay。

 so you could think of the condition number as just how。Over how the， how o your contours are。Okay。

 so there's an idea in optimization that you could prove that in order to get within some distance of the minima。

 you need at least the condition number times log of1 over e。

 that's distance from the minima iterations to get to that a minima。

 Okay so the idea is that the larger the condition number， the more oval， the more squish。

The more squish one dimension is， the more iterations you'll need to get to an optimum。So。So yeah。

 that sucks。 Also， that does mean that if the two， if the condition number， for instance， was one。

 if the two axes were equal， you would only need one iteration to get to the。

 to get to the optimal point。喂。Why if everything was perfectly circular。

 would you only need one iteration to get to the optimal point。Yeah， please。Yeah， exactly。

 if if this is if this is perfectly circular， Dominic， Yeah， Dominic， thank you。 Yeah， So Domin。

 So as Dominic correctly pointed out， if everything is perfectly circular。

 then we know the disscent direction will point towards the minima。

 So if we know the descent direction points perfectly towards Min。

 We don't even really need to take steps。 We just look down the dis direction and find and just go and find the mini along the disscent direction。

 right and then we'll only need to take one step。😊，The issue。

 the reason that we need to take multiple steps is that when things aren't perfectly circular。

 then we aren't looking down towards the minimumma。 We're looking somewhere away from the minima。

 And that's why you will need multiple iterations to get to that to get there。 Okay okay so。

I thought this is like in the little thing。 So condition number。 So remember， condition number。

 again， if anyone tries to throw fancy terms at you， don't be fooled。 These are very simple ideas。



![](img/6d16c6cbcffd1d443899fb9310241f15_99.png)

Okay， so。So。As they said before。Momentum might help us in this case。没有。Okay。Sorry， I made the today。

Graadient descent with momentum is just a variation on the gradient descent algorithm that basically we have。

This term that we've been using for so long， namely。We we have the actual disscent。

 the learning rate time， the learning rate or step size times the actual direction makes sense。

 But with momentum， we actually include aveities term V of K。And this velocity term。Helps us keep。

And this velocity term keeps the momentum momentum going in the direction that you were going the previous step。

Right， so we were going in some particular direction in the previous step。

We were going into at some particular velocity in the previous steps。 So when we reached。

 we want to make a new step。 when we want to make a new step size， we take the gradients， right。

 we take the gradients， but we also take the velocity of the previous step。😊，Time sum。

 times sum beta， times sum momentum coefficient， which almost so which again， I've seen 0。9 a lot。

 but you could adjust it as you want so。We take the momentum， and then we add those things together。

 Okay， so if we look on our previous graph here。

![](img/6d16c6cbcffd1d443899fb9310241f15_101.png)

We start off here and then going and taking this step。we。

 we take the step based off the gradient end， right， but。We also have some sort of velocity here。

 So now at our next step， we are have some velocity from this previous step going this way。

 and then we have the gradient pulling us into other direction。 So the average。

 so these two things get added together and we don't actually go down here will only go down less far right and same thing and same thing also that we have when we go down less far。

 we'll have a velocity that's still going this way。

 but we have also have a gradient that's pushing us this way。 So we'll go down less。

 okay so what's this velocity term doing。 All the velocity term is doing is basically pulling us is basically pulling us making us continue along the direction that we were moving with before。

 which。😊。

![](img/6d16c6cbcffd1d443899fb9310241f15_103.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_104.png)

If our gradient was stable， if this was perfectly circular and we were going very very。

 very carefully， actually。😊。

![](img/6d16c6cbcffd1d443899fb9310241f15_106.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_107.png)

Yeah， which if our gradient was very stable and we were going on a very careful manner down to towards the minimum。

 our the velocity wouldn't really do anything。 It might actually make things go faster towards the minimum。

 right， It will actually give a boost to the gradient。 So in this case， velocity is a great thing。

 But in this case。😊。

![](img/6d16c6cbcffd1d443899fb9310241f15_109.png)

Then， we。Inre， then we， when we want to turn on a dime， namely at this point。

 when we want to turn on a dime， we still have a velocity from the previous term going down。

 And then we have a gradient that's telling you to go up so that you won't go all the way back up to this point。

 It will go back up to somewhere down somewhere less。 and so on。Okay。

 so the velocity is helping hamper oscillations。

![](img/6d16c6cbcffd1d443899fb9310241f15_111.png)

Okay。

![](img/6d16c6cbcffd1d443899fb9310241f15_113.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_114.png)

Sorry， he's driving me nuts。

![](img/6d16c6cbcffd1d443899fb9310241f15_116.png)

There we go。So the velocity is helping us just dampen some of the oscillations and the learning rate is still doing what the learning rate is doing as it was before。

 Okay， so why this works。😊。

![](img/6d16c6cbcffd1d443899fb9310241f15_118.png)

People love to again， people love to come up with explanations。

 like there's a whole thing there's a whole thing about momentum of a ball rolling down a hill。

 I don't think that's particularly relevant。 I don't think that really a lot of this matches a physical system very well。

 But what is interesting。 I think interesting point that people bring up with this momentum is that the velocity is that the using this velocity。

 using this velocity term， it allows you to accumulate the effects of past gradients right because the first velocity is dependent on the first or the case velocity is dependent on the gradient of the K minus-1 value right So you have this progressive term。

😊，This progressive term that's recording the effects。

 That's adding the effects of all the previous gradients to。Your new gradient。

And I think that's part of the reason why this works so well is that you're accumulating the effects of all the。

Also being computationally efficient， okay， that's always the most important thing is that do things in a computationally efficient manner。

 you could always keep the you could always like keep a list of all the past gradients。

 but your memory would run out but in this way， because you are simply adding the past velocities and those past velocities are dependent on other past velocities and past gradients。

 you are in effect collecting the collecting the effects of all the past gradients and it's helping smooth out your trajectory。

😊。

![](img/6d16c6cbcffd1d443899fb9310241f15_120.png)

嗯。

![](img/6d16c6cbcffd1d443899fb9310241f15_122.png)

And。Yeah， and I guess we， we covered smooth updates， accelerating convergence and y。

 accelerating convergence and reducing oscillations， good。



![](img/6d16c6cbcffd1d443899fb9310241f15_124.png)

So。In order to sort of as an example。

![](img/6d16c6cbcffd1d443899fb9310241f15_126.png)

Ope。I should have had that on a separate slide。Slide。Actually。Well。Just let me。There we go。

I forgot I could do that to have two things side by side。



![](img/6d16c6cbcffd1d443899fb9310241f15_128.png)

Well， yes。Okay， so。

![](img/6d16c6cbcffd1d443899fb9310241f15_130.png)

This is gradient descent with and without momentum。 So as you see here。



![](img/6d16c6cbcffd1d443899fb9310241f15_132.png)

Okay， no more。 So we have the gradient descent without momentum。 That's the red line。

 We see it behave， as we saw before， that it goes down， that it goes down to the smaller axis。

 And then it just slowly hits the and then it slowly goes to minima。 the one with momentum。

 basically it wants to it starts off going the same direction。

 But when it gets to this inflection point， the velocity kicks it up。And kicks it up。

 And then it sort of keeps going。 The velocity accumulates。 And then you get a match much faster。

 much faster。A trajectoryjectory to the minimum。Okay， that's when the learning rate is 0。02。

That's when the learning rate is 0。02 and the momentum is 0。09。 I kept that constant。

And we could look at how things behave if the learning rate is too high， because remember。

 one of issues with just spa rating is that the learning rates， the interval of learning rate。

 where the thing。Wass small， right， But it turns out with momentum。You have， I mean。

 with normal gradient descent， when the learning rate is too high。

 you get these accciilitatory behaviors and you get something that won't converge or will converge very。

 very， very slowly， if at all。But with the momentum， you get something， again， you get this。

 you get this behavior where even though the learning rate is high， the the velocity。

 the factor is helping dampen out the oscillations。 And so because of that。

 because of velocity is helping dampen out the oscillations， The oscillations get bigger。

 the oscillations get bigger in one axis directions。 But it also helps the helps the。

Helps the variables get to their optimal point。So。I think it's a cool visual to see how momentum helps。

 how momentum helps get to get the values to a a。And I include you， you then have， well。

I included the code here。

![](img/6d16c6cbcffd1d443899fb9310241f15_134.png)

The code to make the animations here， I don't want to put it in the side because it'ss stupid long。



![](img/6d16c6cbcffd1d443899fb9310241f15_136.png)

But it's really not complicated at all all of this is boilerplate。

 so you play around with the actual you could play around with the actual loss function and the momentum and learning rate parameters if you want to see whatll happen。



![](img/6d16c6cbcffd1d443899fb9310241f15_138.png)

And you can make it better。 let me know if you make the visualization better， isn't my best for。

 but it's not too bad。

![](img/6d16c6cbcffd1d443899fb9310241f15_140.png)

Can't be too down on it， okay。

![](img/6d16c6cbcffd1d443899fb9310241f15_142.png)

Okay， so that's it for today。 And then were next time we're gonna discuss linear regression and。Yeah。

 and then that'll be that。 Thanks for coming today， guys。おく。Yeah。



![](img/6d16c6cbcffd1d443899fb9310241f15_144.png)

![](img/6d16c6cbcffd1d443899fb9310241f15_145.png)