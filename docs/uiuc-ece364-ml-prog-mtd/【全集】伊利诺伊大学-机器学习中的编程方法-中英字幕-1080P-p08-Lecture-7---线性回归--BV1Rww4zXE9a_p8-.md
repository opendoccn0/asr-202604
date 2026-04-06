# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p08-Lecture-7---线性回归--BV1Rww4zXE9a_p8-

Allrry。Hello， okay。嗯。Right。All right。呃，不不不不。Sorry。Start， should we start， Why not。嗯。All right so。

Today。That's not relevant。For me right now。Okay， so today we have a little bit of a shorter light。

 So that should be nice ahead of the weekend。😊，We are going to start our discussion of linear regression。

 and specifically， I want to。Say this is a first lecture in linear regression。 So one。

And then we will。We will do a couple preamble preliminaryaries。s talk about linear regression。

 introduce it a bit。 and then next week on Tuesday。

 we will go a little deeper into linear regression and how you use it for classifications and what the limits of linear classifications are。

😊，Sound good。So， today。 I forgot to change this， well。Oh well。

 today you have lots of exciting things to go on。😊，Okay。

 now do you guys get a glimpse on in my lecture creation process。😊，Okay。

 so let's start off with the main idea behind linear regression。

And let's say we have the following graph。This is a couple little data points。

These are you have some data here and you have some data and you plot it out and you see， you know。

 it follows a pattern as hopefully most of your data follows。

 that would be horrifying if you plot it out。 It's all completely random。

 You see a bit of a pattern here。 So you have to， you want to create a model that predicts this data。

 right， So。A few bits of terminology。You have a couple outcomes。A couple outcomes also known as Taus。

That are all real numbers for covariates also known as inputs that are along the x axis。

 right so you have an input X and you have an output Y。 That's what the data tells you。

And or that's what you measured。 That's what you measured。 And it will plot it here。

 And you want to basically。Create a model that will give you a prediction， given the same inputs。So。

 of course。Depending on。Depending on what you're doing， I mean， depending on what you're doing。

 your data might not be perfect， this data doesn't look very perfect。

 it looks slightly it looks like there is some pattern。

 but does look like there's some randomum that's in here。So。

We need to figure out what the underlying system model is and what the parameters for this model are。

So the first choice we have to make is what model do we choose？And。Our choice for this lecture。

 given that the title of this lecture is linear regression。

 I think we could safely assume maybe a linear model， right so。So we have a graph。

 We assume a model that's something along the lines of y equals M X plus B。And then， you know。

 if you're anything like me， you're not even gonna bother writing a fitting script。

 You're just gonna try to put a bunch of lines overlay them on top of the graph and see what works well。

And in fact。You know， I mean， some some lines work better than others， you have some you have， well。

 you have flat line with the basically00 slope that doesn't seem to fit at all。 So positive slope。

 It seems to fit。 If the slope is too big， for instance，6 x。 that's not great。

 if the slope is too small， seems to diver Also somewhere around2 seems to be correct。

 and you have some。Oset， right， some linear offset。Namely B， That seems to be correct。Namely five。

 that seems to work fairly well。So。That's how we would do this manually， using our own。

Our own massive pattern recognition。Brains。But。The question。The questionest is。

 how do we communicate the best fit to a computer， How do we how do we have the computer find the best fit。

So。We're assuming a linear model， again。 there we go。I resume that。Assuming a linear model。

 And in this case， we're going to say y is a prediction and W is the weight or weights and B is the bias。

 So for right now for this lecture， we're going to assume a one dimensional input， I。

e X is just the scalar。 The next lecture， we're going to expand that to multiple dimensions and so on。

But for right now， let's keep things simple， we have one input X， and we want one output y。

We have two parameters， one is the slope， and other is this offset factor， this linear offset。

How do we。How do we。How do we measure how far or close one set of parameters is to the data。

And so before we go into， before we go too much further。

 let's just get a couple of database notation。Let's just get a little bit of notational info out of the way。

 namely that the points that we saw。Previously。These points right here。

This is what's known as our data set。This is what's known as our data set。

And the data set is simply a tuple of the inputs and output。Of a bunch of different measure points。

 Okay， and typically， the way we describe each particular point。

 each particular element in the data set is with this。With this superscript。Namely。

 the parentheses I。 that describes， okay， This is the zero theta the point。 This is the。

 this is the first theta point。 This is second theta point。 This is the I theta point。

 This is the I theta。Okay， makes sense。And you have， of course， and assuming you have N data points。

Also。The inputs。Is simply a bunch of real numbers。Yeah。

 it's always a bunch of real numbers of some particular dimension。

 So the number of input variables you have is a real number。 is's acombin of D real numbers。 Okay。

 so in this case， we're gonna use just one one dimension input。 So X。

 So the data is simply x is some real number。So again， the question is， given the unseen data X。

 how do we predict。Why。So。WeWe introduced this function last time， but it's always nice to introduce。

 It's always nice to refresh our memories。😊，Namely， we have a loss function。

 the least squared loss function that is or sorry， the yeah。

 the squared error loss function that's simply。Y minus t squared and。That's better。

And I'm including this one half factor。 I'm concluding the one half factor just because it'll make gradient calculations cleaner a bit later。

You know， if， if we take the derivative of the loss function， then this two comes down。

 And so instead of having a floating two constant and all our gradients。

 this two comes down and sort of cancels out with a one half that makes our calculations nicer and cleaner。

 And so I just included the one half， but it doesn't really affect anything， right， Remember。

 when we do when we do what we're doing when we want to match the when we want to match。

When we want a magic function to the data is we want to minimize the distance between the data。

 So it doesn't matter。 So， oh。Then maybe outll。然吗。There we。So we have a particular。

 So we have our data in blue dots， and we have our line guests。 We have some guests that we input。

 right， We'll start with a random soap and a random。Bs。And。

What we want to know is how far away the line the predicted values are from the actual measure values。

So what we do is that for every data point， we measured a distance from the points to the line。

That's pretty simple， right， That's our。Distance term right here， y minus T。

 That's the dashed line in red。Why'm on its team， And then we square it。 Why do we swear it。

 Because sometimes the distance is positive。 sometimes the distance is negative。 So in order to。

 I mean， we don't really care if the distance is positive or negative。

 we just want the distance to be as small as possible。 So it's a good idea just to square it。

 get things out， get things all in the even space。 get the loss completely positive in order to minimize it。

😊，And then。What we， and that what we do is calculate the loss for each one of these datas and。

Try to minimize it。And so back to the point about the one half factor。

 it makes things cleaner because itll cancel out the two when we take the gradient of the loss。

 but also its。It doesn't really affect anything， right。

 Minmizing one half X is the same as minimizing。X， right， It was still。

 X would still be equal to 0 in both cases。 So since we're。

 we don't really care about the absolute loss， value of the loss。

 The absolute loss doesn't really have any physical meaning。All we care about is minimizing the loss。

 So since we're all， since all we care about is minimizing things。

 Since all we care about is the relative value of the loss， we could multiply by any factor。

It won't really change things and doing good things this way makes our lives a little easier。

Does that make sense， yes。Easier for calculations。嗯。

And there's we're gonna go into different loss functions also。

 which we'll use eventually absolute values and stuff。嗯。Yeah， so。This is。

 this is a loss function that we start out with also， because like。

 it's very easy to calculate the gradients for this。U。It could get a little hair later down the line。

Which is why pi torch exists because some of the loss functions people use。

 you don't want to actually have to calculate it by hand。嗯。Okay。

 so depending on the values of the loss we choose， depending on the values of W and B， we choose。

 the loss can div significantly。 Actually， let me make these images a little bigger。

It's always a problem because on when I'm on the Jupiter notebook， when I open the Jupiter notebook。

 the maximum， the default。啊。Okay， fine。 don't do it。Don't be nice。All right， my computer wins。

So the point is。Depending on the values of W and B， we choose， the loss can differ significantly。

 So again， we remind ourselves that we had a previous graph where we just guessed a bunch of possible lines。

 So this blue line had a very small loss function because the distance from the blue line to any one of these data points is fairly small right。

 seems seems like a good middle of the road estimate。😊，Other things， for instance， this green line。

The distance between the green line and and these data pointss is kind of significant。

 especially towards the data points that have larger exits。So。The loss。So we have two variables。

We have two variables and we have two variables， W and B that can affect the loss。 So of course。

 the loss becomes a 3D plane and instead of plotting actual 3D surface plot， which is hard to be。

 we plot a contour plot a little easier to read and we just show that depending on the value of the slope。

And the。And the bias we gets a different loss amount。And so if we look at this。

 if we look at this gradient if we look at this loss function， the place where the loss is minimized。

 becomes fairly clear。 it's somewhere around here。 maybe not completely on B。

 There was a bit I generated that data set by adding some random noise to basically be。

 So so there is some， it's not completely dead on this line， it's probably around here。

 but this is about where the loss is minimized， then we got a bunch of other our other guesses。

 for instance， red which is close to be， but but it's still larger than the minimum loss。

 And if we look at it here。 we see that， yeah， this this line is sort of like B。 I mean。

 it has a very similar slope， it has a similar bias， but it's not quite right。 So that makes sense。

 this red line being being having a similar loss， but not quite。Small as B and also again。

 like we mentioned before is screenline。If we would have a huge loss and what we see right here is actually the loss value afford to green line is way out there。

Okay， so we have。A function。 We have a space。We have a， sorry， We have a parameter space。 Okay。

 this is what's referred to as a parameter space because。Well。

 we're evaluating loss with respect to all the possible parameters。Luckily， lucky for us。

 we only have two parameters at the current moment so we could visualize it easily once we get to。

 you know， thousands， millions of parameters。 I mean。

 we won't be able to graph that out cleanly anymore。But。Forward a moment while we're learning。

 you know， nice ways to visualize things。So。What do we know， What do we want to do from here？ Well。

 we have this parameter of space。And we have this parameter space that for any given set of parameters。

 for any given set of parameters， for instance， for zero， for slope of zero in a bias of zero。

 you get a particular loss。Right around 150。In this case， what we want to do。Is very simple。 We。

 we just want to find the values of M and B that minimize。That minimize this loss。

 We want to find this minima。Right。Going to find the point at which the gradients of the loss is equal to 0。

Makeense， oh， yes， please。Oh， good point。 Yes， the loss that's being plotted here is the summation of the loss of all the points。

 And I didn't put that here。 Oh， bad me。I should have， oh， no， it's cut off。 That's why。I was like。

 I swore I put it there。 Okay， yes， so we extend the loss function to be the loss for the summation of all the points。

 Thank you for catching that。 Thank you。 Yeah， so same same ideas here we have we have the loss function for an individual point。

 And then just for each particular points of we have end points for each particular point。

 we calculate the loss。 we add it together and we get the total loss the total loss of the of the of the current function of the predictive function with respect to the with respect to the data。

😊，And what's important here， we have the predicted value， y minus t。

 we could expand this out a bit and to be Wx plus b minus T and of course X is the inputs for each data points and this is a predictive value and this is the target。

I think of it as a ground truth value。是。T stands for Target。Y stands for the predictive value。

 Other notations。 I see a lot in literature are。 I see a lot of people using why underscore P for predictive value and Y underscore and just Y for target value。

 This is one of those things that notation is notoriously inconsistent。

 especially with with specifically with this Y T， Y， P， Y。I've seen even A and B。

 So there's no standard notation， but this is the one I'm using in this lecture。

 and hopefully you guys will be able to figure out。I figure it out another piece。Okay oh。

 other other important thing is in some paper right now， I'm using predictive value minus target。

 that'll give you the loss。 Other papers use target minus predictive value。But really。

 that doesn't make a difference， right， if you， if you multiply these two values by negative one。

 really， you're not doing anything because you're squaring them anyway。

 So that negative one factors out。O。Everyone with me。All right， yes， so。So， we have。Oh， see。

 I should assume that， O。Okay， so we have a bunch of guesses the guesses give us some particular loss value。

And we know， well， yeah， we know this is a convex。 We know linear。 Well， I'll tell you linear。

 I don't know if I've showed it last time。 I don't， I mean， we're not doing proof。

 So we know linear systems are convex functions。 Okay， so the beauty of a convex function。

 as we remember last time， is what is that it will optimize very well。

 That's really the beauty of it。 Most most most algorithms。😊。

Are optimized very well on convex functions， so。And convex functions always have one global minimum。

 that was the thing I wanted。Convict functionss always have one global minima， which is right here。

 So we got to find a way to get from any random guess down to the minimum there。Okay， makes sense。

Okay， so。This is our optimization problem。And we got to solve it。So let's solve this。And。

Let's start off， as we always do with lots of notation。Oh。

 I should have made it the fancy owl over there。 It's O。 So we have a loss function。 We have。

And this is the generalized loss function。 This will become relevant。

 especially next week when we talk about multidimensional linear regression。

 but we have a loss function where we have a bunch of where we have a bunch of weights times B。And。

 in fact。Let me write this out。We can say。Suming。Y is equal to W。1。X， oops， x 1。Plus。W 2。X 2 plus。

Well， that's。Plus， B。Okay， assuming a multi dimensional， assuming a multidisional linear regression。

 we have this particular loss function。Now， in our case， we only have one weight， which is nice。

 but writing this out。We have the each of the weights writing this out。 We get the loss function。

 We have the predictive value， minus the target value。 And then we want to get the。Actual。

And then we get the actual loss function， which is the sum of all the predictive weights。

 which is the sum of all these， all these。All these linear features。Plus。

 the bias minus the target for every single one of the data sets。 Okay。

 and so if we want to actually。Oh what enabled di， I don't know why that keeps coming up。

You want to actually do that。 and we just say the sum is equal to。W。Times x。呃。And， of course。

Forgot the。W times Xi。On the。Regress。O。So。Does that make sense？

We go from to multiple dimensions down to the one dimension we're using。 And now。What do we do， Well。

 what do we do last time， What do we do with this loss equation， Same thing we did with last time。

 we basically calculate the partial derivatives with respect to the parameters and solve for the parameters W and B。

Make sense。All right。 so let's do that。So。So。Let's simplify the linear equation。

And let's simplify it in a way that。Will help us later on。 Naly， we have two parameters， W， X and B。

But let's generalize this a bit because really， it would be very。

 very nice is to not have two different parameters we're constantly working about。

 working working about。 We would be nice to just sort of optimize for a single。😊，Variable， right。

 to derive with respect to a single variable to optimize for with respect to a single variable。 Okay。

 so instead of saying y equals w X plus B， let's say y is equal to w 1， x 1 plus w 0， x 0。

 where x 1 is the original data points and x 0 is 1。Okay。

 so doing this allows us to write Y is equal to W， X， where。W is equal to。W 1， W and the bias。

Who is equal to the W and the bias And x is equal to one and the actual parameter。Okay。

 so multiplying these two together gives us B plus。W excellent1， does that make sense？

This is the only little confusing step that you have to sort of tolerate。

 And then the rest of the the rest of the derivation becomes very simple。Okay。

 but I'm doing this because it makes the rest of the derivation a lot cleaner。

 And this is more what you see in literature in textbooks。

 So I want to get some consistency with other resources you see outside of class。Okay。

 you guys with me。 So we're rewriting this equation just in a simpler form。

 It's effectively same equation。 But instead of， instead of the， instead of。

Instead of having this bias parameter and a different so parameter and bias parameter， we have just。

Multiple multipleultip slopes。 and we just say the last value of x is one。X has two values， one。

 the actual data value and one， the actual just the value one。

 And so when you multiply these things together， you still get WX plus B。Allright。

 so we have the loss function as before。Namely。We have loss Y of T loss is a function of Y and T。

 and which is the sum for all the data points of the predictive value minus the target value squared。

And then。Lastly， we know y is simply the sum of all the W's times the respective x's minus the targets square。

O。So。Little bit of little bit of notations， but nothing too hard。

 And so if we do the partial derivative。Of this equation。

 if we actually take the partial iter of the of the collective loss Epsilon with respect to W， then。

We get。With respect to a particular function， we get。With respect to W， I should say。

 with respect to W。We get。Something very simple， right， We get the same， the same thing that we。

 we would expect to get in just normal calculus， namely。Collectly。

 all worth of respect to W is the sum of all of the actual value of x of J。 Oh， no， that was W of J。

 sorry。I keep going back and forth。That was obvious。 I was right。 the sum is the simply。The。

 you simply take use the chip。The derivative use the chain rule。 This two， this exponent2 comes down。

 cancels out this one half。 That's why the one half was there in the first place。

 And then we take the derivative with respect with respect to W J， which is simply x of J。

 So the total derivative。For each points。Becomes the。A， the target minus y。

 also known as the residual。 A lot of people call it the residual。At times the actual input。

And to some of that for all possible elements。O。Alright， so nice little clean function there。

 for the most part。嗯。And so。We have the partial derivatives of this function， like so。

 and when we expand it out， namely when we expand it y out。We get。Y is simply the dimensions。

 the number of dimensions of the linear function。 W J W is J times x of J for every data points。

For every， for every data point， right， this is just a number of dimensions。 And in this case。

 since we had， since we defined X as。X is x as one data point。

 There would be two dimensions for this。And so is some of those minus the target。

Then multiply by the rest of this would be the total loss function would be the would be the partial derivative of the total loss function。

Okay， and then。Doing a bit of organization。Like so。You could reorganize this whole expression。

You can reorganize， you can carry out the multiplication。You could carry you could oh。

 you could expand out the multiplication， you could multiply this term times the target。

 and this term times the actual equation y two gets。The the total。The partial derivative of， of， of。

 of the loss function with respect to a particular weight is equal to the number of dimensions times the number of data values of the of x times itself of x of J times x of J prime times Oj minus1 over n。

Xy J times the target。Okay， so not a hard equation。 It looks， It looks a lot more complex than it is。

 but。This gives us。Rraadian of the loss function。Right。So。

So it's very important that we got the gradient in this term。 We could have stopped here。

 And actually， well we， I'm gonna， I'm gonna come back。

 I'm gonna come back to this actual function and to this actual function here。

 But even if we stop here， we have the actual gradients。 and with the actual gradients。😊。

We could do a lot of nice stuff， right？ So how do we。

 how do we use the actual gradient of the loss function， Wella。

 given the last lecture was all about gradient descent and modifications。

 The gradient descent and all of that seems natural that we would just try to use gradient descent right。

 to you， to calculate the optimal value of。😊，Of the slope and bias。Just iteratively。Right。

 that would， that would be step 1。 I mean， why bother trying to get an analytic equation if you have gradient descent。

 So let's do that。Gradient descent is simply the idea behind gradient descent。 We have a weight。

 We have a parameter， and we adjust the parameter by having some learning。

 some learning rate and multiply and by the gradients。And in our case。

Just to keep things a little simple， I'm not going to go down that super complex equation。

 I'm going to go to simple equation， just calculate y minus the target。

 and that will be the gradient with respect to a particular weight times alpha okay。

So let's just test it out。 So let's look at our little bit of code。And so this part here， by the way。

 you guys I include the code because I really want you guys to mess around with it。

 please do this little part here is just to generate some the sample just to generate the sample data that I'm using through the lecture so not too important but。

Most important things is。We have inputs。 We have targets。 Okay， so the one thing I did。 Remember。

 I said that I want X not just to be a。I want X not just to be the dual input。

 I want to actually put a one there。 I want to actually put a one there for the。

 So that's all I'm doing here。 I am。I'm I'm creating a vector of ones and just appending it to the actual input vector。

 Okay， to get that matrix version of x。And then I initialize the slope and bias to two random numbers。

对。This is from our old。W，B。And I just， this is for， this is just information for tracking。 And so。

All I do here。Y is equal to M X plus B， so I know that the gradient is simply equal to the gradient minus sum alpha times 1 over n of the sum of all of the y's times x minus t or all of the sum of the y y minus T times x。

That's all we're doing there。It's， it's kind of nice to， use。

 it's kind of nice to use torch and have all that matrix math done for you， because， you know。

 you don't have to have some mas and for everywhere。 But I promise。

 if you wantna test that out and include and like do it the。😊。

Do it the brute forceway with lots of for loops and stuff。 I encourage you to do that。

But hopefully that makes sense。😊，And we're zeroing out the gradient。 And actually。

 the step isn't completely necessary。At least not for this case， sometimes it becomes necessary。

 but not right now， but still， it's nice to do it。And then we're just recording the we were recording the slope and bias values at every interval。

 and in this case， the iteration we're doing like 5，000 iteration。嗯。This is。

WellWe'll come back to why I chose that big given over。Okay，So。嗯。We ran the code。 I ran it already。

Okay， and we start out。With some initial guests。Come on。There we go。

Start out with some initial guests。 namely， start out biased is equal to 2。5。

 and the slope is equal to。Negative 06。 Yes， negative 。6。Negative 0。65。

 And then we the final guess is the bias is 5， and the slope is equal to 2 roughly。Which。

I think makes sense。So as you'll see， the way I generated the data。

The way I generated it I assumed I just assumed a true function of2 and5 for the slope and bias。

 and then I added some random noise to it， but I think because I added random noise to it。

 then it' sort of shifts the optimal function around a little bit because it's random and it's only 10 points so you're going to get a little bit of you're not gonna get dead on the average。

 So that's why you're getting a slope that's little above to in a slope that's a little above5。

But otherwise， the whole thing seems to be working well， right？😊，Yeah。

 and so this is using the manually。The manually calculated。The manually calculated gradients now。

What's the beauty of pietorrch， The beauty of pietorrch is that。

We don't have to manually calculate the gradients。 And so I also modified this slightly。原么。Yep。

 speaking， do we even need to really calculate the gradient。 So this is basically the same code。

But the only difference here。Is in the for loop。Where。There we go。

 where we don't even bother calculating the gradients。

 we just calculate all the errors and we just do the loss function directly。Right。

So remember what we did in this step oh， maybe I should go over， we for the two parameters， W。

 we simply initialize them to some random numbers， but also we input we set the variable that it requires the gradient equal to true。

RightThat's the most important thing。 That's how you tell。 That's how you tell Python thats。

That you want to calculate the gradient later。We do some calculations， and we literally， this is。

The target， minus。M X plus B， I reversed that a little bit。

 I could have done the M X plus B minus target。 doesn't really matter。

 And then I calculated the loss， which is simply sum of the error squared over n。Same thing。

 And then I simply ask Pi Twrch to calculate， to back propagate and calculate the gradients。

And then when I wanted to find new values for M And B， I just said Al is。 I mean， a W is equal to。

Alpha is equal to W minus alpha times the gradient。Okay， and。B literally gets if we do it out。

 if we run the code。There we go。If we run the code， we get roughly the same values。

 not exactly the same， I could run it for more iterations， but why bother the point is made。

We got somewhere along the lines of 2。0 I think last time it was 2。05。 now we're getting 2。04。

 roughly the same with also a bias of 5。6。 and again， if we check the actual line。

 we see that the line starts out at nothing that pretty much completely wrong。

What was the initial guess。 Oh， the initial guess was the slope was negative。 Y。

 slope was negative and the bias was also negative。 So we come we get a。

 we start out with a line that's initially wrong。 That's completely wrong。

 And then through multiple iterations。We go towards a line that's more in line with the data。

It's pretty much being on。And as we see， they're they loss。The mean squared error。

Continues to decrease with every iteration。First greatly， first suddenly。

 and then sort of exponentially。嗯。Makes sense。What else， what else is there to say for this。 Oh。

 before I move on， and maybe I'll mess with this a little bit。

Why did I choose such a large number of iterations？What's the alternative。

Instead of doing a ton like doing a ton of iterations， what's the alternative。To， yeah。

 what's the alternative to just。Thousands of iterations。I mean。

 this is like this this doesn't this doesn't tax my computer at all。

 So thousands of iterations doesn't bother me。 But assuming that this did。

 assuming that it each iteration was costly。 I there another option。

To make this to keep the number of iterations sort of small。Yeah， the learning rate， right。

 So let's try to make the learning rate a little larger。Let's just make multiply by 10。And。

There you go。Oh， torch。I still don't understand why the first time you load torch， it takes so long。

Yeah， and something breaks。Why is it doing this？Why， when we learn。

 why when the learning rate is large， does the whole thing kind of break down。Yeah， it's just。

 it's just， it's unstable， right， So same thing we saw last lecture。And also。

 there was sort of hints of that。 There was hints of that previously。 If we jump back sort of slides。

 I'll keep。I'll restore this。IfWe jump back a lot of slides。Yep， to these。Where was the contour map。

 I had it， oh。If we jump back to sort of size， we sort of saw a hint of this， namely that。

The principal aes were uneven。 right It's a very， very slim ellipse。 So because of that。

 you're pretty much guaranteed。 if you raise the learning too much。

 you're guaranteed unstable behavior， especially with a fixed learning rate like I was doing。

 And so we learned ways to counteract that。Assuming I was less of a lazy programmer。

 How would I counteract， And I still， and still wanted to。And I still wanted to。

And I still wanted to have fewer iterations。 So I wanted to make the learning rate larger。

But is there a way that I can make the learning rate larger， but have less iterations。

 but still keep it stable？Here， please。Yeah， so you could adjust the step size。

 You could adjust this step size。 You can make the learning。 Okay， so I should it specify。

 So I could if I make the learning name larger initially， but adjust the step size using。😊。

mean Euros condition。 that's an option。 Also， you could use momentum， right。

 That's probably what most people would do。 in this case。 They would use momentum。

 And so momentum would help stabilize things a lot， even with the fixed of learning， right， but。😊。

You know， this is just a proof of concept。 There are always optimizations to make。Okay。So。Sorry。

 zoomed in。 There we go。 Alright， so that's how we use the gradient descent。

 That's how we use gradients。 That's how we use gradient descent to calculate the optimal。

The optimal solution to the data。 There is one of the nice things about linear。

 about linear regression is that we have more than gradient descent available to us。 Naly。

 there is actually a close form matrix solution to the optimal to the optimal equation so。😊。

Remember that expression we came up with before， this is literally just reformulating the derivative with respect with respect to the partial derivative of the loss function with respect to the parameters with respect to the parameters。

This is that formula we came up with before。What's nice about this is that this。

 we could transform into a matrix form to get a very clean closed form solution to the weights to the to the parameters。

 namely。😊，We can simply this term right here is simply x transpose times x。 This is x times x， right？

 So if we want， if since we are simply multiplying x times x， we could simply do that。 matrices。

 right， We don't need the summation。 We could do simply a matrix multiplication and get the same effect here by doing x transpose times x。

 So this covers the two summations times W。Okay， so this is our expression here。

 We could rewrite this whole thing as x prime x transpose times x times W。Minus。

X transpose times the target。All right， that's all we're doing here。

 We have we're multiplying each value of the input。Each value of the input times the target。

That's all we're doing there。And we have to set that equal to 0 because the minima occurs when the partial derivative is equal to 0。

Okay， so knowing that。Having this function。Oh， and we get rid of this。

 And this one over n turn falls apart because we set this equal to 0。

 and we multiply both sides by n。So knowing that， we have a very clean literal equation for。

We have a little very clean little equation for W， right， because we know all the values of x。

 all the x values in the data。 We know all the targets in the data set。

 So really the only unknown in this expression is W。 So in order to get W。

 we simply move this over to the other side to get this expression。

 And then in order to get rid of these two， we simply multiply。😊。

The left side of both of both sides of equality by x transpose times x to the negative one。

And then doing this， we get W is equal to x transpose x to the negative one times x to the transpose times x transpose of T of the target。

Okay， so。I mean。You know， when you first see this， you could trust me。But I wouldn't trust me。

 I could say anything right now。 You shouldn'。 You shouldn't。 You shouldn't necessarily trust me。

 We should test it out。 So we could test it out。 And in fact， if we test it out， like like， so。

If we test it out and we literally have X， which is all the 10 points。 we have the true we have the。

Not ground truth， targets。We have the targets like so generated using the same seed as before。

 we have， so we have the this is a vector， this is a vector。 And so we again， we want the bias。

 we want to know the bias we。Add the ones to the bias。 We had， we add。

We add the ones andend have a ones column for we have a ones column for it to account for the bias then append that to the X inputs。

Okay， to get the full vector。 and then all we do is say w is equal to the inverse of x transpose times x times x transpose times t。

Matrix multiply all of them。 And if we do all of that。And actually， this was。

 I just left this in for debugging。And if we do all of that， we see that the bias is equal to 5。96。

 and the actual slope is equal to。切。And that is the absolute optimal。This。

 that's the absolute optimal。Parameterters for。The function for the y equals M X function that describes the data set we have。

Okay， so it seems to work pretty well because again， the。

 the data set we calculated was using a slope of  two and a bias of 5。

 And we added it in some noise so we can't expect it to always to be dead on two or dead on five。

 And in fact， that seems pretty reasonable。It seemsms reusable， approximately correct。

 if we include the noise。嗯。O。Makes sense。So everything works out。 So， I mean。

 so the real key is that the amazing thing about linear regression。

 about linear systems is that you could solve for to optimal values exactly。 This is how， you know。

 before gradient descent was everywhere， before。😊，Well， everyone's I mean。

 gradient descent has been around for decades。 I mean， pretty much since the dawn of computing。

 But before like machine learning was everywhere， you know。

 when you had when we had to do regression analysis in our physics class when I had to do it like 20 years ago regression analysis by having a bunch of data that we collected and then having to plot a line when we did this in matlab。

 you know，'t Matlab didn't do gradient descent right when it's trying to fit a straight line。

 it doesn't do gradient descent even when it's trying to fit a parabol line doesn't do gradient descent。

 it simply does this equation， this optimal equation。 And bam， it gets the optimal value。😊。

And that's the beauty of linear regressiong， is that linear systems are easy to solve for。In a way。

 nonlinear systems are not easy to solve for。嗯。So， knowing that。Knowing why we had a matrix solution。

Why do we do the gradient In decent？ Why do we even bother with gradient In decent。

I that one to hang for him。Yeah， please， Koby。な？Yeah， exactly。

 So gradient in descent the beauty of gradient in descent is it's applicable to a wide variety systems。

 right， And even as we saw last time， gradient in descent even works。😊，Fairly well。

 And it doesn't always work。 But it works fairly well for even nonconvex systems。

 And that's not 100%。 We'll you'll see examples of that。 But for the most part。

 that's the beauty of it。 great in descent is robust。

 And I think one of the things that it's hard to is easy to forget with computing is that robustness matters a lot。

 One of the reason why， I mean， across the street and not to disparage。

 But across the street every professor that is in electrical engineering has come across some new some new device that is so much better than Mos that that uses less energy and is faster and whatever as mos。

 right these papers are are everywhere。 my PhD topic was on one such device。 Now。

 the reasons MoFs have。😊，Be basically revolutionize everything and are pretty much going to stay pretty much a stableple computing。

 robustness。 voltage。 the idea of voltage is robust currents are not robust。

 currents have noise voltage to a robust。 Sam thing with computers。

 The most popular algorithms that we use are the most robust algorithms， gradient descent。

 These specialized algorithms are wonderful， especially if you're writing a research paper。

 is's like nice to have algorithm that solves a particular problem and more time。 But there is。

 but communicating these algorithms to more people to a wider audience has costs and making and having checks and balances that says。

 okay， if a system is exactly like this， then I could use the special algorithm。

's that's a lot to program。 and really robust algorithms sort of win today day over time。

 So that's why gradient descent is wonderful。😊，And， you know， linear regression seems pretty great。

 But again， why bother with anything else， And we bother with other things because not all data will be linear。

 In fact， most data is nonlinear in the modern world。 So that's something we'll discuss next week。

Okay， and I think it's a good place then。Alright， have a good weekend， guys。 Oh。

 last minute questions。 No， okay， have a good weekend， guys。 And don't forget。

 homework 3 is Zoom Monday。 And there might be a delay on homework 4。

 There's a little bit of a technical issue， but I'll post on piazza， if there is， thanks。😊。



![](img/50628284c307380569416cabe97f812b_1.png)

![](img/50628284c307380569416cabe97f812b_2.png)