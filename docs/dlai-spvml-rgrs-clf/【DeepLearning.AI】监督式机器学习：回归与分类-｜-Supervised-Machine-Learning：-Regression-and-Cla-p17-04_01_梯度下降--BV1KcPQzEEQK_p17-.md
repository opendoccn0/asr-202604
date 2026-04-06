# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p17-04_01_梯度下降--BV1KcPQzEEQK_p17-

Welcome back In the last video we saw visualizations of the cost function J and how you can try different choices of the parameters W and B and see what cost value that gets you。

It would be nice if we had the most systematic way to find the values of W and B that result in the smallest possible cost J of WB。

It turns out there's an algorithm called gradient descent that you can use to do that gradient descent is used all over the place in machine learning。

 not just for linear regression， but for training， for example。

 some of the most advanced neural network models， also called deep learning models。

Deep learning models are something you learn about in the second course。

So learning this two of gradienting descent will set up with one of the most important building blocks in machine learning here's an overview of what we'll do with gradient descent。

You have the cost function J of WB right here that you want to minimize。

In the example we've seen so far， this is a cost function for linear regression。

 but it turns out that gradient descent is an algorithm that you can use to try to minimize any function。

 not just a cost function for linear regression。Just to make this discussion on gradient descent more general。

 it turns out that gradient descent applies to more general functions。

 including other cost functions that work with models that have more than two parameters。

So for instance， if you have a cost function J as a function of W1 W2 up to WN and B。

Your objective is to minimize J over the parameters W1 to WN and B In other words。

 you want to pick values for W1 through WN and B that gives you the smallest possible value of J。

It turns out that gradient descent is an algorithm that you can apply to try to minimize this cost function J as well。

What you're going to do is just start off with some initial guesses or W and B In linear regression it won't matter too much what the initial values are。

 so a common choice is to set them both to0 so for example you can set w to0 and b to0 as the initial guess with the gradient decent algorithm what you're going to do is you'll keep on changing the parameters W and B a bit every time to try to reduce the cost J of WB until hopefully J settles at or near a minimum。

One thing I should note is that for some functions J that may not be a bow shape or hammer shape。

 it is possible for there to be more than one possible minimum。

Let's take a look at an example of a more complex surface plot J to see what gradient descent is doing。

This function is not a squared error cost function for linear regression with the squared error cost function。

 you always end up with a bow shape or hammock shape。

But this is the type of cost function you might get if you're training a neural network model。

 notice the axes。That is W and B on the bottom axes。For different values of W and B。

 you get different points on the surface J of WB， where the height of the surface at some point is the value of the cost function。

Now， let's imagine that this surface plot is actually a view of a slightly hilly outdoor park or a golf course where the high points are hills and the low points are valleys like so。

And I'd like you to imagine， if you will， that you're physically standing at this point on the hill。

 and if it helps you to relax， imagine that this loss of really nice green grass and butterflies and flowers is a really nice hill。

And your go is to start up here。And get to the bottom of one of these valleys as efficiently as possible。

So what the gradient descent algorithm does is you're going to spin around 360 degrees and look around an oso。

 If I were to take a tiny little baby step in one direction。

 and I want to go downhill as quickly as possible to a one of these valleys。

 What direction do I choose to take that baby step。 Well。

 if you want to walk down this hill as efficiently as possible。

 it turns out that if you're standing at this point in the hill and you look around。

 you may notice that the best direction to take your next step downhill is roughly that direction。

 mathematically this is the direction of steepest descent。

And it means that when you take a tiny baby little step。

 this takes you downhill faster than a tiny little baby step you could have taken in any other direction。

So after taking this first step， you're now at this point on the hill over here。

Now let's repeat the process， standing at this new point。

 you're going to again spin around 360 degrees and ask yourself。

 in what direction would I take the next little baby step in order to move downhill？

And if you do that and take another step， you end up moving a bit in that direction and you can keep going。

From this new point， you can again look around and decide what direction would take you downhill most quickly。

Take another step， another step， and so on until you find yourself at the bottom of this valley at this local minimum right here。

What you just did was go through multiple steps of gradient descent。

It turns out gradient descent has an interesting prop。

Remember that you can choose a starting point at the surface by choosing starting values for the parameters W and B when you performed gradient in descent a moment ago。

 you had started at this point over here， right？Now， imagine if you try gradient descent again。

 but this time you choose a different starting point by choosing parameters that place your starting point just a couple steps to the right over here。

If you then repeat the gradient descent process， which means you look around。

 take a little step in the direction of the sequence as descent。So you end up here。

 then you again look around， take another step and so on。

 and if you were to run gradient descent the second time。

 starting just a couple steps to the right of where we did it the first time。

Then you end up in a totally different valley。 This different minimum over here on the right。

The bottoms of both the first and the second valuess are called local minima。

 because if you start going down the first valley， creating descent won't lead you to the second value。

 and the same is true if you started going down the second value。

 you would stay in that second minimum and not find your way into the first local minimum。

So this is an interesting property of the gradient Incent algorithm。

 and you'll see more about this later。So in this video。

 you saw how gradient descent helps you go downhill In the next video。

 let's look at the mathematical expressions that you can implement to make gradient descent work Let's go on to the next video。

Now you've seen a couple of different learning algorithms。

 linear regression and logistic regression they work well for many tasks but sometimes in an application the algorithm could run into a problem called overfitting which can cause it to perform poorly。

What I'd like to do in this video is to show you what is overfitting as well as a closely related。

 almost opposite problem called underfitting。And in the next videos after this。

 I'll share with you some techniques for addressing overfitting in particular there's a method called regularization。

 very useful technique I use it all the time， but regularization will help you minimize this overfitting problem and get your learning algorithm to work much better so let's take a look at what is overfitting。

To help us understand what is overfitting。Let's take a look at a few examples。

 let's go back to our original example of predicting housing prices with linear aggression。

 where you want to predict the price as a function of the size of a house。

To help us understand what is overfitting， let's take a look at a linear regression example。

 and I'm going to go back to our original running example of predicting housing prices with linear regression。

Suppose your data set looks like this with the input feature x being the size of the  holes and the value why they're trying to predict the price of the  holes。

One thing you could do is fit the linear function to this data。And if you do that。

 you get a straight line fit to the data that maybe looks like this。

 but this isn't a very good model。Looking at the data。

 it seems pretty clearer that as the size of thehu increases， the housing prices kind of flatten out。

So this algorithm does not fit the training data very well。

 The technical term for this is the model is underfitting the training data。

Another term is the am has high bias。You may have read in the news about some learning algorithms。

 really unfortunately。Demonstrating bias against certain ethnicities or certain genders in machine learning。

 the term bias has multiple meanings。Checking learning algorithms for bias based on characteristics such as gender or ethnicity is absolutely critical。

But the term bias has a second technical meaning as well， which is the one I'm using here。

 which is if the A has underfit the data， meaning that it's just not even able to fit the training set that well。

 that there's a clear pattern in the training data that the Am is just unable to capture。

Another way to think of this form of bias is as if the learning algorithm has a very strong preconception。

 or we say a very strong bias， that the housing prices are going to be a completely linear function of the size。

Despite data to the contrary， so this preconception that the data is linear causess it to fit a straight line that fits the data poorly。

 leading it to undefit the data。Now， let's look at a second variation of a model。Which is？

If you instead fit a quadratic function to the data with two features， x and x squared。

 then when you fit the parameters W1 and W2， you can get a curve that fits the data somewhat better。

 maybe it looks like this。Also， if you were to get a new a house。

 that's not insati of five training examples。This model would probably do quite well on that new house。

So if you're a real estate agent， the idea that you want your learning algorithm to do well。

 even on examples that are not on the training set。That's called generalization。Technically。

 we say that you want your learning algorithm to generalize well。

 which means to make good predictions， even on brand new examples that it has never seen before。

So this quadratic model seems to fit the training set not perfectly， but pretty well。

 and I think go generalize well to new examples。Now let's look at the other extreme。

 what if you were to fit a fourth order polynomial to the data。

 so you have x x squared x cubed and x the fourth all as features。With this fourth order polynomial。

 you can actually fit the curve that passes through all five of the training examples exactly。

And you might get a curve that looks like this。This， on one hand。

 seems to do an extremely good job fitting the training data because it passes through all of the training data perfectly。

In fact， you'd be able to choose parameters that will result in the cost function being exactly equal to zero because the errors are zero on all five training examples。

But this is a very， you know， wigly curve， it's going up and down all over the place。

And if you have thishu size right here， the model would predict that this house is cheaper than houses that are smaller than it。

So we don't think that this is a particularly good model for protecting housing prices。

 the technical term is that we'll say this model has overfit the data or this model has an overfitting problem。

Because even though it fits a training set very well， it has fit the data almost too well。

 hence it's overfit， and it does not look like this model will generalize to new examples it has never seen before。

Another term for this is that the am has high variances。In machine learning。

 many people will use the terms overfit in high variances almost interchangeably and will use the terms underfit in high bias almost interchangeably。

The intuition behind overfitting or high variances is that the algorithm is trying very。

 very hard to fit every single training example， and it turns out that if your training set were just even a little bit different。

 say one house was priced just a little bit more little bit less。

 then the function that the algorithm fits could end up being totally different。

So if two different machine learning engineers were to fit this fourth order polynomial model to just slightly different data sets。

 they could end up with totally different predictions or highly variable predictions。

 and that's why we say the album has high variances。

Contrasting this rightmost model with the one in the middle。For the same house。

 it seems the middle model gives the much more reasonable prediction for price。

There isn't really a name for this case in the middle。

 but I'm just going to call this just right because it is neither underfit nor overfit。

So you can say that the goal of machine learning is to find a model that hopefully is neither underfitting nor overfitting in other words。

 hopefully a model that has neither high bias nor high variance。

When I think about underfitting and overfitting high buys in high variant。

 I'm sometimes reminded of the children's story of Goldilocks and the three bears。

In this children's tale， a girl called Goillots visits the home of a bear family。

There's a bowl of porridge that's too cold to a taste， and so that's no good。

There's also a bowl of porridge that's too hot to eat。So that's no good either。

 but there's a boa parish that is neither too cold nor too hot， the temperature is in the middle。

 which is just right to eat。So to recap， if you have too many features like the fourth for polynomial on the right。

 then the model may fit the training set well， but almost too well or overfit and have high variances on the flip side if you have two few features。

 then in this example like the one on the left it underfits and has high bias。

 and in this example using quadratic features， x and x squared that seems to be just right。

So far we've looked at underfitting and overfitting for a linear regression model， similarly。

 overfitting applies to classification as well。Here's a classification example of two features x1 and x2。

Where x1 is maybe the tumor size and x2 is the age of a patient。

 and we're trying to classify if a tumor is malignant or eye。

 as denoted by these crosses and circles。One thing you can do is fit a logistic regression model。

 just a simple model like this， where as usual G is the sigmoid function and this term here inside is Z。

So if you do that。You end up with a straight line as the decision boundary。

 this is the line where z is equal to zero that separates the positive and negative examples。

This straight line doesn't look terrible， it looks kind of okay。

 but it doesn't look like a very good fit to the data either。

So this is an example of underfitting or of high bias。Let's look at another example。

 if you were to add to your features these quadratic terms。

 then Z becomes this new term in the middle and the decision boundary that is where z equals zero can look more like this。

 more like an ellipse or part of an ellipse。And this is a pretty good fit to the data。

 even though it does not perfectly classify every single training sample in the training set。

Notice how some of these trusses get classifiedified among the circles。

But this model looks pretty good， I'm going to call it just right。

 and it looks like this will generalize pretty well to new patients。And finally。

 at the other extreme， if you were to fit a very high order polynomial with many。

 many features like these。Then the model may try really hard and contort or twist itself to find a decision boundary that fits your training data perfectly。

Having all these higher order polynomial features allows the algorithmm to choose this really overly complex decision boundary。

If the features are tumor size and age and you're trying to classify tumors as malignant or beign。

 then this doesn't really look like a very good model for making predictions。So once again。

 this is an instance of overfitting and high variances because this model。

 despite doing very well in the training set， doesn't look like or generalize well to new examples。



![](img/882ee51df2f58b6693097c4ac159f76d_1.png)

So now you've seen how an algorithm can underfit or have high bias or overfit and have high variances you may want to know how you can get a model that is just right In the next video we'll look at some ways you can address the issue of overfitting。

And we'll also touch on some ideas relevant for azureing underfitting， let's go on to the next video。



![](img/882ee51df2f58b6693097c4ac159f76d_3.png)