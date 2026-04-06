# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p20-04_04_学习率--BV1KcPQzEEQK_p20-

![](img/058cd36e0e826001f857200459669427_0.png)

The choice of the learning rate alpha will have a huge impact on the efficiency of your implementation of gradient descent and if alpha the learning rate is chosen poorly gradient descent may not even work at all In this video let's take a deeper look at the learning rate This will also help you choose better learning rates for your implementations of gradient descent。

So here again is the gradient descent rule W is updated to be W minus the learning rate alpha times the derivativeive term to learn more about what the learning rate alpha is doing。

 let's see what could happen that the learning rate alpha is either too small or if it is too large。

For the case where the learning rate is too small， here's a graph where the horizontal axis is w and the vertical axis is the cost J。

 and here's a graph of the function J of W。Let's start creating descent at this point here。

If the learning rate is too small， then what happens is that you multiply your derivativeive term by some really。

 really， really small number， so you're going to be multiplying by number alpha that's really small。

 like 0。0000001。And so you end up taking a very small baby step like that。Then from this point。

 you're going to take another， you know， tiny， tiny little baby step。

But because the learning rate is so small， the second step is also just minuscu。

The outcome of this process is that you do end up decreasing the cost J， but incredibly slowly。

So here's another step and another step， another tiny step until you finally approach the minimum。

 but as you may notice， you're going to need a lot of steps to get to the minimum。

 So to summarize if the learning rate is too small， then gradient descent will work。

 but it will be slow， it will take a very long time because it's going to take these tiny tiny baby steps and is's going to need a lot of steps before it gets anywhere close to the minimum。

Now， let's look at a different case。What happens if the learning rate is too large？

 Here's another graph of the cost function。 And let's say we saw gradient in descent with W at this value here。

 So is actually already pretty close to the minimum。So the derivative points to the right。

 but if the learning rate is too large， then you update W via a giant step to be all the way over here and that's this point here on the function J。

So you move from this point on the left all the way to this point on the right。

 and now the cost has actually gotten worse。 It has increased because it has started out at this value here。

 and after one step， it actually increased to this value here。Now。

 the derivative at this new point says to decrease W。But when the learning rate is too big。

 then you may take a huge step going from here all the way out here。

So now you've got to this point here。And again， if the learning rate is too big。

 then you take another huge step with an acceleration iteration and way overshoot the minimum again。

So now you're at this point on the right and one more time you do another update and end up all the way here。

 and so you're now at this point here。So as you may notice。

 you're actually getting further and further away from the minimum。

So if the learning rate is too large， then gradient descent may overshoot and may never reach the minimum。

And another way to say that is that gradient descent may fail to converge。And may even diverge。

So here's another question you may be wondering。What if your parametered W is already at this point here so that your cost J is already at a local minimum。

What do you think one step of gradient descent will do if you've already reached a minimum？

So this is a tricky one。When I was first learning this stuff。

 it actually took me a long time to figure it out， but let's work through this together。

Let's suppose you have some cost function J。And the one you see here isn't a square error cost function。

 and this cost function has two local minima corresponding to the two valuess that you see here。Now。

 let's suppose that after some number of steps of gradient descent， your parameter w is over here。

 say equal to5。And so this is the current value of W。

 This means that you're at this point on the cost function J， and that happens to be a local minimum。

Turns out if you draw a tangent to the function at this point， the slope of this line is 0。

 and thus the derivativeive term here is equal to0 for the current value of W。

And so your gradientding descent update becomesW is updated to W minus the learning rate times 0。

 where here that's because the derivative the term is equal to 0。And this is the same as saying。

 let's set W to be equal to W。So this means that if you're already at a local minimum。

 gradient descent leaves W unchanged because it just updates the new value of W to be the exact same old value of W。

So concretely， let's say if the current value of w is 5 and alpha is 0。1， After one iteration。

 you update W as W minus alpha times 0 and it is still equal to 5。

So if your parameters have already brought you to a local minimum。

 then further gradient descent steps do absolutely nothing， it doesn't change the parameters。

 which is what you want because it keeps the solution at that local minimum。

This also explains why gradient descent can reach a local minimum。

 even with a fixed learning rate alpha。Here's what I mean。To illustrate this。

 let's look at another example， here's a cost function J of w that we want to minimize。

 let's initialize gradient descent up here at this point。If we take one update step。

Maybe it'll take us to that point。And because this derivative is pretty large。

 braing descent takes a relatively big step， right？

Now we're at this second point where we take another step。

And you may notice that the slope is not as steep as it was at the first point。

 so the derivative isn't as large， and so the next update step will not be as large as that first step。

Now read this third point here and the derivative is smaller than it was at the previous step and will take an even smaller step。

As we approach the minimum， the derivative gets closer and closer to0， so as we run gradient descent。

 eventually we're taking very small steps until you finally reach a local minimum， so just a recap。

As we get nearer a local minimum， gradient descent will automatically take smaller steps。

And that's because as we approach the local minimum， the derivative automatically gets smaller。

 and that means the update steps also automatically gets smaller。

 even if the learning rate Al is kept at some fixed value。

So that's the gradient In descent algorithm。You can use it to try to minimize any cost function J。

 not just the mean squared error cost function that we're using fold linear regression。



![](img/058cd36e0e826001f857200459669427_2.png)

In the next video， we're going to take the function J and set that back to be exactly the linear regression models cost function。

 the mean squared error cost function that we had come up with earlier。

And putting together gradient descent with this cost function that will give you your first learning algorithm。

 the linear regression algorithm。In this video we'll figure out how to get gradient descent to work with regularized linear regression let's jump in。

 here's a cost function we've come up with in the last video for regularized linear regression。



![](img/058cd36e0e826001f857200459669427_4.png)

The first part is the usual squared error cost function。

 and now you have this additional regularization term where Lada is the regularization parameter。

 and you'd like to find parameters W and B that minimize the regularized cost function。

Previously we were using gradient descents for the original cost function。

 just the first term before we added that second regular term。And previously。

 we had the following gradient descent algorithm， which is that we repeatedly update the parameters Wj and B for J equals 1 through n according to this formula。

 and B is also updated similarly。Again， alpha is a very small positive number called the learning rate In fact。

 the updates for a regularized linear regression look exactly the same。

 except that now the cost J is defined a bit differently。Previously。

 the derivative of J with respect to WJ was given by this expression over here。

 and the derivative respect to B was given by this expression over here。

Now that we've added this additional regularization term。

 the only thing that changes is that the expression for the derivative in respect to WJ ends up with one additional term。

This plus lambda over m times WJ。And in particular， for the new definition of the co function J。

 these two expressions over here， these are the new derivatives of J with respect to Wj and the derivative of J with respect to B。

Recall that we don't regularize B， so we're not trying to shrink B。

 that's why the updated B remains the same as before。

 whereas the updated W changes because the regularization term causes us to try to shrink WJ。

So let's take these definitions for the derivatives and put them back into the expression on the left to write out the gradient descent algorithm for regularized linear regression。

So to implement gradient descent for a regular linear Russian。

 this is what you would have your code do。Here's the update for WJ for J equals 1 through n and here's the update for B。

 and as usual， please remember to carry out simultaneous updates for all of these parameters。Now。

 in order for you to get this algorithm to work， this is all you need to know。

 but what I'd like to do in the remainder of this video is to go over some optional material to convey a slightly deeper intuition about what this formula is actually doing。

 as well as chat briefly about how these derivatives are derived。

The rest of this video is completely optional， it's completely okay if you skip the rest of this video。

 but if you have a strong interest in math， then stick with me。

 it's always nice to hang over with you here and through these equations perhaps you can build a deeper intuition about what the math and what the dus are doing as well。

 so let's take a look。Let's look at the update rule for WJ and rewrite it in another way。

We're updating WJ as。1 times Wj minus alpha times lambda over m times Wj。

 so I've moved the term from the end to the frontier。

And then minus alpha times1 of a M and then the rest of that term over there。

So we just rearranged the terms a little bit。And if we simplify。

 then we're saying that Wj is updated as Wj times1 minus alpha。Times Lada over M。

Minus alpha times this other term over here， and you might recognize this second term as the usual gradient descent update for unregularized linear regression。

This is the update for linear regression before we had regularization。

 and this is the term we saw in week two of these calls。

And so the only change when you add regularization is that instead of Wj being set to be equal to Wj minus alpha times this term is now w times this number minus the usual update。

So this is what we had in week one of this course so what is this first term over here Well alpha is a very small positive number。

 say 0。01 lambda is usually a small number， say one or maybe 10。Let's say Lada is1 for this example。

 and M is the training set size， say 50。And so when you multiply alpha lambda over M。Say 0。

01 times 1 divided by 50， this term ends up being a small positive number， say 0。0002。And thus。

1 minus alpha lambda over m is going to be a number just slightly less than1， in this case， 0。9998。

And so the effect of this term is that on every single iteration of gradient in descent。

 you're taking WJ and multiplying it by 0。9998， that is by some numbers slightly less than 1 before carrying out the usual update。

So what regularization is doing on every single iteration is you multiping W by a number slightly less than1 and that has the effect of shrinking the value of WJ just a little bit。

 so this gives us another view on why regularization has the effect of shrinking the parameters Wj a little bit on every iteration and so that's how regularization works。

If you're curious about how these derivative terms were computed。

 have just one last optional slide that goes through just a little bit of the calculation of the derivative term again。

 this slide and the rest of this video are completely optional。

 meaning you won't need any of this to do the practice labs and a quizzes。

So let's step through quickly the derivative calculation。The derivative of J， with respect to。

WJ looks like this。Recall that F of x for linear regression is defined as w dot x plus B。

Or W dot product X plus B。And it turns out that by the rules of calculus。

 the derivatives look like this is 1 over 2 m times the sum I equals 1 through M。Of W dot x plus B。

Minus y times 2 xj plus the derivative of the regularization term。

 which is lambda over 2 m times 2 Wj。Notice that the second term does not have the summation term from J equals1 through n anymore。

The toolss cancel out here and here and also here and here。

And so it simplifies to this expression over here。And finally， remember that Wx plus b is F of x。

 and so you can rewrite it as this expression down here。

So this is why this expression is used to compute the gradient in regularized linear regression。



![](img/058cd36e0e826001f857200459669427_6.png)

So you now know how to implement regular linear regression using this。

 you really reduce overfitting when you have a lot of features in a relatively small training set。

 and this should let you get linear regression to work much better on many problems。

In the next video， we'll take this regularization idea and apply it to logistic regression to avoid overfitting for logistic regression as well。

 let's take a look at that in the next video。😊。