# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p06-Lecture-5---梯度下降--BV1Rww4zXE9a_p6-

All right。So why don't we begin， all right， six lecture， the section of 364。

And today we will be talking about gradients， the scent。

G very much tying everything we've learned over the past two or three lectures together。Just。

How we calculate， well， I mean， we've gone through how to calculate the gradients using computation graphs extensively。

 So now we're going to actually use the gradients to try to find the minimum of functions。To try to。

 and more importantly， to try to fit the functions to a particular data set， a rudimentary data set。

And so with all of that， doing all of that， that'll get us nice。

Nice and ready for more advanced data sets， more advanced functions。

 all of that good stuff that you typically see with deep learning。 Okay， so today。

 we're just gonna focus on some simple functions。😊，simple functions。

 finding a minimum of those simple functions。 and then。the next couple weeks。Gradually increase your。

So were right。To know that。De learning deep deep。So I start off with motivation behind gradient descent。

 so。Most of machine learning focuses on finding the minima of a particular function。This is what's。

 you often hear the word minimizing the loss。 Los itself is a function。 So most。

 so most of machine learning is focused on minimizing that function。 Okay， so the reason。

So we'll go over that in more detail why that's important later， but for right now。

We just want to try to find the input values for which a function F is minimize。Okay。

 that's what we're going to do for the next couple slides。

Just we have a function and we want to minimize it。

 We want to find the inputs that give you the smallest value possible in that function。So。

Let's so for some functions， this is very easy。 For some functions。

 you could very easily derive the actual minimum by simply looking at the functions and solving for them analytically。

 So， for instance， with's sign。ThesteinX， the Minma occurs。Yeah， three house pie。Because。You know。

 it's a side wave。You got a sine wave。 And then the minimum。

 the minimum of sine x is at when x when F is equal to negative one。

 So F is equal to negative one and three has 5。Hope I'm doing that， right， yeah。嗯。

You have other functions， for instance， you have a basic polynomial function。

To the basic power to polynomial function， where， you know， x is minimized at a particular root。

 If a is positive， If a is not positive， then it's otherwise minimized。 If a is like negative。

 then you got the parabola that goes in the negative that goes。That's not a cup。 It's a。

What's the word， sayy hump。 That's not the correct word。 So let's go with that。 say hump。

 And therefore， the minimum value occurs at。

![](img/25984a5c7e4e080ca5f00f900c30992a_1.png)

![](img/25984a5c7e4e080ca5f00f900c30992a_2.png)

Okay， there we go。The minimum values occurs at either end。Is okay。Ler。Very。Okay， oh， strange。Okay。

I got a feeling I jigled the computer。But'。Okay， anyway， so we could solve for this analytically。

 But then there are complex functions where we can't solve for things analytical。T to get them bit。

はいです。Is。Fairly difficult。Okay， we could solve for it， I have faith than you guys。I mean。

 I'm sure if I put that out of a homework question， you could expand out everything。

 you could get the roots。呃。And you get the roots， Yeah。

 you could definitely solve for the roots of a polynomial  sixth。Of a polynomial 6 equation。

 But it will be pretty difficult， right， Itll pretty be pretty difficult pre times consuming。

 And the worst， the most offensive thing is that it's gonna be time consuming。

 You could never reuse that code again。If you solve for a particular function， that's。

 that's like that's the computer scientist' worst。Doing something that you could only do。

 That's only useful once。There's a famous quote， I think it's attributed to Canuth。

 it's attribute word Linus that basically a computer scientist will spend three hours doing a task that would take one hour just doing it manually。

嗯。That' that's the thing right here。 You don't want to actually make something。

 You don't actually want to solve a particular。only because that effort。ableble to be reused。

 you want to do something that's more general。So。We graph this。If we graph this。

 we see it's a basic parabola。And the minimum。It is。Not at 0。 It's not even at one。

 It's somewhere around here。75， 0。8， something like that， but we need a more exact solution。So。

A major thing。How do we find a more exact solution？What do you guys。Without pie's or。

This is we're now in basic algorithm not basic algorithm。Oh yeah。

 let's go with basic conference for're now back in。We' now back in algorithm。How would we。

 how would we find it。How would even find a minimum？Its yeah。That's true。

 We could take the derivative of the function and set it to 0。 But then that would require us。

To actually mess with the function a good bit and find a derivative of。Which I。

 I would like to avoid possible。 Also， if we set it to 0。

 then we would have to still solve for that function， right， So then we would still have to use。

Probably simple to solve for the derivative function。Find value of that。And I could tell you from。

Its as much as I have a deep affection for SimpP， they're doing the people that are working on it for free are amazing programmers。

 but I could tell you it's incredibly buggy if I had a choice。

 I would never want to use Simpphi because it is very buggy and if the equations even get marginally complex。

 there are all sorts of regression。😊，I could， I could opine about that all day。 But， yeah。

 but that is an option。 but it's's not the ideal option。 Let's go with that。 Any other ideas。Yeah。

 let's go。Could we do the min operator？ Oh， that's an interesting thought。 Yes， we can because。😊。

Because this is Python。 and you have all sorts of functions available to you， right， you can。

 but it's not gonna to be super fast。 I could also tell you from experience。 I love Python。

 But this is an awful thing about Python is that it gives you too much， too much in your toolbox and。

😊，You end up using suboptimal functions。So I would like something a little faster。Yeah， please。Yeah。

 I mean。Yeah， that's， that's probably the simplest approach where you like that's the basically。

 it's not brute force。 brute force was sort of。Rearch。But that's that's。Iterative approach。

 So what Dominic could say， we just guess a value of x。

 we start off we could start off with x equals to 0， and then we could say all right。

 if we change x a little bit， let's say we try x equals 0。5， does F get smaller， yes， all right。

 that's our new x or for instance， if we start off at x equals 07，1。

75 and we say now x is equal to 0。8， we say oh no， the function is getting bigger。

 we'll go the other way。😊，Iterative approach。 That's that's， that's effectively the pathfin。

In certain ways， Oh， you know what， I think you would classify that as a greedy algorithm， also。

The definition of greedy algorithms aren't well set， but I'm。

 I'm thinking about Donald Co's art of computer program。 And I think that's how he class。agree yeah。

That basically you take a point。And then you say， all right， I'm going to。

The left I'm going to look to the right of that。Whichever is smaller。这个。Right。

 so that's a nice iterative。干嘛？So how do we do that， Well， we could implement a nice piece of code。

Oh。While true。We just simply set。An initial value for x。 we have an x。

 and we set it to initial value。 What is x are。 Well， in this case， we're getting 1。7， we say。Okay。

We start off with an x at a particular value， and we look at the current value of x。

 and then we change。 We perturb x a little bit。 We add a small little step。

And then at every sort of luid duration at next。If x is， if x， if the function over F of x。

 if the function increases。Then， we。Go the opposite way。Right。

 because we're trying to find the minimum。If the function increases， we say okay。

 clearly the delta we took， the delta we're taking is positive in this case always。

 so if the function is increasing with the change in delta， then we made a mistake。

 we're going to go the reverse way。So。And then we， and then we go on。So on and so forth。And。对。Yeah。

 so if we do all of this。If we do this while and we have we have to have。 we can't do this forever。

 of course。 So if we have， for instance， a。A tolerance parameter。

 I forgot what the tolerance parameter。 Oh， yeah， one is a negative5 congence criteria。

 If we have set of tolerance that we end， if we get a delta that that changes by a very small amount。

 If when we apply Dlta， it changes by。All about。嗯。Then。We sort of find our way， and。We get。A graph。

right。Yes， oh， there we go。Sorry。We get a graph like this。We start off to add a particular value。We。

Keep going。We we test the change in x。 we say we see， oh， that change in X， goes down。第二。

They I explain persuadeu。F of a snack equals dots。If the function value reduce the step size and reverse the direction。

 Oh， I， I should have reduced it。 I should have reversed it， I should have。I did I did both things。

 so we reverse it I should have I should have explained that。 So as we're going down。

 as we take each step， as long as we're decreasing， we take we take another step towards the minimum。

And then as soon as the function increases again， we reverse the change。 And then we also。

 at the same time， were。We're dividing this step size by two。

When we start increasing to sort of get to。So nice little iterative algorithm there seems to work pretty well。

What's the issue。Are there any issues with this。这会上了。Yeah。That's true。 So let's。

 let's hold off on the true minimum talk for a moment。 I'm gonna address that because that's。

 that's true of a lot of algorithms， unfortunately。

but the the major issue with this hetero algorithm is that， yes。

 we are starting off at a position we are starting off relatively close to a minimum because I saw the graph。

😊，And then I entered graphin。Now， if， for instance， my Delta start is something like。I don't know。

 point000025。 And then I started x at， I don't know，10 or something。Right， then。

I got a feeling it has to change your X limit， yep。Have to change it。Let's see that。

 Let's see what we get。Yeah， then we're going to end up making a whole bunch。Oh， dude。

 I didn't change the Y limit。Hi limits。 I'll do you 850。Even that's not， that's not enough。Okay。

 well you guys get the point。あは。😊，We do a whole bunch of unnecessary steps， where。

We didn't really need to。Not ideal。Also， it's a very serial process。That's the major。 that's， that's。

 I think， a bigger issue。Thenhan even the initial parameters， right， every algorithm。

 you have some every， Well， I should say， every it iterative algorithm。

 which gradient is then is pretty much You have this， you have this issue of。Value is correct。

 The learning rates， et cetera， et cea。So by that measure， this isn't， this isn't too much worse。

 but。It is an incredibly serial process because you have to basically get a point。 We test the point。

 and then you go over。And then it's hard to generalize。But this works pretty well。 Okay。

 it works pretty well。 The major thing that。Really， we could optimize。Is this part here。Right。

 instead of calculating the function at a new point。

And calculating a function and then estimating and then just taking a predetermined step。Really。

Let's look back at our parala。 if we're at this point。And we know。If we're at this point。And。

We see that the function is almost vertical。It's almost vertical。

Why would we only take a step size of points。0，02，5， right。Like we're at this point and we're like。

 it's decreasing by so much。 And we know the minimum occur is when the derivative is equal to 0。

 right。So why would we only take a step size， Why we only take a small little step size and move down our functions slowly。

 But when we're at this point。Well， we say that to ourselves because we're like。

 we don't know we're at this point。 What if we were at this point that was relatively close to a minimum。

 In that case， we should take a very small step size in order to get to the minimum。

 because if we didn't take a small step size。For instance， let's。Let's change the little things back。

We have our original function again。 Let's take a huge sub size。 Let's take a huge delta。

 We're going just put a 10 rate there。What will happen。Something's terrible happens， right？

 In that case， it's， it's the whole thing becomes unstable because we're taking huge step sizes。

 We're doing a lot of extra effort。 And we're going around the curve and jumping back and forth。

 That's not what we want。So that step size whole thing。Is really the flaw of this idea。

 There is a good idea in here。 The good idea is that we have a step。 We。

 we start off at a certain point。 We take a step。Towards the minimum， right。

But bad idea is that we're just setting our step size manually， so。How do we。How do we。

How do we resolve that？Yeah， we start a value， wrong instrument。Wrong I instrument。

 So the question is， how do we resolve that and。We resolve that。By looking at the derivative， right。

 when we look at the derivative and we see the function is very large。For instance， over here。

Can we go back yes。When we look at the function again here， when we're away away from the minimum。

We could look at the derivative， and we see， hey， the derivative here is super large。

So because the derivative here is super large， there's a pretty good chance I could take a big step。

 and I still won't overstep the minimum， but I'll get a lot closer to the minimum than I otherwise would have if I just take a small step constantly。

But over here。The derivative is very small。 And in fact。

 we know the minimum is when the derivative is at 0。 So if the derivative is very small here。

 then we're probably somewhere close to minimum， so we should adjust our sub size to be small because we don't want to overshoot the minimum。

So。Our descent and this so we want our descent to be controlled by a gradients。

 And that is why we use a process called gradient descent。 That's where the name comes from。

 We want It simply the idea that we have iterative algorithm。And the step size。

 instead of manually setting it and adjusting it every。Ajusting it every so often。 instead of that。

 we simply make the step size controlled by the gradient。

 And as long as it's controlled by the gradient in our learning gradient。Yeah。Or。

 we should have a very stable path towards the minimum。So idea behind great an set。嗯。

So if we want to minimize our function， we have to step in the direction of the negative gradients。

 We already saw that with the， with the iterative algorithm。We异议。Basically。

 pertubed the function a little bit。 We have take a step to the left。 take this step to the right。

 We take the， we take the。嗯。We take the。We take this step that leads， we take the direction。Yeah。

 the the left or right that leads to a smaller value。 Same thing in here。

 except we don't really need to take a step to the left or to the right。 We simply say。

 if the gradient is positive。If the gradient is positive at that point， then what does the mean。

 It means the step to the left。 I mean， the step to the right is gonna be larger than taking a step to the left。

If the gradient in is negative， then it means the step to the left is going to be larger than taking than going to the right。

So all we do， so all we need to do as far as what direction we go along the curve is simply take a step。

Take a step in the direction of the negative gradient。 That'll help us minimize everything。And then。

The idea becomes， sosing we have a differential function， F of x。And that we would like to minimize。

But we cannot find a closed forum solution for， or even if we could find a closed forum solution for it。

 we're just not in the mood to do that。We are going to initialize a guess。

Towards that somewhere in the vicinity of the minimum， hopefully， but maybe not。

 It's just random guess works just fine。Then we'll update x by the next step by moving its value opposite to a gradient。

 I。e X of K plus1 is equal to x of K minus。The gradient F of X。Minus the alpha。

 And this alpha is what's called the。The learning rate is that， well。

 this alpha is a step size that we did in the iterative。In the iterative。The iterative algorithm。

 but this alpha is also what people commonly refer to as the learning。And why is that important。

 it's because， as we saw earlier。You don't want that。 You don't want to take huge steps， right。

 but you also don't want the steps to be too small。 So optimizing the alpha is kind of important。

The gradient only tells you the direction。The direction of the。

The direction of the iteration of the steps that you should to take and how the step size should scale。

 right， It doesn't tell you what the actual value of the step size should be at any particular point。

 The gradient gives you a good idea of how a step size near to mini should。

How this step size near the minimumma should be relative to a step size that's far away from the for that's far away from the minima。

 But it gives you a relative measure， not an absolute measure。 I don't think there is any。Well。

 and in complex， in complex functions， there is no a to。 There is no optimum。 There is no optimum。

Step size， right， So in that case。The grade ink gives you a relative。

 it gives you a relative approximation of the how to scale the subsize。

 And so this learning rate it sort of gives you the absolute value。😊。

The absolute the absolute step size to start at and sort of absolute value that scales as you come closer to as you come closer to the。

Does that make sense。So。We have this。 we modified our inner algorithm again。

 And so the important thing here is to find the gradients。 For the moment。

 we know that there's we know that there are better ways to calculate the gradient other than symbolically。

 But since were since we're programming this as humans。 we're taking this one step at a time。

 And so let's keep the symbolic computation going。 We're gonna we're gonna step away from symbolic computation later in lecture。

 but for now we could we have the original function， which is a six degree polynomial。

 And now we can solve for we could take the derivative of that and get the gradient in this case。

 which would be a five degree polynomial。😊，Does everything make sense。

 derivative of one third x minus12 to 6 is equal to6 times one third to x minus12 to 5。 Yeah。

 oh that makes sense。Okay， so we could。We have the function that we want to minimize。

 We have its gradients。And we have the process here。So from a starting point， x0 equals 0。

We'll choose a learning rate。And we'll run this gradient descent for however many iterations。

100 iterations seems fine。 These are all arbitrary values I'm picking out of the air。

And then we'll plot the values of X of x and C。And see， and see what we get so。

We have a piece of code。Like， so。And I am good。Right here。We have a piece of code here。

And that's exactly what we're doing。 We have an initial guess for X。This this。

Spickerings driving me nuts。Oh my God。 I could see it out of the corner of my eye。 Like。

 I feel bad for you guys more than anything， but also I feel bad for meca it's like。

I can't stand that sort of thing。I swear like I've been。I've been asking them to fix。

 I think it's a loose connector here。Com on。 You could do this。Here we go。 Okay， thank God。 Alright。

 By the way， next time， just tell me that you guys don't have to San for this。😊。

Youre you're paying way too much tuition and dollars to have to stare at a screen that's like flicking a variety console。

嗯。All right。呃。So。We have have an initial guess for x。Again， what did I choose，1。7。 Well， yeah， I we。

 I'm doing this because I know sort of what， what's gonna happen。 I mean， where the。

 where the rough minimal is， but it's not necessary to be that close to rough anyway。

We choose an initial guess for X。We choose a learning rate。1 E and a negative 3 is pretty common。

 People always choose it like it's， it's very， it's very common。1，1。

So a rule of thumb is that the more complex your model。

 the smaller the learning rate should be and the less complex your model。

 the larger your learning rate should be。 I don't know why that is。

 I genuinely still have trouble understanding。 I think it's just that the number of parameters that you need to optimize。

 if there's more parameters。 the learning rate should be smaller。

 So all the parameters get optimized well together versus reverse。 But， you know。

 I don't think there's a theoretical foundation behind that。 Yes， please。

So you don't need to change your learning rate。 Ideally， the gradient should be changing your step。

 right， So because the gradient is changing your step that ideally。

 you won't have to change your learning rate， there are papers that have argued that you should change your learning rate during during fine tuning。

 But that seems like a lot of work。 But there are papers that do that。 And actually。

 the more advanced algorithm values I think Adam does that。

 I have to check the exact algorithm that goes into Adam。 But yeah， ideally， for this step。

 we're not gonna change our learning rate。 but we guess the initial value。😊。

We have a gradient that we calculate manually here。

 and then we simply say the next value of x is simply x minus learning rate times x gradient okay。

And。We just， I mean， this is just to append the values of the gradients。

 This is just for the graphs that we。That we want to do later。

 And then we just do this for some number of iterations。 Okay。

 so before we had a while loop that we basically， we took a while loop and we did it until the step sizes got small。

 Remember， before the iterative algorithm， we had an initial step size。

 then we have that if the step size kept going if the step size increased。Every so often。

 And that once the step size became small。 then we were like， okay。

 we're close enough to the minimum this， we don't even need to do that。 right。

 we don't even need to have that logic。 All we're gonna do is just run it for a bunch of iterations。

 Ideally， the gradient should make the step size small itself as you get closer to。

 as you get closer to the end and。😊，We don't need to bail early， but we can always， if you wanted to。

 you could always say， you could always put a condition here that says like， if。

The gradient is below a certain value。Just break the loop。 All right。

 but we're not doing that in this case。 We're keeping it very simple。 Okay， so we plot it all out。

 And what do we get， We get the same function as we hope for。

 It's a little stretched out because I wanted to make the layout of the three different graphs look nice。

 But when we see is that when we start out at 1。7， we're taking some big steps towards the minima。

 So over here， the step size is pretty huge。 And in fact。😊，Yeah， yep， right here。

 magnitude of the gradients。 So in fact， we see that the magnitude of the gradient is pretty large。

 We， we。We multiply that by the learning rate to get some step size there。

 So we start off with a huge step size。 And then as we move closer to the minima。From here， we see。

Step size becomes a little smaller。 Why， because the gradient becomes a little smaller。

 Sam thing here。 Next iteration。 Step size becomes a little smaller because the gradient becomes a little smaller。

 And so we do that 100 times slowly getting towards a towards a minimum。 And in fact。

 if you see the value from x。 you can see a exponential decay， starting from 1。

7 and ending right around 。8。 I think it's a little larger than 。8。It's like 。805 or something or 03。

嗯。But yeah， that's the idea behind gradient descent。 Very， very simple。

 It's simplified a lot of different things。 all we do。We。

 we all we need is to calculate the gradient， multiply by learning rate， and then take a step。Okay。

 and if we do that， notice there's no trouble of overshooting。Right。

Is iss there a problem overshooting in this case？In this case， there isn't。

Can we overshoot the Min though。对，现下。I do agree。 Defitely agree with you that if you start off with if you if you have something that's very。

 if you have something that's very， very small， like I。

 I totally agree with if the graph itself has like a very precise minimum。 absurdly small mini。

 And we kept all the other parameters the same here。 then yeah， we could overshoot the minimum。

 right， because it's even if the gradient is like negative， strongly well。

 the gradient is like some value like negative 100， then we'll。😊，Overshoot it。

 We'll go We'll go pass the minima onto the other side。

 And then the gradient there will be positive 100。 We overshoot it。

 and we bounced back a couple times。I agree with you。

 Is there a way we can modify this just to make it over just to make it overshoot here。Yeah。

 change your learning rate， right， What should we make the learning rate。And actually。

 I'm gonna make the initial guess closer。2 x， but will， I don't know。

Let's make it something like that。我了。Oh， the result is too large。Oh， boo， you failed me， Python。

 Don't give me that。啊。It's really funny。I'm gonna。I was 1002 large。 I did this。Oh， at 340， I see。

All right。Oh， yeah， I could decrease the number of iterations。 Yeah， why am I doing this， yeah。

Good call。Why are you doing this？OK。Yeah， pretty much。 So you pretty much see what happens there。

 And actually， I'll decrease the number of iterations even further。😊，嗯。How many was this 10。

 So all I need to do is go to 9。 then then Ill illustrate the point much better。There we go。 Okay。

 so if the learning rate is too high。What's happening。

 We basically start off very close to the minima， But our learning rate is too high。

 So the amount we change our step size overshoots it。 And， in fact， it goes past。

 and we end up at a larger value， a larger absolute value than we were before。 But the model is like。

 no， don't worry， we could do this。 And so。😊，So we overshoot it again and we overshoot it again。

 and we overshoot it again。 And unfortunately， it gets out of hand very quickly， right。第二。

A fun little exercise， I think。 But yeah， So you could make this unstable if you make the learning rate too large。

😊，But we don't necessarily need to worry about that。Well， this keep increasing forever。

 I know Python has a problem with the magnitude being too great。

 But do you think this will keep increasing forever。Actually sure this will be make a good。Oh man。

 I wish I thought of this in for homework。 This would be such a good problem。

When we discuss learning rates， let me just write note。Yeah。😊。

I want to come up with a good animation。We'll leave it。 We'll leave it for。O， anyway。Okay。

 so let's leave that。 Okay， so that was fun。😊，Okay， so that makes sense to everyone， right？So。

Let's move。To the next bit。Do you try。嗯。There good。Okay， yeah， so。Gian descent has a lot of。

Has there's， there's， there's entire typesbook are in on gradient sense。 There's， I mean。

 I I'm pretty sure there's I mean， there's any major machine learning there's。

There areThere's an entire section devoted to optimization algorithms。So。Yeah。

 the world of optimization is very， very， very large。 So I'm sure if you have an idea。

 if you think about an optimization that you could do， Well。

 there' it's not guaranteed that it's been thought of before。

 but so you feel free to throw it out there。 But there have been a lot of ideas on how to on how to better optimize large models。

And。You guys will experience a lot of the major ones throughout this course。But yeah。

 there's a course in ECE called ECE 490 Intro to optimization if you want to take that。

Or if after this course， that should help you。Okay。So。There is a drawback。

 There's a major drawback of radiant descent， which Doy pointed out， so。So eloquently earlier。

 I mean， it's not just a drawback gradient。 and it's a drawback of any iterative algorithm where we're trying to find a minimum。

 And that's simply that it finds a mini in stick step。Right， so for the previous function。

That was fine。 You know， we had a function that was。Had one mini。 And so wherever。

 whatever we initialized X to， we were guaranteed to get to that minimum。So that's fine。That's ideal。

 but that's not。That's not， that's not usually the case。 when you're dealing with large models。

 You have a bunch of different parameters。 You have very complex sort of。

 you have a very complex parameter of spaces， and you could have multiple minis。

 And so to illustrate this points。 Let's go and look at。

A function that we've been staring at for a long time。 these past couple lectures。

 namely F of x is equal to sine x， a signine of the log of x square plus1。Okay， so right away。

 it's not a polynomial。 It's a trick function。 And tra functions。 What do we know about them。

 They are periodic。 So there's likely going to be lots of little minis in this function。 And。

 in fact。Well， we have the。 we have the gradient there。 And， in fact， if we actually calculate out。

 if we actually。Pt out this function。 We see a nice little complex graph with some minis there。

 Minmas that go extended down to negative  one， but also minis that only extend down to 0。

This zero occurs because at 0。At 0， at x equals 0， this one comes into play。

 And so this one comes into play。 Then you have 0， then you have s sine of 0， which is 0， right。

So this x squared plus one， this plus one is screwing you over a little bit here。Although。

What would the value of this function be if that plus 1 wasn't there。

What what the function look like。This has nothing to do with machine learning， but you know。Why not？

 Why not just have。Yes， please Patrickrick。Yep。Yeah， basically， it would go close to it would。

 it would reach negative infinity。 Yeah， so it would just like absolutely lastly faster and then add 0。

 it's undefined。 Yeah， good， anyway。Thanksice， little。Nice slow side。

 So that plus one helps us there。 But the major point of this whole thing is that we have multiple minimum here。

 Okay， we have multiple minimum here。 and so。😊，Since we have multitimo， the question is。

 where will the algorithm stop？So let's find the middle。

 Let's use the same gradient ascent algorithm。 I， the only things I I replace were the actual gradients。

 Again， I this is hand calculations。 We don't need to do that。 We don't necessarily need to do that。

 but we did that。 And I calculated the actual， And I changed actual function。

 F of x to be signed a log of x square plus one。😊，嗯。Yeah， so。We have that。So if we plot out。

 if we do a gradient design algorithm， we get。嗯。You got something It's not completely that doesn't completely make sense。

What's happening here。Any ideas。とさ。The gradient is small。 In that case， yeah。But I shouldn't like。

Is there how do we fix it， We could do a different initial guess， right。

Should we do a different initial gas。It's not staying in place。 So that's a good。

 that's a good good idea。 So let's see。So that's the first thing we should check。

 Is it staying in place。 So it starts out at 1。7， and then it goes down to 1。6821。6818。 Okay。

 so it's not staying in place。 It is decreasing。It is decreasing。So the gradient descent is working。

A。She's is incredibly slow。What do we change to fix to speed it up a little。Yeah， please yeah。Yeah。

 yeah， exactly。 I just did this。 So we got you guys saying it。 so if we change it， I don't know。

 we chose one E then I get three。Now， let's do 10 to negativega 3 still doesn't seem big enough。

 Let's do 100。See 100， there we go。There we go。 All right， So now we do appear to reach a minimum。So。

 all is well。So you were right。 The one issue here is that at this maxa， at this maxa。

 the gradient is very small。But so it doesn't move very much there。That sucks。 But at the same time。

 it does move a little bit。 And slowly， we do get closer to the minima。 The gradient becomes larger。

 The step sizes become larger。 And then as we get closer to the minima。

 the step sizes decrease again， so。😊，Everything works out a bit。

All we needed to do was increase the gradient a ton by 10000 fold。 So that's good， but。

What's the problem here。Yes， please。Yeah。Yeah， exactly。 We there's， there。

 we wanted to find the minimum of the function and the minimum of the function。 I mean， in this case。

 the minimum of the function has multiple mins。 We have its period。😊。

It's not periodic because we have that log in there， but it has multiple minimums， that negative one。

So we should， we want to find a minimum a negative one and probably we want to depends on our application。

 We probably can't find all the minima。 There's probably a function。

 There's probably a solution for the minima of all of this。 Oh， there's definitely a solution。

 We can solve。 We could probably solve the function for the minima for a function that defines Min。

 the semiperioic mini。But。It's getting， but right here it goes。

 and it's just on the other side of this maximum。 So it falls right into this well， which is set。

 which is at a minimum of0， right。So。That sucks。Well， I could tell you。That。

 there is no algorithm alive that will give you the absolute Minma of， of any function。Like。

 there's nothing that guarantees it other than like brute force。

 I guess if you brute force look like infinite， infinite irannularity。

Then I guess in theory that could happen， but you can't do infinite granularity。

There's no real algorithm that will give you the absolute minimum。So。That sucks。 So there， there is。

 so this is a drawback of gradient descent。 What can we do to， to hedge against this， though。

Is there anything we could do if we really want the。Actual minimum。A actual minimum in this case。

A better man。不す。Yeah。Yeah。You can try different starting points。So in this case， X of 1。7。

 I don't know why I chose 1。7， but then let's do。1。9， Does that help us enough。Did that do anything。

 Oh， let's do， I don't know，2。5。回来。There we go。Oh。And we were getting there。

What should we do in this case， Should we increase the learning rate again。Hey。

 we'll just increase the number of iterations。The number of iterations will just go to 8000。

There you go。And then we find a number of。嗯。And then we find the actual minimum。

 So in machine learning， this is called sort this is called that has many names。

 but one one common one is like a parameter space search。

 you initialize parameters to random values and then you initialize them to multiple random values and sort of find and optimize based off multiple random seats。

😊，Okay， and then you get sort of mini。 And what you'll find is that。

Machine learning models depend like you， depending on the seed you could get。

Different results you could get， if you're evaluating on well known data sets。

Especially with the large English models， you could get2 or3% the percentage point accuracy difference depending on the sge that you choose。

 which is why if you're reading a research paper and they tell you my method led to a2 to3% improvement in accuracy。

That's a， that's a red flag。 it's possible to get that。

 It's possible to get that accuracy by choosing a different seed。 Yes， I've seen it。 Yes。

 I've proven that。 Yes， I've proven that that happens。Sort of sucks。

 but that's just a like real tip for you guys。Okay， make sense。So so very， very your initial point。

 you won't always。In fact， you'll hardly never be able to actually view the function like this。

 So you're gonna basically do this gradient ascent。 You're gonna get an optimal value。

 And it's possible that that's the absolute best opt that's optimized those are the absolute best optimized parameters you could get。

 That's very possible。 But it's also very possible that， you know。

 it's just a local minimum that your parameters that's stuck in and that there are other better local minimum。

 So you should maybe try running it again at a different seed and just see if things approved。😊。

And also give more and give more credence to people that actually do this， there are some。

 it should be more common practice， but the way to handle this is basically to run and to train multiple different models and have a range and to define a range of acuracies instead of just a single accuracy number。

Which I'm a big proponent of， but isn't enforced， unfortunately。In major half。Anyway。I sorry。

 don't want to be salty， but man。 you you guys have had no idea how much time I wasted trying to replicate results of papers where it's just awful。

 Alright， anyway， So enough salt。 So we did that gradient descent。 we beat that into the ground。

 So let's take it a step further and let's talk about automatic differentiation。

 So the thing with the other examples that we did I gave we had to do， Okay。

 so the main idea gradient descent is that we have a learning rate and we take a step size that is proportional to the gradient。

 right， And so the previous examples， we calculated out the gradient the gradient manually。

 and then we took we took， we multiplied by that by the learning rate and took this step size like that。

 right now。😊，Pytorch does， I mean， well， Pytorch in Python in general。

 doesn't do things symbolically， right， computers don't like to do things symbolically。

 They are bad at it。 So what are the options that we could choose。

 How do we calculate the differential， How do we calculate the gradients。How do we differentiate。

 How do we derive it， How do we create， How do we create。

 How do we calculate the derivative without actually symbolically calculating the derivative。So。

I mean， the symbolic we did。 So we could we could also do this numerically， right？

 That was something we talked about extensively that we just pertubed the point a little bit right。

 We have a particular point。 and we just change we just change we just look slightly to the left at that particular point。

 evaluate the function at the left and then take the slope there。

 that gives us approximate value for the slope at a particular point， right。

 This is a very common thing that computers have been doing for like 100 years since the dawn on computers。

 That's been basically the most popular way to guess a slope is basically pertubed the point a little bit。

 you have a point。 You take that point plus。0001 to the left。

 that point plus and then take then you pertubed that point a little bit。

 You evaluate it on the perturbation。 you evaluate it on the actual point。 You take the slope ba。😊。

You have the gradients at that point， right。Very reasonable thing to do。 computationally expensive。

especiallyspec with a lot of different parameters and such。So， a better option is。

What we did last lecture。We construct a computation graph。Right。

 we compute the value of the function at a particular point using a forward pass。

And then we compute the the， the derivative at a particular point using the backward pass。And then。

We， I mean， we do this via accumulation of the chain of we do this via accumulation using the chain rule。

 And so doing things this way allows us to reuse values。This， we compute the function twice。

 It's not the worst thing in the world， but it does mean we have to compute the function at least twice。

 and we have to perform a division， which is costly divisions are always costly。 And it's not exact。

 right， This back propagation。 We could reuse a lot of the computed values。

When we do the forward and back propagations， and what's more important is that we not we're not doing a estimate of the we're not doing we're not getting an estimate of the gradient。

 We are getting the actual value of the gradient itself。 It's a much more stable process。Okay。

 as as much parameters we could remove from our optimizations。

 the better we don't want to keep having fitting parameters everywhere。 We are engineers， I。

 more than anyone and totally sympathetic to putting fitting parameters and making things work as the next guy。

 But ideally， we shouldn't want to do that。 Okay， so that's the beauty of back propagation where we construct the computational graph We calculate the function value in the pass。

 and then we calculate the function derivative at that point in the backward pass。

 And then we use those values to to do gradient ofscent。😊，Okay。So。So。Before we get to that。Actually。

 the slide is a little before we get to that， one thing I want11 notion I want to introduce is the objective function。

The objective function is the idea that maybe we don't want to calculate the minimum。

 Maybe we want to calculate the value of x， where。F is equal to 0。5， okay。

So how do we do that and how can we do that， It's fairly simple。 We simply。We simply。

Create a new function that wraps around the previous function。Okay。

 we create a new function that wraps around the previous function。

 We say we have the previous function， and we say we wants to minimize this new function that is smallest when F of X is equal to the value we want to obtain。

😊，Okay， and we square it mainly because we want positive and negative errors to be treated the same。

 And we don't want any negative values from this from this， from this objective function。

 But the idea here is that instead of。Basically， always having to calculate what value F F S is equal to 0。

 Now we calculate， we minimize this whole function。

 And so if we minimize this whole function and we set y equal to 005。

Then we will calculate the value of x for which y is equal for which f of x is equal to 005。

 because when F of x is equal to 005， y is equal to 005， and this whole thing becomes 0。Okay。

 so this is what's known as the mean squared error loss function。 It's basically the。

Hello world of loss functions。 be， We'll discuss different loss functions later。

 But this does the job in 90% of the cases fairly well。So same thing。

 let's try the example that we had before， we had F of x， we have this loss function， F of x。

 and so we want the derivative of this loss function。

We want to take the gradient of this loss function， which is we set y equals to 0。05。

 So we take the derivative of 0。05 minus F of x squared。 So it's 2 times 0。

05 minus F of x times the gradient of F of x， D X。Okay。So the code would look something like this。

 where。All we've done is change it。To is change a gradient to include the gradient of the objective function。

And。So， if we actually calculate。The graph， if we actually do the graph again。

We see that if we take gradient descent， we start out 1。7。

 and we go down and we reach a value where x， where y is equal to 005。Okay。

So that's so that's the objective function。That's how objective function works。

 We don't necessarily have to always optimize for a particular function equal to 0。

 We optimize for a particular function that we want equal to something。Okay， so as you can imagine。

 this becomes relevant when we're discussing data， when we're trying to fit a model to a particular piece of data。

 this is where app becomes important。Does that make sense。All we need to do is。

Wrap the original function up in a objective function。 I。e。

 we wrap it up in a new function where this new function is。

Minimized when F of x matches some predefined value that we care about。Okay。

 and doing things like this allows us to optimize， allows us to use gradient descent to find the value of x where for which。

Y equals a particular value， in this case。O。All right。So， brief diversion。Maybe。Come on。 there we go。

So if we want to match multiple data values。We can simply change the loss function。Cha well， yeah。

 we call it you could call it the loss function also。

We could change it so that the loss function or the objective function is dependent on each one of the data values。

 So if we have multiple if we have multiple values for which we want y to be equal to。

We simply minimize the， we simply calculate the loss for each one of those values。Okay。

 and so for in this case， in the case of this single。The single function， single parameter。

 it doesn't make sense。 but if you have multiple parameters。If you have multiple parameters。

You want to optimize。 You want to average out those multiple parameters so that they match all your data as good as possible。

 And there will be conflicts。 But that's the idea behind machine learning is that you won't be able to。

Get every single， you won't be able to match every single data point。 correct， exactly。

 but you won't be able to minimize the loss in this case。

But the loss doesn't necessarily have to go to 0。 It could stay at some high value。

 It just has to go to some particular minimum。Which is what， is what gradient in descent does。

 It always tries to minimize the function。O。All right。So。So sorry about that。 That was that slide。

 This slide was bit of place， but。Back to the automatic differentiation。

The back proplication is simply we construct a simple computational graph of a function。

 and then we calculate out the derivative gradient rules to get the gradients and accumulate the results based versus the chain rule and。

😊，There we go。 There we go。 Now I'm back on track， so。We have a particular computation graph here。

Could anyone quickly tell me what， what function this is representing。We have X。

 So there's one to parameter input， and then。There are， well， there's one input here。 There's one x。

 and then there are a couple different parameters。So in this case， we have A， B and C parameters。

So let's say x is propagated W1 is simply equal to x。 It's just a fan out。 So this becomes x。

 So W2 sends outputs x squared。And then W3 outputs a times x squared。Okay。And then that goes to W 5。

 which has multiple inputs coming into it。 W 1 X， and it goes B， X， Okay， so B， X， it gets added to。

A X squared， okay， and then we add C to that all also。 So we get A X squared。Plus Bx plus C。

That is the function we have。Makes sense。And then。Well， we have this little bit at the end here。

We have。The law we have the objective function。 We have the particular data。

 We are trying to match another inputs。And then we pass it to W 7， where W 7 outputs， y minus。

This function， squared。So it output， So the total computation graph goes to this objective function to the computer。

 when we， when we tell pi torch， we want to minimize a particular function。We give it this function。

Right，The computer doesn't， doesn't know if we're giving it the actual function that we're trying to fit to piece of data or the loss function。

 It just knows that we get a function。 I want to find the set of values that make the function as small as possible。

Okay， and we use that。We use that by simply saying， okay。

 we wrap our function up into a new function and then we minimize this so that we could match this function to this particular output。

😊，Everyone with me there。O。So。We calculate the gradients like we did before。And namely。

What we're trying to do in this case， we have a particular input。And we're trying to match。

 and we're trying to fit this function to a particular output value。Okay， so really。

 what we want to do in this example is change the values of A A， B， and C so that。

Y is so that when x is equal to some value， it will。When we put it through the function， A X plus B。

 A squared plus B X plus C， when we put it through that function， we get out。Yhy， I， okay。

 So instead of trying to find the X that gives you a particular value。We have what x is。

 and we're trying to find the parameters of the function that give you a particular value。

So what we do here is simply optimize from the， from the from the loss function down to。

We optimize from the loss function。 We back propagate。

 We get the gradients for each of the for each of the functions here。

 So the law So the gradients for the loss function， we back propagate。 it's equal to1。

 we back propagate W 7， which is equal to two times the y minus the loss function。 That's there。

 and so on。 And so eventually we come up with。😊，The gradients。For a。

Hes negative two times W2 is X times Y minus。The function， A A X squared plus B， X plus C。

The gradient for C is equal to two times that loss function， not squared。And B。

 the gradient for B is 2 negative two times X times。The y minus the function。Okay。

 we just performed the same back propagation we did before。And what happens well。Now， we could。嗯，那么。

So we do the same batch propagation we did for before。 We have a set of parameters。 Do we define。

 We use the theta symbol to。To represent these set of parameters involved in a particular function。

 And we simply say that we want to optimize the set of parameters so that so therefore this we want to optimize the set of parameters and change them at every step of the grade and descent so that the loss between so that。

The loss between the two functions。There we go。So， that's。F of x is equal to y。

 I don't know why I didn't put that there。But we want to change the parameters in a way so that it becomes closer to a certain set of data points。

 We have a set of data points here。 We have we have the set of values that the functions at a particular parameter of a particular theta K give there。

 and then we change the parameters ever so slightly every step in order to get closer to the y data point。

So， for instance。If we look at the actual code here。Let's say we have a ground truth。Okay。

 we have a ground truth with where A is equal to 3。 B is equal to 2， and C is equal to one。 Okay。

 this will be our data set。This is our ground truth data set where， yeah， this is where。

 where we'll just calculate 20 points so that we have something that we could optimize to。Okay。

 and then。Let's try and see if we could recreate this function without using these values。

 Let's see if we could recreate this function， starting with initializing A， B and C to some random。

 to some random values。And then。Initializing them to some random values。

 This is just to record the values as， as the gradient ins occurs。 and then we'll calculate the。

And then we calculate the error。 and then we calculate the gradient for each of the functions。

Depending on the value of y。Okay， so remember here， y is a vector of data。

And we will calculate the error for each piece of data against whatever the current set of parameters gives us。

Okay， and then we change the set of parameters。Based on the gradients that we calculated for them。

Chas your say of parameters based on gradients we calculate for them。

And so after we do this 100 times， I'm guessing。100， oh no， editor。What did I say to， Oh， yeah。

100 times after we do this 10 times。We sort of see what the final guess we get is。

 And if we look at the graph。Doesn't allow me to。Oh exactly， me。Let me just。No， I could。

Everything's so tiny， yay， okay。No， no， okay。If we do this a thousand times。

 we start off with a function that doesn't match the data at all。But after a few iterations。

 we get a curve there that matches the function more。

 And then we get a bit more of a curve and a bit more of a curve and a bit more of a curve。

 until we get something that's pretty close。 Okay， And if we actually look at the mean squared error。

😊，For this function， we see that after 20。We， we see that that the error between the function that we start off with。

At the very start， when the A， B and C are just random numbers， we see that the error is very large。

 but then as we run gradient descent， especially around iteration 20。

 where you get a nice curve going。The air greatly decreases。

 And then if we keep running gradient descent， we get closer and closer to the ground truth values。

Does that makes sense。 So all we're doing very simple。 We wrapped up the original function。

 has some parameters。 We generated some sample data。 We generated some sample data。

 We wrapped up the original function in the。In the air， in the in the me squared error。

 and then we back propagated on the， then we back propagated on A， B and C。And so。No。There we go。

So this is even easier in pie toch。 This is even easier in p toch because you don't need to calculate the gradients itself。

 You could simply do the same thing。You could do the same thing。 Basically， you calculate the error。

And you simply calculate the mean squared error here， the loss function。

You're not even calculating the gradient for A， B and you're not calculating a gradient for A B And C。

 You're literally only calculating the loss。 And then you're calculating the backward gradient by simply saying loss up backward。

 You're calculating that gradient。 and for each of。A， B And C， you are simply finding the。

Gradients of a of B of C。 and then multiplying it by some learning rate and changing it like so。

 Okay， so we didn't even really need to do the back propagation ourselvesself。

 Pi torch is doing that for us， right， Pi torch is doing that for us。

 and we are just benefiting because pi torch says backward lost that because when we say lost that backward。

 Pi torch literally running that gradient that backward。That backward。Gient accumulation for us。

 And then all we need to do to find actual values of。

D of the derivative of the loss with respect to a is simply say a that gradient。

 And then we multiply that alpha。 And then we get the step for a。 And then we do。

 we visualize it the same we did。 like， so we have the actual， we have the actual function。

 ground truth data， and then the function slowly matches more and more。Okay。

 I don't know why it's getting cut off， but this is all visible in the notebook。

 if you want you take a look。Okay。Some just some points that。We wanted to。

Just some points that to emphasize， you need to turn requires a gradient on。 So when we。

 when we initialize X and A and B and C， you need to make sure the requires gradient is oh， not X。

 when we initialize。B， A， B and C， We want to make sure it requires gradient set to true so that the program knows。

 Yes， these functions will will need to calculate the gradient for these functions。

 That's why you should start creating the computation graph。

 Li when we initialize them And whenever we perform an operation with those with those variables。

 continue to update the computation graph。 That's all requires gra is doing。

 It's just telling a computer。 This will become important。 These parameters will become important。

 Please keep track of them。 All you're doing there。😊，嗯。😊，And then theres。

 there's a couple of little things out dataated。 that item gives you attribute gives you access to the actual value and the tensor。

 not the tensor itself。 Some of these are。Necessary from a technical sense。 But the reason why it's。

 there's just sort of。The reason why is to avoid certain outlier cases。 It's good practice。

 but you could get away with not using， for instance， you could get away with not using detachedump。

You torch。 no grad if you're not writing to the actual parameter value。

But these are just things to be aware of。 It's good practice。 But you guys could。

You guys could experiment with your own。 see what happens。 Allright， so last function。

 remember to remember the sigma function that has two parameters。😊。

B and tau that change the0 that change the inflection points and the and the shape of the sigmoid function。

That that change that changed the inflection point in the shape of the sigoid function。

 So we could do the same thing there。 We don't have to just work with paralas。

 We could literally generate some data points。 We want to fit。

Generate an initial guess of the parameters。Go through the back propagation process like so。

 Remember， we're doing the same thing that we did before。

 except F of x is now equal to sigma function and。All we're doing is。Literally。

 we're just computing loss of backwards。 The loss is literally y minus F of x squared。

 We're computing loss。 We're saying loss sub backwards torch。

 please compute the backward gradient for us。 and then we're altering B and tau to we're alter we're changing them by the learning rate and by their gradients。

 respective gradient。And then doing all of this gives us。A nice little fit。

 So we start off with something that doesn't match the curve at all。 I mean。

 it starts off at 0 and doesn't match the curve very much。 But after a couple iterations。

 we get something that matches the curve pretty much perfectly。 Okay。

 so play around with the learning rate。 Play around with the different parameters with the different functions。

 It's after doing this a couple times。 youll， you'll get the hang of it very quickly。 But yeah。

 that's it for today。😊，There we go。And so have a good weekend。 Home or2 is you Monday。

 And I guess I'll see you guys next week。😊，Thank you。Thank you。



![](img/25984a5c7e4e080ca5f00f900c30992a_4.png)

![](img/25984a5c7e4e080ca5f00f900c30992a_5.png)

![](img/25984a5c7e4e080ca5f00f900c30992a_6.png)