# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p11-Lecture-10---多分类逻辑回归--BV1Rww4zXE9a_p11-

Okay。Okay， yeah， sorry， sorry about the delay， guys。 I ran into a tech shoe with the website。

It' not letting me。 It's not letting me push to the repo， so。

I didn't get a chance to upload the slides， but I'm gonna。

I'm going I fix it right when I get back to my office。After lecture。Keep， keep your。 So， yeah。

 So for now， let's work off the left work off the projection。 And then if you have any questions。

I promise the size will be up in the next couple hours after the lecture。Okay。

 so last time we left off with。With。What did we do last time？We started with linear regression。

 we talked about support vector machines。So the type of support vector machines we talked about I should have clarified last time we were specifically talking about soft margin SMs。

 basically。Basically SDMs that could operate on data that isn't necessarily linearly separable。

 that's in contrast to hard margin SEMs， which has just a slightly different loss function。

 but requires separability。So。That's all well and good。

 Then we finished the lecture with logistic regression。 And so today。

We're going to talk a bit more about logistic regression。

 We're going to sort of go back over cost functions。And then。And then we will get into multi class。

Classification， and then。Yeah， that'll be， that'll be a good set points。 And then we。

 and then the next couple， and then the next two lectures after this will be discussing sort of the。

ToP towards specific libraries and how to more effectively write the write the optimizers or the optimization and regression algorithms that we've been talking about for the last couple weeks。

Allright， so so that is our plan for today。Yeah。So binary loss， binary cost functions。

 Let's do a brief review of what we've learned。And。Oops。So just a just a bit of data。

 we have a bunch of we have a data set and we have a bunch of and we have a bunch of labels。

 Okay so with the binary case specifically there are labels are of the form01。

 but later in this lecture， we're going to have multiple labels basically C labels but for now let' let's consider if our labels are either positive or negative。

 That's the words we used last time， and it's either labeled with0 or 1 or we could label label everything with negative 1 and1 right depends on what we're trying to do。

 depends on the cost functions we're trying to implement okay。So how do we。

 how do we build a classifier to。How do we be able to classifier we' basically classify a data set to be trained on the data set and classify future labels。

The first thing we discussed was linear regressionggress。 We have a。Vure regression model。Y equals。

WT W Y equals some slow parameters times x x is one or more data parameters， and we have some bias。

 And so we have a actual we have a linear function here。

We classify by assuming that there's some sort of threshold i。e。 the threshold is either one2。

 or some people just remember last time we were saying that the threshold could be zero and we were just concerned about the sign of the y variable either way。

 whatever you want to set your threshold is fine because this threshold automatically gets absorbed into the bias anyway。

As you train。So we have that linear regression model and then what we do is we use a particular loss function。

 in this case， the squared error loss function named for the fact that we're taking the error。

 basically the difference between the predicted classification Y and the actual label and we're squaring it。

So if the model， for instance， predicts a value， predicts a label of1 or even like 0。

8 and the actual the actual classification is also one。

 then that loss is going to be kind of small it to be very close together。

 which is exactly what we want， but on the other hand， if the model predicts， for instance， a one。

 and the actual true， the true label is a0， or if it's a negative one either way。

 the loss will be fake。Right。So we want the loss function to reflect that when the。

Model and the targets are aligned。 We want the loss function to be small。

 When the model and targets are not aligned， we want the loss function to be big。Right。

 and then this will help us because then we can minimize the loss function by changing the values of by changing the values of W。

 right， That's what we want so。The least squared loss at least the squared error sorry。

 the squared error loss function does this well。And for simple data sets， this works very well。 Now。

 the problem with this was， of course， that this linear model isn't really classification model。

 It's just it's just a line， right， It's just a line that gets fitted to some data。

 So what happens is that the data itself is not linear。 The data itself has two possible values。

 It has some。It has some negative values， and it has some positive values。 So when you have a line。

So we have a line trying to fit basically a two level。A step function。

 You're not going to get an optimal。 you're not going get an optimal fit。 and specifically。

 four values that the line is very confidently predicting positively， For instance。

 this large residual actually screws the monolo， right it forces it forces the slopes to get shallower。

 and that's not what you want， right， ideally， and especially in this case。

 we want the slope to be like this。Perfectly vertical， right， We want a clear separation。

But that's not what a linear model does。 A linear model gets fitted to the data， All the data。

 So the data at the end causes a large residual， as does the data， the data the data。

 the data at the end causes a large residual and just messes with the fit。Okay， so。

Linear model is good for a lot of applications， but it's also not so good for a lot of applications。

 And classification is one of those things that might not be so。So。

Confidence is poisoned to to linear regression。 So what do we do now。

 We went on to the logistic function。Okay， so。As we saw in the example here。

 there's no real reason to predict values outside of 0 and 1 or outside of negative 1 in1。

 whichever one you're using for labels。So if we just need to predict values between 0 and1。

 we should have a function that。Just。Stays within0 and1。

So that's the whole point of this sigmoid function here。Or the logistic function， sigmoidto well。

 or whatever name you choose to use。The soidal function basically states that。If。

That you have that basically， if you have a large， what this is called， if you have a large Z。

Z in this case， is also what's known referred to as a loit。Just a logical bit。 That's where it comes。

 That's where that word comes from。If Z is very large， then it means this value will be small。

If z is very large， enemy means this value will be very small， and then sigma will equal 1。Right。

 which makes sense。 If Z is very small。Closer to 0。 And it means that this value will get very large。

 and then sigma will be。Will be closer to zero。So。That's the idea behind the sigma function that you have。

 basically a。Step。Can I make this bigger。whatever。So that's the idea， oh， no。

 this is the loss function， sorry。That's the idea behind。 So I didn't plot the sigma function。

 but you guys know how it looks。嗯。That's the idea behind the sigma function that basically you have a step that goes from 0 when the parameter is when the。

 when the parameter or I。e logic is small， and then it goes to one when the logic is large， right。

 So you have a nice little step function there。 The actual logic itself。Is a linear function？Okay。

And then of course， we have this y， which is equal to this sigma of Z。

 and this y will give us the actual classification。And the classification is between zero and1。

 so we don't need to have any thresholds or anything like that there。So。Good， so that's good。

 So we have this nice little sigma function。And the question really is， how do we fit it。

How do we alter it， How do we get it to fit the data， So we didn't go over this last time。

 But for the sake of completeness， I wanted to emphasize why we didn't this last time。

 which is that really， the natural thing to do。In this case。

 what would be to use squared error again， right， Why shouldn't we use squared error Last time we did。

What we did cross entropy， although I didn't call it by that name。 I will in a second。

 but this but let's say， let's take a step back from what we did last time and say。

 why don't we just use the squared error function like last time， basically y is equal to or y。

 which is the sigma function is why the error is equal to the sigma function minus the target。

 So the target could be one， The target could be0， whatever。

 But why don't we just use that as the squared error。So。Let's actually plot this loss function。

So if we plot this loss function， let's assume that the target is one。Yes， okay， good。

I want to get those equations there。Okay， let's assume that this target is one。 I mean， yeah。

 let's assume the target is one。 The target classification is one。And plot the loss function。

 So what is this loss function doing， Basically， we have a。We have， if。Let me， let me rephrase this。

 If Z is very small。IfZ is very small， close like a very small negative。 Then what does that mean。

 I mean， sigma is going be close to 0。And then， the target is one。So sigma， the target is one。

 so the total loss will be on the order of one times1 squared times 05， which is around 05。

Then as sigma gets larger。Basically goes from 0 to one。 This air gets smaller。This is one。

 This goes from 0 to 1。 So as as sigma gets larger， this error becomes smaller。

 So you go from 05 down to 0 for the loss。Okay， so when Z， when that logic is very large。

Sigma Z becomes 1， and then1-1 is no error。 So you go down to 0。

So you have a nice little reverse sigma function for the， for the。A the air。Okay。

 so on this basis this it doesn't seem like a bad thing。This does not seem like a bad thing。

 Basically， that you have a nice， large。 I mean， you have a nice continuous function。

 It is differentiable， so。That's good there。So we could do this squared to error loss。

 There's nothing。Theoretically stopping you from doing to swear error loss。

There is a practical issue。Could anyone see the practical issue。Yeah， please。Yeah， yeah。

 that's exactly。 That's exactly correct。 Basically， let's say that the misclassification is huge。

 right， Let's say that the target is one， But for whatever reason。

 like we we initialize this randomly。 Let's say we initialize this randomly to to a point where the logic for this value of x is comes out to like negative 10 or something。

 negative 10， negative 100 right， something very negative。 So what happens。 We have the loss squared。

 and we're somewhere around here for the least squared。 Okay， Okay， that's okay。

 we have we want we have a loss that's non optimal， which is okay。😊，But what's not okay is that now。

 what do we do and what do we do when we want to train a model。

 we take the gradients and adjust the weight based off the gradient。Right。

 but the issue is here is that the gradient is nearly 0 here。Right。

 so if you're super confidently wrong。If you， if the model is super confident， but it's also wrong。

 then that means it will dig in further。It's like a real life version of politics。So。That's not good。

It would be very hard to overcome this， and so this isn't impossible to overcome。😊。

I don't want to make it seem like you absolutely can never solve this issue。Right。But。

It's gonna be a tough one。 Okay， you would have to play。

 You would have to basically play around with some very advanced， very advanced。

Very events step size。Step size， dynamic step size algorithms， right。

 You could possibly make this work。If you use a lot of very advanced step size algorithms or optimization algorithms。

But。Really， what's the point what's the point of that if you're going through how just to make this work。

 well maybe the loss function you're using isn't great right at a certain point you have to look at your you have to look and be like if I have to go through and use unbelievably complex optimizer to optimize this loss function。

 maybe the issue is a loss function， right？😊，So this， by the way， there is a term for this。

 is the term for this is that the loss function order learning algorithm does not have a strong gradient signal。

 basically that if you are confidently wrong， that if you are very wrong。

 that the gradient is not very responsive to to your error。嗯。So。What did we do。

 So what should we do in this case， Well， in this case。

 what we should do is go to a different loss function， Okay， so。We did something different。 Okay。

 so we did what we， what I'm now telling you is known as cross entropy loss。Okay。Basically。

 we know y could be between 011。Okay。And so because y is between 0 and 1。The big leap in assumption。

 Okay， there is no real mathematical， empirical proof for why this is correct or anything like that。

 but。Because we have sort of a distribution that goes from 0 to 1。 I mean。

 that's pretty much looks like a cumulative distribution function。

 So why don't we just call it a probability。Right。So。If this is so， we could estimate that。

We could estimate this as a probability distribution that this particular target is equal to one or a particular target is equal to 0。

Okay， so。What we do。In this case， is look at if the target。Is equal to one， right。

 The probability that that the target is equal to one is equal to y。 But also。

 we take the log of y because the log of y， as we saw last time。

 it makes the math just work out better。😊，Okay， it makes math work out better when you have a bunch of different data points that you want to compare。

Okay， this doesn't change anything。 minimizing， minimizing y versus minimizing log of y should give you the same parameters for W either way。

So。If if the target is equal to one， then we simply say that the probability。

 that the target is equal to one， the probability is basically just equal to y or log of y。So if Z。

 if this logic is very large。Again， if this logicite is very large， if C is very large。

This term goes to 0， and this term goes to one， right。 So if the model。

Pdicts so if the model is very confident。So if the model predicts a large Z。

 then it's basically saying， I'm very confident that this data label is。

 this data label has its target equal to one。Okay， which is what we want， right。

 We want the model to correspond to， we want the probability to correspond to that to the model being correct。

 right， We don't want the probability to correspond that to。The data point。Being one or 0。

 We want the probability to correspond to the data points being correct， to the model being correct。

 Okay， so that's why we break up these two cases。This corresponds to data point is 1 or 0。

We want this。 We want this， however， corresponds to the data points being correct。

 assuming the target is equal to one。And also， we could do the reverse。

 assuming the target is equal to 0。Again， we would assume if the model is correct for the target equal to 0。

 then we want we would want this value to be very small。 We want that logic to be negative， ideally。

 largely like negative。 So in that case。In that case， we take one minus this probability。

And that corresponds to if the model the to the probability that the model。

To the probability that the model is correct， assuming that the target is equal to 0。Okay。

So this is what's known as the cross entropy loss。 Basically。

 you're taking the probabilities of the model being correct for different data value， data labels。

Okay， so we could do a whole bunch of things there。 We could do a whole bunch of things。

From here at this point， which we did last lecture。

 And I I don't I don't think we need to go through it again。 But the major。

 the major point is that we could a generalized form of the cross entropy loss is simply negative T。

Negative this target times log y。Minus or net plus negative of this target，1 minus C。

Times log of1 minus y。That's the binary cross entropy loss。The generalized form。 And you don't this。

 this works for multiple different， like， this works for all sorts of different。

All sorts of different functions， but it's most commonly seen with sigmoidal functions because sigma actually does differentiate very well。

Yes。Why is there no。Oh， there should be A Z。 Oh， thank you。Yeah， yeah， yeah。

 They definitely should be easy。 Thank you for catching that。I don't know where it disappeared to。

 Yeah， good。Wow， it's amazing how you could like your mind fills in sort of these things， okay。😊。

So if we actually look at this loss in this case。We see something more interesting， namely。Thats。

If t is equal to one， we have two losses pretty much。

 We have the loss for when the true label is equal to  one。

 and we have the loss for when the label is equal to 0。 Okay， so if the true label is equal to one。

The loss， basically it goes very large。 if Z is very negative， that makes sense。 as we've said。

 or as I've said， the Z being very negative correspond to and not all believing the label is negative。

 right， which is bad。 So we want the loss to be large。But。

If the log Z is very positive and the true label is one， then the loss is going to be nearly 0。

 which， again， is what we want。The Z， the logic being very positive means that the model believes the label is positive。

 which。It is， so we want the loss to be zero。Okay。Same thing in reverse for if the true label is 0。

If the true label is 0。If the true label is 0， but the logic is very positive， This Z value here。

Is very positive。 Then what does that mean。 It means that if this is positive。

 this term goes to 0 and y predicts a1。 It predicts a positive label。

 which is wrong because the true label is 0。So that means the loss should be big。Then what we want。

 the loss gets， the loss gets small as if only if the model predicts that the。

Only if the model predicts that the label should be negative by basically predicting that this logic is very negative。

Okay， that makes sense。So this is actually what's referred to as hinge loss。Basically， you have。

 it's a hinge right around 0。 You have a transition from a loss that goes very large to a loss that evens out towards 0。

And what's nice about this hinge loss， at least the way it's done in the logistic case。

Is that even a？Even if you're on the correct side， let's say the true label is one and Z is weakly positive。

 Let's say the logicger predicts a positive one。 You are correct in this case。

 You're absolutely correct。 And the model is absolutely correct in this case， but it's not confident。

And you want to punish that。You want the model to push itself to be as confident as possible。

 You want want to， you want the model to change the data points so that。For this。

 for whatever data point you're working on right now。

 the logic gets as positive as possible because we know the true label is positive。

Does that make sense。Confience confidence is actually incorporated into this model。Okay， so it's， it。

 it， it's very similar to the support vector machine with the support vector with the margins， right。

 with the margins you had a hinge loss that basically went to one and then。And then，0。

 this is almost the same thing， but it's more of a continuous function。

 and continuity is good for gradients。可以。Does all that make sense？O。So。That's binary classification。

 That's a rundown of what we did for binary classification。 linear regression model。

 least squares error。Or squared error， sorry， not least square。 squared linear regression。

 squared error， logistic regression， cross entropy lost， okay。So。That's where we're at。

 So we just have to extend pretty much what we've done a little bit to do multiclass regression。

 Okay， why is this important， It's important because most classification problems aren't dealing with binary classifications。

 They're dealing with。Well， multi labelbel classifications more than super binary classifications。

 And so lots of things have lots of things have lots of things aren't binary。

 but they're still classification problems， Apple animal species， car manufacturer models。

 your final grade。 are final all these are classification problems， but they're not binary。

 right so we got to figure out a way to build models that could handle nonbin classification problems。

😊，So。More than。2。That's occasion classes。Therery go。So。

So there are a couple ways we can go about this。We could go about this。

We could go about this sort of the avoidance way， okay。

Vvoidance way says that we've already worked hard to get our linear classifiers working。

And it seems like a lot of effort to rewrite a whole bunch of things。

 So it seems like a lot of effort to rewrite our。Whole。呃。Like our whole model。

 just for additional data labels。 So what we're just gonna do is use our old binary classification to。

Reduce what we're going reduce the multi label classification to a binary classification problem。

 Okay， so how do we do that。Well。We could look at a graph。 Suppose we have some data points。

We have some data points there。And we have multiple labels， right， We have three labels。

 instead of two。Okay， so what do we do in this case well。We could draw a lot of boundaries。We could。

 instead of having just a single binary classifier， we could have many binary classifiers。 In fact。

 if there are C class， if there are C classifications， we could have C classifiers。😊，Right。

 and for each class。We could simply。Re label the data。 So to be， basically， this is positive。

 and these are negative。And then we train our classifier to simply say。This is。A classas triangle。

 this is class not triangle。Right。So。We could do this for multiple。

 we could do multiple classifiers like this。And。Then。We're left with。3 classifiers。

 each of which each of which considers one class to be a positive class and the other class to be a negative class。

 So hopefully each of these classifiers will give you one of these lines。And then you just simply。

 for the final prediction， you just run the data input on every single one of these classes。

And find the classifier that is most confident。That this data label is positive this class。

Does that make sense？So you're basically just reducing a classification problem。

 let's say you of three labels into a classification problem of is this a circle or is this not a circle。

 Is this a triangle， I this not a triangle， Is this a square， Is this not a square。

 And then you look at your three classifiers and it says， okay。

 triangle classifier has a output of 0。08。Square classifier has output of 0。03 and。Oh。

Tangle classifier has a classifier has a output of  point8 Square classifier has a output of 03 and。

Circle classifier has a output of。Po2， right， So， of course。The classifier that is most confident。

 You just go with that， and I'll put and say， that's our label。可。嗯。

So this this option does the works actually doesn't work too badly。 The code for this。

 for some reason， again， my computer is not acting correctly today。

 So the example got screwed so the example graph isn't rendering。

But I'm gonna upload it when I upload the slides later on。 So this doesn't necessarily work， this。

 this doesn't necessarily not work， but it is a bit tedious。 And if。

You have like 1000 classes training 1000 different classifiers。Is， it's kind of， it's kind of insane。

 right， It， is at this point， at a certain point， the amount of work you save by not writing a new classifier code is far。

 far， far less。Then。The amount of work you're putting in。To generate。1000 different class buyers。

 right， so。So it's not so it's not perfect。 Okay， so this is what's known as one versus rest classification。

 It's not it's not completely unknown， but it's not it's not really uncommon either。 Okay。

 especially when we have sort of better classifiers available to us。Which we could talk about now。

 so。Any questions before I move on？Okay， so。Let's regain for some footing。 And so what do we know。

 Basically， we know that the sigmoid function， and this should have been sigma。



![](img/b1b7345d0d79a049994dbc99404bca85_1.png)

OK。Sigma， I don't know why。Yeah， there we go。Yeah， there we。

 So we know the sigma function is defined as one over one plus E to a negative S。

And so whereas it's just some real number， the function。Da sigma。

Sigmas maps any real value S to a number interval of 01， and is monotonically increasing。

So the probability gets represented by So that we saw before。

 And then we can also write this as some function sigma equals y times W time W T， X， okay。O。So。Oh。

 well， I'll fix this later。So。In the binary case， we only need one probability because P of y is equal to plus 1。

 and P of y is equal to negative sum equal sum to one。Okay， that's the major thing。Over here。

 we only needed one probability。 Basically， the probability that's for a positive classification is one minus the probability of a negative classification。

So。That was good。Now， the issue is we have multiple labels。We have multiple labels。

 but the probability that each of the labels is equal to。

That y is equal to one of their particular labels。 That probability should also sum to one。

That's the idea here is that we had a stigmoid function。Probability that。

 is that the that the input is a positive that the input is a positive。

And the input that that is a negative should be sum to one， but。If we have multiple labels。

 we still expect that functionality。Right，We still expect the the sum of all the。

 the sum of all the probabilities that a input is equal to a particular label should equal one。

And the other thing we want is basically non negativity。

That's basically you wants why you want this probabilities to exist on an interval of 0 to one。

 and you don't want the probabilities to become negative， right， Probabilities can't be negative。

Yeah， probabilities can't。 It shouldn't be negative。 Let's， let's， let's talk about that。

 Let's leave it at that。 So what kind of function can satisfy these constraints。Well。

If a single logistic function is of the form1 over E plus negative S。

And then you could write this itself as E to at S over1 plus E to at S。

Then we could add all of the different probabilities together。Namely， the probability that。Namely。

 the probability that。Sorry， namely the probability that's。Some's up here。 Oh， no， that's correct。

 Okay， yeah。Yeah， there we go。 So we could add these probabilities together to get a simple sum that the sum of all the probabilities should be。

Equal to we should divide each of these probabilities。

 the probability that the particular value X or the particular lodge of V is equal to a particular label divided by the sum of all the probabilities of all labels。

Okay。So the sum of all the probabilities of all labels。Belong。

 So the sum of all probabilities of all labels is basically the sum of。

The exponential times W times X， exponential times W。W， the probability of oh。

 W of the label1 times x the the the parameter the parameters associated with label 2 times x parameters associated with label 3 times x。

 and then we have。This whole， this whole， we have the numerator。

 which is simply the exponential of that linear function。

 the exponential of parameters associated with some some label。The the probability that。

The the probability of some label T of x is equal is divided by the probabilities that x is could be one of any possible label。

哎。So。So this is basically a extension， a sigmoid。 Okay， and the one thing thats。

Is important to realize here is that this value can never be larger than this value， right。

 So it has to always be somewhere between 0。 So this thing who together has to always be between。

0 and one。Okay， which is， which is good。 So this function is what's known as soft mass。 Okay。

 so whereas this this was the logistic function， this is a soft mass function。

 which basically simply states that。😊，Which simply tries to output something between a 0 to 1 for。

It simply ties to output， the probability that a particular data point X is equal to a label。Why。

That's why I'm。Or is equal to a particular data labeled T。 This is what this is what's going on。

 Yeah， that's why I'm stumbling。Y is equal to T。 There we go。I was wondering， what to Aritzs， O。So。

All we want is a probability that a particular data that the data point is labeled as probability T。

 so we simply take the exponential for that linear model for the parameters t times the input parameters of x。

 and then we do this for all possible labels as well。For the parameters for all possible labels。

 Okay， so the major thing here is that， yeah， again。This right here。

 their very likelihood is that this cannot possibly be larger than this。

 because this term right here is included in the summation。But there are also other terms。

 included in the summation， namely the probability， for instance， that x is part of label 0。

 that's included in the summation。 probability to x is part of label1， included in the summation。

 Okay， so what this what this function does is basically emphasize。One particular label。

 that x one particular label for x。And it does that because it puts this linear model inside an exponential。

 Okay， because an exponential grows so rapidly， even if this W X is only a a slightly larger than W 0 x。

That slightly larger is significant when it's race to an exponential。Right。

 so whatever W X for whatever label W X is greatest is typically going to be the highest probability among all the probabilities。

8月瓦。 so that's the beauty of softm。 I that it's saying it's basically taking a bunch of labels。😊。

It's taking a whole bunch of labels and basically emphasizing one of the labels。

 It's emphasizing one of the labels， and it's emphasizing that label for which W X is greatest。

 And it doesnt W X doesn't have to be significantly greater than， for instance， W 0 x。

But as long as it's a little greater than Z0 x， then this is going dominate all the other summations in all the other values in that summation。

So。Again。WTX or calledlogits， and every class has its own weight vector。Associated with it。

 So you are in a way， training a bunch of different classifiers。But the beauty of doing it like this。

Doing this this softm function is that one of these labels is going to be emphasized。And you don't。

 you don't have to deal with tiebreakers as much as you would with the all versus one notebook as all versus one。

 one versus rest classification。So。Let's， so let's just train a model with the probabilistic model。

 And let's see if the results makes sense。And so。We have some example data， like。 so again。

 we did generate it the same way we did last last class， except now this sample。

Has three different labels，0，1， and 2。But the major thing is that these labels overlap。Okay。

 so they're not linearly separable， which kind of hampers one versus all versus。

One versus rest classification。 There we go， One versus rest classification。So。

 but if you have an x equals to 0， you should probably want the highest probability to be at y equals 1。

 if x is at。3， we should want the highest probability to be x before y equals 2。But also。

 we don't want the probabilities。 The rest of the probabilities to be 0 either， right。

 even at this point， theres， there is a good chance that x is could be labeled as 0 or 2。

 We just want the highest chance to be for y equals 1。Okay。So。The question is， how do we do that？

 And so to do that， we train our classifier。We have a maximum likelihood or negative log likelihood function。

 namely。The loss is equal to the negative log times the probability。Okay。

 it's very similar to cross entropy， except now the probability curve。Is equal to the crosscentroppy。

is equal to the soft mass function， sorry。So， now。Now that the probability is equal to the soft mass function。

We could plug that in。 so we got this whole thing inside log， inside negative log。

 And we want the minimum value of that。And so。And so what do we do in this case？

We simply do out logs， for instance， the log of a minus a over B is equal to the log of A minus the log of B。

 We use that log identity to separate the numerator and opera in denominator。

 the log of exponential times any value is simply equal to that value。 That's how that comes out。

 and we can't do much else we can't do much else with this summation。So， we go from。

This negative wild likelihood。We plug in the softftmax and we get a new loss function here。

So this is basically saying that we want to minimize。This term here。

 So we want the parameters times X T to be as large as possible because of this negative。

 So we want this logict to be as large as possible。 That makes sense。And then we wants， its the。

 we want the denominator here to be relatively small。

 We want the sum of this denominator to be compact。 Okay， so if this is very large。

If this is very large， the only way to decrease this this denominator is to make basically everything that's not all the classes that are not T。

Smaller。Right， compresspress the rest of the classes。 the。

 increase the value of the class that belongs to the correct label。That seems reasonable。

 That seems like a very reasonable thing We want our， our loss function to do。Okay。

So how do we implement this objective function？ Remember， we have a set of weights for every。

 for every class。So。We get a set of weight for every class。 No， no， no， no two ways around it， right。

嗯。对。So we have a set of weights， we have a set of parameter weights for every class。And so。We just。

Generate some generate initial。Generate our initial parameters。 Remember。

 last time we had a bias plus the a bias plus the actual weight。Plus the weight。

 So we had M X plus B。 This includes M， and this includes B。

 And then we do we do a set of two for each of the different classes。So， we get a。

So we get a matrix of six weights。And then we have our objective function。 Namely。

 we have that first term。嗯。Yeah， we have that first term， which is just w times x。

And we have the second term， which is the log of the sum of exponential of all the logics。可以。

Nice in build functions to make things easier。So。We do all of this。And if we train it。

 we see that the loss is decreasing， which is always a good sign。If the loss is decreasing。

And it's not just going crazy。 It's always a good sign。 something is working。 Now， the question is。

 how do we visualize it。We have six parameters。Or well， actually， our W matrix is like so。B times M。

 B times M， B times M for class 3。So the question is， how do we actually visualize this？Well。

 we can't， we can't plot this in parameter space anymore because theres6， there's six functions。 And。

 you know， graphs are 2D。I mean， if it was two parameters， it would be much easier。

 but we did plenty of two parameter plotting。 Pting 6 parameters is gonna be a。Really weird3D model。

 So it's hard to do that， but。What we could do。Is simply plot the probabilities， right。

 We have the probabilities here。 We have。The probabilities for each label。Here。

And so we could just simply plot it。To get。This。The actual probability curve for each of the labels。

And so what do we see， We see that remember the original data。 Once C the original data。

 C equals 0 was a bunch of data points here for C equals1。

 was a bunch of data points in the middle for C equals 2 is a bunch of data points to the right。

So we see that for C equals one， if x is very small。Then it's probably part of class 0。

 If x is very large， it's probably part of class 2。

That corresponds to the data set that we synthetically generated。And also， if。

X is somewhere in between。If x is part of class 1， then。Most likely， it's part of class 1。

 but there's also a non zero probability as part of class 2 and a non zero probability as part of class 0。

Whi makes sense with our intuition， which makes sense which makes sense with what we saw and what we generated synthetically。

Right。So。That's a good way to， that's a good way to visualize softmax。 is that because we can't。

 because， I mean， the number of parameters is much greater than in a binary classification。

 We can't really just be like， you know。2D plot，2D scatter plot or anything。

 But we could always we could always plot the probability distribution curves of。

 of each possible label。And so as long as it makes sense， then we're golden， right。嗯，OK。

Any questions so far。Yeah， please。What's the notation where， oh， it's。

 it's the probability of given given input parameter X， it's the probability thats the label that。

The data point belongs。 The data point has a label Y。 That's the， that's what it's saying。 So it's。

 So it's given some， some input。 That's， that's all that line means， given some input X。

Probably that the class is the task that the class， that the true class belongs to some class。Y or T。

Either way。Yeah。O。So。嗯。So， so that's how that's softftmax and that's a lot of the different model and optimizations we wanted to cover。

 but in anticipation for next in the next two lectures。

 I just wanted to start to sort of what what your app site for for the nice little things that Piy T is capable of And then next time we're gonna go into a deeper dive on how how the actual library is set up and how you could actually code up these classifiers。

So。Pthtor actually has an in in builtil function called cross entropy loss， which is。I mean。

 it looks very simpler。 It is not very simpler。 It looks very simple to the lit it's literally the cross entropy loss that we just discussed。

 But at least in this case， we don't have to。We don't have to code it out。

We don't have to code it out by hand。 We could simply have a。We could simply define the logics。Y。

 I mean， the different logicdges are the parameters times x。That's good。

 And then we simply say law the loss is equal to this cross entropy loss。And then， we simply。

Say this F is equal to F is equal to。Yep， S is F is equal to the cross entropy loss。Given the inputs。

 given the larger inputs and particular， the ideal outputs。 Okay， and then Pi for pretty much。

ItP much calculates all of that itself without us having to go into it。 And， of course。

 the F dot backward and optimizer step。 you guys have seen that100 times before。

 but you calculate the gradients and then。You modify the values。

And you modify the values in this case by instead of saying W equals required grad。

 Well you do put that there。 you put you tell you tell pi torch to instead of doing this W equals equals W minus equals alpha times W grad。

 you instead tell pi torch， this thing needs to be optimized。

 So use some gradient descent optimizer and then at every interval optimize do a step optimization。

Okay， so this is the beauty of the torch and N module。 Okay， what we。

 what we've been doing has been a very manual process。

 although it hasn't been that manual compared to like， you know，10 years ago before Pi Torch。

 we would have had to calculate all our gradients constantly and do everything by hand。 we。

 we were't getting away by not having to calculate gradients。 but。😊，Even the update。

 even the even the even the parameter update was a little manual that we've been doing so far。

 This little code basically says that the parameter update。

 We don't even need to be concerned about it because we could give the parameters to a optimizer that does' a whole bunch of fancy complex complex optimizes to properly update the parameter。

 And depending on the optimizer you choose。 like it's not just a fixed parameter fixed alpha optimizer。

 It has all the advanced little bells and whistles， the momentum the velocity stuff。

 All of that is included with most of these optimizes。 actually， I the momentums disabled here。

 But you couldn implement it if you wanted to。😊，And。Yeah。

 and even for things like cross entropy loss， you don't have to calculate that manually。

 And so if you do all of this， all of this is to say。

 if you do all of this and go through the optimization， you still get the same values。And。

Even things like。The weights。 So remember， X， X， we had to include that extra parameter for bias。

 right。We had to include that different extra parameter for bias because we had to include that。

Extra parameter。Or wait。Weight shouldn't， shouldn't be yeah。 We shouldn't be。

 So we had to include that extra parameter for bias， but we don't really need to。 We could even。

Have we don't even really need to include the weights anywhere in our code。

 We could do a whole bunch of optimizations。And I'm going skip ahead a bits。Yeah。

 we could just simply set a bias equal true， we could set the logicits。

 we don't really have to include， we don't have to include the logic calculation。

 we could just say it's a linear layer， it's just a linear set of logics。

And do a whole bunch of optimizations and gets the actual parameters。 which match what we had before。

 Okay， so I went through through that quickly on purpose。 It's because we're not。

 it's because this isn't meant to we're not meant to learn torch and N right now。

 This was more meant to show you where we're gonna go next with the next two lectures namely instead of machine learning concepts。

 The next two lectures are just gonna be devoted to using the Pi Torch library and implementing the concepts that we've learned so far in a easier for us。

 And really， it's gonna work better because we're using the libraries and the libraries have been optimized by all sorts of geniuses。

 So things end up working better anyway。 always use libraries。

 That's the thing that's as an algorithms professor， I could tell you。

 don't ever implement your own algorithms。Use a library。 anyway。 That's it for today。

 Next time we're gonna discuss the tour shut out in the library。 And， and yeah。

 I'll see you on Thursday。😊。

![](img/b1b7345d0d79a049994dbc99404bca85_3.png)

![](img/b1b7345d0d79a049994dbc99404bca85_4.png)

![](img/b1b7345d0d79a049994dbc99404bca85_5.png)