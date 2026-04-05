# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p09-Lecture-8---线性分类--BV1Rww4zXE9a_p9-

Okay。All right。Allright， so。Cold day today， but thank you guys for braving the cold and coming here。

 so。We are going to continue our discussion of linear regression。嗯。Scusion of linear regression。

Namely， we're going to discuss multi parametermeter regression， polynomial regression。

And regularization。And then that will round us out next。On Thursday。

 we'll start on logistic regression。And。Yeah， and then I'll cover all the basic regressions。

 and then we'll get some more exciting stuff。Okay， so。So。Ha。😊，One day。

Then I wish they made a spell check for Ju notebooks。 Well， they probably do。 I should see if I can。

嗯。Okay， so。Let's， let's begin linear classification 2。

 Let's begin with multi parameter linear regression， okay so。Last lecture。

 we discussed a lot of linear regression stuff。嗯。I my bike working？Yeah， okay。

 sounding a little word from up here。 But okay yeah， so last lecture。

 we discussed a bunch of linear regression stuff。 but mostly we kept our we kept our discussion limited to single slope parameter。

 single bias parameter。 right So this is this is referred to as simple linear regression。

 simple as in you have a single， I mean， it's a single line It's up explanatory， right。

 So we could have multiple different types of linear regression， specifically。

 we could have multiple parameters， which we fit for。 to get a single value。

 So this is called multiple linear regression。😊，The naming scheme is very clever， isn't it？So。

What so what do we do with multiple linear aggression。 Well。

 we treat this pretty much the same as we treated。Simple linear regression， right，Luckily。

 the way we define things last time we define things in a way that's easily generalizable。う。

So we have a biasster or， I， or this could also be written as M0 times x。X0 to the0。

 or m0 times x to1。At times 1。 And then we have a slope。Term times the first parameter。

 a slope term times a second parameter， a slope times term times the third parameter。

So looking at this encode code。Let's say we have a 2D。

So all of this is just flavor to generate some synthetic data set。 We don't need to really do that。

But let's say we want to fit a 22D series of code， namely。

 we want to fit a plane to a particular data set。What do we do， Well， we have two parameters。

 So we need a W2 and a W1 valve。 We need the B valve。 So we have a particular set of parameters。

 which we， which we want to。Go down the gradients up。

And then we have and then we have a particular set of gras we want to go down to gradient enough。

 This requires us to turn the gradients tracking， turn a gradient tracking on for pythor。

 Remember that。And then we do pretty much the same thing as we did last time we have the ground truth values。

 the truth values， which is this is just the synthetic data set plus some noise。

 We have the ground truth values minus the actual minus the parameters times minus the inputs times the parameters。

 Then we do the mean squared loss。And then we propagate their gradient backwards。

 and then we modify the gradient by some learning rate， again。

 we're using very simple standard gradient descent。And we're clearing the gradients there。And then。

We log the information。 And so。If we。Zoom out bits。So。



![](img/29e8f9b37193c5470dc704d970de254b_1.png)

We start off with some random points along the 2D plane。W1 and W2。Are here。 These are W1。

 W2 are here。 These are the parameters。 There is some bias value， of course。

 but these are the two parameters we're concerned about。 These are the two inputs。 sorry。

 the two inputs， X1 and x2。And so we start off with a plane that's pretty much close to 0。

 I've actually found that if you use。

![](img/29e8f9b37193c5470dc704d970de254b_3.png)

Going back up here。One of the little tricks I found， if you use MP random that normal。

 it gives you a value that's usually very close to 0。

 which makes sense because I'm setting the mean to be 0 so。



![](img/29e8f9b37193c5470dc704d970de254b_5.png)

![](img/29e8f9b37193c5470dc704d970de254b_6.png)

So we have a plane that's very close to a flat plane。 And then after several iterations。



![](img/29e8f9b37193c5470dc704d970de254b_8.png)

After 50 iterations， it goes closer to the points and closer。



![](img/29e8f9b37193c5470dc704d970de254b_10.png)

![](img/29e8f9b37193c5470dc704d970de254b_11.png)

And closer。And closer。 So after 500 iterations， this plane looks pretty much dead on to describe the synthetic data set。

 Now， knowing we had， we generated a synthetic data set。



![](img/29e8f9b37193c5470dc704d970de254b_13.png)

Let's see we could refer to the values or the values of this synthetic data set。1。3， true them2。

 yeah，1，3，3。 So if we look at the actual。Actual。Values we get。



![](img/29e8f9b37193c5470dc704d970de254b_15.png)

We gets a final guess that's closer to 13。2。 Okay， and that's only because we're adding some random noise that biases the data set one way or the other because we have a limited number of points and so。

You know， we don't get exactly what we get with the synthetic data set。

 but we guess something that's very close， especially with the slopes。嗯。Yeah， and this is， this is。

 this is a far cry from the initial guests， which was。I don't know。 Ne 。5， negative 2， negative 5。

 negative 。2 negative。Does that make sense？So literally， we're doing exactly what we did with。

The simple regression， we're just doing it with more parameters。So。That works， right， so。

What's interesting here。Is that。Well。嗯，我。哦对。What's interesting here is that。Literally， the same。

The same matrix solution that we derived for the optimal fitting parameters from time for the simple regression。

 that same matrix solution still works here and we're going to come back to this matrix solution more in this lecture。

 but I just wanted to point out that we could still do the same matrix solution as we did last time。

 it's just the only difference is that now instead of。Now， x， instead of being a2 by。Now。

 instead of only having a column for W0 and W1， now x has a column for W 0， W1 and W2。

And so X is slightly larger。 And but all of that is accounted for。 So if you do the same matrix math。

 you get the optimal values， which is fairly close to what you get over here。



![](img/29e8f9b37193c5470dc704d970de254b_17.png)

We created this。Okay， so。That's kind of cool， isn't it？

That we don't actually need gradient thiscent to do linear regression。 We really， only， we。

 we really only need this little。Term。This literal。Matrix solution。 and we could get a multi。

 we could get a multi parameter gradient。 We could get to the optimal fitting parameters for a multi。

For a multi。multi input linear model。I think that's kind of neat， right？嗯。Yeah， oh， this was just。

This was just me。A coding。Yesterday。Oh man， so。

![](img/29e8f9b37193c5470dc704d970de254b_19.png)

With all that， With all that。One might， one might question ask。

 why not we do just do linear regression for everything， right？



![](img/29e8f9b37193c5470dc704d970de254b_21.png)

Why don't we just do linear regression for everything and。Let me fix the formatt。干嘛。There we go。

You deserve your own side Ali。Allright， so。Question is， if linear regression， we have。 it works。

 At least it' has been working for our synthetic data sets。It works for a lot of data sets actually。

 it works for a lot of data sets。The question is， why don't we linearly regress pretty much everything。

 I mean， especially if we have an analytic solution， right， that's kind of the。

Nice thing about this is that we have a pure analytic solution that。For for a fitting model。

 which isnt， which is not that common， right？ So why don't we do that。

 So let's look at a more complex data set。 And let's look at a real world data set。

 I want to introduce sort of using real world data。A bit because eventually。

 you're gonna have to use them so。嗯。So one of the neat things about Python well。

 one of the neat things about。Well， yeah， Python is that you have all sorts of libraries。AndMainly。

 you have the S theci can't learn library that has a whole bunch of data sets preloaded with it。

 So it makes loading some of these data sets very easy and so。With the。SK learn data sets。

 this is one of the， this is like a classic data set。 There's a classic California housing data set。

That basically gives you。The how， the housing prices of California homes。

 I think this is from years and years ago。 I think probably in the 90s。 it was created。

 I think I'm pretty sure it was created in the 90s， roughly 20020。

Enries and it gives you the price of California housing given a bunch of parameters。



![](img/29e8f9b37193c5470dc704d970de254b_23.png)

Now， it gives you。The house value， given the median income。Given the house age。



![](img/29e8f9b37193c5470dc704d970de254b_25.png)

Give in the average number of rooms。Average number of bedrooms。



![](img/29e8f9b37193c5470dc704d970de254b_27.png)

Population that the population density， should say that the house is in， the average occupancyancy。

 latitude， longitude gives you a bunch of little factors and so you could play around with it。



![](img/29e8f9b37193c5470dc704d970de254b_29.png)

![](img/29e8f9b37193c5470dc704d970de254b_30.png)

And actually evaluate how much a house weigh back。嗯。way back in。In the 90s was。

 So for some of these things。

![](img/29e8f9b37193c5470dc704d970de254b_32.png)

It does seem like linear regressiong might work， right？ So especially for median income。

 which kind of makes sense。 median with median income， the median house values seems to， I mean。

 there's a huge variance。 There's a huge variance here。

 but the median but the median house value does seem to average to range linearly with the median house value。

 which makes sense， right， richer people get bigger houses。 And really， I mean。

 the standard piece of advice。 I think people give you is that your home your mortgage shouldn't exceed more than 30% of your of your income。

 so。😊，I mean， that is a linear function。

![](img/29e8f9b37193c5470dc704d970de254b_34.png)

嗯。So that would make sense。 Now， there are other factors that seemingly have no real， have no real。

Pattern， namely houseage。Average number of rooms。

![](img/29e8f9b37193c5470dc704d970de254b_36.png)

Average number of bedrooms。

![](img/29e8f9b37193c5470dc704d970de254b_38.png)

Population， average occupancy occupancyancy。

![](img/29e8f9b37193c5470dc704d970de254b_40.png)

Latitude， longitude。This is by far the dumbest parameter that they collected。

 I don't know why they collected this parameter because this because guess guess guess what the does anyone want to look up the the the latitude and longitude of San Diego。



![](img/29e8f9b37193c5470dc704d970de254b_42.png)

Look it up on Air a real play。I looked this up last night。Oh yeah。Where is it， Yeah， please。

32 negative 117 so like right there yeah so this will correspond and right there so this would correspond to like the San Diego I mean I spent summer in San Diego so this corresponds to a city proper and this corresponds to the areas north of the city that all the good companies are in like broadcom and everything。

 all the rich people are there and the same thing here。San Diego， slightly north。So。

So that that so San Diegos there。 And of course， these two big spikes correspond to San Francisco Bay Area。

So really， latitude and longitude don't really tell you anything in trying to fit a linear。

 trying to fit a linear model to these parameters iss actually pretty terrible。

 The gradients are horrible。 in this case。 I'll show you guys what I attempted。 It wasn't successful。

 but。I will show you regardless。 So I did the same I did the same gradient descent。Does let me。

Go pass Okay， whatever。 doing the same gradient descent。 you have initial guesses。

 You have a multiparameter model。 and usually when you and usually when we do the gradient of sense。

 you get some values。 But of course， in this case， you get some absurd numbers like negative E to the negative  E to the E to the 27。

 and you get not a number。 this happens when basically integers and flows overflow。

 you just the gradient doesn't work。 when you try to fit the data when you try to fit the data to a linear model。

 the gradients become absurd and you end up getting。Garbage。And it sort of makes sense because this。

 none of most of these things are not linear。Most of these things are not linear。 They're barely。

 I mean， these things aren't linear。 This only thing that might be linear is the first metric。

 which is medium income， which granted。Is the first metric。

Right there that actually does sort of work。 Oh， no， Yeah， point5 median income。

 the house value is 05， which actually makes a good amount of sense， I mean。Yeah。

 it actually makes a good amount of sense。 The rest of these are absolute garbage。

 especially the latitude and laitude。Values， which makes sense。 So linear models aren't always。

 linear models aren't always appropriate。 And most of life is not linear， especially。

Especially when you're gathering stupid variables like this。 So play around with this data set。

 I'd be interested to see if you guys could figure out a good fitting model。😊，For this。 Well。

 there are plenty of different fitting models online。 You could look up some research papers， but。

But。对以。But the the major point of all of this is to say that linear regression models aren't always perfect。

 So what do we do， How do we， We don't want to lose。We really don't want to lose。

Like sort of the analytic solution。 We don't want to even lose like the linear fitting model， right。

 even if we didn't have the analytic solution。 and we had this， we had gradient descent。

 It still works well， The gradient descent， right， We just want to be able to fit more。



![](img/29e8f9b37193c5470dc704d970de254b_44.png)

Robust models， more complex models to the data。 So in that case， what do we do。



![](img/29e8f9b37193c5470dc704d970de254b_46.png)

There we go。That case， what do we do， We look at something that's not linear。 Naly， we look at。

Polynomial opening。Okay， so。Let's go back to our synthetic data。

 We could leave California behind us for a couple lectures。

 rear these synthetic these wellknown data sets will come back。

 we come back to we'll come back interview， but for now we could go on to go on to we'll just have good working examples for ourselves and let's have a synthetic data set。

 which is。Something like this， right， now， looking at this data。Looking at this。

A linear motto might not be the best here。Right， I mean， this doesn't look very linear。

 We could probably fit a line that goes something like this。Or something like this， oh。

 maybe that will be a good better fit。But。It won't be ideal。 Why it's because。

We being an intelligent human beings， having the nice little pattern recognition engine in our brain。

 We could see that。This。Is it working， This is more like probably the of what the data is describing。

 right？So。Subscribing some polynomial function。But。So is' describing some polynomial function。

 So the question is can we fit a polynomial function to this data？Oh， the linear model。

 So this is the optimal linear model。Again。Not ideal。 It's not horrible， actually， given。

 given all the terrible models we've seen， the terrible fits I've seen。

 not the worst fit in the world， but it's not optimal， right。So what do we do in this case？Well。

 we think about the last couple lectures。 We've fitted way more complex models than linear those linear models to the data。

 So I guess we'll just have to do that again。Aimly。A complex polynomial。

Its simply the combination of a bunch of powers of X。So if we can combine。Comine。

Linear functions together。Why not。Combinine polynomial functions together also。So let's see。

 let's try to do that。So we do this。 So doing So combining combining polynomial functions together or combining any comp or any number of functions together is what is done using what we know as a feature map。

 So what does this remind you of this， this little vector of polynomials。

You've seen an abstraction of this before in one of the lectures。Yeahは、とさ。Yeah， yeah。 Whoa， I mean。

 basically， when we were all doing all the matrix calculus， right。

 we had I was telling you guys that let's suppose we have a function that is a vector of functions。

 And then we do all the derivatives and all that matrix calculus。 Well。

 this is sort of what it was all for。 Well， not all for。

 But this is one of the one of the reasons it was for。 one of the reasons why we did all of that。

 because we we can we basically have this concept of a feature map。

 And all the feature map is is the combination of a bunch of different functions。

 And so with polynomials with polynomial fitting。 The feature map is simply a combination of a bunch of polynomials。

 like so。😊，And then。We can simply make the regression model。The parameters。Defiing parameters。

That we will modify and optimize for times the featureture map。Okay。And。

Doing this allows a lot of things that we did in the previous lecture and in the。

 in the previous lecture to remain the same。 And we're gonna come to that in a minute。

 But let's just look at how the feature map would work。 Namely， we have a one。

 Now we have a one input system。😊，And we have a feature map。

Like if we have a one input system and a one output system。And so let's define our。

 let's define our feature map again。 This is， again， just to generate the synthetic data right here。

 So let's。Yeah， okay。So。Let's define a particular order。Let's say order3， which means that we have a。

We have all polynomials up to and including execute。And let's simply say that。The fits。

It's simply a bunch of the inputs， a bunch of inputs， a bunch of weight inputs times。

So the zero weight input， this is a bias plus weight1 times x to1。Plus， weight2 times x2 to 2。

 plus weight 3 times x2 to 3。Okay， this is literally just the polynomial fit。

 I just wrote it a bit generally， because。Just to make the code a little bit more generalizable for later for our discussion later。

And so we have a gradient， we have a bunch of weights， a gradients。

 which we need one weight for every polynomial plus the bias。 right？ So we need so for。Order 3， I。e。

 we need to wait for x to 3。 We need to wait for x to square。 We need to wait for x。

 and we need to wait for just by term。So we need order plus one weights。

And of course will set the gradient equal to true， telling Pis scores。

 keep track of this variable and any functions that work off this variable。嗯。And then also。

 we do the same thing that we did before we calculate y。

 which is simply the sum of the weight times the x to the I for all I in。0 to order。

And then we calculate the error between the predicted value and the actual target value。

 which is our synthetic theta， and we calculate the squared loss。Okay。That。Okay， and。

And to do the update step， instead of doing the update。

 instead of doing the update as WGD equals negative alpha times WGD， we simply do。

We simply do WGD is equal to WGD。Plus， the velocity。

 where the velocity is equal to the momentum times the previous velocity。Yep。

 the momentum at times the previous velocity plus WGD times out。Okay， now。One important thing。

 maybe I should， maybe one side note， I want to take here。Why didn't I do this？Lastity， and。And plus。

Or minus。呃 for。Yeah， I'm I got。I'm going to comment these out again， before I forget。

Because it does break the code。 But why did I do this？Why did I go through and do all of these。

 do all of this。Yes， please。Yes， okay， good， good。Parick。 Yes， okay just want to make sure。 Yeah。

 So Patrick。 I mean， clearly， you've been messing with pietorrch a lot。

 So I think you've run into this。 So this is like one of the one of the big new big mistakes everyone at some point makes when they heard learn Pi torch is that when we do this what we're doing is basically allocating new memory。

 new like a new data structure。 like when we were doing this part， allocates a new data structure。

 And then we're assigning that new data structures to WGD， which isn't the worst thing in the world。

 But when we allocate the new data structure。 we're not turning on。😊，The gradient requires true。 And。

 in fact， the new data structure is separate than the previous data structure。 right。

 So if we do this， pi torch。 So if we do this after one in iteration， basically。

The WGD that we allocated here that we turned to gradient off for。

 that sort of goes out into the ether and sort of disappears。 and therefore。And。

 and Pi To basically complains that you can't do that。 So when you want to。

 when you want to actually。Updates a particular value。

When you want to update a particular value with a gradients over a for loop。

 you have to use all in place operations。which is why I used all in place operations here a little annoying。

 but that is that is why you have to do that and that's also why the Torch NN library exists because that will take a lot of this hassle the optimizers will take a lot of this hassle away from you。

Basically optimize your code so that you don't have to do everything in it。Just a nice little side。

 I wanted to point that out because those of you that are experimenting with this already。

You might might run into that issue。Anyway。So。So this time around。

 so we're doing the same thing where cal mean squared loss。We're calculating loss。 We're we're。

 we're assigning the loss equal to the gradient。 We're calculating gradient of the loss。

 And then we're modifying the， we're modifying the fitting parameters According to that loss。

 times the learning parameter。 And in this particular case。

 I did do the momentum method for the gradient for the gradients。It was very。

 It took a lot of time to get this code to work。 The more complicated the models。

 the less cooperative， cooperative。Simple， the less cooperative Py towards because， well。

 it's not really piy towardsch is fault is math。 math is， the real villainer。

 But the more complicated models， the more complicated your learning function。

 your update functions have to be。 So that's why if， if you did。

 if I did just the standard or WGD minus plus alpha WGD， it would not work。

 It would not conver very well。But anyway， good thing we have the momentum method it because。

We update the gradients， and we get some。Final guesses。 Okay， so looking at before the true。

 the true。The true， the underlying function was。Negative was 。25， negative 。5， negative 10 and 20。

F the parameters。 And if we actually go through this process。We get。25。Negative 。47。

 very close to negative 。5。Negative10。05， very close to negative 10。23。78， very close。

20 or was it 25， either way， very close。嗯。It was 20， okay， so。So it was 23。 So so a few off the 23。嗯。

So works pretty well， I think。And also， if we actually plot out the regression function。

 you see the line that the model gets， the actual function that the gradient regresss to and the data points。

 and I think everything is pretty much spot on。没。Probably a better fit than the than the ground truth model that we had previously。

 thanks to the variation of the noise that we input into the synthetic data。Makes sense。Okay， good。

So。I think that's kind of neat。That， you know， the same thing， brain and descent is pretty robust。

 although again。You probably need the velocity you need the momentum a bit to stabilize it。

 I just get tired of constantly writing that。 So I always try to do this simple approach first。嗯。O。嗯。

Why。Okay。There we go。Okay， so。What's more， what' I always find interesting is just viewing how the function changes over time。

 So again， we could view how the functions changes over time over the。

 I think I put it for 200000 iterations。 Again， it's the more complex model。

 the harder it is to get it to converge。 Well， But that's。

 that's what we learned last time with our discussion of primal optimization。

 working with the gradients becomes more difficult。More uneven the principal axes become。

 which is very true in this case。The principal axes become very are uneven because oh。Because。

We have one value that's 20， another value that's 10， another value that's 0。05。

 all those principal axes。Just from that， the principal axes of the different dimensions are uneven。

 so it makes convergence a little more difficult。嗯。Yeah， but again， as we see。

 the function starts off at just a random guess。 And this is pretty much just。I mean。

 x cubes plus x squared plus。Plus， x plus。One， I think that's this is roughly the values there。

 It's just a， it's just a。Normal， third degree polynonomial， standard， third degree polynomial。

 And then as we iterate on it， it slowly gets the height curve。

 It slowly updates the X x parameter and the x squared parameter to get this rise and dip。

 this humpback。And then you obtain the final results like stuff。

Kind of needs to see the curve evolving over time。嗯。All of that make sense？Okay， so。

What's nice about the， what's nice about polynomials。

 the polynomial fitting is that we could still get a matrix solution to the polynomial fit。😊，And。

The key to realize is that。This isn't really。 We didn't really do anything different than the linear regression case than the multiparameter linear regression case。

喂。Had the same matrices。 But we just defined it a slightly different way。

 So let's go through and define the define the polynomial function as a series of matrices， namely。

We have。A particular polynomial function here。 we have y equals the fitting parameter times 1。

 this is basically the by speed times M1 times x to 1 times M2 times x to 2。

 M3 times x2 to 3 all the way up to M N times x to the N。And。As we know， X is independent variable。

 Y is a dependent variable and M。And0 through M1 and M and and are the coefficients of the regression model。

W are you being know。Oh， I know why。There we go。嗯。So article efficiency is the regression model。

 And so we could redefine the system。As。A model for each data point， namely data point1。

Y1 is equal to one。X， x squared that all the way to X M times M。M1， M2， M M。 Oh， this should be。

It should be。I screw。Something up。Yes， yeah。Oh。Next one。Yeah。I think I I I double check this one。

 especially。 Oh， well。So we have y 1 is equal to1 x 1， x squared all of this multiplied by M 0。

 M1 M2 add up to M N。 So the major thing is we take。All of this。And then so1 gets multiplied by M 0。

 X 1 gets multiplied by M1。 X2 gets multiplied， or X1 squared gets multiplied by M2。

that gives us this function here。 and we say that's equal to data 01。Same thing， data  point2。

 same thing， data point3， all of this down to data point N。And this。

 we rewrite this as y is equal to M times x， right， same thing as we did before。

 except the one difference here is that before we would have1 x 1， x2， x 3， x 4， x 5， x 6。

 x 7 over here， instead of all of that， we're just doing one。😊，X1， x1 squared， x1， Q， X 1，2 to 4。

 etc ce。So instead of x 2， x 3， we're just doing x x squared x cubed， et cetera， etc cetera。Okay and。

Yeah， so X 2 in this case is effect， effectively x squared。So we define this matrix like and follows。

 and then we do a similar optimization that like we did before， namely。

 we want to calculate the loss， so we want to calculate the minimum arguments for W where the ground truth minus y squared is minimized some of all these data points is minimized。

Then， we。Can I we。Rewrite this a little bit more。 Y is of4 is equal to x times W then。

We could rewrite this in terms of matrices， get rid of the summation sign。

 basically t minus x times W squared。 We want the argument of that。 Then we expand out the squared。

 So we simply take the transpose times the normal vector of all of this。And then again。

 we we expand out this whole， this whole term， and we get。These matrices here， this expression here。

 it ground truth。Tranpose times the ground truth minus the ground truth。

 transpose times x transpose W minus W transpose X ground truth plus W transpose X， X transpose W。

So this is all just the basic math we're doing。 And then we want to find the minimum。

 we want to find where where we want to find the point which where the loss is minimized。

 So we basically take the gradient of the loss and set it equal to 0。

And doing that with respect to the weight W， of course， and in doing that， we get。

This whole thing disappears。 This is not a function of W。

 We get this term stays because this because it's like a linear term。 It's like a A X。

 the derivative of A X with birth respect X。 You just get rid of the X， and you keep the。

Con you keep the scalar。 So we're keeping the scalar here。 Sam thing for this。

Keeping the scalar and same thing here， except here we get a factor of two because W is in this twice。

 Okay， effectivelyect， we have W squared。 Yes， please。イエダビュー。Okay， good。 you could。

 You could actually keep the W here。 You could actually write this as W X X transpose to。 It。

 It would give you the same result。 Yeah， matrix math。

 you can do multiple ways to get the same result， but it does work out。😊，Yeah， but。Good。

 good question， though。 You could do either。 And， in fact。

 this formulation is slightly different than the formulation that we did last time the lecture。

 and this slightly different than the formulation in code。 And I'll point that out when I get to it。

 but。😊，You could flip around the transposers and get the same thing。嗯。And so we get rid of this term。

 we modify these terms to take the derivative。 And so we're left with an expression that's equal to0 of we're left with this expression that's equal to 0。

 do we do a bit of annagling。 We combine these two terms。 We move it to the other side。

 and then we multiply both sides by X x transpose to the negative one。😊，To the negative one。

There we go。And then。We get the matrix solution to 4 W as x transpose x to the negative1 times oh。

 we get the matrix solution to W as x x transpose to the negative1 times x times the ground truth。

And this is actually slightly different than the formulation we got last lecture， namely。

 we last lecture， we said x transpose sense x is in negative1 times x transpose times t。Times。Ti。

And so it is different， but it's also pretty much the same because the transpos。

 the X transpos are just flipped around and flipping them around and doing this consistently gives you。

The same value。Does that make sense。嗯。It's kind of neat that all of this works out。

 As long as you're consistent the matrix math will work out。 Its it's multiplying the。

 it's like multiplying the whole thing by one。Or， or putting it。

 Or I should say it's like making the exponent to the one。 But， oh， in this case， I think the。

 the dimensions of W will be transposed。But really。

 that doesn't really matter tos Ptorch P toch figuress out way， which is always nice。

Speaking of pie torch。We could do literally that in pi torsch instead of doing the whole gradient descent。

We just had the order and we calculate， we calculate x， namely， we calculate this x。

Mattrix by saying X is initially first column is all once。Then， next column is all。X2 to1。

Second column is x squared。 Third column is。X cubes all we're doing here is basically starting out with a column of ones。

 then adding a column x's， then adding a column of x squares。

 then adding a column of x cubes to keep our formulation in line with how we formulated the problem here。

So we have that little bit of code to properly formulate the X matrix。

 We don't really need to do anything to T and。Yeah。

 and we have everything we need to calculate the optimal W。

 namely the inverse of x transpose x times x transpose times T。And if we actually。Ploot that out。

 We get a particular tensor。 that's 025， negative 0。54， negative 10。28。

 This is different than what the gradient descent gave us。

 I think gradient de same gave gave us something different， especially for the bias。

 I think the bias is somewhere around 24。 This is around 28。But this is the optimal points。

 the optimal analytic point。 And actually， if we plot it out， we see that， yeah。

 this does look pretty optimal。I mean， we can't really。Judged by just looking at it like， oh。

 that's optimal。 We don't really know just by picture if something is mathematically optimal。

 but given that the picture looks pretty good and that we we've we've calculated out this matrix solution。

😊，We've reasoned out this matrix solution from here。It's free， it's pretty convincing that， yep。

 we have the optimalim formulation there。Makes sense。So。

That matrix solution also works for polynomial fitting。I think that's interesting。

What's more interesting is that we could do it for more than X cubes。

 We could do it for many different degrees of polynomial， namely。We could do it since there are。

10 points，1，2，3，4，5，6，7，8，9，10。 This actually got cut off。 The equation here got cut off。

 There is an x to a9 term。 There is a bias term。 There is a y equals term。Here。

 but the title got cut off a it。 But as you see， if you have， you can always fit a order。

N-1 polynomial2 a data of size N。Perfect。All right， like you could。

 because it's like a system of linear equations。 You have a system of you have a， you have。

10 data points。 and you have 10 unknowns。 So doing that。

 you could fit a function perfectly to the data， but。This is what we would refer to as a overfi。

 Do we believe the ground truth data， the underlying model behind this data to look like this。

Probably not。 All right。 This is just demo。 This is just the computer doing what the computer does。

 which is doing what we ask the two to absurd levels of conciseness。And。

And so we have to pretty much。A lot of human intuition has to come into play here。

 which is we have to determine how complex the model should be for a particular data set。

And work from。Does that make sense。Yeah， but the code is there。

 You could try fitting you could try fitting models of difference difference。嗯。Oh。

 you could try fitting models of difference。 what is it orders。 Yeah。

 you can try fitting models of different orders to the data， see what the models come out to。

 You could try using different data again， by just modifying different data by modifying this X difference。

And different order and differentnomial polynomials by just modifying this parameter to see what you get。

 kind of fun。嗯。And it was very hard to get working。 So I hope you guys enjoy play around with。Okay。

 so。So。That's good。 That's polynomial regression， basically the same as linear regression。

 except we just have to modify the X per X matrix a little bit， as we showed。And then， of course。

 we could combine polynomial regression with multi variable regression。 That might be a good。

That would have been a good homework problem if we didn't already write the homework。 But。

 but we could also， we could also combine those two things together using it just a bit of help that way。

嗯。Okay， all that makes sense。Alright， so last part of lecture， regularization。

 So let's look at some more synthetic data。 Naly， let's look at this synthetic data model here。

And if we look at the synthetic data。为。Have。Was。Ptty， was's pretty， pretty consistent line。

 If we were just to draw a line here。We would probably。Do something like so。

Probably be pretty close to。Something x equals negative 1。 I mean， Y equals negative x。

 something like that， because we have。X is， x is y is negative 10 at x equals 10。

 and y is 10 at y is 10 at x equals negative 10。 So the true fit line。

 or maybe the ground truth thin， as we would see it as human beings with great pattern recognition。

 brains is probably somewhere around y equals negative x。But we have noise in our data。

 We have noise in our data。Specifically， We have two big jumps and variables here， and the computer。

Likes to consider all data is equal。 It doesn't consider outliers。

 We're not actually calculating outliers or anything yet。 or're just calculating。

 We're just have this big jumps and the computer is trying to fit everything。

 And because it's trying to fit everything。 It's do， it's just。

Making is just increasing the bias to sort of minimize the loss between。These points here。

 im it to the loss between the line and these points here。开。

So not great for a multitudeude of reasons。 The biggest reason is that。Usually when we try to。

 when were trying to fit machine learning model， when we're trying to fit machine。

 when we're trying to fit models to data， we've gone through the step of。

Making the data largely consistent。 So in this case， largely even， right。

 One of the best things we learned from primal optimization is that if the loss is。

 if the principal axes for the loss are uneven versus the parameters。Then。Then。

Then gradient descent doesn't work that well。So of course。

One of the best things that you could do to make the principal aes more even is just to scale。

The scale， the。Scale the parameters。That would make the that would make the loss instead of an ellipse。

 It would make it more circular。So we could sort of do that here。 The loss。

 the loss function for the underlying function is more circular because the underlying function is y equals negative x plus 1。

So that's a pretty circular loss function because the parameters， M and B are roughly equal。

 They're on the same order magnitude， too。Unfortunately， because of these two noise。

 the computer tried the， the computer made the made the parameter for B significantly larger than the parameter for it。

Okay， we don't want that。 Let's say we knew that our parameters are roughly。Are roughly equal。

 And we won't want the computer to skew the fit towards one parameter or the another。Okay， so。

Stopping the computer from skeing the skewing the from skeing for favoring different parameters。

 from skewing the the fit to one parameter or other is what's known as regularization。Okay。

 a regularization works with linear regression very well。

 which is why we're discussing it in this slide。So。



![](img/29e8f9b37193c5470dc704d970de254b_48.png)

Regularization is simply the idea。Its simply the idea that is simply the idea that we can encourage the model to normalize parameters。

 to minimize。And two normalized parameters。To minimize one parameter getting pulled a particular way。

 to minimize one parameter be basically becoming solely responsible for the output。

 for the predicted output。And so in order to do this。

We have there is multiple different types of regularization。

 but the most common one that we're going to talk about in this lecture， well。

 not the most common one， but the most basic one is what's known as L2 regularization and what L2 regularization is is simply a penalty term in the loss function where this lambda is a fitting term。

 but basically we take the square of all the weights and sum them up and just add them to the loss term。

So what does this do？This。Basically tells the， tells the loss function that if one of the weights is significantly greater。

 then that will cause。This square turns to blow up。 and that'll increase the loss function。

 And remember what we're trying to do always do。 We're trying to minimize the loss function。

 We're trying to make the loss function as small as possible。

 So if we're trying to make the loss function as small as possible。This is a bad thing。

 We want all the weights to be as small as possible。As small as possible。

 And we don't want one weight to be huge and one weight to be small。

 because even though that one weight， that's one small weight won't do much。

 that one huge weight will do it will scale polynomially。Okay， and so。Our goal。

 So the computer has this new loss function， and the computer's goal is simply to look。



![](img/29e8f9b37193c5470dc704d970de254b_50.png)

对。To look at these two losses and try to find the weight to the minimum here and also to try to find the weight to the minimum there and find the point at which the minimum of these two matches。

嘿。Namely， another way to visualize this is that if we overlay the two losses on top of each other。

This is the L2。 the blue is the L2 loss function that's very circular that makes sense because the contribution from each one of those parameters is equal with the L2 loss。

And we have the linear loss。Function to the data that is ellipsoidal。 again。

 because we know the slope has more of a significant impact than on the loss and。The device。

We want to find the law。 The computer has a point， has a computer has a loss。

 and it wants to find its way to the minima， both to this L 2 minima and to this L 1 minima。 Now。

 we can't do both。It can't find。 It can't go to the L2 mini because then it'll increase the linear minimum because then it will increase the linear loss。

 It cant find it cant go to the linear loss to this point here， You see these red contours。

 This is the linear gradient can't go all the way here because then the L2 loss is increased to a point。

 So it has to find a medium point。 It has to find a particular contour。Where。Where the L 2。

Loss matches the linear loss。 And basically at this point， the computer is pulled two ways。

 It both wants to go。 it both can minimize the loss by going to L2。

 It can minimize the loss by going towards the linear minima。 But if it does either。

 it'll increase the overall loss because again， it's the the whole loss function is mean squared error。

Right， so going one way going one way increases the loss for one more than it decreases the loss。

Okay， so visualizing it this way。 hopefully it's clear why this is known as ridge regression。

 You're trying to find a particular ridge。So you have this ridge here， contour here。

 you have this contour here。And right where it meets， right where those two contours meet。

 that's the ridge that you're trying to find your way to。 That's the minimum point。

 That's the new minimum point of the whole function。Okay， so。In this case。So in this case。

 what do we do， Well， we could do the same we could do the same gradient descent algorithm and get the loss there。

Or。Another thing we could do is do the matrix solution again。So。What do we do in this case。

 We simply have a new loss function。 We have。Y minus X W squared。 And then we have the gradient loss。

 We have the。We have the L2 regularization loss， the regularization penalty， I should say。

And so we take the gradient。 We set the gradient equal to 0。Get rid of the two constants。

 We get rid of the two terms。 We have this lambda times W term。 And again， remember。

 this lambda term is the fitting parameter。 And so we go through this math。

We go through this math like so。 And we get eventually。

 we get to a point where we see that W is equal to。X transfer is x plus。The plus the lambda times。

 this is the identity matrix inverse plus x transpose y。That is our new loss。And so。

That's all well and good， but let's see how it works if we test it out if we actually test this out。

 namely， if we construct our x column like so basically in this order。

 we have just a order one function and we're just so basically we have ones a column of ones and then a column of just x's。

 we have a new lambda parameter， which is we're sending it to zero now。

 So if we do the matrix multiplication a solution， we get the following figure。

Which is the same as what we saw before。 That's good。 That's our control。 Lata is equal to 0。

 So we have no L 2 regularization loss。 So we have no L2 regularization loss。

 So we don't need to really。So nothing changes。 So the good news is the matrix solution that we've developed with the regularization。

 it works as if lambda is equal to 0。 Now， if we make lambda equal to 10。😊，No。No， wait a minute。

Wait a minute。 I know what's going on。Is the polynomial to string function。There we go。Got to。

Run that all。 There we go。Yep。嗯。Go back。There we go。Now， if we make lambda equal to 10。

 we see the line go more towards the other values here。We see if we make it equal to。

Let's just make it equal to 50。Os。What happened here， I don't even know what happened。Yeah。嗯。

Let's just make lambda equal to 50。Then we get something that's pretty much bang on these other。

 these other values。That's bay on the vote values， and we've minimized the effect of the spike。So。

We haven't completely eliminated the expect of the spike that data that these are pretty much outliers。

 So the only way to minimize the effect of these is to pretty much get rid of them by doing some outlier computational which we'll discuss later in the course。

But the regularization helps because it is basically forcing these parameters to be smaller。

 to be more equal to each other and to be smaller in general。Right。

 because the L two regularization loss penals large brilliant parameters now。That's great。

The only issue is that if you go two nuts with this。You go two nuts with this。

Then you get a situation where you're basically just forcing that you're just having the L2 regularization。

Become the primary component of the loss。And what happens there？

 If the L2 regularization is a primary component of the loss， then you just get。A flat line。Right。

 so that's not ideal either。In fact， it's very much not ideal， so。Just some things to think about。

 So L2 regularization is useful， especially， especially useful in Bi。

In multivariate linear regression， assuming you format your data so that so that everything is scaled。

Fairly consistently with respect to each other， L2 regularization is very important there if you take the Andrew N course on Coursera。

 he has a good data set with L2 regularization。That， that highlights its importance。

 It's a little involved， though， not good for。But。嗯。But anyway。

 but you but it's useful in a variety of contexts。 and what's more important。

 I think that the most important thing that I wanted to put across is that modifying the loss function of bits。

Like， so still allows you to get a closed form solution for。

The optimal weights of linear regressiong。 really， that's the beauty of linear regression is this closed form solution that you don't need to do gradient thecent way。

嗯。And so。Some things to remember。Something to remember a lot。Okay， so。

 so that about covers Ureization。 I think that's it for today。

 We're going discuss logistic regression next time。 And yeah， stay warm。 I'll see you on Thursday。



![](img/29e8f9b37193c5470dc704d970de254b_52.png)

![](img/29e8f9b37193c5470dc704d970de254b_53.png)