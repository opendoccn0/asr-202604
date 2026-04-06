# 【全集】伊利诺伊大学-机器学习中的编程方法-中英字幕-1080P-p15-Lecture-14---多层感知器--BV1Rww4zXE9a_p15-

Alright。Okay。Alright。嗯。All right， I think we should begin。 and why not？So。Welcome back， everyone。

Hope everyone's break went well。I hope it was nice and restful。And I hope you're。

 I hope it's not too hard getting back into this silly of things。嗯。Yeah， so。Today。

 so we discussed in the first part prior to midterm1， we discussed a bunch of stuff。

 We basically discussed all the major utilities that we need to create deep neural networks。

 We discuss gradient descent， optimization。 all the cool little tools that Pitorrch gives you so you don't have to write everything in nu。

 That's a huge boon。 Itll make hard lives a lot easier in the coming weeks。😊，嗯。

We discussed chain rule， computation graphs。 So at this point。

We know how to fit fit a function to a set of data， right。

So now that we know how to fit some simple function to a set of data and we have all the utilities that we need for that fitting。

 then。The only the only place to go from that from here is to get more complex functions， right。

 So that's what we're going to do in the latter part of this course。

 We're going to discuss more complex neural networks deeper。Deeper， bigger， all that good stuff。

 different architectures， all that good stuff。 And so today。

 we're gonna start off with a very simple version of a deep neural network。 That is a multi layer。😊。

Okay， so that's all we're going to do today。 We're gonna。

 we're going to discuss construction of multi layer networks， the usefulness of activation functions。

 why we need activation functions and。😊，And creating these multi layer networks in pitorrch。

 lots of example codes to do that。Yeah。And then the next time we're going to discuss convolutional neural networks。

 then recurrent neural networks， then Gaussian mixture models， principal component analysis。

 all that good stuff。 itll be fun。This is really the meat and potatoes of this stuff youre going to be tested on during interview。

So。Itll be fine。Anyway， so when we last left off。Or we last left off。

 We left off with pie torch and like data loaders and optimizations。 But slightly before that。

 we left off with logistic regression。That last was the last。

That was the last classification model we discussed。 and it works pretty well。

 So let's refresh our mind on what that was。 Basically， we have a。We have a。

 we have basically a linear model， and we pair that with some。Some logistic equation。

 You pass a linear model through a logistic equation。 And that is what a logistic neural network is。

 That is what a logistic regression model is， right， So as we know。In the linear model。

 each of these， each of these components of Z are called logs。

There a little bit of that to remember that terminology that we discussed。

 so these are each one logical units， and then you pass these logics to a logistic model。

 So doing binary if we're doing binary classification。

 we could use a simple sigmoidto model thats we use I don't know in countless lectures in the first part of this course。

But if we're doing multiclass logistic regression， we use the soft max function。

 which is basically extending that sigmoidto model to multiple different classes。So。For now on。

 we're gonna pretty much do everything through softftm。

So all we need to do is have a linear model that takes in a set of input X。

And then it produces a linear output。And then we pass this linear output to the softmax function to get the probability that a that the probability that the model believes that a input is。

That a input belongs to a particular class， Z。APart class wide。Okay， that's all we're doing there。So。

嗯。So。That's all well and good。We saw how well this works on many different data sets。

 and we had we had， we used， I mean， we created so many artificial data sets。

 especially with Psyit learn to see to use Somax and to see how well it works in categorizing binary classes and。

More to binary， multi class class。So that's all well and good。

 We could you guys could you could return to those lectures if you need further proof that this works in some cases。

But。Let's go on to a different example that we haven't seen before。

 Let's construct a new mode of data that isn't necessarily linearly separable。 Okay， so， no。

 this code is too large。 So I am going jump out of the slide format a little bit。

 So let's construct a new data set。And so all I wanted to。

 all we want to do with this new data set is we want to create a two classes that aren't necessarily linearly separable。

 Okay， we want to， we want to explore the limits of logistic progress。So。

How do we create the data set？ Well， we basically took two。 We basically computed two circles。

And then added some random noise here。 So if you want the actual code on how we created this data set。

 you could go here。 it's a very simple， it's a very simple calculation of a circle with some additional noise and going around and having basically a center center for each and then having a radius and then basically plotting points along the along the。

Along the circumference of the circle in a particular manner，So that the actual computation of the。

 the actual construction of this data set is not necessarily important。 What is important here。

Is simply that there is no one line that we could draw to separate these two values。Right。

 because if we try to draw any line， if we， for instance， try to draw a line。Like there。

 we're going to get a ton of values that are misclassified。 If we try to draw a line like there。

 we're going to get a ton of values that are misclassified。 Okay。

 so this is what's known as a non linearly separable data set。So。This is important to note。

 because there are。There are， there are optimization methods that require。

That require a priori knowledge that a data set be linearly separable。

 we don't get into that in this course， but for instance， if you're doing support vector machines。

 certain certain schemes， schemes for support vector machines is notably hard margin。

 support vector machines that is a requirement that the data set be linearly separable。

 we should the data set is not when we did support vector machines， we basically discuss soft margin。

Back the machines。If you guys want to know more about that， I highly recommend。

Alex Schwing's course pattern recognition， I think it's 544。He goes into this in great deals too。

So we have a data set that is not linearly separable now。Not the end of the world， necessarily。嗯。But。

It might make our lives harder。 So let's。Go back。Here。Okay， so let's try out a logistic。Model。

 a logistic regression model on this data。 And for the purposes of this exercise。

 we won't worry about creating a separate training， validation testing， split I mean。

 I know we discussed that last time with the data loaders。 But in this case， this is。

 this is just like a proof of concept， right， We're not actually trying to create a model that。

And we're not trying to create a model that will be released publicly。嗯。So。Let's。

 look let's recap what our logistic ceron。Move is visually。I want to say node。Its visually。

 and that is a linear model。And followed that feeds into a logistic function。 Okay。

 so this will be a new。 this is a new。 This is where we introduce a news term。

 which is simply a perceptron， namely a。Function。A function that namely。

 this is a perception is simply a function that takes in a。Linear is。

 is simply it takes in a logict and outputs a particular。

 the result of a particular activation function。 This whole thing together is known as a perception。

And this is， and so， when we have。When we talk about multi layer perceptrons。

 where we talk about basically having this this perceptron feed into another perceptron。

 which shes into another perceptron， which shes into another。So that's what that's what per on me。

It's a very old term， I think， from the 60s when they when people first century。Regression models。

 that's the terminology they used。So。We have this single perceptron。Linear model， x1 times weight 1。

 x2 times weight2 plus a bias。 You sum them all up。 You get a particular logic。

 You pass this logic into a logistic function， namely softftmax。And so let's do that code。

 And if we do it。There we go。

![](img/87a2b714819f0217f430cdbffc274130_1.png)

We get this。Kind of beautiful。 I must。Kund of beautiful but。Not ideal。But it makes sense， right。

 The whole issue with this data set。Is that its not logistically it's not linearly separable okay。

We see end。 But But we at our current moment only have a linear perceptron available to us。

We have only this thing。This thing right here， that is a linear function that feeds into a sigma curve。

 So we're， so the barrier we're gonna get。Is a linear is a straight line， right， That's the limit。

We can't get a curved line because this is literally the sum of X1， W1 plus X2 W2。Plus， B。

So all we so all we have is a single， is a single straight line。



![](img/87a2b714819f0217f430cdbffc274130_3.png)

And when we feed it into the machine。It's gonna try to make the straight line fit the data as best as it can。

Which it doesn't do too terribly， honestly。It starts off at a very high loss。

And then we get sort of that exponential decay curve。

 and we sort of settle out down particular at a particular loss value here。As we。

 as the model optimizes around the minimum。And。The classification accuracy pretty much Peters out around。

80。7 in%。Which。Makes sense， because。The best thing that this could do is pretty much this line shows that it classifies all these points correctly。

 It classifies these points correctly， but there are just some points right at the ends that it can't manage you classified correctly。

 And yet， this is the best， this is the best line， because if we do a line in any other direction。

 if we have， for instance， a line like this， we're gonna get way more values misclassified。

 If we have a line like this。 We're gonna get way more values to classifiedify。 So。The good news is。

 the model is working。As intended。The bad news is。The intended function is not sufficient for what we want。

Really， what we want is a barrier that could curve itself around。These。Curve itself around the class。

 right， that would be nice。So。

![](img/87a2b714819f0217f430cdbffc274130_5.png)

Question becomes， how do we get that。嗯。Question becomes， how do we get that。And specifically。

Let's look at the actual function。 Let's look at the actual。Class。

 let's look at the actual model class。 So if we go to our two layer model， which is oops。

 multi class logistic regression。I'm gonna。Sorry。😔，I am gonna。Go back， multiclass linear aggression。

There we go。Multticlass on your。No， most class logistic regression， sorry。Okay。

 so multiclass logistic regression。 remember that it is simply a weight matrix。Basically。

 we have an input dimension， and we have a number of classes， okay。

The multiclass linear regression is simply a weight is simply a matrix of。

Its simply a two by two matrix in this dimension。 And so the important thing to remember is that this weight matrix right here。

Is literally this。And we have a particular bias because in our code， we actually。

 we don't need to define the bias。 We just set biases equal to true。

 And so the high to implement a bias。So。This whole model。Is。This right here。These lodges right here。

Okay， so why am I emphasizing this。Wa。If we know。That。The if we know that Z is defined by basically。

 we know that Z is equal to， or I should say Z1 is equal to W1 times X 1。I mean，W1。00。W 0。

1 times x 1。0， w 0， W1，1 times x 1，1。Thatll make that sense。

 and that will make more sense in a minute。 if we know the C is equal to W1 times x 1。

Or W1 times x plus B1。 What we could do is actually plot the line。

 We could plot what the barrier is equal to。 And that is， in fact， what we do right here。Thank you。

No， that this one。Did my format9， No， I know it wass wrong。



![](img/87a2b714819f0217f430cdbffc274130_7.png)

Area。There go。That is， in fact， what we do rightre here。Instead of actually。

 instead of just being like， okay， we're just plotting the probabilities and stuff。

 we could actually plot。The barrier by looking at the particular weight matrix here。And devices。

Andmp plotting what these are equal to。And all we need to do， oh。

 it's probably a good thing to go to show you how to do that。



![](img/87a2b714819f0217f430cdbffc274130_9.png)

I should have put the actual meat of that function here。 I just put it all in one class one cell。

 so all we need to do to do that is simply go into the model。

 we say model what are all the name parameters we loop on all the name parameters we look for to parameters that require gradients because there are multiple there are many parameters that are just sort of bookkeing stuff for pytorch。

 so we want to look for the parameters that you're actually。Iterating on。

 and then you print those parameters there， right， So this is a very useful function because now we are able to look。

😊。

![](img/87a2b714819f0217f430cdbffc274130_11.png)

It actually plots the separation。 The ideal separation that's。

Pi to optimizes two in order to separate one class from the other class。Okay， so。So， to reiterate。

The problem is that there is only one separation。And I should say there is one separation because since we're using softftmax。

 there there is one barrier for positive positive classes and there's one barrier。

 we do one barrier for both one barrier for positive case and other barrier for the negative case。

Okay。I just we don't if we did logistic regression。

 we could do a single barrier that separates the two classes， but。We should get used to softmax。

 So the reason， so the reason there's two is because there's two outputs。

So because there's two outputs where there's two barriers。



![](img/87a2b714819f0217f430cdbffc274130_13.png)

So。What we want。So。The provided data set。The two moon data set is clearly separable by a curvy line。

 but currently， we only have a single straight line。So。



![](img/87a2b714819f0217f430cdbffc274130_15.png)

What do we do well。What if we have more lines， What if we have more， more separations。

 and then we add them together。That's the idea behind multi layer network。

And that's what we're going to do next。So， let's try that。



![](img/87a2b714819f0217f430cdbffc274130_17.png)

Let's try that。back into slide mode。We'd like to implement barriers that aren't just straight lines。

 but are also curves。And。Let's， for a moment， just ignore training， ignore optimizations and stuff。

 How could we get a curve。Brier going。How could we get， How could we implement a curve barrier so。

Let's say we have the following code。O。Let's say we have the following code and in fact I have two particular types。

 I have two particular values that this weight matrix can be。

 exact this is the exact same class that I did for logistic regression just trying to mess with the actual values directly。

So。I'm just setting up two different values， right， So let's。

 let's go up and let's look at this first custom weight here。So custom weight values。 So， again。

 I'm not optimizing。 This is just a random set of values that defines a particular set of barriers in the code。

 right， straight lines。 Okay， so I have the weight matrix for the multiclass religious regression， I。

😊，Have a set of particular values。 I copy those particular values into the weight matrix。By the way。

 it's important you do things this way， because if you try to do things the other way by just defining a。

 well， by simply saying， like， this is equal to a。Tensor。

 then you lose a lot of the linear functions and all of that。 You don't want to do that。

 So that's why I did things this way。 I just copy the values。into the linear weights， worsely。

So just a piece of code you might want to refer to later。If we do the custom weights and biases。

 the first set of custom weights and biases。We could get。等会。We could get a particular。Boundary。

Or actually。Let me real quick run。I want to make sure that it's running correctly。Like kernel。Area。

 yeah， okay。All right。 Just wanted to make sure。I restarted the kernel right before class。嗯。So。

 we have a。So for the first set of values， custom weights and bias is one。We have。A particular line。

Right， a particular line， not the optimal one。It's not terrible， but it's not the optimal one。开。

This is one barrier。Now， if we change the if we change it to some other values。Okay。

 and notice that all I'm doing here， the only difference between custom weights and biases 1 and custom weights and biases 2 is simply the negative sign on the X。

On the and on the X bias。And so what's the expected barrier？If I change the， since I change the。

Negatives here。Does anyone have idea of how the barrier will let athlete these factor。Yeah。

 it will be flipped along perfect。 F along the X axis。

 That's much better than the way I would have put it， so。😊，If we run it again。Ideally。

 it goes flip along X axis， right？So we have two different barriers。And。They are different。

 One goes like this。One goes like this。 The other one goes like this。And what we want。Is the ability。

 And so we have two different barriers。 One goes like this。 One goes like this。 And you know what。

It would be really， really swell if we could just add the two together。Right。

 that's really what we want。 We want the ability to add both of these particular boundaries together to get the sum of the boundary。

 to get some sort of curve going。Okay， so how do we do that。Well。

We could do that by having two layers instead of one。 Oh， yeah。 do you have a question。one。

So basically you're doing the method with the during the multiclass。Basically the multiclass。

 the multiclass logistic regression lecture had when we trained multiple logistic regression models and then pick the one that was most confident for each class。

 that's sort of the same idea， right， Yeah， so that's a good idea。 And you could absolutely do that。

 a little bit tedious。😊，It is a little bit tedious especially if you get a ton of barriers going。

 but that's， that's excellent where your mind is at。

 I'm going to propose some something slightly different。😊，So， what we could do。

It simply create a new model。 So before we had a single perceptron。

That fed into the logistic regression。Now。And just have two perceptrons。Alsoible with two weights。

 And actually， this should be like weight 3 and weight 4。 that's bad for these are and bias2。

 these are markedly。 Sorry about that。 But all we need to do is instead of having a single single feeding into feeding into the sigmoid function。

 We just have just sum two logicts feeding into the sigmoid function。

 So let's see what we get in that case。😊，So how do we do this well。En code， well。

 all we really need to do。Is have。Yeah。All we really need to do is simply have both the barrier functions。

 So instead of having so in this case， we have the first barrier function with the bias there。

 then this is the second barrier function with that bias。 Remember the first barrier。

 The second barrier is the same as the first barrier， except with the x value flipped。

 the X y and the bias value slips。😊，So we have we simply have these two barriers。 these。

 we simply have these two barriers。 We simply define a row for each one of the barrier functions。

 Okay， And then we multiply this by x。 And so what will this gives us。 This will give us Z1 and Z2。

This weight matrix times x gives a C1 and Z2。 And then if we want to sum those two together。

We simply， what do we do， We multiply it by a two by one matrix。 Okay， In this case。

 I am multiplying it by a two by two matrix， but I am simply doing that because the first row represents the positive。

The， the positive class and the second row represents the negative class。 Okay， again。

 we're using multi class， multi class。Cross entropy， multiclass， softm logistic regression。

 So we have to have a output for each for each deposit class， and negative class。 So visually。

 we're thinking， what's the probability for the positive class。

 Because probability for positive class should be one minus the probability for an negative class。

Intellectually， we， I mean， but in code， we have to have one for each。 Okay。

 so that's all that's the only reason for this last for this second output。 I have。

 I have two rows because I need one row for positive， one row for night。But otherwise。

 doesn't matter。Doesn't matter because to get the positive up there。

 I simply need to sum the two barriers together and to sum the two barriers together， I have。

I simply multiply it by。A1 by two matrix。 Yep， because Z is a two by one matrix。

 I multiply by one by two matrix。 And then that sums the two logics together。 Does that make sense。

So。And and I don't put any biases。 We could， I mean， you could adjust the biases and stuff later。

 You could play around with it later。 But， but that's all this， that's all this class is doing。

 Basically just having two different， two different linear models defined。

 And then summing the two different linear models together。 I putting them。

 and because we're using binary because we're using。Cross entropy softm cross entropy。

 that adds in the logistic data adds in di function。 And we get。A particular。A particular barrier。

Okay， we get a barrier。 We have two different barriers represented by the black lines。



![](img/87a2b714819f0217f430cdbffc274130_19.png)

Okay， there we go。You have these two barriers that are defined like so。

And there is a bias shift because I am not doing the biases correctly。 Well。

 I did put a bias in the first layer。 So the there because of that， theres。

 there's a vertical shift because of that。But the more important thing。

 the most important thing that I just want to emphasize is that by adding the two different barrier lines together。

 you get a curve。Right。So hopefully this hopefully seeing this。

It'll become obvious why if you add more barrier curves。

 you could get even more complex shapes going。 You can get even more complex barriers going。

 even more complex cluster， even more complex， even more complex separations going。

Does that sort of make sense？So the reason we're doing multiclass。

 the reason we need multiple layers is because we want to define multiple potential barriers。

 And then we need another layer to sum those barriers up。Okay， to get something more complex。

 And then if we want to go even more complex。Like3 three layers，4 layers。 That's the same sort of。

 that's the same idea。 that goes more complex。 Let's say we wanted to go to three layers。 Well。

 if we have a barrier like this and another barrier like this。

 that would be that would each of those we would have two barriers on two curved barriers on the second layer。

 and then we want to summarize we want to sum up those two curved layers into a third。

 into a super curved layer on the third layer。😊，Does that make sense？

So that's why multiple layers become important。 And so this is just sort of a proof of concepts。

 But if we do something with。

![](img/87a2b714819f0217f430cdbffc274130_21.png)

But we could do something more complex now。I don't know how many of you caught this。

 but in when I defined this model。I， I did one very important thing。And specifically。

I separated these two layers by a particular what's known as a activation function。

 We've discussed activation functions before， right。

 the sigmoid function is a particular activation function。 Re is a particular activation function。

 An activation function is simply a non nonlinear function that takes in a particular input and maps it to a particular output。

Now， the question is。Why did I do this？Why did I actually put Why did I actually Why did I separate the first layer from the second layer。

By a particular activation function。So let me answer that right now。Let's try the。

 let's try what we just did without re real quick。 right。

 So we're do so we have the same multiclass linear regression。

 And all I'm doing here is commenting out the value。Okay， so if I comment out the value。

What happens in this case， well。If I run it。No。If I run it。And run thats。Then。I get a straight line。

 again。Okay， so。I have。 I could promise you that I'm not doing any optimization here， right。



![](img/87a2b714819f0217f430cdbffc274130_23.png)

I'm not doing any optimization here。 Remember， in this model， I am just。

 I'm just manually setting the barriers in the first， in the first layer。This，These are my barriers。

 I'm manually setting down。 These barriers are still the same。

 I'm still plotting these barriers here，But I'm doing difference is that instead of having some some activation function in between these two。

 I'm simply multiplying those barriers and summing them up and outputting them。Okay。So。

Before I was had those barriers， I put passed them through an activation function。

 and then I summed them up。Now。I'm taking the entire value of those of those layers and just summing them up and then outputting them。

So。Doing that， doing the second thing gives us。Something bad。 Well， it doesn't give us something bad。

 It just gives us something that we don't want， right， It gives us to sum of the two。

 It gives us sum of the two active。 It gives us the two， some of the two barrier functions。

But sum of the two barrier functions is just a straight line。

Which isn't the curved line that we want。 isn't， isn't the curve line that we saw before。

So what's so special about that activation function。Well。Let's think about it。Without the value。

The output is simply。First， layer。Goes into second layer plus bias。 Okay， in this case。

 we you set the bias to 0 without， that's without the activation function。Then if we do out the math。

If we do have the math， which we are perfectly able to。 I mean。

 this is just a normal algebraic function。 We could just do a normal algebra。 We could just sort of。

😊，We could just expand out the function。 We could multiply W2 by W1 x and multiply W2 by B1。

 And then so we get a new activation function that is W2 times W1 x plus W2 times the first bias plus the bias。

 the second bias。Okay。So。If。If we don't have anything between the layers。What happens is that。

 mathematically。This is still just a linear function。This mathematically。

 this stays a linear function。And really， the model will just treat this。These two weights here。

 as these two weight matrices here as a single weight matrix。

It's just going optimize it the same way that if we had just a little single W here。

 single weight matrix here。 It's going optimize it the same way。It's going stay the same。

 It's still a linear function。So you just are doing one big， big matrix multiply。And， I mean。

 I guess you have a more complex bias， But a bias is just a single value。 It's just a constant value。

 It's just gonna shift the line up down left right。 It's not really gonna do anything， so。

That doesn't help us。What's special about having an activation function。

 what's special about is that you break up the linearity。Of the model。So in the case of the。

 in the case of the rectified linear unit， remember， rectified linear unit was simply a。

 was simply a activation function that。If you that if it took in a positive value。

 it just passed that positive value through。 If it took in a negative value， it passed out a0。

 Basically， it would never output anything less than a0。 The activation function looked like this。

Right。So in that case， so because this value is not linear。It is。Its thresholds negative number。

 so it is a nonlinear function。Then you have a case where the new function becomes W2 times value W1 x。

 So this W2 cannot be passed through this value function into and just added to the W1 x。Okay。

 so because of that， you have two separate layers and because you have two separate layers。

 you get that curve。So Re bends the input space。By zeroing out the negative components of the input vector。

 And because of this， the network behaves differently in different regions of the input space。

 That's why you get that nice curve。 because in the left region， one of the in the left region。

 one of the barriers is prominent and the right region， the other barriers is prominent。Okay。

 and that's because when one of the barriers becomes negative。

 the re basically makes that barrier disappear。When， so you get a nice curve going there。

So returning back to our dual half moon example。And。The code is long。

 So I'm just going to jump back to the notebook form。

So we're returning back to our two half moonon example， knowing what we know。Knowing what we know。

 All we're gonna do。Is define two different layers。Okay， we're gonna define two different layers。

 and we're just gonna make the intermediate layer some number of elements long some number of elements large。

In this case， we're gonna make the intermediate layer 8 elements 8 elements smaller， right。

 So having a。So。I should say I'm gonna go， I'm gonna jump ahead。 So all we're doing is basically。

 we have a bunch of inputs。 And now we're mapping。 we're gonna have a bunch of intermediate what's called intermediate layers or hidden layers。

And then we're gonna go and pass these intermediate the outputs of these intermediate layers to the output layer。

Okay， so we could choose really any number of elements。

 We could choose any size of intermediate layer in this case。Right， in the case of the half moon。

 I mean， in this particular case， we could choose a size of8。 It doesn't really matter。

 We still have a input size of two inputs。 The input is two dimensional。

 We have an output size of two classes。Okay， so we have a layer that's two elements。

 Then we have a hidden layer。That's 8 elements。 And then we have an output layer。

 That's two elements again。Okay。So we define the model。 like so。

 And the most important thing is we add a non linear activation function in between the two layers。

And so that that allows us to have barriers combine in a way that curves the sum the sum summative barrier around the classes。

And then we optimize。 in this case， we optimize。 And so having a 8 hidden layers means we okay。

 so we do all of this。

![](img/87a2b714819f0217f430cdbffc274130_25.png)

And so， we gets a function。That looks like so。 Okay， which looks pretty good， actually。

It is a nice curve layer， and it curves around the classes。 Okay。

 so what we so where as before we had a single straight line。

 Now we're effectively getting multiple straight lines。😊，So if we look more closely。

 if we look at the actual values of this weight matrix。

 if we look at the actual values of this first matrix weight matrix。



![](img/87a2b714819f0217f430cdbffc274130_27.png)

![](img/87a2b714819f0217f430cdbffc274130_28.png)

And then draw them。 We will find that we have eight different barriers defined by this first weight matrix。



![](img/87a2b714819f0217f430cdbffc274130_30.png)

![](img/87a2b714819f0217f430cdbffc274130_31.png)

Like so， so each of these black lines。Each of these black lines here corresponds to a difference weight matrix。



![](img/87a2b714819f0217f430cdbffc274130_33.png)

And then these black lines all sum up to give you a sum barrier that curves around the different half moons。

 That basically gives you a non linear， a nonlinear。嗯。Class barrier in the 2D space。Okay。

 and actually， if you analyze this sort of single barriers here， you could， for instance， see these。

 the point at which these two barriers intersect is the point at which this barrier curve goes from going up to curving down。

 the point at which these barriers intersect is the point at which this these at which the total barrier goes from going down to curving up。

So if you play around with this model， you could very easily see how having multiple linear barriers on the first layer。

Gets sum together into one non linear barrier in the second layer。And then again。

 this is you don't necessarily only have to do two layers， but the idea is the same。 If you have。

 for instance， three layers， the second layer would give you multiple nonlinear barriers。

 you can have one barrier that's like this you could have one barrier that's like this。

 And then the third layer would sum up all those nonlinear barriers into a new nonlinear barrier and so on and so forth。

 and that's how you scale up a model basically you start off with a bunch of linear barriers。

 you get bunch of nonlinear barriers， you sum those nonlinear barriers up into some some more super nonlinear barriers and and then you sum up those super nonlinear barriers into exceptionally into a set of exceptionally nonlinear barriers and so on。

 that's the beauty of deep neural networks， that you could effectively construct very many different types of nonlinear functions from multiple linear functions。

This， this is and this is related。 This comes up in many， many different aspects of computing。

 constructing something nonlinear from something that is linear。

 This is basically the premise behind all the computer computer graphics， right。

 Every single computer graphic， Every single image we see is just a single triangle polygon。

 And then you put a whole bunch of triangles together。 and you get something， some 3D。Complex shape。

Same thing here。 You put a bunch of linear barriers together。 You get some super。

 you get some complex non nonlinear barrier。 You put a bunch of those together。

 You get something even more complex and so on and so on and so on all the way down the line。

Does that make sense？Okay， okay， so I hopefully have beaten in。No， hopefully。

 but I think I have beaten in that horse to death。

![](img/87a2b714819f0217f430cdbffc274130_35.png)

嗯。为I mean。You could do any activation function that you really want。 I think almost。

 I think I've tried most of these activation functions。

 and they all work okay in the in the model in the code above。

 So I would encourage you to try it out to just change re to sigmoid or whatever you want and try to see what different activations to give you。

😊，The major points， the major important thing is that the non activation functions are non nonlinear。

 which almost all activation functions that pyth gives you are。 I mean， I don't， I don't think。

Is there， I don't know if I got a check。 Is there a defined linear activation function。

 I don't think it needs to be， because you just something together， but I could always be wrong。

 I could always just be a function for the sake of it。 But yeah。

 but Piytor gives you a whole bunch of different non nonlinear activation functions。 Yeah。

 if you guys want to experiment with the code just downloaded off the site。 Just change。

Just change this line。Just change the model， yeah， change， change this line right here。Line 11。

 instead of value， you could do tangent or sigmoid or whatever。 You can see how that affects things。

It does affect the model， but I mean， it it still will give you sort of that complex nonlinear barrier。

Yeah。嗯。

![](img/87a2b714819f0217f430cdbffc274130_37.png)

Yeah， I think I think all of that makes sense。 Any questions so far， No， okay。

 so that is the concept behind。 that is， that is the concept behind deep neural net。

 And let's go back to here。

![](img/87a2b714819f0217f430cdbffc274130_39.png)

查吗？All right， so now back to some definitions。The model we created is known as a two layer the model we created is known as a two layer perceptron。

 a individual weight a perceptron is simply is simply one of the layers okay so similar to that diagram we showed above。

 It's simply a perceptron is simply deconcatetnation is simply is simply input vector is simply one vector being fed into another vector and then transformed by some nonlinear activation function。

 That is what's called a perceptron。嗯。The concatenation of multiple perceptrons separated by nonlinear activation functions is known as a multilayer perceptron for obvious reasons。

 Basically you have linear bunch of linear barriers。 you get a bunch of linear barriers output here。

 you get you put a bunch of nonlinear barriers into this input。

 you get a bunch of nonlinear barriers into this and so on and so forth。So。Every layer。

 So what's important is that even though it's not shown， every layer is。嗯。

Every layer is followed by an activation of function。 Oh， come on。

Every layer is followed by activation function。And is referred to as a hidden layer if it separates the input and outputs of the model。

 So all in the model we have a input layer that simply takes in a bunch of inputs。

 we have that output layer that simply outputs some values。

 the probability of that probability that a class belongs a class， a input belongs to class K。

And then all the layers in between those two are called hidden layers because you don't see them。

 You don't interact with them directly。 Hopefully that makes sense。嗯。

And every layer has an input and output dimension。That be basically is， oh。

 every layer has an input and output dimension。 that is a hyper parameter of the model architecture。

 And that's very important because at least in the standard neural network models that you're gonna see。

 you are going to see。那回来。I'm gonna jump back to。The model， yep。

In the standard neural networks models that you see。

 the one thing you have to define is simply the size of your layers。

You don't get too dynamically defined the size of your layers after effects。

What do you think the a computer would do， Let's say， let's say you， the computer allowed you to。

 let's say you said it to your computer。 You know what。

 not only can you change the weights inside the matrices。

 but you could also change the size of the matrices themselves as well。

 What do you think will happen。Yeah， please。Yeah， the computer would just make the matrices as large as host。

 because why not， right， so。😊，so， I mean， there are sort of evolution algorithms that basically allow you to change the structure of your model as you evolve things。

 But those typically you have to come up with some constraint for the size of your model。

 is something there has to be some function that constrains the model size。 So in this case。

 the the simple neural network models we're considering the only thing that you must must define is the size of your layers。

Right， and and I mean， and the order and structure of your layers and all that。 Okay。

 so just the architecture of your model is the thing that you have to define。

 And then you could just set everything to start off at some random variable。

 And the the computer will try to figure out if if it makes if everything will work。

 But the size of your layers and the activation functions between the layers。

 you have to define that what's actually kind of nice is that。😊。



![](img/87a2b714819f0217f430cdbffc274130_41.png)

![](img/87a2b714819f0217f430cdbffc274130_42.png)

Did I put this here？嗯。Tau is trainable， right， Yeah， in some in some。

 in some for some activation functions， you have parameters that could be that you have parameters in the activation function that could be trainable。

 So tau， I think in this case， is trainable。 There are some more complex activations that could be slightly adjusted by the optimization parameter。

 But that's a more complex optimization。Anyway， so with deep neural nets， your job is basically。

Make sure you define the system architecture。 That's it。So in this case， we defined a。

We define so in the previous instance， we defined a two layer， two layer。

 multi layer a two layer perceptron model in this case this will be called a three layer perceptron model because you have one to three layers。

 typicallyy you don't include the input layer into in the sort of name because the input layer is just sort of copying with the input value right it doesn't really do anything。

So in this case， this is a three layer， three layer perceptron。

 And you could go on to like a 20 layer perceptron also。嗯。Or 100。100。

Although probably theres a diminishing， there's a lot of diminishing returns on that。Okay， so。

Last example， I promise。One more example， so。One reason is that multilayer perceptionors are so good or are so useful is because。

 you know， before we had。We had。Arguably， what what was a beautiful but kind of simple classification data set。

 Okay， there are more complex classification data sets。 So， for instance， a classic one。

 besides the Ms number data sets。 there is the Mnes fashion data sets。

 which gives you a 2028 by 28 pixel image of particular clothing items。

 And your job is basically to classify the image as。😊，You know， what is this a of pants？A dress。

 a sandal， a shirt， a bag， etc ce。28 by 28 images。 It's hard to believe that at one point in time。

 this was actually this was actually hard for computers to render so。

So this is a small So this is a huge data set。 Actually， did I write down。

I don't remember the true size。 Okay， I'm not gonna oh， good look。Oh is it precise size。



![](img/87a2b714819f0217f430cdbffc274130_44.png)

Fashsion in this。Yeah，10000 examples。Yeah， or oh no， no， no， no。 Oh yeah。 It's 80000 examples。

 I think，60000 trainings examples test that of 10000。 Oh。

 I guess they want us to split the training into validation and training set。 Okay。

 so 70000 examples。 they don't， they don't define a particular validation set that's okay。



![](img/87a2b714819f0217f430cdbffc274130_46.png)

So the M， So this is the， this is what's called the Mnes data set Mist， like the。

National Institute of Standards。What does NIS stand for， what was the last word in the N。

 National Institutes of Standards， not weights。嗯。Oh， Sanders and technology， right。Yeah， so。

National Sanders， they have a lot of such data sets。 So the， I mean。

 everyone's familiar with the Mni number data set。 This is this is pretty much the same thing。

 You accept the fact that this is clothing items。 Ims are a bit more complex， but。

What's nice is that this is a 202028 by 28 great gray skill image of clothing items。

 And so that it's a relatively simple data set。 So what we could do is simply。😊，Its simply。Creates。

拿给了。There we are。We could create a model。And in this case， we， we could create a。3 layer model。

Oht know， Two layer model。 Yeah， only a two layer model。 simple two layer model。

 We have an input dimension， which is。28 by 28， That's the number of pixels in the data set。

 We have some hidden layer dimension， and we have an output dimension。

 So the output dimension is the number of。Number of classes in this。

 in the case of the Ms fashion data set there are 10 classes， shirt， shoes， bag， pants。Pullovers。

 I'm forgetting a bunch of them。 I think I think it differentiates sandals and sneakers。

 something like that。 But there is 10 output classes。 There are 28 by 28 inputs。

 So that will give you 784 input dimension。And then there's some number of hidden。

 Then then there's whatever you want your hidden layer size to be。 So in this case， we're。

 we're gonna make our hidden layer size 1，28。 Why， because it seems to work pretty well。

 but it isn't too big， isn't too big。嗯。And so we define， again， a2 layer， a2 layer。

 multi layer perceptual model where first layer goes to where first layer goes to the goes from the input to active to the hidden layer。

 which is the input dimension to the hidden layer1， that matrix。

 And then we have some particular activation function， which we。

which we defined as in this code re again， you could come here and change the activation function of the hidden layer and then we have a second layer。

 which is hidden layer to output。 So we have 10 class 10 So we have 10 output classes。

 So that's why we need the output dimension to be 10。And then the hidden layer。

 So it comes from the hidden layer。 So whatever the dimension of the hidden layer is has to be the first dimension of the of the weight matrix weights。

 And by the way。This this matrix here corresponds to the weights in between the nodes。



![](img/87a2b714819f0217f430cdbffc274130_48.png)

RightI think everyone has that， is but that always confused me when I was first learning this。

 weight that the matrices correspond to the weights in between the notes and not these notes themselves。

These nodes themselves are the actual outputs of the mattrices of the matrix multiplications anyway。

So single， simple two layer perceptron。I mean， there's nothing special that we did here。

 The only other thing is that we're using a data loader to。Upload the Mni data sets。

 and we are using the。And we're downloading the ethnicNs data set from Torch Viion， okay， so。

By the way， so if you run this code。Don't get annoyed， but it will， But if you run this code。

 it will download the fashion Mnes data set to your local folder。 That's how the torch vision works。

 Basically， you call this function。It， it sends it sends。It sends a request to。

I don't know the torch server， I don't know where who maintains the torch server。

 And so you download the actual fashion M this data set locally。 and then you run everything。

 It's not very big。 It's only a couple megabytes so。So simple two layer perceptron。

 We define our data load loader to give， give us batches of。Images。

 so we're doing stochastic gradient ascent over here。

 So this is how we do our this is how we train our optimizer。 So again。For every batch。

 we zero the grad。 We calculate the predictions by inputting the batch into the model。

 and then we calculate the loss by。Calculate by doing binary， by doing not binary。

 by doing multi multi class cross entropy loss on the predictions and the actual targets of the Y batch。

And then we calculate， and then we do the loss backwards。 and we do the optimizer step。

 All of this is very standard code that you've seen before。 And so if we run through this。

If we run through this， we get a particular decrease in our loss， a significant decrease in our loss。

 Our loss starts out at。2。Which is， you know， which is pretty high， and it ends around 00。0015ishh。

And then our training accuracy goes from。30。4% to almost 100%。

 as does and our validation accuracy goes to above 80 so。So it works pretty well。Right。

 so multi layer perceptionrons work pretty well。 But there is a slight problem。

 And the slight problem is。Thats with the fashion M this data set， you had a。

 you had an image that was 28 by 28 pixels large， right。

 And the reason that the pixels is so grainy because you want the input to be small because you're just trying to learn neural networks。

 and you don't want to deal with training on GPs or anything yet。

 So you need to have small images so you can train these things on your CPU。



![](img/87a2b714819f0217f430cdbffc274130_50.png)

![](img/87a2b714819f0217f430cdbffc274130_51.png)

![](img/87a2b714819f0217f430cdbffc274130_52.png)

The issue becomes when youre when you need to figure out larger images。 So， for instance。

 if your image is 256 by 256。And the out， the， the output of this layer has an identical size。

Then how many weights would be necessary， There will be around 4 billion weights necessary。

 I don't know if you guys keep track of L LMs， but the small LMs have on that orbit of magnitude。

 Theres a， I mean， the most popular small L M1 7 V has has 7 billion trainable parameters。

 And I could promise you that a simple two layer perceptron that has 4 billion parameters。

 even with 4 billion parameters is not nowhere near as useful as a large language model with 7 billion parameters。

 Okay， so that all that is to say that。I mean， in theory。

 you could probably conquer any problem by just having as large a simple multi layerer perception as possible。

 But there are limits。 That's why we have algorithms sort of computer science。

 Not everything can be handled through brute force， so。That's what we're gonna talk about next time。

 We're gonna talk about difference。 We're gonna talk about convolutional neural networks。

 which is sort of the next the next newest architecture to handle handle complex data handle large data inputs。

 So that's all we have for today。 homework and grades will be posted today or tomorrow。

 everyone did really well。 So yeah， don't worry about it。 But yeah。

 it will be posted today or tomorrow。 project descriptions will be posted within the week。

 And then we're setting we're still the architecture behind the evaluating the projects is still giving us a little bit of difficulty。

 So that's the reason for the delay。 But well post up the descriptions at minimum within the week。

 So thank you guys for coming today and I'll see you on Thursday。 Thanks guys。😊，H already。Hey。

What does activation。

![](img/87a2b714819f0217f430cdbffc274130_54.png)