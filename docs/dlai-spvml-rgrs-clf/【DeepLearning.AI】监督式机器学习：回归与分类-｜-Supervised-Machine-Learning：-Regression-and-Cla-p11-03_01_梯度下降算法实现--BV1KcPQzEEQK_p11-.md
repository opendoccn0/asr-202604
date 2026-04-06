# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p11-03_01_梯度下降算法实现--BV1KcPQzEEQK_p11-

To fit the parameters of a logistic regression model。

 we're going to try to find the values of the parameters W and B that minimize the cost function J of W and B and we again apply gradient descent to do this let's take a look at how。



![](img/3620843ac34aa4f2e7c6bcdc67b4c939_1.png)

In this video， we'll focus on how to find a good choice of the parameters W andB。

After you've done so， if you give the model a new input X。

 say a new patient at the hospital with a certain tumor size and age that needs a diagnosis。

 the model can then make a prediction or it can try to estimate the probability that the label Y is1。

The algorithm you can use to minimize the cost function is gradient descent。

Here again is the cost function， and so if you want to minimize the cost J as a function of W and B。

 well here's the usual gradient descent algorithm where you repeatedly update each parameter as the o value minus alpha the learning rate times this derivative term。

Let's take a look at the derivative of J with respect to WJ， this term up on top here。

 where as usual， J goes from1 through n， where n is the number of features。

If someone were to apply the rules of calculus， you can show that the derivative with respect to Wj of the cost function capital J is equal to this expression over here is1 over m times the sum from1 through m of this error term that is。

F minus the label Y times。X， J。Here this XIJ is the J feature of training example I。

Now let's also look at the derivative of J with respect to the parameters of B。

It turns out to be this expression over here and is' quite similar to the expression above。

 except that it is not multiplied by this X superstr I sub J at the end。So just as a reminder。

 similar to what you saw for linear regression， the way to carry out these updates is to use simultaneous updates。

 meaning that you at first compute the right hand side for all of these updates。

 and then simultaneously overwrite all the values on the left at the same time。

So let me take these derivative expressions here and plug them into these terms here。

This gives you gradient descent for logistic regression。

Now one funny thing you might be wondering ishu， that's weird。

 these two equations look exactly like the am we had come up with previously for linear regression。

 so you might be wondering is linear regression actually secretly the same as logistic regression？

Well， even though these equations look the same， the reason that this is not linear regression is because the definition for the function F of x has changed in linear regression。

 F of x is this is wx plus B， but in logistic regression。

 F of x is defined to be the sig1 function applied to wx plus B。

So although the algorithm written looked the same for both linear regression and logistic regression。

 actually there are two very different algorithms because the definition for F of x is not the same。

When we talked about gradient descent for linear regression previously。

You saw how you can monitor gradient descent to make sure it converges。

 you can just apply the same method for logistic regression to make sure it also converges。

I've written out these updates as if you're updating the parameters WJ1 parameter at a time。

Similar to the discussion on vectorized implementations of linear regression。

 you can also use vectorization to make gradient descent run faster for logistic regression。

I won't dive into the details of the vectorized implementation in this video。

 but you can also learn more about it and see the code in the optional labs。

So now you know how to implement gradient descent for logistic regression。

You might also remember feature scaling when we were using linear regression where you saw how feature scaling that is scaling all the features to take on similar ranges of values。

 say between negative1 and plus one， how that can help gradient in descent to converge faster feature scaling applied the same way to scale the different features to take on similar ranges of values can also speed up gradient in descent for logistic regression。



![](img/3620843ac34aa4f2e7c6bcdc67b4c939_3.png)

In the upcoming optional lab you also see how the gradient for logistic regression can be calculated in code。

 this will be useful to look at because you also implement this in a practice lab at the end of this week。

After you run gradient in descent in this lab， therell be a nice set of animated plots that show gradient in descent in action。

You see the sigmoid function， the contour plot of the cost， the 3D surface plot of the cost。

 and the learning curve all evolve as gradient descent runs。

There will be another optional lab after that， which is short and sweet。

 but also very useful because I'll show you how to use the popularsed Learn library to train the logistic regression model for classification。

Many machine learning practitioners in many companies today use PsL regularly as part of their job。

 and so I hope you check out the Ps learn function as well and take a look at how that is used。



![](img/3620843ac34aa4f2e7c6bcdc67b4c939_5.png)

So that's it， you now know how to implement logistic regression this is a very powerful。

 very widely used learning algorithm and you now know how to get it to work yourself。

 congratulations。😊，In this video， we'll look at what the overall process of supervised learning is like。

Specifically， you see the first model of this course。

 a linear regression model that just means fitting a straight line to your data is probably the most widely used learning algorithm in the world today。

 and as you get familiar with linear regression， many of the concepts you see here will also apply to other machine learning models。

 models that you see later in this specialization。

![](img/3620843ac34aa4f2e7c6bcdc67b4c939_7.png)

Let's start with a problem that you can address using linear regression。

 say you want to predict the price of a house based on the size of a house。

 This is an example we see earlier this week。We're going to use the data on house sizes and prices from Portland。

 a city in the United States， here with a graph where the horizontal axis is the size of the housing square feet。

 and the vertical axis is the price of house in thousands of dollars。

Let's go ahead and plot the data points for various houses in the data。Here at each data point。

 each of these little crosses is a hose with a size and the price that it most recently was sold for。

Now， let's say you're a real estate agent in Portland and you're helping a client sell her house。

 and she's asking you， how much do you think you're going get for this house？

This data set might help you estimate the price she could get for it。

You start by measuring the size of thehull， and it turns out that herhu is 1250 square feet。

 How much do you think this house could sell for。One thing you could do is you can build a linear regression model from the dataset。

 your model will fit a straight line to the data， which might look like this。

And based on this straight line fit to the data， you can kind of see that if a holes is 1。

250 square feet。It will intersect the best foot line over here。

And if you trace that to the vertical axis on the left， you can see the prices maybe around here。

 say about $220，000， So this is an example of what's called a supervised learning model。

 we call this supervised learning because you are first training your model by giving a data that has the right answers because you get the model examples of houses with both the size of the house as well as the price that the model should predict for each house。

Where here the prices that is the right answers are given for every house in the data set。

This linear regression model is a particular type of supervised learning model。

 is color regression model because it predicts numbers as the output like prices and dollars。

 Any supervised learning model that predicts a number such as 220000 or 1。5 or negative 33。

2 is addressing what's called a regression problem。

 So linear regression is one example of a regression model but there are other models for addressing regression problems  too。

 and we'll see some of those later in course 2 of this specialization。And just to remind you。

 in contrast with the regression model， the other most common type of supervised learning model is called a classification model。

 a classification model predicts categories or discrete categories such as predicting if a picture is of a cat nowo or a dog wolf。

Or if given the medical record， it has to predict if a patient has a particular disease。

You see more about classification models later in this course as well。

 so as a reminder about the difference between classification and regression in classification there are only a small number of possible outputs if your model is recognizing cats versus dogs that's two possible outputs or maybe you're trying to recognize any of 10 possible medical conditions in a patient。

So if there's a discrete finite set of possible outputs， we call it a classification problem。

 whereas in regression there are infinitely many possible numbers that the model could output。

In addition to visualizing this data as a plot here on the left。

There's one other way of looking at the data that would be useful。

 and that's a data table here on the right。The data comprises a set of inputs。

 This would be the size of the house， which is this column here。 It also has outputs。

 You're trying to predict the price， which is this column here。

Notice that the horizontal and vertical axis correspond to these two columns， the size。And the price。

And so if you have， say，47 rows in this data table。

 then there are 47 of these lower crosses on the plot of the left。

 each cross corresponding to one row of the table。For example。

The first row of the table is a house with size 2104 square feet。 So that's。Around here。

And this house sold for $400，000， which is around here。So this first row of the table is plotted as。

This data point over here。Now let's look at some notation for describing the data。

This is notation that you find useful throughout your journey in machine learning。

As you increasingly get familiar with machine learning terminology。

 this would be terminology they can use to talk about machine learning concepts with others as well。

 since a lot of this is quite standard across AI。You be seeing this notation multiple times into specialization。

 so it's okay if you don't remember everything the first sign through。

 it will naturally become more familiar over time。The data that you just saw and that is used to train the model is called a training set。

Note that your client's Hu is not in this data set because it's not yet sold。

 so no one knows what its price is。So to predict the price of your client's health。

 you first train your model to learn from the training set。

 and that model can then predict your client's health's price。In machine learning。

 the standard notation to denote the input here is lowercase X。

 and we call this the input variable is also called a feature or an input feature。For example。

 for the first house in your training set， x is the size of the house， so x equals 2，104。

The standard notation to denote the output variable， which you're trying to predict。

 which is also sometimes called the target variable is lowercase y。And so here。

 why is the price of thehu？And for the first chain example， this is equal to 400。 So y equals 400。

So the data set has one row for each house， and in this bi training set。

 there are 47 rows with each row representing a different training example。

We're going to use lowercase M to refer to the total number of training examples。

 and so here M is equal to 47。To indicate a single training example。

 we're going to use the notation parentheses x comma y， so for the first training example， x comma Y。

 this pair of numbers is 2104， comma 400。Now we have a lot of different training examples。

 we have 47 of them in fact， so to refer to a specific training example。

 this will correspond to a specific row in this table on the left。

I'm going to use the notation x superscript in parentheses I comma， Y superscript in parentheses I。

The superscript tells us that this is the IF training example。Such as。The first。

 second or third up to the 47th training Apple。I here refers to a specific row in the table。

So for instance， here is the first example。When I equals one in the training set。

And so x super strip1。Is equal to 2104 and y superscript 1 is equal to 400。

And let's add the superscript one here as well。Just a note。

 this super stripped eye in parentheses is not exponation。 So when I write this。

This is not x squared。This is not X power 2。 It just refers to the second training example。

 So this I is just an index in the training set and refers to row I in the table。



![](img/3620843ac34aa4f2e7c6bcdc67b4c939_9.png)

In this video you saw what a training set is like as well a standard notation for this driving this training set in the next video。

 let's look at what it'll take to take this training set that you just saw and feed it to learning algorithm so that the algorithm can learn from this data Let's see that in the next video。

