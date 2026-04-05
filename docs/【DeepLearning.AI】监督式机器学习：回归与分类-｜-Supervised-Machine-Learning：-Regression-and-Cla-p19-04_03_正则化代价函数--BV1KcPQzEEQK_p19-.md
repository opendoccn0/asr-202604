# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p19-04_03_正则化代价函数--BV1KcPQzEEQK_p19-

In the last video， we saw that regularization tries to make the parameteral values W1 through WN small to reduce overfitting。



![](img/3161cfc991686dfcd4ddf1b73baa3921_1.png)

In this video， we'll build on that intuition and develop a modified cost function for your learning algorithm they can use to actually apply regularization。

 Let's jump in。Recall this example from the previous video in which we saw that if you fit a quadratic function to this data。

 it gives a pretty good fit， but if you fit a very high order polynomial you end up with a curve that overfits the data。

 but now consider the following。Suppose that you had a way to make the parameters W3 and W4 really。

 really small， say close to zero。平そ难民。Let's say instead of minimizing this objective function。

 this is a cost function for linear regression。Let's say you were to modify the cost function and add to it 1000 times w3 squared plus 1000 times w4 squared。

 and here I'm just choosing 1000 because it's a big number。

 but any other really large number would be okay。So with this modified cost function， you'd in fact。

 be penalizing the model if W3 and W4 are large， because if you want to minimize this function。

 the only way to make this new co function small is if W3 and W4 are both small， right？

Because otherwise， this 1000 times W v squared and 1000 times W4 square terms are going to be really。

 really big。So when you minimize this function， you're going to end up with w3 close to 0 and W4 close to 0。

 so we're effectively nearly canceling out the effect of the features executed and x the power4 and getting rid of these two terms over here。

And if we do that， then we end up with a fit to the data that's much closer to the quadratic function。

 including maybe just tiny contributions from the features execute and X the4。

And this is good because it's much better fit to the data compared to if all the parameters could be large and you end up with this wggly quadratic function more generally here's the idea behind regularization。

 the idea is that if there are smaller values for the parameters。

 then that's a bit like having a simpler model， maybe one with fewer features which is therefore less prone to overfitting。

On the last slide， we penalize， or we say we regularized only W3 and W4。But more generally。

 the way that regularization tends to be implemented is， if you have a lot of features。

 say 100 features， you may not know which are the most important features and which ones to penalize。

 so the way regularization is typically implemented is to penalize all of the features or more precisely you penalize all the WJ parameters and it's possible to show that this will usually result in fitting a smoother。

 simpler， less wggly function that's less prone to overfitting。So for this example。

 if you have data with 100 features for each host， it may be hard to pick in advance which features to include and which ones exclude。

 so let's build a model that uses all 100 features。So you have these 100 parameters， w1 through W100。

 as well as 101st parameter B。Because we don't know which of these parameters are going to be the important ones。

 let's penalize all of them a bit and shrink all of them by adding this new term Lada times the sum from J equals 1 through n。

 where n is 100 the number of features of Wj squared。

This value Lada here is the Greek alphabet Lada and is also called a regularization parameter。

So similar to picking a learning rate alpha， you now also have to choose a number for Laer。

A couple things I would like to point out。By convention。

 instead of using Lada times the sum of Wj squared。

We also divide Lada by 2 m so that both the first and second terms here are scaled by 1 over 2M。

It turns out that by scaling both terms the same way。

 it becomes a little bit easier to choose a good value for Lada and in particular。

 you find that even if your training set size grows， say you find more training examples。

 so M the training set size is now bigger the same value of Lada that you have picked previously is now also more likely to continue to work if you have this extra scaling by 2M。

Also， by the way， by convention， we're not going to penalize the parameter B for being large in practice it makes very little difference whether you do or not and some machine learning engineers。

And actually， some learning algorithm implementations will also include Lada over 2 m times the B square term。

But this makes very low difference in practice， and the more common convention which we' used in this course is to regular only the parameters W brought into parameter B。

So to summarize。In this modified cost function， we want to minimize the original cost。

 which is a mean squared error cause， plus additionally the second term。

 which is called the regularization term。And so this new cost function trades off two goals that you might have。

Trying to minimize this first term encourages the algorithm to fit the training data well by minimizing the squared differences of the predictions and the actual values。

And trying to minimize the second term， the a also tries to keep the parameters Wj small。

 which will tend to reduce overfitting。The value of Lada that you choose specifies the relative importance or the relative trade off or how you balance between these two goals。

Let's take a look at what different values of launder will cause your learning algorithm to do。

Let's use the housing price prediction example using linear regression。

 so F of x is the linear regression model。If Lada was set to be zero。

 then you're not using the regularization term at all because the regularization term is multiply by zero。

 and so if Lada was zero， you end up fitting this overly weeklyly。

 overly complex curve and it overfits。So that was one extreme of if lambda was zero。

 let's now look at the other extreme， if you set lambda to be a really， really， really large number。

 say lambda equals 10 to the power of 10。Then you're placing a very heavy weight on this regular term on the right。

 and the only way to minimize this is to be sure that all the values of W are pretty much very close to zero。

So if Lada is very， very large， the learning algorithm will choose W1， W2。

 W3 and W4 to be extremely close to0， and thus F of x is basically equal to B。

 and so the learning algorithm fits a horizontal straight line and underfis。To recap， if La is zero。

 this model will overfit， if La is enormous like10 to the power of 10， this model will underfi。

 and so what you want is some value of Lada that is in between that more appropriately balances these first and second terms of trading off minimizing the mean square error and keeping the parameters small。

And when the value of Lada is not too small and not too large， but just right。

 then hopefully you end up able to fit a fourth order polynomial， keeping all of these features。

 but with a function that looks like thisis。

![](img/3161cfc991686dfcd4ddf1b73baa3921_3.png)

So that's how regular works When we talk about model selection later into specialization。

 we'll also see a variety of ways to choose good values for Lada。In the next two videos。

 we'll flesh out how to apply regular to linear regression and logistic regression and how to train these models with gradient in desent。

 with that you be able to avoid overfitting with both of these algorithms。



![](img/3161cfc991686dfcd4ddf1b73baa3921_5.png)

Now let's dive more deeply into gradient descent to gain better intuition about what it's doing and why it might make sense。

Here's the gradient descent algorithm that you saw in the previous video。And as a reminder。

 this variable， this Greek symbol alpha is the learning rate。

And the learning rate controls how big of a step you take when updating the model's parameters W and B。

So this term here， this D over DW， this is a derivative term and by convention in math。

 this D is written with this funny font here， and in case anyone watching this as a PhD in math or as an expert in multivariary calculus。

 they may be wondering that's not the derivative， that's the partial derivative and yes they'd be right。

 but for the purposes of implementing a machine learning algorithm。

 I'm just going to call it derivative and don't worry about these little distinctions。

So what we're going to focus on now is get more intuition about what this learning rate and what this derivative are doing and why when multipied together like this。

 it results in updates to parameters W and B that makes sense。In order to do this。

 let's use a slightly simpler example where we work on minimizing just one parameter。

So let's say that you have a cost function J of just one parameter Wview where W is a number。

This means that gradient in descent now looked like this。

 W is updated to W minus the learning rate alpha times D over Tw of J of w。

And you're trying to minimize the cost by adjusting the parameter W。

So this is like our previous example where we had temporarily set B equal to zero。

With one parameter w instead of2， you can look at two dimensional graphs of the cost function J instead of three dimensional graphs。

 let's look at what gradient descent does on dysfunction J of W。

Here on the horizontal axis is parametered W and on the vertical axis is the cost J of W Now let's initialize gradient descent with some starting value for W let's initialize it at this location so imagine that you start off at this point right here on the function J。

What gradient descent will do is it will update W to be w minus learning rate alpha times d over dw of J of w。

Let's look at what this derivative term here means。

A way to think about the derivative at this point on the line is to draw a tangent line。

 which is a straight line that touches this curve at that point。In math。

 the slope of this line is the derivative of the function J at this point。And to get the slope。

 you can draw a little triangle like this， and if you compute the height divided by the width of this triangle。

 that is the slope。So for example， the slope might be you know two over1， for instance。

 and when the tangent line is pointing up into the right， the slope is positive。

 which means that this derivative is a positive number， so is greater than 0。

And so the updated W is going to be W minus the learning rate times some positive number。

The learning rate is always a positive number， so if you take W minus a positive number。

 you end up with a new value for W that is smaller。So on the graph， you are moving to the left。

 youre decreasing the value of W。And you may notice that this is the right thing to do if you go is to decrease the cost J because when we move toward the left on this curve。

 the cost J decreases and you're getting closer to the minimum for J， which is over here。So so far。

 grade in descent seems to be doing the right thing。Now let's look at another example。

 let's take the same function J of w is above， and now let's say that you initialize gradient descent at a different location。

Say by choosing a starting value for W， that's over here on the left。

So that's this point of the function J。Now the derivative term remember is D over dw of J of w and when we look at the tangent line at this point over here。

 the slope of this line is a derivative of j at this point。

 but this tangent line is sloping down into the right。

 and so this line sloping down into the right has a negative slope， In other words。

 the derivative j at this point is a negative number， For instance， if you draw a triangle。

 then the height like this is negative2 and the width is1 so the slope is negative2 divided by one which is negative2 which is a negative number。

So when you update W， you get W minus the learning rate times a negative number。

And so this means you subtract from W a negative number。

But subtracting a negative number means adding a positive number。 and so you end up increasing W。

Because subtracting a negative number is the same as adding a positive number to W。

So this step of gradient descent causes w to increase。

 which means you're moving to the right of the graph and your cost J has decreased down to here。

And again， it looks like gradient In descent is doing something reasonable。

 it's getting you closer to the minimum。So hopefully。

 these last two examples show some of the intuition behind what the derivative term is doing and why this helps gradient descent change W to get you closer to the minimum。



![](img/3161cfc991686dfcd4ddf1b73baa3921_7.png)

I hope this video gave you some sense for why the derivative term in gradient descent makes sense One other key quantity in the gradient descent algorithm is the learning rate alpha How do you choose alpha what happens if it's too small or what happens if it's too big in the next video let's take a deeper look at the parameter alpha to help build intuitions about what it does as well how to make a good choice for a good value of alpha for your implementation of gradient descent。

