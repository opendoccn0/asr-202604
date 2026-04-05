# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p05-02_01_逻辑回归成本函数--BV1KcPQzEEQK_p5-

Remember that the cost function gives you a way to measure how well a specific of the parameters fits the training data and it thereby gives you a way to try to choose better parameters In this video we'll look at how the squared error cost function is not an ideal cost function for logistic regression and we'll take a look at a different cost function that can help us choose better parameters for logistic regression。



![](img/f74992895ea0daf2847301edd16148af_1.png)

Here's what the training set for a logistic regression model might look like。

 where here each row might correspond to a patient that was paying a visit to the doctor and wound up with some sort of diagnosis。

As before， we'll use M to denote the number of training examples。

Each training example has one or more features such as the tumor size， the patient's age。

 and so on for a total of n features。And so let's call the features x1 through Xn。

And since this is a binary classification task， the target label Y takes on only two values。

 either zero or1。And finally， the logistic regression model is defined by this equation。Okay。

 so the question you want to answer is， given this training set。

 how can you choose parameters W and B？Recall for linear regression。

 this is the squared error cost function The only thing I've changed is that I put the1 half inside the summation instead of outside the summation。

 and you might remember that in the case of linear regression where F of x is the linear function W dot x plus B。

The co function looks like this is a convex function， a bow shape or a hammock shape。

And so gradient descent will look like this where you take one step， one step， one step。

 and so on to converge at the global minimum。Now you could try to use the same cost function for logistic regression。

 but it turns out that if I were to write f of x equals1 over 1 plus e to the negative w x plus B。

 and plot the cost function using this value of f of x， then the cost will look like this。

This becomes what's called a non convex cause function is not convex。

 and what this means is that if you were to try to use gradient in descent。

There are lots of local minima that you can get suck in so it turns out that for logistic regression this squared error cost function is not a good choice instead there will be a different cost function that can make the cost function convex again so the gradient descent can be guaranteed to converge to the global minimum the only thing I've changed is that I put the one half inside dis sumation instead of outside dis sumation this will make the math you see later on the slide a little bit simpler。

In order to build a new cost function， one that will use for logistic regression。

 I'm going to change a little bit the definition of the cost function J of W andB in particular。

 if you look inside the summation， let's call this term In the loss on a single training example。

And I'm going to denote the loss via this capital L and is a function of the prediction of the learning algorithm。

 F of x， as well as of the true label y。And so the loss。

 given the predicted F of x and the true label Y is equal in this case to one half of the squared difference。

We'll see shortly that by choosing a different form for this loss function。

 we'll be able to keep the overall cost function， which is1 over m times some of these loss functions to be a convex function。

Now。The loss function inputs F of x and the true label Y and tells us how well we're doing on that example。

I'm going to just write down here the definition of the loss function we' use for logistic regression。

If the label y is equal to 1， then the loss is negative log of f of x。

 and if the label y is equal to0， then the loss is negative log of 1 minus f of x。

Let's take a look at why this loss function hopefully makes sense。

Let's first consider the case of y equals 1 and plot what this function looks like to gain some intuition about what this loss function is doing。

And remember， the loss function measures how well you're doing on one training example and is by summing up the losses on all of the training examples that you then get the cost function。

 which measures how well you're doing on the entire training set。So if you plot log of F。

It looks like this curve here where F here is on the horizontal axis。

And so a plot of negative of the log of F looks like this where we just flip the curve along the horizontal axis。

Notice that it intersects the horizontal axiss at F equals1 and continues downward from there。

Now F is the output of logistic regression， thus F is always between0 and 1 because the output of logistic regression is always between0 and1。

The only part of the function that's relevant is therefore this part over here。

Presponding to F between0 and1。So let's zoom in and take a closer look at this part of the graph。

If the algorithm predicts a probability close to one and the true label is one。

 then the loss is very small， it' pretty much zero because you are very close to the right answer。

Now， continue with the example of the true label Y being1， so say it really is a malignant tumor。

If the algorithm predicts。0。5， then the loss is at this point here。hi is a bit higher。

 but not that high， whereas in contrast， if the am were to have output 0。1。

 if it thinks that there's only a 10% chance of the tumor being malignant，But why really is one。

 it really is malignant， then the loss is this much higher value over here。So when y is equal to one。

 the loss function incentivizes or it nudges or helps push the algorithm to make more accurate predictions because the loss is lowest when it predicts values close to one。

Now， on this slide， we've been looking at what the loss is when y is equal to1。On this slide。

 let's look at the second part of the loss function corresponding to when y is equal to0。

In this case， the loss is negative log of 1 minus f of x。When this function is plotted。

 it actually looks like this。The range of f is limited to zero to1 because logistic regression only outputs values between zero and1。

And if we zoom in， this is what it looks like。So in this plot， corresponding to y equals zero。

 the vertical axis shows the value of the loss for different values of f of x。

So when F is0 or very close to zero， the loss is also going to be very small。

 which means that if the true label is 0 and the model's prediction is very close to0 zero。

 well you nearly got it right， so the loss is appropriately very close to zero。

And the larger the value of F of x gets， the bigger the loss。

 because the prediction is further from the true label zero。And in fact。

 as that prediction approaches one， the loss actually approaches infinity。

Going back to the tumor prediction example。This is that if a model predicts that the patient's tumor is almost certain to be malignant。

 say 99。9% chance of malignancy， but it turns out to actually not be malignant， so y equals zero。

 then we penalize the model with a very high loss。So in this case of y equals 0。

 similar to the case of y equals1 on the previous slide。

 the further the prediction f of x is way from the true value of y， the higher the loss， and in fact。

 if F of x approaches0， the loss here actually goes really。

 really large and in fact approaches infinity。So when the true label is1。

 the algorithm is strongly incentivized not to predict something too close to zero。So in this video。

 you saw why the squared error cost function doesn't work well for logistic regression。

We also defined the loss for a single training example and came up with a new definition for the loss function for logistic regression。

It turns out that with this choice of loss function。

 the overall cost function will be convex and thus you can reliably use gradient and descent to take you to the global minimum。

Proving that this function is convex is beyond the scope of this course。

You may remember that the cost function is a function of the entire training set。

 and is therefore the average or one of m times the sum of the loss function on the individual training examples。

So the cost on a certain set of parameters W and B is equal to1 over M times the sum over all the training examples of the loss on the training examples。

And if you can find the value of the parameters W andB that minimizes this。

 then you'd have a pretty good set of values for the parameters W andB for logistic regression。

In the upcoming optional lab， you get to take a look at how the squared error cost function doesn't work very well for classification because you see that the surface plot results in a very wggly cost surface with many local minima then you take a look at the new logistic loss function and as you can see here this produces a nice and smooth convex surface plot that does not have all those local minima。

So please take a look at the code and the plots after this video。



![](img/f74992895ea0daf2847301edd16148af_3.png)

Alright， so we're seen a lot in this video in the next video let's go back and take the loss function for a single training example and use that to define the overall cost function for the entire training set。

And we'll also figure out a simpler way to write out the cost function。

 which will then later allow us to run gradient descent to find good parameters for logistic regression let's go on to the next video。

So welcome back let's take a look at some techniques that will make gradient descent work much better in this video you see a technique called feature scaling that will enable gradient descent to run much faster。



![](img/f74992895ea0daf2847301edd16148af_5.png)

Let's start by taking a look at the relationship between the size of a feature that is。

 how big are the numbers for that feature and the size of its associated parameter。

As a concrete example， let's predict the price of ahuse using two features， x1。

 the size of thehullse， and x2， the number of bedrooms。

Let's say that X1 typically ranges from 300 to 2，000 square feet。

 and X2 in the dataset set ranges from zero to five bedrooms。So for this example。

 x1 takes on a relatively large range of values， and x2 takes on a relatively small range of values。

Now let's take an example of a housese that has a size of 2，000 square feet， has five bedrooms。

And a price of 500 k or $500，000。For this one training example。

 what do you think are reasonable values for the size of parameters W1 and W2？Well。

 let's look at one possible set of parameterss。Say w1 is 50 and W2 is 0。

1 and B is 50 for the purposes of discussion。So in this case。

 the estimated price in thousands of dollars is 100，000 k here plus 0。5k plus 50 k。

 which is slightly over 100 million， so that's clearly very far from the actual price of $500，000。

And so this is not a very good set of parameter choices for W1 and W2。Now。

 let's take a look at another possibility， say。W1 and W2 were the other way around W1 is 0。

1 and W2 is 50 and B is still also 50。In this choice of W1 and W2。

 W1 is relatively small and W2 is relatively large， 50 is much bigger than 0。1。So here。

 the predicted price is 0。1。Times 2000 plus 50 times 5 plus 50。The first term becomes 200 k。

 the second term becomes 250 k and then plus 50， so this version of the model predicts a price of $500。

000， which is a much more reasonable estimate and happens to be the same price as the true price of the house。

So hopefully you might notice that when a possible range of values of a feature is large。

 like the size in square feet， which goes all the way up to 2000。

 it's more likely that a good model will learn to choose a relatively small parameter of value like 0。

1。Likewise， when the possible values of a feature are small， like the number of bedrooms。

 then a reasonable value for its parameters will be relatively large， like 50。

So how does this relate to gradient in descent？Well。

 let's take a look at a scatter plot of the features where the size in square feet is the horizontal axis x1。

 and the number of bedrooms x2 is on the vertical axis。If you plot the training data。

 you notice that the horizontal axis is on a much larger scale or much larger range of values compared to the vertical axis。

Next， let's look at how the con function might look in a contour plot。

You might see a contour plot where the horizontal axis has a much narrower range， say between0 and1。

 whereas the vertical axis takes on much larger values， say between 10 and 100。

 so the contours form ovals or ellipses and they short on one side and longer on the other。

 and this is because a very small change to W1 can have a very large impact on the estimated price。

 and thus a very large impact on the cost J because W1 tends to be multipplied by a very large number。

 the size in square feet。In contrast， it takes a much larger change in W2 in order to change the predictions much。

 and thus small changes to W2 don't change the cost function nearly as much。

So where does this leave us， this is what might end up happening if you were to run gradient in descent。

 if you were to use your training data as is。Because the contours are so tall and skinny。

 gradient descent may end up bouncing back and forth for a long time before it can finally find its way to the global minimum In situations like this a useful thing to do is to scale the features this means performing some transformation of your training data so that x1 save might now range from0 to1 and x2 might also range from0 to1 so the data points now look more like this and you might notice that the scale of the plot on the bottom is now quite different than the one on top。

The key point is that the rescale x1 and X2 are both now taking comparable ranges of values to each other。

And if you run gradient descent on a cost function defined on this rescaled x1 and x2 using this transform data。

 then the contours will look more like this， more like circles， and less tall and skinny。

 and gradient in descents can find a much more direct path to the global minimum。



![](img/f74992895ea0daf2847301edd16148af_7.png)

So to recap， when you have different features that take on very different ranges of values。

 it can cause gradient descent to run slowly， but rescaling the different features so they all take on comparable range of values can speed up gradient descent significantly。

How do you actually do this， let's take a look at that in the next video。

So what is machine learning in this video you learn a definition of what it is and also get a sense of when you might want to apply it。

 let's take a look together。

![](img/f74992895ea0daf2847301edd16148af_9.png)

Here's a definition of what is machine learning that is attributed to Arthur Samuel。

 He defined machine learning as the few study that gives computers the to learn without being explicitly programmed。

 Salus claim to fame was that back in the 1950s， he wrote a checker' playing program。

 and the amazing thing about this program was that Arthur Samuel himself wasn't a very good checkers player。



![](img/f74992895ea0daf2847301edd16148af_11.png)

What he did was he had programmed a computer to play maybe tens of thousands of games against itself。

 and by watching what sort of board positions tend to delete to wins and what positions tend to delete to losses。

 the Check andplain program learned over time what are good or bad board positions。

By trying to get to good and avoid bad positions， his program learned to get better and better at playing checkers。

Because the computer had the patience to play tens of thousands of games against itself。

 it was able to get so much checkers playing experience that eventually it became a better checkers player than Arthur Samuel himself。

Now throughout these videos， besides me trying to talk about stuff I'll occasionally ask you a question to help make sure you understand the content here's one about what happens if the computer had played far fewer games please take a look and pick whichever you think is a better answer。

Thanks for looking at the quiz and so if you have selected this answer。Would it made it worse。

 then you got it right。In general， the more opportunities you give a learning algorithm to learn。

 the better it will perform if you didn't select the correct answer the first time that's totally okay too the point of these quiz questions isn't to see if you can get them all correct on the first try these questions are here just to help you practice the concepts you're learning。

Aruthur Samuel's definition was a rather informal one。

 but in the next two videos we'll dive deeper together into one of the major types of machine learning algorithms。

In this class you learn about many different learning algorithms。

 the two main types of machine learning are supervised learning and unsupervised learning。

We'll define what these terms mean more in the next couple videos。

Of these two supervised learning is the type of machine learning that is used most in many real world applications。

 and has seen the most rapid advancement and innovation in this specialization which has three causes in total。

 the first and second course will focus on supervised learning。

 and the third will focus on unsupervised learning， recommended systems and reinforcement learning。

By far that most used types of learning algorithms today are supervised learning。

 unsupervised learning and recommend systems。The other thing we're going to spend a lot of time on in this specialization is practical advice for applying learning algorithms。

 This is something I feel pretty strongly about Tea about learning algorithms is like giving someone a set of tools and equally important or even more important then making sure you have great tools is making sure you know how to apply them because you know what good is it if someone were to give you a state of the art hammer or a state of the art hand grow and say good luck now you have all the tools you need to build a three storyhu doesn't really work like that and so too in machine learning。

 making sure you have the tools is really important and so it' making sure that you know how to apply the tools of machine learning effectively So that's what you get in this class the tools as well as the skills that applying them effectively。



![](img/f74992895ea0daf2847301edd16148af_13.png)

I regularly visit with friends and teams in some of the top tech companies。

 and even today I see experienced machine learning teams apply machine learning algorithms to some problems。

 and sometimes they've been going at it for six months without much success。

And when I look at what they're doing， I sometimes feel like I could have told them six months ago that the current approach won't work and it's a different way of using these tools that will give them a much better chance of success。

So in this class， one of the relatively unique things you learn is you learn a lot about the best practices for how to actually develop a practical valuable machine learning system this way you're less likely to end up in one of those teams that end up losing six months going in the wrong direction。

In this class， you gain a sense of how the most skilled machine learning engineers build systems。

 and I hope you finish this class as one of those very rare people in today's world that know how to design and build serious machine learning systems。

So last machine learning in the next video let's look more deeply at what is supervised learning and also what is unsupervised learning in addition you learn when you might want to use each of them supervised and unsupervised learning I'll see you in the next video。

