# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p18-04_02_应对过拟合--BV1KcPQzEEQK_p18-

Later into specialization we'll talk about debugging and diagnosing things that can go wrong with learning algorithms。

 you also learn about specific tools to recognize when overfitting and underfitting may be occurring。

But for now， when you think overfitting has occurred， let's talk about what you can do to address it。

Let's say you fit the model and it has high variance， it's overfit。

Here's our overfit house price prediction model。One way to address this problem is to collect more training data。

 so that's one option if you're able to get more data that is more training examples on sizes and prices of houses。

Then with the larger training set， the learning algorithm will learn to fit a function that is less wigly。

 so you can continue to fit a high order polynomial or some of the function with a lot of features and if you have enough training examples。

 it will still do okay。So to summarize。The number one tool you can use against overfitting is to get more training data。

Now getting more data isn't always an option， maybe only so many houses have been sold in this location。

 so maybe there just isn't more data to be had， but when the data is available。

 this can work really well A second option for addressing overfitting is to see if you can use fewer features。

In the previous video， our model's features included the size x as was the size squared that the x squared and x Q and x the4 and so on。

 these were a lot of polynomial features。So in that case。

 one way to reduce overfitting is to just not use so many of these polynomial features。

But now let's look at a different example。Maybe you have a lot of different features of a house with which to try to predict a price。

 ranging from a size， number of bedrooms， number of floors， the age。

 average income of the neighborhood， and so on and so forth to the distance to the nearest coffee shop。

 it turns out that if you have a lot of features like these，But don't have enough training data。

 then your learning algorithm may also overfit to your training set。Now。

 instead of using all 100 features， if we were to pick just a subset of the most useful ones。

 maybe size。Bedrooms。And the age of the halls。If you think those are the most relevant features。

 then using just that smaller subset of features， you may find that your model no longer overfis as badly。

Choosing the most appropriate seller features to use is sometimes also called feature selection one way you could do so is to use your intuition to choose what you think is the best seller features what's most relevant for predicting the price。

Now one disadvantage of feature selection is that by using only a subset of the features。

 the algorithm is throwing away some of the information that you have about the houses， for example。

 maybe all of these features or 100 of them are actually useful for predicting the price of a holes。

 so maybe you don't want to throw away some of the information by throwing away some of the features。

Later in course 2， you also see some algorithms for automatically choosing the most appropriate set features you use for prediction tasks。

Now this takes us to the third option for reducing overfitting， this technique。

 which we'll look at an even greater depth in the next video， is called regularization。

If you look at an overfit model。Here's a model using polynomial features， X X squared。

 X cube and so on， you find that the parameters are often relatively large。Now。

 if you were to eliminate some of these features， say if you were to eliminate the feature x4。

 that corresponds to setting this parameter to0。So setting a parameter to zero is equivalent to eliminating a feature。

 which is what we saw on the previous slide。It turns out that regularization is a way to more gently reduce the impacts of some of the features without doing something as harsh as eliminating it outright。

What regularization does is encourage the learning algorithm to shrink the values of the parameters without necessarily demanding that the parameter is set to exactly zero。

And it turns out that even if you fit a higher order polynomial like this。

So long as you can get the algorithm room to use smaller parameter values， W1，W2， W3， W4。

 you end up with a curve that ends up fitting the training data much better。

So what regular does is it lets you keep all of your features。

 but it just prevents the features from having an overly large effect。

 which is what sometimes can cause overfitting。By the way。

 by convention we normally just reduce the size of the WJ parameters that is W1 through WN。

 it kind of doesn't make a huge difference whether you regularize the parameter B as well。

 you could do so if you want or not if you don't， I usually don't and it's just fine to regularize W1W2 all the way to WN but not really encourage B to become smaller。

In practice， it should make very low difference whether you also regularize B or not。So to recap。

These are the three ways you saw in this video for addressing over5。One。

 collect more data if you can get more data， this can really help reduce overfitting。

Sometimes that's not possible， in which case some of their options are two。

Try selecting and using only a subset of the features。

You learn more about feature selection in course 2。

Three would be to reduce the size of the parameters using regularization this will be the subject of the next video as well。

Just for myself， I use regularization all the time。

 so this is a very useful technique for training learning algorithms。

 including neural networks specifically， which you see later into specialization as well。

I hope you also check out the optional lab on overfitting。In the lab。

 you will see different examples of overfitting and adjust those examples by clicking on options in the plots。

😊，You' also be able to add your own data points by clicking on the plot and see how that changes the curve that is fit。

You can also try examples for both regression and classification。

 and you really change the degree of the polynomial to be x x squared， x cubed， and so on。

The lab also lets you play with two different options for addressing overfitting。

 you can add additional training data to reduce overfitting and you can also select which features to include or to exclude as another way to try to reduce overfitting。

So please take a look at the lab， which I hope will help you build your intuition about overfitting as well as some methods for addressing it。

In this video you also saw the idea of regularization at a relatively high level I realized that all of these details on regularization may not fully make sense to you yet。

 but in the next video we'll start to formulate exactly how to apply regularization and exactly what regularization means and then we'll start to figure out how to make this work with our learning algorithms to make linear regression and logistic regression and in the future other algorithms as well avoid overfitting Let's take a look at that in the next video。



![](img/72aada3deeb653c15adcc7adae73fbe0_1.png)

![](img/72aada3deeb653c15adcc7adae73fbe0_2.png)

Let's take a look at how you can actually implement the gradient descent algorithm。

 let me write down the gradient descent algorithm。Herear is on each step。W。

 the parameter is updated to the old value of w minus alpha times this term d over dw of the cost function J of WB。

So what this expression is saying is update your parameter w by taking the current value of W and adjusting it a small amount。

 which is this expression on the right， minus alpha times this term over here， okay。

So if you feel like there's a lot going on in this equation its okay， don't worry about it。

 we'll unpack it together。First， this equal notation here。

 notice I said we're assigning W of value using this equal sign。

 so in this context this equal sign is the assignment operator。Specifically in this context。

 if you write code that says a equals C， it means take the value of C and store it in your computer in the variable A。

 or if you write a equals a+1， it means set the value of a to be equal to a+ 1 or increment the value of a by 1。

So the assignment operator in coding is different than truth assertions in mathematics。

 where if I write a equals C， Im asserting that is I am claiming that the values of A and C are equal to each other and hopefully I will never write a true assertion A equals a+1 because you know that just can't possibly be true。

So in Python and in other programming languages， truth assertions are sometimes written as equals equals。

 so you may see code that says a equals equals C if you are testing whether a is equal to C。

 but in math notation as we conventionally use it， like in these videos。

 the equal sign can be used for either assignment or for true assertion。

 and so I'll try the Miche is clear when I write an equal sign。

 whether we're assigning a value to a variable or whether we're asserting the truth of the equality of two values。

Now， let's dive more deeply into what the symbols in this equation means。

The symbol here is the Greek alphabet alpha。 And in this equation。

 alpha is also called the learning rate。 The learning rate is usually a small positive number between 0 and1。

 and it might be， say 0。01。What Alpha does is it basically controls how big of a step you take downhill。

So if Al is very large， then that corresponds to a very aggressive gradient in descent procedure where you're trying to take huge steps downhill。

And if Al is very small， then you'll be taking small baby steps downhill。

We'll come back later to delve more deeply into how to choose a good learning rate alpha。And finally。

 this term here。That's the derivative term of the cause function J。

Let's not worry about the details of this derivative right now。

 but later on you get to see more about the derivative term。

 but for now you can think of this derivative term that I drew a magenta box around as telling you in which direction you want to take your baby step and in combination with the learning rate alpha。

 it also determines the size of the steps you want to take downhill。Now。

 I do want to mention that derivatives come from calculus。

 and even if you aren't familiar with calculus， don't worry about it。

Even without knowing any calculus， you be able to figure out all you need to know about this divive term in this video and the mix。

One more thing， remember your model has two parameters， not just W but also B。

 so you also have an assignment operation to update the parameter B that looks very similar。

B is assigned the O value of B minus the learning rate alpha times this slightly different derivative term D over Db of J of WB。

So remember in the graph of the surface plot where you're taking baby steps until you get to the bottom of the value。

Well， for the gradient descent algorithm， you're going to repeat these two update steps until the algorithm converges。

 and by converges， I mean that you reach the point at a local minimum where the parameters W and B no longer change much with each additional step that you take。

Now， there's one more subtle detail about how to correctly implement gradient in descent。

You're going to update two parameters， W and B， right？So this update takes place for both parameters。

 WNB。One important detail is that for gradient descent， you want to simultaneously update W and B。

 meaning you want to update both parameters at the same time。

What I mean by that is that in this expression， you're going to update W from the old W to a new W。

And you're also updating B from its old value to a new value of B。

And the way to implement this is to compute the right side。

Computing this thing for W and B and simultaneously at the same time。

Update W and B to the new values。So。Let's take a look at what this means。

 here's the correct way to implement gradient descent， which does a simultaneous update。

This sets a variable temp W equal to that expression， which is W minus that term here。

Let's also set another variable temp B to that， which is b minus that term。

 so you compute both righthand size， both updates and store them into variables temp W and temp B。

Then you copy the value of temp W into W， and you also copy the value of temp B into B。Now。

 one thing you may notice is that this value of W is from before W gets updated。Here。

 notice that the pre update W is what goes into the derivative term over here， okay？In contrast。

 here's an incorrect implementation of gradient descent that does not do a simultaneous update。

In this incorrect implementation， we compute1W same as before， so far that's okay。

And now here's where things start to differ。 We then update W with the value in temp W before calculating the new value for the other parameter to B。

Next， we calculate temp B as b minus that term here。

 and finally we update B with the value in tempmp B。

The difference between the right hand side and the lefthand side implementations is that if you look over here。

 this W has already been updated to this new value and it this updated W that actually goes into the cost function J of WB。

It means that this term here on the right is not the same as this term over here that you see on the left。

And that also means this temp B term on the right is not quite the same as the temp B term on the left。

 and thus this updated value of a B on the right is not the same as this updated value for variable B on the left。

The way that gradient deent is implemented in code。

 it actually turns out to be more natural to implement it the correct way with simultaneous updates。

When you hear someone talk about gradient descent， they always mean the gradient descent where you perform a simultaneous update of the parameters。

If however， you were to implement non-simultaneous update。

 it turns out it will probably work more or less anyway。

 but doing it this way isn't really the correct way to implement it is actually some other algorithm with different properties。

 so I would advise you to just stick to the correct simultaneous update and not use this incorrect version on the right。



![](img/72aada3deeb653c15adcc7adae73fbe0_4.png)

So that's straight in descent in the next video we'll go into details of the derivative term。

 which you saw in this video， but that we didn't really talk about in detail。

Derivatives are apo of calculus and again if you're not familiar with calculus， don't worry about it。

 you won't need to know calculus at all in order to complete this course or this specialization and you'll have all the information you need in order to implement gradient descent。

Coming up in the next video we'll go over derivatives together and you come away with the intuition and knowledge you need to be able to implement and apply gradient descent yourself I think thatll be an exciting thing for you to know how to implement so let's go on to the next video to see how to do that。

