# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p10-Lecture-9---逻辑回归--BV1Rww4zXE9a_p10-

![](img/129dc44a9f4ea78dcd103d34f0f6b798_0.png)

There you go。All right， so another cold day in champagne， but thank you guys for coming。

So today is the 10th second。 It is the 10th lecture and this。Of course。嗯。And。

We are going to be discussing。Logistic regression。 we're going to be discussing classification。

 So maybe， maybe I'm going to change the title a little bit。When maybe be discuss any classic。

Acation and logistic regression。Okay， and so we're gonna talk about linear classification。

 We'll discuss the weaknesses of linear classification， logistic regression。

And support vector machines。So。Let's begin。All right。So previous lectures。

 we talked about linear progression， we talked about linear regression fitting a linear model so that it matches the data and the hope when after you fit a linear model to a set of data is that。

Could export the model later。When you have a particular input you could predict what you expect the output to be right that's the goal of all of this。

 we have some set of data which well train a model on and then in the future we're going to get some new inputs and hopefully we could predict what the outputs for those and new inputs will be without knowing it without actually going through and measuring it and doing all of that。

But， you know， most data， like， I mean， we， we talked a lot of it like the data we were considering it was。

A continuous input。 and you had a continuous output， right， You had an output that was between one。

 I mean， between0 and you had an input that was some range of numbers。

 and you had a output that was some range of numbers。 So a lot of data is not like。Of course。

 a lot of data is just classes。It's just one。's just a binary。 It's something like gender。

 race species。 all these things are are not elements on a continuous axis。

 They're just classification。So。We need to be able to。Produce classifications。 We need to be able to。

Fit models to classifications。嗯。To predict you zeros and one， guesses and nos and all of that。

 So the next two lectures， we're going to talk about classification and classifiers。Okay， so。

Since we were doing linear models before。I mean， let's let's keep。

 keep the theme going and do a linear linear。 Let's do classification using a linear model now。So。

Classification， we define classification as predicting a discrete value target。And in our case。

 we're just going to do binary classification。 We're going to extend this to。

We're going to extend this to multiple parameters later on。

Let's suppose we have a bunch of training examples with some inputs and we have some targets and we have a binary classification。

 which means that for some sets of inputs， the target is one。

 one the class one and for the other for the other set of inputs。

 the input it's class zero or a negative example。We define a linear function， a linear classifier。

 using this linear function， like so。 But we put another layer on top of it by saying。This function。

 if this function exceeds a certain value， we output a1 it exceed not。

 if it doesn't exceed that value， we output a  zero。Makes sense。So。

There's a way to simplify this model。内妹。Well。Yeah， there's a way to simplify this model。

 namely if we want。This model to be greater than or equal to some arbitrary value R， well。I mean。

 that's really the same thing as wanting this model to be。To be greater than zero。

 but just has but just shifting R over to the other side。And。Really。

 when you have two constants here， you have a bias from the original model， and you have。

A new constant R， which is like classic。Prell。I mean。

 you don't really need these two things separately。

 you could just combine them to get a single value。

you will call this bias prime so first thing we do is eliminate the threshold because it's not really helping or doing anything。

 we'll， we'll just simplify our work that way and just say binary classification is when the linear model is greater than or equal to zero。

 we output a 1 if it's less than zero， we output a 0。And then。

We do what we did in the previous lecture， which is eliminate the bias。 Well。

 we don't really eliminate the bias。 We just sort of。Make the notation cleaner， even with the bias。

 And just say that。X is。X x0 always takes the value of one。嗯。

And so w0 would always just we just say that's the bias。 Okay， if the column x 0 is always equal to1。

 then w0 is equal to the bias， and then the next columns are the actual input。

And then so we have this model， we have our linear model， which is the same as we saw last lecture。

Z equals W times x。 I put transpose there。 I mean， it how it depends on how you define the matrices。

嗯。And then again， the classification is like one layer on top of it。

 which is if the linear model exceeds zero， we output a one if it does not exceed。Makes sense。

So basically， this is a sine function。 if the sine of z。We just say y is equal to the sine of Z。

 Actually， that may be a good thing to put down。Test cases is why。Its equal to。No。I that。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_2.png)

A lot of textbooks， a lot of textbooks and lecturers write it as just a sign up。

The sign of a particular virus。嗯。But I don't necessarily do that always。 Okay。

 so does all that make sense。To start off where we were and very busy basically an your classification model。

We just add， I mean， very basic linear model。 We add sort of a classification layer on top of it。

 We simplified a linear model， and then we get to as simple a model as we。So。Next。

Let's classify some functions。 Let's， let's use the linear。

 Let's use the linear classifier to classify some functions。And name， I would like to。Classified not。

Okay， this is， this is just a nice little exercise to show you in your classification could be used in a multitude of ways。

 Naly， we have a particular inputs。😊，We have a particular input。 X 1 is input。 By the way。

 x 0 is a bias。 Remember that。And we have X x1。Is class 1 And x， I mean， when x 1 is 0。

 we have to output a 1。 And when x 1 is 1， we have to output 0。

And we have to use a linear classifier to class。So what do we do？What next one is equal to 0。

 That means theres no W。 So then but the bias has to be greater than 0。When x when x1 is equal to1。

 we have to have 0 or less than 0， which means the bias plus to slow has to be less than 0。

So there are multiple solutions for this， of course。But the nice。

 simple solution is if the bias is equal to one and if the slope is equal to negative 2。

 then you are able to classify it's not a function。Right，Because。And when x1 is 0。

 then the whole function is equal to one。 So you get O1。When x1 is1。

 it the whole function is equal to。us-2， which is equal to negative1。So you get a negative one。

 which would be R 0。There a little trick there。Let's go on在 next。There we go。

So actuallyll I'll hide it。H pace。But let's work that。So let's say we have the and function。

We have x1 x2， we have two inputs， x0 is， of course， a bias， so we just put one all the way there。

So we have X1 and x2 and。And and the output is 0 unless x1 and x2 are both。嗯。

So if X one to next we are both one， we wanted to output a one。 Otherwise， we wanted to be。

Let me rerase that when x1 and x2 are both one， we want the output of the linear function to be greater than 0。

Which would give us a one。And when that's not true， we want the output of the linear function to be。

To be less than 0， which would give us。今二。So。What should we assign the values of B，W1 and W2 equal？

You get a linear classifier working。What you guys。Yeah。Yeah， I think that works roughly correctly。

Let's see。Well。I should， I should have said， so。If B1。

And if B1 is equal to1 and W1 and WR are both equal to1， then if for this case。One。

 if one of them is equal to for these cases， the output of the linear function would be 0， exactly0。

 So depending on how we define this， I mean， we did define this correctly， I want to say。No。

 we didn't。 Wait How do we define the linear， It was it exactly if what was a。Oh， yeah。

 So because we define this as if the Z is equal to 0， then we output a one still。Then。If B。

 if B is equal to 0， basically， if W1 and w， if B is equal to negative1 and W2 and W1 and W2 are both1。

 then for this function， then we would get 0 and we get at of1， right， But easy。

 but it's easy to fix because we could just shift it and say B is equal to。B is equal to。

Will you say B is equal to negative one or one。You may be negative。Oh yeah。 I mean， that still works。

 yeah。 Yeah， yeah。 it， it still works。 So， I mean， if we do what you did。 So if B is equals1。

 W1 and W0 are negative 1， then at 0， this would equal1， which would be all three of these。

 which be a nant function。 Not not a big deal because then you could shift B up by。😊。

Or you can shift B down。 You can make B。05。 Yep， that works。 You can make B。05 and W 1， I mean。005。

 You can make it 0。5 And W1 and W2 both equals to negative 1。 And that would work。嗯。Or you could do。

 I mean， in this one， I'm doing it from the reverseurction。 B is equal to negative 1。5 W1。

 W2 or equal to1。 And so the only way W1 and W2 are the only way to get a positive value is simply for both of these to be positive。

For x1 and x2 to both。But that makes sense， everyone。It's just a reverse s。Yeah， please。Could you。

 you say that again。Yeah。Yeah。四分の。Oh， greater n or equal to 0。 Oh， yeah。Typically。

 you want to avoid sort of the boundary conditions。

 and it becomes it becomes an issue with differentiation。

 P Thorr has an issue when you go right up to the boundary conditions or actually right on boundary conditions。

 differentiation becomes annoying。 So typically you want to try your best to avoid those boundary conditions。

 So that's why I'm just doing it like this。 But yeah。

 that's for in theoretical sense perfectly valid。😊，In the practical sense。

 you might run into a slight issue， but， you know。That's the problem for tomorrow， you。Yeah。

 any other questions。Alright， good。 So Xor， I didn't put anything down。What do you guys think？

How do we define B， B and。PM1 and M2， right，2 inputs， yeah。Two of us。Yes， please。比要4。Perfect， oh man。

 that's actually a better explanation that I could to come up with。 Allright。

 so just to sort of re summarizeize your explanation for a recording。😊，Yeah， so this。

 this one is the exor is of what we call not linearly separable。

 And so there's a couple ways to show this。come to that in a minute。

 There's a couple ways to show this。 One is just a graph way。 if we graph it， basically we have x1。

1 axis x20 axis。 we see that we can't really draw a line where we only get we can't really draw a straight line because this is a linear classification。

 we can't draw a straight line where we get only one class on one side or the one class on the other side。

 but exactly the logical explanation makes perfect sense that that makes sense basically we have a bias。

 we know that if x2 goes from0 to1， we want the function to shift from0 to1 we know we have this row telling us if x1 goes from0 to1。

 we want to function to shift from0 to1， but we also have this row telling us that if the x2 shifts from0 to1。

 we want it to go from one to0， So theres a logical inconsistency right this isn't linear。

 it's dependent on if this isn't a linear function anymore。

Because depending on the value of the other guy， this guy has to change its class。

The shift this guy has to change the classification， depending on how it shifts。

 This guy has to change the shift， depending on the shift class。You guys know what I'm saying。

So from that standpoint， Xor is not linearly separable。 So that is major。

Issue with linear classifiers。 I mean， not all， not all functions and not all data is gonna be linear linearly separable。

 In fact， a lot of data is not linearly separable。 So there there are mathematical ways to prove linear separability that we won't get into the course。

 but that's sort of I wanted to bring that up。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_4.png)

As a quick aside。As a quick aside。We could do the trick we did with polynomial fish with exor in particular。

 And this isn't， this isn't true for all non linearly separable。All linearly separable data sets。

 in fact， for most nonlinearly separable data sets to。Well for XO in particular。You could。

You could do the trick that we did with polynomial regression。

 which is instead of having the features be X， V。Y is equal Z is equal to。M 0 plus M1， X1 plus M2 x2。

You could make the feature， make you could map each of those values to a different feature space。

 to a different feature， to a different function， right。

 so with the polynomial fitting with the feature maps。

 we defined a feature map that was instead of X1， x2 x3， it was X， x squared x X cubed。

You could do something similar here。 define a feature map where you have X where you have basically M0。

Plus， M1， X1 plus M2 X2 plus M3， X1， x2。Okay。So in that case， you have four features。

That you have to optimize for， not a huge deal， but。How does this help us？没。Nope。

 I didn't put the answer。So this is just for us。In this room。Maybe I should put this on with her， by。

 not this one， but。This one is like a brain teaser on， they make terrible exam problems。嗯。

But what would the， what were the values of。W0 M right， we were using the value What were we using。

 No， yeah， W， yeah。What would the values of B，W1， W2， and W3 be to make this whole thing work？

You think。BW1， W W。Yeah， please， Toby。Yep。没有。Okay。Renew have be。Okay， yeah。So， I mean。

 you're pretty much bang on。 So I mean， I'll modify your answer slightly。 So we avoid the zero case。

 but if we make b negative 。5， let's say and then make x1 and x2。

 both one right that covers these two that covers these two rows right if we if b is negative 。5。

 if both of them are 0， we get a negative and so we output a 0。 if b is negative 。

5 and and M1 and M2 or both1， then we get a positive 。5 here。 So we get a1， we get a positive 。

5 here。 we get a1。Then。For X1 and x2 being positive。So since both of those slopes are one。

 then B is negative 。5。 So then we get。B plus M1 plus M2 is equal to 1。5。

 So all we could do is say M3 is negative 2， bring it right back down。

 That covers all all of the issues。 right， we get a 0 again。So。嗯。kind of a nice little。

 nice little reminder of feature maps that。That， you know。

 the feature map doesn't have to be just the variable。Right。

 the feature map could be combinations of variables。 It could be functions of variables， whatever。

That's the that's the reason we did the whole matrix vector， the matrix， sorry， the function。

 the function vector calculus stuff。 we covered it because you could do all sorts of different feature maps and define those as vectors and then do all the computation and then do all the gradient stuff same way as we do it with just when the features are just X1 xs。

😊，Good， good， good， nice little brain tea。嗯。Let's see。Okay。嗯。So， linear classification。

So suppose we have the following data and we're just representing the data a little differently now。

It's not that different。 but again， we have。Some X values。And then we have their targets all right。

 And in this case， we just defined a synthetic data set where when the x values are mostly positive。

 when the x values are positive， the out values are positive， when the x values are negative。

 then the out values are negative。And。Instead of 0 and1。

 we're gonna define our we're gonna define the targets as one and negative one。

 and thatll become clear。 that'll become clear in a moment。 But again。

 it doesn't really change anything。Instead of going 0 and1。

 positive positive positive samples and negative samples， we just have。1 and negative one。

 positive samples， negative samples makes more sense。 So I need to really think about it。嗯。😊。

We use 0 and1 as a， as a consequence of。AsOf mo， but you know， this really makes more sense anyway。嗯。

So。嗯。So suppose we have the following data。 and then we do a linear。Classification。

And so we do the same steps as normal。We have our。After all。

We solve our optimal matrix solution for the linear regression model。Because remember。

 we first have the linear model， and then we have that classification layer on top of it that interprets the linear model that says one linear model is positive。

 we output a1， one linear model is we output a 0。So we just have to fit the linear model in a way。

 so that。It outputs a one when we get a1 and 0 when we want a 0。So again。

 we could use this little matrix solution。And。Like so。 And we fit a linear model to that data set。

Okay。Seems to work fairly well。 Basically， we have this linear model。

 and we have the little classification。On top of it。 And so whenever the linear model is positive。

 we have a positive classification。 when it's negative， we have a negative classification。

 and overall。😊，Make sense。 Linear the slope is roughly。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_6.png)

I mean， really the linear model is y equals x， which given the synthetic data。

Givenvin how it's generated。 That's pretty much bang on。 So all of that makes sense， I think。

No really issues there， right？So。Let's now。Extend our data。Let's say we had。 we we had a。You know。

 someone else went into the field collecting data， collecting more data and came and added it to your graph after sort facts。

So we have。More data， and。I mean。Really， it didn't really change much intuitively。

 Our pattern recognition， our pattern recognition brains in our head look at this and say， well。

 everything still fits。So， you know。That's， that's nice。 But， I mean。

 you can't always look at the data。 So you'll go through the same process again。

You'll go through the same process again， do the matrix fit， and you get a new linear model， which。

Is there。So。This does not seem ideal， because。Now， some of these are going to get misclassified。

Basically， some of these are going to get low lower classified。

 And the slope of the linear model seems completely wrong。I mean。It makes some sense。

It makes some sense because， you know it's trying to average out these data points。

 is's trying to fit these data points， It's trying to fit these data points。

 It's trying to fit these data points， and all the model linear regression is doing is saying。

 just find a linear model that fits all these data points。That makes sense。喂。It's not right。Right。

 it doesn't seem right。It the model is getting pushed around， and namely。

 it's getting influenced by the extreme。So。Pinar regression。So optimal， in this case， right。

All right， well。So the question is， what do we do about it？So what do we do about it。

 We have multiple things we could do about it。 But the first thing we're gonna。

 the first thing we we're gonna try to do about it。Is support vector machines。

 the first thing we're gonna to do is use a tech use a technique or a model called support vector machines。

 So we're gonna leave this， we're gonna leave this data for a second。

 We're gonna discuss support vector machines。 and we're gonna come back to。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_8.png)

Okay， so。What are support vector machines？The big issue。Was with the。

 with the previous graph was that all the points contributed equally to determining the boundary of between the positive and negative values。

Deposing and negative samples。So again， looking at this model。We have， really。We。

 the boundary should be just a line straight up。Right， like there， right。

 Something X is like X is a billion。 Like the model should be Y is。

A billion times x or something like that， right， Something here should be a nearly vertical around line separating these two points。

 But the reason it's not a vertical line is that。This。

 these points are pulling the linear model towards them。And therefore。

 the slope gets altered by the points that are very far away。

 by the points that have very high value of x。 but are still the same classification as these points here。

Right， so。This does not seem right。RightReally， what we want is to find the points that are near the boundary。

 and those are the points that should influence the boundary most。

That's how we we have two different classifications and at some points。

 the classifications are going to be close or even overlap。

 And really that's those are the points that matter for the boundaries。

 The extremes are kind of irrelevant。 The extremes will be fine。

 willll be classified correctly regardless。 But classifying the points at or near the boundary。

 that's the challenge。 that's the whole point of classification right The whole point is to create a boundary and really the boundary。

 the most important points for the boundary are。These that are around it。Okay， so。

That's the idea behind support vector machines。That you have a graph。

 And instead of the 1 D graph that we were using before。

 we're using a 2D graph now because it's visually more pleasing and easier to understand。

So we have a two feature graph。And again， we have a boundary。

 We want our model to fit a boundary that separates。Poitive samples from negative sample。But。

The issue is that。But what we're gonna do here is basically。

 we want there to be sort of a margin around this boundary。 And we want to tell our model， okay。哎。

There are points inside or are on the margin。 These are the points that you should you should focus on shifting the boundary to account for。

Okay， we want to guess。As many points outside the boundaries as possible。 Wow。

 also getting the points on the correct side of the boundaries， right。

 so we don't care about these points。 We shouldn't use these points in the calculation。

 These are outside the boundaries， and they are already correctly classified。对。

These points that are on or near inside the boundary。

 These are the points that we should use to calculate how to alter the boundary condition here。Okay。

So。We have a， so we have a boundary condition。 and again。

 we're defining it as w times x where x is where x is the actual inputs plus the one column。

We have that boundary condition。 And now we just altered a boundary condition slightly to be。

 we want。From the boundary condition we want。This boundary is defined as w times x is equal to1。

 And this boundary is defined as W times x is equal to negative  one。 Okay。

 so we're just increasing the size of that boundary。 And again。This we could， we could directly call。

 We could directly have a boundary variable， like。With I think that would be like BW。 we have a BW。

 This W times x is equal to negative BW。 W times x is equal to positive BW。

 But then we put it on the other side， and it could get absorb， get absorbed by the bias term anyway。

 So it's not really necessary。 major thing。 We just want we just want the boundaries to。

To have a certain width。 Okay， and we want the model to optimize the width of the boundary。OK。So。

So how do we define this？Os， there we go。So。Let's assume that the blue circles here are let's assume the positive。

 the positive samples are plus1 again， and let's assume the negative samples are negative。

 the negative samples are equal to -1。 it makes the math work better。So for each negative class。

You should say negative sample。For each negative sample we want or for each sample。

 we want W times x to be greater than one。If this sample is positive。

And w times x to be less than negative1。If the sample is negative。If the true。

 the true sample is that。So。We could rewrite this another way。We could rewrite this as。T T time。

 we can rewrite this as we can use these actual label to rewrite the this condition as T times W X。

Is he greater than one。 That makes sense because T is one in this case， and W X is greater than one。

We could also。If if we multiply this side by T。Then we could also rewrite it like this because if T is equal to negative  one。

在呢。T times W X is greater than one。 mean negative1 times W X is supposed to be greater than， sorry。

 let me rephrase this for the negative sample where T is equal to negative 1。

 We still want this condition。Namely。If we have that negative sample。

And we multiply this by negative  one。 we flip this sign。

 and we want T we still want TWX to be greater than1。Okay， this also works in reverse。Namely。

If we put this to the other side。嗯。Yeah。Yeah， that works。 Okay。

 So if we have this condition that holds true， that's basically the same condition for both cases。

 We have this case。 W X is greater than1 if T equals1。 That also means， I mean。

 we could just add T to the equation。 We don't change this this。This phrase here。

 and this are equivalents。 Then also if T is equal to negative one。This here。

Is equivalent to this here？Right。So。We so this condition captures both these cases。

 This one condition。 That's kind of the clever thing here。

 This one condition here captures both what we want for the negative。 when they。

 when T is negative and what we want for when T is positive。It's kind of nice。

That's the clever thing about classification classifiers and we'll see this also in logistic classifiers that we could rewrite both these conditions as a single inequality。

Okay， and then from this inequality。We could also， well。

 it's always nice to have 0 on one side of the equation。

 So we also just move this to the other side to get one minus T times W X is less than0。You看。

Flow everything follows。 Everything follows neatly from this one leap that basically you could represent two conditions here。

As one inequality。 by just including the classification label in that inequality。Okay。So。

This inequality right here。Is satisfied as long as W X is greater than one。Right。

 and when if as long as W X is greater than one， then this value here is greater than this。

 And then the whole thing becomes negative， which satisfies this inner body， which is less than 0。

Okay。But beyond that point。Really， who cares？That's the real， that's the real point。 As long as W X。

As long as this is negative。This whole thing， the sign of this whole thing is negative。We're happy。

Right。As long as we're happy， but。We're happy only as long as。

W X is greater than the the absolute value of W X is greater than one。 And if T is positive。

 we're happy as long as W X is greater than1。 If T is negative。

 we're happy as long as W X is greater than negative 1。 I mean， is less than negative1。😊，Right， so。

If we only care that about the values that are within this parameter。Oh， before I go down。

But if W X is something less， if the magnitude to W X is something less than than one。

 let's say W X is equal to negative point negative 0， negative 。5。 Okay。

 if W X is equal to negative 。5。Then。Yeah， then negative one， then if the positive。

 if this sample is a negative sample， then we have negative， negative。 So negative positive 。5。

And then this whole thing，1 minus positive 。5 is equal to 05。 So is' it correctly classified。

 but we get a non ideal。We get a non ideal amount， okay。

So what we want to do is penalize the model when this。wholehole thing is not satisfy， and we do that。

By basically taking the max of 0 T times W X minus WFN。 Oh， it should be 1 minus。 That's why。

 that's why I'm tripping up。what the hell is going on， all right。

I don't even know why it's rendering like this， okay。Something's wrong with my renderer。 I think。

 I think something happened with the rise rendering right now， so。哦。I will fix you later。But for now。

I'm going to make the necessary changes。O。So。W is O。 we want the max of either0。Or1 minus T of N。

 W X， whatever。 Okay， Oh yeah，1 minus T W X， Okay， so T minus W X is 0 as long。 I mean。

 is T minus W X the only way to be this to be。Greater than 0 is a。If this is misclassified， right。

 if this is misclassified， let's say this is positive。 and we have a negative value here。

Then we get negative times negatives positive， positive， positive。

 So then the max function will be something positive， a positive value greater than0。

 If it's misclassified， let's say that it's actually classifies it as negative。

 but this is a positive sample here。 Let's say this is something negative， this is a negative value。

 this is a positive value。 So then we get negative times negative is a positive One plus positive is something positive。

 So we get a positive there。 So the only way for this max function to output something that's greater than 0。

 is if a， if it's misclassified。😊，Or B， if it's classified correctly， let's say we get we。

 it's a negative sample， but also W X is negative。 So negative， negative， negative， good。

 But if the magnitude of W X is not greater than1。 Let's say it's 。5， then we still get 1。5。

 which is。Positive is not as positive as a misclassification， but it is still positive， right？

 And so in this case， well get something， it will still get something that's not0。

 something that's greater than 0。 Okay， so remember what we're trying to do with the loss function。

 We're trying to come up with a function that basically give gets larger。

 the the it gets larger when it we the model is doing something we don't want。😊，Okay， and so a。

 we don't want our model to misclassify， misclassify data。And B。

 we don't want our model to be have have data points very close to the boundary。

 We want the boundary to be far from the data points。 Okay， so this does both things。

 both it has it gives a positive value， when something is misclassified， it gives a positive value。

 when something is within that boundary。 when a data point is right on that boundary still be it could still be correctly classified。

 but if it's within that boundary within those margins， you still get a positive value。

 So if we do this， So if we square this， always with a squared mean error loss。 we。

 we want to square it to make to make sure we don't get any negative values。 although in this case。

I'm not sure that's necessary， but still。 it's nice。So as long as we square this。

 we get a loss function that basically increases the more data points that are misclassified and increases the more data points that are closer to the margin。

 that are farther away from margin。 And if something is correctly classified。

 and something is far away from margin。 let's say something was a negative， negative sample。

 negative one。 And then the magnitude of W X is very negative is less than negative one。

 Let's say it's negative2。 So negative， negative， negative。

 So all those all those cancels allow to get negative。 And then that would be one-2。

 which would give us negative one， which would output a0。😊。

So if something is correctly classified and the magnitude of the classification is larger than one then we get a 0。

 And that would be the bottom。 The minimum value of our loss function would be 0。

 if everything is correctly classified and everything is outside of the margins of the malagerie。

 then that we we have a loss function of 0， but。😊，If some things are misclassified。

 or if some things are within the boundary， we would still get a loss function of。Positive。

 we would still get a loss function， some positive loss function。

 And then we could use pi torch to minimize loss function by adjusting the， by adjusting the。

 the W parameters and do things that way。 Does that make sense。😊。

So that's why it's called the support vector machines。

 You have a boundary and you have some support vectors。And it's helping you adjust the boundary。2。

 is helping adjust the boundary by caring for all the data points that are within the support vectors and not really focusing on the data points that are way outside the support vectors that are correctly classified。

 those data points。It's cover。We only care about the data points that are not correctly classified and the data points that。

Are within the boundaries， within the boundaries， because， again。

 the data points that are close to the boundary。 You want to adjust the boundary of it。

 You want the boundary to be very far away from all from all the data points， if possible。

Does that make sense， Yep， all right so。We have。So one more optimization。I know that that was that's。

That that's， that's the hardest thing to understand was for vector machine。 Well。

 the hardest thing is understanding how that one inequality could represent both cases。

 But as long as you get that， everything flows kind of nicely。 But also， the loss function。

 So we have the loss function for we have this loss function。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_10.png)

No， what we had this loss function here。 The other thing thats that you really do need。

 And the only way to show the only way for you to really internalize why you need this is to play around with it。

 but you need。2。嗯。But you need to have the model adjust the width of the margins。Okay， because。

 again， you want the margins to be as wide as possible。 right， And so if you do out the math here。

If you do so the margins you have this and so if you do out the math， the margin。

 the distance from this point to the corresponding point on the margin。

 assuming assuming a 90 degree line， the distance between these two is equal to two two divided by the length of the vector W。

嗯。So。Yeah。This is because， you know， we want the top line has a formula。 W X 1 is equal to 1。

 The bottom line has a formula。 W X 2 is equal to negative 1。 So then we。we combine both functions。

 W times x1 minus x2 is equal to negative is equal to 2。 We omit the bias term。

 the bias term gets canceled out when we when we add W X1 and W X2 together。

So that's the reason for this right here。 and so。That means that x1 minus x2 is equal to。2 over w。

 So the length of the distance between the distance between x1 and x2 is equal to the distance of W。

 Okay， so the absolute distance is just the two over the absolute distance of W。

 So we want to maximize this margin。 We want the margin to be as large as possible。

 We want we want to basically get the separation between the positive and data positive and negative data samples to be huge。

 as huge as possible。 so。Another way to say that is that we want the inverse。

 We want to minimize the inverse of this， right， loss functions， you know。

 Pyth is set up to always minimize values。 So instead of saying we want the maximum of this。

 we say we want the minimum of this。Okay， so hopefully that makes sense。

 So you add this term to the loss to the loss function， and then you add a term C to basically。

 to basically prioritize。Minimum max prioritize either maximizing the margin or classifying all the。

Classifying all the， all the data points correctly。Okay， so you have two。

 you have two different competing competing interests。

 You could either adjust the boundary condition so that more data points fall on the correct side of the boundary or more data points fall outside the margin or inside the margin。

 or whatever。 So you could adjust the boundary to do that。

 or you could actually just adjust the margin。Okay， so。To competing interests。

 So you typically need a fitting parameter to sort of weigh those two interests。

 And then it's just a matter of playing around with the fitting parameter to get something that looks good。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_12.png)

嗯。Okay， so。Let's see how this works in practice。One one thing I want to point out。

 SKt Learn has some amazing data set tools and one of the more one of the more cool things is that it has a a sample classification a sample data set creation for class for classification so you could test how well your model。

😊，Your model classifies data points， so。Nice little function there to use。

 So that's how I'm creating this synthetic data here。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_14.png)

So。There we go。So again， doing the same thing as before， I have some sample data， I have the labels。

 the target labels， so we have so I'm doing a 2D classification here， X1 and x2。

 similar to the diagram I mean， I'm just trying to replicate the diagram I drew in the previous slide so I have two I have two parameters。

 two parameters of bias and then。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_16.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_17.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_18.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_19.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_20.png)

Oh， yeah。 here。 So we modify X to include the bias term and the actual parameter inputs。

 And then we do just do the same thing。 We define the error or we define the。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_22.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_23.png)

We define the actual loss function， which is simply that margin term。That margin term times。

Times the max function， that little max function here。And then， we simply。

We simply do gradient descent back we do back propagation on that loss。

 We adjust the parameters as normal。 All of this is copied from previous from previous lectures。

 and then we plot out。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_25.png)

The we plot out the lines that we get， the boundaries that we get。 All right。

 So if we do all the that。 So， for instance， this is a synthetic data set。

 this isn't quite as clean as what the， the image I drew out。 But you could see some。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_27.png)

Clear。Categories， you can see two clear categories， a group here。 and a group here。

 and you see the boundary is pretty good。 I think the boundary is drawn pretty good。

 it's a little misclassifies a couple a couple blue points here。

 But that's also because there are a couple red points here。

 That's impossible to get to without without misclassifying more blue points。

 So this is the optimal points。 And then you have the margin， the margin lines， which again。

 you have most of the points outside of the margin， a few points inside the margin。

 but especially for the negative samples， it does a good a good job of getting that margin of getting all most of those samples outside the margin。

And only examples that are within the margin are sort of。I mean， really， it's hard to get。

 It's hard to adjust the margin any than that。嗯。But sort of looks， looks very similar to our theory。

 right， so we could be confident that it works。Other thing is that you could adjust， if you want。

 you could adjust the random state here to get difference， to get difference。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_29.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_30.png)

Data points and see how the the how the model how the support vector machine classifies the data。

 how it draws the line， oh， and also you can adjust the C parameter here。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_32.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_33.png)

Yeah， so play around with it。 Have fun。But yeah， so it seems to be working pretty well。Okay。

 so that's good。 It means our theory is correct。 if we could， if we could show that it works in code。

So。That's good。 And then let's go back to our motivating graph。 Remember， from so many slides ago。

 it seems like eternity。 We have a。😊。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_35.png)

Bonch of data thats we have a one parameter。Data sets。 So basically the data set that we created。

 And if we go up here， the idea is that if。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_37.png)

The if the value， if the x is negative， then we want it to classify it as negative。 If x is positive。

 we wanted to classify it as positive。 That was， that was the synthetic data set we generated before。

 So we have， we plotted that。 And again， if we run the support vector machine。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_39.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_40.png)

We get。Something that's pretty good。 We get basically a boundary。

 and we get the support vectors and we get all the lines outside of that boundary。

 So everything seems to work well。 So the linear model。 and again， we， we， I mean， intuitively。

 we said that the optimal linear classification would be basically if Z was equal to like a billion times x plus0 really。

 there's no bias here。 And that's pretty much what we get。😊。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_42.png)

Well， not a billion， but it's basically Z is equal to。8ight times x， what do you know， I mean。

 there's， I'd like there's yeah， there's plenty of space。 So it's a pretty high slope。

 So everything works out pretty well。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_44.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_45.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_46.png)

Make sense。Alright， so that's what support vector machines are。 Not difficult。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_48.png)

The really， the， the only sort of difficult thing to support vector machines is knowing how to read how to how to represent multiple boundary conditions as a single inequality and everything flows quite nicely from there。

 And also the other thing is that support vector machines。

 The idea behind them is simply that you have。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_50.png)

Multiple oops。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_52.png)

You have a boundary， but you have al you have margins around the boundary。

 and so you make you make your loss function consider the margins。

 you make your loss function so that so that the data points within the margins are considered the data points that are misclassified are considered。

 but the data points that you don't， but the data points that are correctly classified but fall way outside of the margins。

 those aren't。嗯。OK。There we go。嗯。I'm missing one plot。 Oh， that sucks。

 one of the plots that I made last night didnt make it its way into。All right， anyway， no worries。So。

 okay， so now we could move on to a different type of classification model。 one of the more， I mean。

You don't see support vector machines。 Oh， no， you do。 Also， by the way。

sK has a support vector machine， support vector machine function like library。

 So you don't really need to go through the whole gradient descent and all of that that we did。

 This was just for us， just to show basically the idea behind of it。

 Buts kit has a support vector machine classifier that works very well。 so。😊。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_54.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_55.png)

Yeah， you're never going see per evil manually kx support vector machines。

 especially on a pythtorch but。You know。It's good It's learning。 We're learning。 Allright。

 so now we're just gonna do logistic regression。So looking at this model， again。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_57.png)

I mean， like the shape of this model pretty much gave away that it looks like the sigmoid model。

 which we discussed many lectures ago， right， This graph like looks exactly like the sigmoid graph that from。

I mean I think it was lecture three or four that we first introduced sigmoid function， so I mean。

 it's only natural that we use that function， so that's what logistic regression is using the sigmoid function。

 using a nonlinear function to classify to classify points， okay。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_59.png)

So again， we have the sigmoid function that basically goes between 0 and1。嗯。0 and one， give。

 given that a particular， a particular input or set of inputs。So again。

 this right here within the EXP term。This is still。A linear function。 right， This is still M1。

 I mean， this is still bias plus M1 X1 plus M2 X。Plus M3 x3。

 this is still a linear function within it， but you just have a nice little wrapper around it that says one over one plus the exponential of that linear function。

And so if this linear function is huge。嗯。If this linear function is huge。

If this linear function is huge， then this whole function， this part goes to zero。

 this whole function goes to1， If this linear function is small， then this part goes becomes big。

 this whole function goes to zero so depending on the size of W T X Wx plus B。You go from 0 to 1。

 right， That's how the sigoid function works。 So how do we use this for classification。

 That's the question。So。We have a couple annotated data points。啊。嗯。We have a couple of data points。嗯。

So。We have。A data point。 We have a couple data points with a label of one。

 and we want whenever the data point has a label of one。

 we want the sigmoid function to be as large as possible。 I we want it to be one。

Whenever the data point has a label of negative one。

 we want the signaligoid function to be as small as possible。 I。e。 we want it to be 0。Right。

 same ideas as before。 I mean， before we defined it explicitly using a piecewise function when。

When the sign of the linear function was positive1， we wanted one。

 when the sign of linear function was negative  one， we wanted negative when the sign was negative。

 we wanted a negative one。 same idea。 Okay， the only difference is that instead of that piecewise function。

 we're wrapping this function。 we're wrapping the linear function up in a signaligoid。Okay。And。

So whenever the annotated data point has a label of negative one。

 we want the sigcamoid function to be as small as possible， as close as possible to 0。So。

The last point we could be formulated differently that whenever the annotated data point has whenever it's a negative sample。

 we want one minus the sigoid function to be as large as possible。 So to be one。

 which is equal to one plus the exponent the one plus the exponent of WT of W X。Okay。

That makes sense。This is hearkenening back to what we discussed in the support vector machine。So。

If we have two conditions， one。If the condition， if the label is positive。

 we want the whole function， this whole function to be as large as possible。

 If the label is negative， we want this whole function to be as small as possible to be。

 we want this whole thing to be this whole thing to be as small as possible。

 which means we want this whole thing to be large as possible。So what does that give us。

 it gives us basically representing two conditions as a single boundary as a single inequality。

 same as we did with the support vector machine。 We use true do we use the label of the data point and basically when the label is positive。

 We want this one to be as large as possible。 Make sense。When the label is negative， then this label。

 everything still works out because then negative times this negative， we get this。

 and we still wanted this to be as large as possible。Okay， so we want to maximize this function。

Does that make sense， everyone。So again， we're doing this basically the same thing we did with the SVM。

We just are doing it with the sigmoid function， and we're representing multiple conditions as a single function。

Using the using the data label。Okay， so this this is probably old hat to you guys， but just in case。

Because the function varies between 01， we think of this as a probability curve。

 you've seen this probability， you've seen this sigmoid probability curve a lot probably in in your studies。

 so it's useful to think of this thing。 we could just call this a probability curve a cumulative distribution function。

And we just label this as this whole thing is the probability that given x。

 that all the labels of y are equal to y。嗯。And so。We could just rewrite that a bit。 We don't have to。

 we don't have to be so explicit constantly。 We could just write some shorthand。 In fact。

 this is the way it's normally written in textbooks。

 And then we have to expand it for every single data set。 So if we want。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_61.png)

To。If we want to basically minimize or maximize this probability。For multiple data points。

It is a probability。 So because we're dealing with probabilities， instead of。Instead of， you know。

 actual values， it makes little sense to add probabilities together。

 like adding 25% plus 50% plus 83% that sort of thing together。 no one does that doesn't make sense。

 So instead， we're just gonna multiply the probabilities together。

 and we want to try to get all the probabilities multiplied together to be as large as possible。Okay。

 so that's what we're doing here。 We want the argument of Max。 We want all the。

 we want the values of W where the where the probabilities for every label。

Is maximize for every label And D is maximize。 The multiply together is maximize。

And then we want to play around with this a little bit。

And the main thing we want to do is is look at ourselves and say， well。

 it doesn't change anything to maximize this function directly or maximize the log of this function directly。

 I mean。The max， the w for this the value of W， the value of the parameters for the max of this function will still be the same value of the parameters for the maximum of the log of that function。

 right。It's just a difference， it just scale differently。😊，We're gonna add in the log here。And。

Instead， we're adding in the log。 And then， of course。

 when we're multiplying logs together when we're oh， when we have， when we have the。

When we have the logarithm of multiple values。Of the。

 when we have the algorithm of something multiplied of a multiplied by B。

 That's equal to the logarithm of a plus the logarithm of B。 That's the log identity。

 So this product。 So since the log is outside the product here now。We get a sum of logs。

 We take this product。 We bring it outside the log， make get into a summation。

 So now we get a sum of logs。 And instead of maximizing because again。

 pi torch lakes minimize functions instead of maximizing。

 we add a negative sign to minimize this whole thing。Okay， makes sense。

 So all of these little steps make sense。Makes sense on their own。And then， of course。

 we replace the probability， probability， the probability curve here with actual with the probability。

Function with the actual function there。嗯。So。All of this。On its face。Makes sense。Right。Yeah。

 and because， oh， I should， I should mention。 And because we had this， this function。

 the actual probability function was one over this。But that's but because that's one over。

 So log of one over a is equal to negative log of a， right， because it deals with， again。

 log identity。 So that's where this negative went， this that's where this one over went。

 It can got canceled out by this negative here。哎。So each one of these steps。

Each one of these is a littleeral step， but we get from。

Just here or something we get from this sigmoid function here。To here taking a bunch of little steps。

 But all these little steps together allow us to really get a nice little loss function going。

So we have to find the values of W that minimized this function。 So， of course。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_63.png)

So， of course， this becomes our。Laws function，a。This becomes our loss function。 If we wanted to。

 we could take the gradient directly。 This is， I think previous previous semesters。

 they took the gradient directly by taking the derivative with respect to W and doing all of this。

 I was a little tired last night。 I didn't want to do。

 I didn't want to go through and manually calculate the gradient。 So I just made the loss function。

I just made the loss function directly。 So again， same code as before this boiler plate。

 I'm sure you guys are tired of seeing this boilerplate， but again， this is our synthetic data。

 if x is if x is negative， then we want negative that we want the classification to be negative one。

 if x positive， we want the classification positive one just to generate some synthetic data and again。

 all we do is this。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_65.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_66.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_67.png)

Loss here that we defined in the previous slide， this sum of the log of the sum of all the data points where for each data point。

 we calculated log of one plus the exponential of x times W GD。And we have one parameter。

 so that one W plus divide。嗯。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_69.png)

And so。We just change around that log。 We do all that。



![](img/129dc44a9f4ea78dcd103d34f0f6b798_71.png)

Good boiler plates and map and。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_73.png)

Oh， there we go。And we get something that looks pretty reasonable， right？



![](img/129dc44a9f4ea78dcd103d34f0f6b798_75.png)

We get a logistic function that gives you a one every time we every time most， I mean。

 every time the data set is equal to one， the class classification is equal to one and a 0。

 every time the classification is equal to negative one， which is what we want。Right， so。第二。

So that's logistic classification。There's more to it。

 There's more caveats to to logistic classification， namely our loss， the types of loss functions。

 how we could， how we could fine tune it， how we could do it for multiple classes。 But you know。

 this actually served as a good input so。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_77.png)

I will stop there。 Oh right on time。 That's surprising。 So we'll stop there。 Have a good weekend。

 Home for dueoo Monday， and then we'll talk about， we'll continue talking about classification and logistic regression Tuesday。

 and then we'll go on to， I think， pie toch optimizes and stuff after that。😊，Yeah。

 have a good weekend， guys。

![](img/129dc44a9f4ea78dcd103d34f0f6b798_79.png)

![](img/129dc44a9f4ea78dcd103d34f0f6b798_80.png)