# 【DeepLearning.AI】监督式机器学习：回归与分类-｜-Supervised-Machine-Learning：-Regression-and-Cla-p06-02_02_特征缩放-第二部分--BV1KcPQzEEQK_p6-

![](img/d55176796bb572762610bae44f249225_0.png)

Let's look at how you can implement features scaling to take features that take on very different ranges of values and scale them to have comparable ranges of value to each other so how do you actually scale features Well。

 if x1 ranges from 3 to 2000 one way to get a scale version of x1 is to take each original x1 value and divide by 2000 the maximum of the range so the scale of x1 will range from 0。

15 up to1。Similarly， since x2 ranges from0 to5， you can calculate a scale version of x2 by taking each original x2 and dividing by 5。

 which is again the maximum， so the scale x2 will now range from 0 to 1。

So if you plot the scaled x1 and x2 on a graph， it might look like this。

In addition to dividing by the maximum you can also do what's called mean normalization。

 So what this looks like is you start with the original features and then you rescale them so that both of them are centered around zero。

 so whereas before they only have values greater than zero now they have both negative and positive values but maybe usually between negative1 and plus1。

So to calculate the mean normal of x1， first find the average also called the mean of x1 on your training set。

 and let's call this mean new one。With this being the Greek alphabet mu， for example。

 you may find that the average of feature1， mu 1 is 600 square feet。 So let's take each X 1。

 subtract the mean mu 1。And then let's divide by the difference， 2000 minus 300。

 where 2000 is the maximum and 300， the minimum， and if you do this。

 you get the normalized x1 to range from negative 0。18 to 0。82。Similarly to me normalize x2。

 you can calculate the average of Fika 2， and for instance， mu 2 may be 2。3。

Then you can take each x2， subtract mu2 and divide by 5 minus0 again， the max 5 minus the min。

 which is0。The mean normalized x2 now ranges from negative 0。46 to 0。54。

 so if you plot the training data using the mean normalized x1 and x2， it might look like this。

There's one last common rescaling method called Z score normalization。

To implement Z score normalization， you need to calculate something called the standard deviation of each feature If you don't know what the standard deviation is。

 don't worry about it， you won't need to know it for this class。

 or if you've heard of the normal distribution or the bell shaper sometimes also called the Gaussian distribution。

 this is what the standard deviation for the normal distribution looks like。

 but if you haven't heard of this you don't need to worry about that either。

 but if you do know what is the standard deviation， then to implement a z score normalization。

 you first calculate the mean mu as well as the standard deviation which is often denoted by the lowercase Greek alphabet sigma of each feature。

So for instance， maybe feature one has a standard deviation of 450 and mean 600。

Then to these or normalize x1， take each x1， subtract mu1， and then divide by the standard deviation。

 which I'm going to denote as Sigma 1。And what you might find is that the score normal x1 now ranges from negative 0。

67 to 3。1。Similarly， if you calculate the second features standard deviation to be 1。

4 and mean to be 2。3， then you can compute x2 minus mu2 divided by sigma 2， and in this case。

 the z score normalized by x2 might now range from negative 1。6 to 1。9。

So if you plot the training data on the normalized x1 and x2 on a graph， it might look like this。

As a rule of thumb when performing feature scaling。

 you might want to aim for getting the features to range from maybe anywhere around negative  one to somewhere around plus one for each feature X。

But these values， negative 1 and plus one can be a little bit loose。

So if the features range from negative 3 to plus 3 or negative 0。3 to plus 0。3。

 all of these are completely okay， so if you have a feature x1 that winds up being between0 and3。

 that's not a problem and you can rescale it if you want。

 but if you don't rescale it it should work okay too。Or if you have a different feature。

 x2 whose values are between negative 2 and plus 0。5， again that's okay， know harm rescaling it。

 but it might be okay if you leave it alone as well。

But if another feature like x3 here ranges from negative 100 to plus 100。

Then this takes on a very different range of values than something from around negative 1 to plus1。

So you're probably better off rescaling this feature x3 so that it ranges from something closer to negative1 to plus1。

Similarly， if you have a feature X4 that takes on really small values， say between negative 0。

001 and plus 0。001， then these values are so small， that means you may want to rescale it as well。

Finally， what if your feature X5， such as measurements of a hospital patient's body temperature ranges from 98。

6 to 105 degrees Fahrenheit in this case these values are around 100 which is actually pretty large compared to other scale features and this will actually cause gradient descents to run more slowly so in this case future rescaling will likely help。

There's almost never any harm to carrying out feature rescaling。

 so when in doubt I encourage you to just carry it out and that's it for feature scaling with this little technique you often be able to get gradient in descent to run much faster。

So that's feature scaling and with or without feature scaling when you run gradient descent。

 how can you know how can you check if gradient descent is really working。

 if it is finding you the global minimum or something close to it in the next video let's take a look at how to recognize if gradient descent is converging and then in the video after that this will lead to discussion of how to choose a good learning rate for gradient descent。



![](img/d55176796bb572762610bae44f249225_2.png)

In the last video you saw the loss function and the cost function for logistic regression In this video you see a slightly simpler way to write out the loss and cost functions so that the implementation can be a bit simpler when we get to gradient descent for fitting the parameters of logistic regression model let's take a look as a reminder here's the loss function that we had defined in the previous video for logistic regression。



![](img/d55176796bb572762610bae44f249225_4.png)

Now， because we're still working on the binary re classificationification problem。

 why is either zero or one？Because y is either zero or1 and cannot take on any value other than0 or1 willll be able to come up with a simpler way to write this loss function。

You can write the loss function as follows。Given the prediction F of x and the target label Y。

 the loss equals negative y times log of F minus。1 minus y times log of1 minus F。

And it turns out this equation， which we just wrote in one line。

 is completely equivalent to this more complex formula up here。Let's see why this is the case。Now。

 remember， why can only take on the values of either one or zero？In the first case。

 let's say y equals1。This first y over here is1， and this1 minus y is 1 minus1。

 which is therefore equal to0， and so the loss becomes negative1 times log of f of x minus0 times a bunch of stuff that becomes0 and goes away。

And so when y is equal to1， the loss is indeed the first term on top negative log of F of x。

Let's look at the second case when y is equal to 0。In this case， this y here is equal to zero。

 so this first term goes away。And the second term is 1 minus0 times that logarithmic term。

So the loss becomes this negative one。Times log of 1 minus F of x。And that's just equal to。

This second term， up here。And so in the case of y equals0。

We also get back the original loss function as defined above。

So what you see is that whether y is1 or zero， the single expression here is equivalent to the more complex expression up here。

 which is why this gives us a simpler way to write the loss with just one equation without separating out these two cases like we did on top。

Using this simplified loss function， let's go back and write out the cost function for literacy regression。

So here again is the simplified loss function。And recall that the cost J is just the average loss。

 average across the entire training set of M examples。

 so is1 over M times the sum of the loss from I equals 1 to M。Now。

 if you plug in the definition in for the simplified loss room above。

 then it looks like this 1 over m times a sum of this term above。

And if you bring the negative signs and move them outside。

 then you end up with this expression over here and this is the cost function。

The cost function that pretty much everyone uses to train logistic regression。Now。

 you might be wondering why do we choose this particular function when there could be tons of other cost functions we could have chosen？

Although we won't have time to go into great detail on this in this class。

 I'd just like to mention that this particular cost function is derived from statistics using a statistical principle called maximum likelihood estimation。

 which is an idea from statistics on how to efficiently find parameters for different models。

And this cost function has the nice property that it is convexed。

But don't worry about learning the details of maximum likelihood iss just a deeper rationale and justification behind this particular cost function。

The upcoming optional lab will show you how the logistic cost function is implemented in code。

 I recommend taking a look at it because you implement this later in the practice lab at the end of the week。

This upcoming optional lab also shows you how two different choices of the parameters will lead to different cost calculations。

 so you can see in the plot that the better fitting blue decision boundary has a lower cost relative to the magenta decision boundary。



![](img/d55176796bb572762610bae44f249225_6.png)

So with the simplified cost function， we're now ready to jump into applying gradient descent to logistic regression。

 let's go see that in the next video。

![](img/d55176796bb572762610bae44f249225_8.png)

Machine learning is creating tremendous economic value today。

I think 99% of the economic value created by machine learning today is through one type of machine learning。

 which is called supervised learning， let's take a look at what that means。

Supervised machine learning or more commonly supervised learning refers to algorithms that learn X to y or input to output mappings。

 the key characteristic of supervised learning is that you give your learning algorithm examples to learn from。

 that include the right answers whereby right answer I mean the correct label Y for given input X。

And is by seeing correct pairs of input X and desired output label Y that the learning algorithm eventually learns to take just the input alone without the output label and gives a reasonably accurate prediction or guess of the output。

Let's look at some examples。If the input X is an email and the output Y。

 is this email spam or not spam？This gives you your spam filter。Or if the input is an audio clip。

And the algorithm's job is to output the text transcript。Then this is speech recognition。

Or if you want to input English and have it output the corresponding Spanish， Arabic， Hindi， Chinese。

 Japanese， or something else translation。Then， that's machine translation。

Or the most lucrative form of supervised learning today is probably used in online advertising。

Nearly all the large online ad platforms have a learning algorithm that inputs some information about an ad and some information about you。

And then tries to figure out if you will click on that ad or not。

 because by showing you ads that you're slightly more likely to click on for these large online ad platforms。

 every click is revenue。This actually drives a lot of revenue for these companies。

This is something I once done a lot of work on， maybe not the most inspiring application。

 but it certainly has a significant economic impact in some companies today。

 or if you want to build a self-driving car， the learning algorithm would take as input and image and some information from other sensors such as a radar or other things。

 and then try to output the position of， say other cars so that your self-driving car can safely drive around the other cars。

Or take manufacturing， I've actually done a lot of work in this sector at landing AI。

You can have a learning algorithm， takes this input， a picture of a manufactured product。

 say a cell phone they just rolled off the production line and have the learning algorithm output whether or not there is a scratch。

 Dent or other defect in the product。 This is called visual inspection and is helping manufacturers reduce or prevent defects in their products。

In all of these applications， you would first train your model with examples of input X and the right answers that is the labels Y。

After the model has learned from these input output or X and Y pairs。

 it can then take a brand new input X， something has never seen before and try to produce the appropriate corresponding output Y。

Let's dive more deeply into one specific example。Say you want to predict housing prices based on the size of thehu。

You've collected some data and say you plot the data and it looks like this。

Here on the horizontal axis is the size of the house in square feet， and yes。

 I live in the United States where we still use square feet。

 I know most of the world uses square meters。And here on the vertical axis is the price of the house in。

 say， thousands of dollars。So with this data， let's say a friend wants to know what's the price for their 750 square foothu？

How can the learning algorithm help you？One thing a learning algorithm might be able to do is say fit the straight line to the data。

And reading off the straight line， it looks like your friend's house could be sold for maybe about。

 I don't know，$150，000。But setting a straight line isn't the only learningarrow you can use。

 there are others that could work better for this application。For example。

 routed in fitting a straight line， you might decide that it's better to fit a curve。

 a function that's slightly more complicated or more complex than a straight line。

If you do that and make a prediction here， then it looks like， well。

 your friend's healths could be sold for closer to $200，000。

One of the things you see later in this class is how you can decide whether to fit a straight line。

 a curve or another function that is even more complex to the data。

Now it doesn't seem appropriate to pick the one that gives your friend the best price。

 but one thing you see is how to get an algorithm to systematically choose the most appropriate line or curve or other thing to fit to this data。

What you've seen in this slide is an example of supervised learning because we gave the algorithm a data set in which the so-called right answer that is the label or the correct price Y is given for every house on the plot。

And the task of the learning algorithm is to produce more of these right answers。

 specifically predicting what is the likely price for other houses like your friend's house。

That's why this is supervised learning。To define a little bit more terminology。

 this housing Christ prediction is a particular type of supervised learning called regression。

 and by regression， I mean we're trying to predict a number from infinitely many possible numbers such as the house prices in our example。

 which could be 150，000 or 70，000 or 183，000 or any other number in between。



![](img/d55176796bb572762610bae44f249225_10.png)

So that's supervised learning， learning input， output or X to Y mappings。

 and you saw in this video an example of regression where the task is to predict a number。

But there's also a second major type of supervised learning problem called classification let's take a look at what that means in the next video。

